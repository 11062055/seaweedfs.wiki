# 详解: 原理 和 代码

```
```

## 说明

```
本仓库的 master 同步原项目的 master 分支.

本仓库的 dev_note 分支对源码进行分析和注释。

git diff dev_note master 可查看所有注释。

git diff dev_note master 只新增额外注释。

所有注释以三个斜杠开始 '///', 以区别和查询。
```

## 简介

```
seaweedfs 是一个应用层的分布式文件系统, 支

持海量数据(只受限于磁盘大小), 支持动态热扩容。

支持多数据中心多机架, 支持数据的异地灾备冗余。
```

## 原理

```
```

### 部署

```
物理分层。Master Servers -> Volume Servers( DC \ Rack)
```

```
Volume Servers 分布在不同数据中心 (DC) 不同机架 (Rack) 上.

上面保存了各个文件的数据和元信息, 且同一个文件可在多个 Volume

Servers 上保存多份, 具体的备份规则可以自己定义.
```

```
Master Servers(奇数个), 通过 raft 选出一个 Leader Master,

Leader Master 保存整个 Volume Servers 的拓扑信息, 结构如下:

Topology -> Data Center-> Rack -> Data Node -> Volume.

这样可以通过 Data Center-> Rack -> Data Node 查找一个 Data

Node 上的所有 Volume 信息. 但是,我们也需要根据一个 Volume 去

查找它所在的所有节点, 所以 Leader Master 还维护另一个结构如下:

Topology -> Collection -> VolumeLayout-> Data Node List

其中, Collection 对 VolumeLayout 的组织是按备份方式分类区分,

VolumeLayout 保存每个 Volume Id 到其具体位置Data Node List

的映射, 并且保存了 Volume 的可读写性质.
```

```
Leader Master 跟各个 Volume Servers 通过心跳保持连接, 并且可

获取各个 Volume Servers 上的卷信息(增\删\过期等). 再将 Volume

的位置信息通过 RPC 方式同步给其余 Master. 当要上传文件时, Leader

Master 还负责分配一个全局唯一且递增的 ID, 作为文件的 ID.
```



### Master 接口

```
/dir/assign

分配 Volume, 即分配一个数据节点和文件id, 之后可以用这个id将数据上传到对应的数据节点节点上去.

Leader Master 首先查找本地的 VolumeLayout 中有没有对应副本数的节点, 如果有就拿出节点出来,

如果没有就进行 Volume 扩容, 同时远程调用对应 Data Mode 节点的 AllocateVolume 方法,分配

Volume, Data Node 将该新增的 Volume 信息通过 SendHeartbeat 发送给 Leader Master, 而

Leader Master 通过 KeepConnected 机制将该数据同步给其余 Master Client.从而完成 Volume

的分配.
```

```
/dir/lookup

查找一个 Volume 的 Location, 如果是 Leader Master 则从本地 Topology 获取, 如果是 普通

Master 则从 Master Client 中获取, 当中的数据是通过 KeepConnected 机制从 Leader Master

中得到的。
```

```
/col/delete

删除一个集合 Collection 下的所有 Volume. 从 Leader Master 的 Topology 中获取一个集合的

所有 Volume Server, 然后 通过 DeleteCollection 向 各 Volume Server 发起远程调用, 删除

硬盘上的所有数据, 之后 Leader Master 再从本地 Topology 中删除该 Volume 的信息.由于只有在

Leader Master 上才有该信息, 所以并不用通知其它 Master 关于该信息. 但是 Volume Server 会

周期性地调用 CollectHeartbeat 收集本地地 Volume 信息, 通过 SendHeartbeat 发送给 Leader

Master, Leader Master 会根据收到地信息对比之前该节点中的老数据, 然后计算得到哪些 Volume 是

下线或者上线了的, 即计算增量, 然后 Leader Master 通过 KeepConnected 机制发给其它 Master.
```

```
/vol/grow

新增 Volume, 逻辑 与 /dir/assign 中的扩容操作一致.
```

```
/vol/vacuum

文件空洞压缩, Leader Master 从本地的 VolumeLayout 中获取各个 Volume 的位置 List, 然后

向各个 Volume Server 发起 VacuumVolumeCheck 远程调用, 以检查垃圾率是否超过指定值, 如果

超过指定大小, 则向 Volume Server 发起远程调用 VacuumVolumeCompact 进行压缩, 在这期间该

Volume 不可写. 压缩过程实际是将.idx文件读入到LevelDb中(删除操作实际是追加到.idx文件尾部),

读完一遍后 LevelDb 中就保存的所有在用的数据, 之后再将 LevelDb 中的数据遍历一遍, 并且从.dat

文件中读取数据保存到临时拷贝文件中, 再将 LevelDb 中的数据dump到临时的.idx文件中去。如果所有

的 Volume Server 上的压缩过程完成了, 再向各个 Volume Server 发起 VacuumVolumeCommit进

行提交压缩(将压缩期间的增量数据拷贝到上述建立的临时 .dat 和 .idx 文件,之后将临时文件rename)。

如果期间哪个 Volume Server 压缩失败了, 则向所有 Volume Server 发起 VacuumVolumeCleanup

远程调用, 删除产生的临时文件。
```

```
/submit

通过 Master 提交文件, 首先执行类似 /dir/assign 的功能进行获取文件id和目标 Volume Server

节点的地址, 然后执行数据的提交到目标节点。目标节点向 Leader Master 查询一个 Volume 的位置,

其逻辑类似于 /dir/lookup, 然后再向所有备份节点上传数据, 然后写入本地, 从而完成所有备份机制。
```


### 关键机制

```
Leader Master 会在 StartRefreshWritableVolumes 中做三件事情。


1. 遍历本地内存map中的所有 Volume, 如果某个 Volume 的大小超过指定大小, 就会将对应的 Volume

从 VolumeLayout 的可写列表中删除. 并且从 VolumeLayout 中获取这个 Volume 的所有 Location,

并从 DataNode -> Rack -> DataCenter -> Topology 调用 UpAdjustActiveVolumeCountDelta,

递减活跃的volume数目。 


2. 遍历本地所有 Collection 中的 VolumeLayout 中的 Volume Location List, 对于非只读 Volume,

调用对应 Volume Server 的 VacuumVolumeCheck 获取 GarbageRatio, 根据指定垃圾率查看是否需要压

缩清除文件空洞, 对于需要压缩的 Volume 则将其从 Leader Master 的 VolumeLayout 的可写列表中删除,

并且向各个 Volume Location List 指定的 Volume Server 发起 VacuumVolumeCompact 请求进行压缩,

如果都压缩成功了则向各个 Volume Server 发起 VacuumVolumeCommit 请求以提交压缩, 并将该 Volume

加入 Leader Master VolumeLayout 可写列表中, 否则向 Volume Server 发起 VacuumVolumeCleanup

请求以清除压缩内容. 该期间这个 Volume 不可写.


3. 各 Master 通过 Raft 进行 Leader Master 选取, Volume Server 由 SendHeartbeat 向 Leader

Master Server 发送心跳, 报告 Volume 状态信息; 各 Master 由 Master Client 的 KeepConnected

操作 从 Leader Master Server 进行数据的同步. 所以, 当查询一个 Volume id 的具体位置时,  Leader

Master 直接从 本地 的 Topology 中读取, 非 Leader Master 则从本地 Master Client 中获取数据.
```



volume 接口:





### 外部依赖

   raft 和 etcd 和 leveldb 和 grpc 和 protobuffer 和 kafka 等

### 关键流程(待写)

怎样选取 leader master

master 之间怎样通信, 怎么保持心跳, 传递什么数据, 怎样保证数据一致性

master volume 之间怎样通信, 怎么保持心跳, 传递什么数据

怎样扩容，或者分配volume bucket.

怎样进行垃圾回收(磁盘碎片回收\复制)

增删查改

副本机制\数据损坏\节点动态上下线

支持远端存储备份 IsRemote( 。

图片缩放。

分块存储。

Redirect重定向。

全内存的优缺点。

kafka异步实时备份。

erasure code 支持多个节点失效恢复, n + m 中任意 m 份失效, 冗余度为 1.x。

失败的文件怎么恢复。

## 代码

### master 相关

所涉及命令 ./weed master

代码注释见: [这里](https://github.com/11062055/seaweedfs/commit/85d0d9fb54d77dde56a883ab286c08e86e0e817a)

### volume 相关

所涉及命令 ./weed volume

代码注释见: [这里](https://github.com/11062055/seaweedfs/commit/d8c6191162fe4a8197212476aa82990547593ce1)