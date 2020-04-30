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

![组织图](https://github.com/11062055/seaweedfs/blob/dev_note/img/deploy.jpeg)

### 组织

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



### Master Server 接口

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


### Master Server 关键机制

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



### Volume Server 接口

```
GET/HEAD /vid/fid/filename  /vid/fid.ext  /vid,fid.ext


从 Volume Server 获取一个文件, 其中 fid 格式为 [NeedleId(8字节)][Cookie(8字节)]. 当接收到请求

后, Volume Server 从所有 DiskLocation 中查找看是否有该 Volume, 如果没有, 就向 Master 发起一个

/dir/lookup 请求, 获取具体位置, 然后返回一个 302 跳转给调用方; 如果数据就在该 Volume Server, 就

把数据读出来, 对比 Cookie 和 CheckSum 是否正确, 如果正确就将数据返回给调用方.
```

```
DELETE /vid/fid/filename  /vid/fid.ext  /vid,fid.ext


删除文件. 当 Volume Server 收到请求后, 从本地读出文件, 并且检查 Cookie 是否相等, 如果相等则将文件

从本地的 Needle Mapper 中删除, 并且往 .dat 文件尾部追加一个 data 为空的 Needle 文件,并且往 .idx

文件中增加一个 size 为无效的记录, 以标志该 Needle 已经被删除了. 所以, 删除文件不进行硬删, 而是软删.

当本地的文件被删除后, 再往其它 Volume Server 发出同样的删除请求, 以删除所有其它的备份文件. 从这里也

能看出, 文件并没有从 .dat 文件中真正删除, 从而会产生垃圾文件, 这就有赖于垃圾回收操作进行空间腾挪压缩.
```

```
PUT /vid/fid/filename  /vid/fid.ext  /vid,fid.ext


上传文件. 当 Volume Server 收到请求后, 检查文件是否已存在, 并检查 Cookie 和 CheckSum 和 Data 是

否相等, 如果相等则直接返回, 否则往 .dat 文件尾部追加一个 Needle 文件,并且往 .idx 文件中增加一条记录

当本地的文件增加以后, 再往其它 Volume Server 发出同样的写入请求, 以提交所有其它的备份文件. 
```

### Volume Server 关键机制

```
总览


Volume Server 是文件实际存储的位置, 对文件的组织是按如下格式进行的: 

      Store -> DiskLocations -> Volumes -> Needles

其中 DiskLocations 对应不同的目录, 每个目录中有很多 Volumes, 每个

Volume 实际是一个硬盘文件 .dat, 其中分段保存一批上传的业务文件, 为了

快速定位一个业务文件在 .dat 中的位置, 每个 Volume 对应个 .idx 文件,

用于保存所有业务文件在 .dat 文件中的偏移量和文件大小, 起到了索引的作用.

为加快查询索引速度, Volume Server 启动时会将 .idx 读到 LevelDb 中,

虽然一个业务文件在多个 Volume Server 作为主备, 但各 Volume Server

是对等的, 平等接收外部请求, 当收到上传业务文件后, 会将文件传到其它机器.
```

```
心跳


Volume Server 和 Master 之间通过 grpc doHeartbeat 心跳保持交互的

通过心跳交互; Volume Server 从 Leader Master 取 VolumeSizeLimit

作为单个 Volume 的大小限制; Leader Master 从 Volume Server 处统计

各 DiskLocation 中的 Volume 总数, 最大的文件 Key Id, .dat 文件大小,

FileCount DeleteCount DeletedSize 这类指标数据;Volume Server 会

周期性地向 Leader Master 报告这类数据, 同时当有新 Volume 增加, 或者

删除, 或者过期回收的时候, 也会向 Leader Master 报告该类数据, 这样一来

Leader Master 就会获得哪些 Volume 分布在哪些 Volume Server, 并对各

Volume Server 的状态有感知.
```

```
空间回收


由于 Needle 的删除是已追加的方式进行软删除的, 所以 .dat 文件中可能会存在

已删除的文件, 所以超过一定比例后就需要回收进行空间压缩. 压缩的过程实际是将

.idx 文件读取到 LevelDb 中, 并且将已经删除和过期的文件过滤, 并且将其输出

到临时 .idx 的拷贝文件 .cpx 中去, 并且按其中的记录读取 .dat 文件中对应的

数据输出到 .cpd 文件中去. 执行完上述复制压缩过程之后, 再进行 Commit, 将

刚才生成的 .cpx 和 .cpd 文件 rename 成 .idx 和 .dat 文件.如果这个间隔

中产生了有新的 Needle, 则将新产生的 Needle 追加到新生成的文件的尾部.
```

```
Needle 格式


Needle业务文件在 .dat 文件中存储的格式分三部分: [Header][Data][EXT]

各部分的组织如下:

Header: [Cookie(4字节)][NeedleId(8字节)][DataSize(4字节)]
Data:   [Data][CheckSum(4字节)][LastAppendNs(4字节)][Padding]
EXT:    [Flags(1字节)]
        [NameSize(1字节)][Name]
        [MimeSize(1字节)][Mime]
        [LastModified(5字节)]
        [TTL:Count(1字节)][TTL:Unit(1字节)]
        [PairsSize(2字节)][Pairs] 

其中 Name 到 Pairs 字段是可选的, 由 Flags 字段的相应位标志有没有该字段
```


### 外部依赖

```
   Raft 和 etcd 和 LevelDb
```

### 特性

```
1.  Master 之间怎样通信, 怎么保持心跳, 传递什么数据, 怎样保证数据一致性.

2.  Master 和 Volume 之间怎样通信, 怎么保持心跳, 传递什么数据.

3.  怎样扩容，或者分配 Volume Bucket.

4.  怎样进行垃圾回收(磁盘碎片回收\复制).

5.  数据增删查改.

6.  副本机制\数据损坏\节点动态上下线.

7.  支持远端存储备份 IsRemote.(待写)

8.  图片缩放.()

9.  分块存储和下载.(待写)

10. Kafka 异步实时备份.(待写)

11. Erasure Code 支持多个节点失效恢复, n + m 中任意 m 份失效, 冗余度为 1.x.(待写)

12. 损坏文件恢复.(待写)

13. 全内存读取文件缺点.
```

## 代码

```
master 分支 实时 同步, dev_note 分支有详尽中文注释.
```

## 扩展

```
1.  Erasure Code.
2.  Raft.
3.  LevelDb.
```