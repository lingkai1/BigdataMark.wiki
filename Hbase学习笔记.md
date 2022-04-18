# Hbase学习笔记

## 概述

数据存储使用HBase来承接，HBase是一个开源的、面向列（Column-Oriented）、适合存储海量非结构化数据或半结构化数据的、具备高可靠性、高性能、可灵活扩展伸缩的、支持实时数据读写的分布式存储系统。

## 典型特征：

- **大表**

  一个表可以有上亿行，上百万列

- **列存储**

- **稀疏**

  表中为空（null）的列不占用存储空间

  

## Hbase结构

![img](https://support.huaweicloud.com/productdesc-mrs/zh-cn_image_0264277992.png)

- **Hmaster**

  又叫HMaster，在HA模式下，包含主用Master和备用Master。

  - 主用Master：负责HBase中RegionServer的管理，包括表的增删改查；RegionServer的负载均衡，Region分布调整；Region分裂以及分裂后的Region分配；RegionServer失效后的Region迁移等。
  - 备用Master：当主用Master故障时，备用Master将取代主用Master对外提供服务。故障恢复后，原主用Master降为备用。

- **Client**

  Client使用HBase的RPC机制与Master、RegionServer进行通信。Client与Master进行管理类通信，与RegionServer进行数据操作类通信。

- **RegionServer**

   RegionServer负责提供表数据读写等服务，是HBase的数据处理和计算单元。RegionServer一般与HDFS集群的DataNode部署在一起，实现数据的存储功能。

- **ZooKeeper**

  ZooKeeper为HBase集群中各进程提供分布式协作服务。各RegionServer将自己的信息注册到ZooKeeper中，主用Master据此感知各个RegionServer的健康状态。

- **HDFS**

  HDFS为HBase提供高可靠的文件存储服务，HBase的数据全部存储在HDFS中。



## Hbase原理

![img](https://support.huaweicloud.com/productdesc-mrs/zh-cn_image_0264277954.png)

HBase以表的形式存储数据，数据模型如图所示。表中的数据划分为多个Region，并由Master分配给对应的RegionServer进行管理。

每个Region包含了表中一段RowKey区间范围内的数据，HBase的一张数据表开始只包含一个Region，随着表中数据的增多，**当一个Region的大小达到容量上限后会分裂成两个Region**。您可以在创建表时定义Region的RowKey区间，或者在配置文件中定义Region的大小。

| **名称**      | **描述**                                                     |
| :------------ | ------------------------------------------------------------ |
| RowKey        | 行键，相当于关系表的主键，每一行数据的唯一标识。字符串、整数、二进制串都可以作为RowKey。所有记录按照RowKey排序后存储。 |
| Timestamp     | 每次数据操作对应的时间戳，数据按时间戳区分版本，每个Cell的多个版本的数据按时间倒序存储。 |
| Cell          | HBase最小的存储单元，由Key和Value组成。Key由row、column family、column qualifier、timestamp、type、MVCC version这6个字段组成。Value就是对应存储的二进制数据对象。 |
| Column Family | 列族，一个表在水平方向上由一个或多个Column Family组成。一个CF（Column Family）可以由任意多个Column组成。Column是CF下的一个标签，可以在写入数据时任意添加，因此CF支持动态扩展，无需预先定义Column的数量和类型。HBase中表的列非常稀疏，不同行的列的个数和类型都可以不同。此外，每个CF都有独立的生存周期（TTL）。可以只对行上锁，对行的操作始终是原始的。 |
| Column        | 列，与传统的数据库类似，HBase的表中也有列的概念，列用于表示相同类型的数据。 |