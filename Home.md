# 详解: 原理 和 代码

## 说明

本仓库的 master 同步原项目的 master 分支.

本仓库的 dev_note 分支对源码进行分析和注释。

git diff dev_note master 可查看所有注释。

所有注释以三个斜杠开始 '///', 以区别和查询。

## 简介

seaweedfs 是一个应用层的分布式文件系统, 支

持海量数据(只受限于磁盘大小), 支持动态热扩容。

支持多数据中心多机架, 支持数据的异地灾备冗余。

## 原理

### 部署图

分层组织。Topology -> Data center -> Rack -> Data node

不同角色。Master -> Slave

raft 和 etcd 起的作用。

### 外部依赖

   raft 和 etcd 和 leveldb 和 grpc 和 protobuffer 和 kafka 等

### 关键流程(待写)

怎样选取 leader master

master 之间怎样通信, 怎么保持心跳, 传递什么数据, 怎样保证数据一致性

master volume 之间怎样通信, 怎么保持心跳, 传递什么数据

怎样扩容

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