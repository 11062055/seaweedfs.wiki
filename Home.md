# 详解: 原理 和 代码

本仓库的 master 同步原项目的 master 分支.

本仓库的 dev_note 分支对源码进行分析和注释。

git diff dev_note master 可查看所有注释。

所有注释以三个斜杠开始 '///' 。

## 原理

部署图

外部依赖

   raft 和 etcd 和 leveldb

关键流程

## 代码

### master 相关

所涉及命令 ./weed master

代码注释见: [这里](https://github.com/11062055/seaweedfs/commit/85d0d9fb54d77dde56a883ab286c08e86e0e817a)