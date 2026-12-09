# Database Technical Notes

数据库运维与原理技术笔记仓库，以 **MySQL（内核、索引、锁、复制、高可用、DDL、故障排查与面试总结）** 为核心，同时包含 SQL、PostgreSQL 与 Linux 运维记录。

```bash
git clone git@github.com:Kiirabi/blog.git
cd blog
```

## 目录总览

| 目录 | 说明 |
|---|---|
| [mysql/InnoDB/](mysql/InnoDB/) | MySQL 体系结构、InnoDB 参数与调优 |
| [mysql/index/](mysql/index/) | 索引原理、规范与常见面试题 |
| [mysql/lock/](mysql/lock/) | 锁机制与加锁分析资料 |
| [mysql/repl/](mysql/repl/) | 主从复制、Binlog、备份与恢复 |
| [mysql/ha/](mysql/ha/) | 高可用架构（MHA / MGR / Orchestrator / VRRP） |
| [mysql/ddl/](mysql/ddl/) | Online DDL、gh-ost 与 pt-osc |
| [mysql/slowlog/](mysql/slowlog/) | 慢查询日志分析 |
| [mysql/somecase/](mysql/somecase/) | 实战案例与排障记录 |
| [mysql/interview/](mysql/interview/) | 面试核心要点、大厂笔记与 OCP 资料 |
| [mysql/ops/](mysql/ops/) | 运维配置模板、监控面板、权限与架构图 |
| [sql/](sql/) | SQL 编写、分析与 Vastbase 笔记 |
| [linux/](linux/) | Linux / CentOS 诊断与内核参考 |
| [pg/](pg/) | PostgreSQL 基础笔记 |
| [percona-qa/](percona-qa/) | Percona QA 测试脚本库 |

---

## 一、MySQL 内核、索引与锁

### 体系结构与 InnoDB
- [MySQL体系结构和组件](mysql/InnoDB/MySQL体系结构和组件.md)
- [MySQL架构体系](mysql/InnoDB/MySQL架构体系.md)
- [InnoDB 参数说明](mysql/InnoDB/Innodb参数.md)
- [INSERT 流程](mysql/InnoDB/insert%20流程.md)
- [MySQL 调优策略](mysql/InnoDB/MYSQL调优策略.md)

### 索引
- [MySQL 基础](mysql/index/MySQL基础%28blog-img.coolsen.cn%29.md)
- [MySQL 索引连环 18 问](mysql/index/MySQL索引连环18问%28blog-img.coolsen.cn%29.md)
- [索引字节限制](mysql/index/索引字节限制.md)
- [up mysql note](mysql/index/up%20mysql%20note.md)
- [uping](mysql/index/uping.md)

### 锁机制
- [MySQL LOCK 解析 (SQL)](mysql/lock/MySQL%20LOCK解析.sql)
- [更多加锁分析与行锁超时参考资料](mysql/lock/)

---

## 二、复制、备份与高可用

### 主从复制、Binlog 与备份
- [复制资料](mysql/repl/复制资料.md)
- [binlog cache 简介](mysql/repl/binlog%20cache简介.md)
- [Event 之 GTID_EVENT](mysql/repl/Event之GTID_EVENT；.md)
- [MySQL · Event 格式](mysql/repl/MySQL%20·%20Event格式.md)
- [MySQL BINLOG (my2sql)](mysql/repl/MySQL%20BINLOG%28my2sql%29.md)
- [MYSQLBINLOG 使用记录](mysql/repl/MYSQLBINLOG使用记录：.md)
- [MySQL 备份汇总](mysql/repl/MySQL%20备份汇总.md)
- [Clone 插件 (plugin_clone)](mysql/repl/plugin_clone.md)
- [云 MySQL 数据恢复至自建 MySQL](mysql/repl/云MySQL%20数据恢复至自建MySQL.md)

### 高可用架构
- [高可用架构 MHA](mysql/ha/MHA/高可用架构MHA.md)
- [MGR 高可用](mysql/ha/MGR/MGR%20高可用.md)
- [Orchestrator - Raft MySQL (Percona)](mysql/ha/Orchestrator%20-raft%20MySQL（percona）.md)
- [MySQL VRRP](mysql/ha/or/MySQL%20vrrp.md)

---

## 三、DDL 与慢查询优化

### 在线 DDL
- [Online DDL](mysql/ddl/Online%20DDL%28202103%29.md)
- [MySQL DDL 阻塞](mysql/ddl/MySQL%20DDL阻塞.md)
- [gh-ost](mysql/ddl/ghost.md)
- [gh-ost 与 pt-online-schema-change 对比](mysql/ddl/ghost%20与%20pt-online-schema-change.md)

### 慢查询分析
- [MySQL SLOW LOG 分析](mysql/slowlog/MySQL%20SLOW%20LOG分析.md)

---

## 四、实战案例、面试与运维工具

### 实战案例
- [备份失败 flush table 排查](mysql/somecase/备份失败flushtable.md)
- [浅谈 binlog format](mysql/somecase/浅谈binlog%20format.md)
- [OGG SQLServer—MySQL](mysql/somecase/OGG%20SQLServer—MySQL.md)

### 面试与认证
- [MySQL 面试核心要点与专题清单 (case.md)](mysql/interview/case.md)
- [字节相关笔记](mysql/interview/字节.md)
- [OCP 8.0 认证参考 (PDF)](mysql/interview/ocp8.0.pdf)

### 运维配置、监控与架构图
- [MySQL Role 权限管理](mysql/ops/MySQLrole.md)
- [my.cnf 配置模板](mysql/ops/mycnf/)
- [MySQL Exporter Grafana 面板](mysql/ops/MySQL%20Exporter%20Dashboard-UPDATE202507181640.json)
- [mysqld_exporter 采集项说明](mysql/ops/mysqld_exporter_collect.txt)
- [MySQL Shell 拆模记录](mysql/ops/MySQL-Shell拆模.txt)
- [架构与原理图 (2PC / 备份等)](mysql/ops/diagrams/)

### 实用运维笔记
- [percona-toolkit 简单使用汇总](mysql/somecase/资料/percona-toolkit%20简单使用汇总：.md)
- [MySQL 误删数据文件解决方法](mysql/somecase/资料/MySQL%20误删数据文件解决方法：.md)
- [MySQL dump 限流数据](mysql/somecase/资料/MySQL%20dump限流数据：.md)
- [MySQL LOAD DATA](mysql/somecase/资料/MySQL%20LOAD%20DATA.md)
- [MySQL SHELL](mysql/somecase/资料/MySQL%20SHELL.md)
- [MySQL TSHARK 网络抓包](mysql/somecase/资料/MySQL%20TSHARK网络抓包.md)
- [MySQL INSERT 流程](mysql/somecase/资料/MySQL%20INSERT%20流程.md)

### 日常命令速查
- [常用 SQL 与运维命令速查 (blog.md)](blog.md)

---

## 五、SQL、PostgreSQL 与 Linux

### SQL
- [Base SQL](sql/base%20sql.md)
- [SQL Analyze](sql/sql%20analyze.md)
- [US SQL](sql/us%20sql.md)
- [Vastbase G100](sql/vastbaseG100.md)

### Linux / CentOS
- [CentOS 诊断笔记](linux/centos%20diagnostic.md)

### PostgreSQL
- [PostgreSQL 基础速记](pg/pgbasic.txt)

---

## 六、延伸资料与工具库

- [综合学习笔记 (MySQL 实战 45 讲 / Redis / OS / 网络 / Java 等)](mysql/somecase/资料/Note/)
- [MySQL Tech (何登成技术分享索引)](mysql/somecase/资料/MySQL%20tech_何登成/)
- [社区技术分享 Slides](mysql/somecase/资料/slides/)
- [Percona QA 测试脚本库](percona-qa/)
