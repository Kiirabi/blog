# 面试案例

## 一、核心知识点

### 1. 索引
- InnoDB 使用 B+Tree:非叶子节点只存键,叶子节点存数据并通过双向链表相连,范围查询高效。
- 聚簇索引(主键)叶子存整行数据;二级索引叶子存主键值,需要回表;覆盖索引可避免回表。
- 最左前缀原则;索引下推(ICP);避免在索引列上做函数/隐式类型转换。
- 树高通常 3~4 层即可支撑千万~亿级数据。

### 2. 双写(Doublewrite Buffer)
- 问题:InnoDB 页 16KB,而操作系统/磁盘写入以 4KB 为单位,宕机可能造成"部分写"(页损坏),redo 无法修复损坏的页。
- 原理:脏页刷盘前,先顺序写入 doublewrite 区(共享表空间中 2MB),再写入数据文件;崩溃恢复时若数据页损坏,用 doublewrite 中的副本还原,再应用 redo。

### 3. SQL 执行过程
- 客户端 → 连接器(认证/权限) → 查询缓存(8.0 已移除) → 解析器(词法/语法) → 优化器(选索引、join 顺序) → 执行器 → 存储引擎。
- 更新语句:执行器调用引擎 → 写 undo → 修改 Buffer Pool 页 → 写 redo(prepare) → 写 binlog → redo commit(两阶段提交)。

### 4. MVCC
- 依赖:隐藏列(DB_TRX_ID、DB_ROLL_PTR)、undo log 版本链、ReadView。
- ReadView:m_ids、min_trx_id、max_trx_id、creator_trx_id,用于判断版本可见性。
- RC 每次查询生成 ReadView;RR 在第一次查询时生成,复用至事务结束。
- 快照读用 MVCC;当前读(select ... for update / DML)用锁。

### 5. MySQL 三大特性
- 通常指 InnoDB 三大特性:插入缓冲(Change Buffer)、两次写(Doublewrite)、自适应哈希索引(AHI)。(另有 预读 Read-Ahead)
- 或事务 ACID:原子性(undo)、一致性、隔离性(锁+MVCC)、持久性(redo)。

### 6. MySQL 主从复制
- 流程:主库写 binlog → 从库 IO 线程拉取写入 relay log → SQL 线程回放。
- 模式:异步、半同步(after_sync / loss-less)、MGR 组复制。
- binlog 格式:statement / row / mixed,推荐 row。
- 复制方式:position 与 GTID。
- 并行复制演进:5.6 按库 → 5.7 LOGICAL_CLOCK(基于组提交 last_committed/sequence_number) → 8.0 WRITESET。

### 7. 复制的演进与分库分表
- 单机 → 主从读写分离 → 一主多从/级联 → 垂直拆分(按业务分库) → 水平拆分(分库分表)。
- 分片策略:range、hash、一致性哈希;全局唯一 ID(雪花、号段);
- 带来的问题:分布式事务(2PC/TCC/Seata)、跨库 join、跨库分页、扩容迁移、主从延迟导致读不一致。
- 中间件:ShardingSphere、MyCat、Vitess 等。

### 8. redo / undo
- redo log:物理日志,WAL,保证持久性(crash-safe);循环写,先写 log buffer,按 innodb_flush_log_at_trx_commit 刷盘(1 最安全)。
- undo log:逻辑日志,保证原子性(回滚)和 MVCC;由 purge 线程清理。
- binlog 是 Server 层逻辑日志,用于复制和恢复;与 redo 靠两阶段提交保证一致。

### 9. 事务隔离级别
| 级别 | 脏读 | 不可重复读 | 幻读 |
|---|---|---|---|
| READ UNCOMMITTED | 是 | 是 | 是 |
| READ COMMITTED | 否 | 是 | 是 |
| REPEATABLE READ(默认) | 否 | 否 | InnoDB 通过 MVCC + Next-Key Lock 基本解决 |
| SERIALIZABLE | 否 | 否 | 否 |

### 10. 备份原理
- 逻辑备份:mysqldump / mydumper,导出 SQL,`--single-transaction` 利用 RR 一致性快照,适合小库。
- 物理备份:xtrabackup,拷贝数据文件 + 持续拷贝 redo,最后 FTWRL/备份锁获取 binlog 位点,prepare 阶段应用 redo 做崩溃恢复。
- 增量备份基于 LSN;恢复 = 全备 + 增量 + binlog 回放至时间点(PITR)。

### 11. 锁
- 粒度:全局锁、表锁(MDL、意向锁)、行锁。
- 行锁类型:Record Lock、Gap Lock、Next-Key Lock、插入意向锁;共享锁(S)/排他锁(X)。
- RR 下范围查询/不存在记录的等值查询会加间隙锁,防幻读;RC 下无间隙锁。
- 死锁:循环等待,InnoDB 自动检测并回滚代价小的事务;`innodb_lock_wait_timeout` 控制等待超时。

### 12. MySQL 体系结构
- Server 层:连接器、解析器、优化器、执行器、内置函数。
- 存储引擎层(插件式):InnoDB、MyISAM 等。
- InnoDB 内存:Buffer Pool(LRU 冷热分区)、Change Buffer、Log Buffer、AHI;磁盘:表空间、redo、undo、doublewrite。
- 后台线程:Master、IO、Purge、Page Cleaner。

---

## 二、面试专题清单

### 1. xtrabackup 原理
- 启动时记录 LSN,拷贝 ibd 文件,同时后台线程持续复制 redo;
- 拷贝完 InnoDB 后,执行 `FLUSH TABLES WITH READ LOCK`(或 LOCK INSTANCE FOR BACKUP)拷贝非 InnoDB 表并记录 binlog 位点;
- `--prepare`:apply redo(前滚)、rollback 未提交事务,使备份一致;
- 对比 mysqldump:速度快、恢复快、支持增量/流式/压缩。

### 2. 高可用:MHA 原理与架构
- 组件:Manager + Node;Manager 监控主库,Node 部署在每个 MySQL 上。
- 故障切换流程:
  1. 探测主库故障(多次 ping,二次确认);
  2. 尝试通过 SSH 保存主库 binlog;
  3. 选择最新的从库作为候选主(数据最新、candidate_master 优先);
  4. 补齐 relay log 差异数据,应用到其他从库;
  5. 提升新主、其余从库 change master 指向新主;
  6. VIP 漂移 / 脚本通知应用。
- 局限:单 Manager 有单点,异步复制可能丢数据(配合半同步)。
- 其他方案:MGR、InnoDB Cluster、Orchestrator、PXC。

### 3. 隔离级别与唯一索引触发的锁机制
- 唯一索引等值查询命中:退化为记录锁(Record Lock)。
- 唯一索引等值未命中:在间隙加 Gap Lock。
- 唯一索引范围查询:Next-Key Lock。
- 插入唯一键冲突时,会对冲突记录加 S 锁(RR 下为 Next-Key S 锁),并发 insert 同一唯一键易引发死锁。
- RC 隔离级别下大部分只有记录锁,死锁和锁冲突概率更低。

### 4. 主从原理与 SQL 线程算法
- 单线程 SQL 回放是延迟主因。
- 并行复制:
  - 5.6:DATABASE 级别;
  - 5.7:LOGICAL_CLOCK,同一组提交(last_committed 相同)的事务可并行;
  - 8.0:WRITESET,基于写集合冲突检测,无冲突即可并行,进一步提升并行度;
- 相关参数:`slave_parallel_type`、`slave_parallel_workers`、`slave_preserve_commit_order`、`binlog_transaction_dependency_tracking`。
- 延迟排查:`Seconds_Behind_Master`、大事务、无主键表(row 格式全表扫描)、从库 IO 压力。

### 5. 监控指标
- 连接:Threads_connected / Threads_running、Max_used_connections、Aborted_connects。
- 性能:QPS/TPS(Questions、Com_*)、慢查询数、Select_full_join、临时表。
- InnoDB:Buffer Pool 命中率、脏页比例、redo 写入量、行锁等待(Innodb_row_lock_waits/time)、History list length。
- 复制:延迟、IO/SQL 线程状态、GTID 差异。
- 系统:CPU、IO 利用率、磁盘空间、网络。
- 工具:Prometheus + mysqld_exporter + Grafana、PMM、Zabbix。

### 6. 死锁监控
- `SHOW ENGINE INNODB STATUS` 查看 LATEST DETECTED DEADLOCK。
- 开启 `innodb_print_all_deadlocks=ON`,将所有死锁记录到错误日志。
- 8.0 通过 `performance_schema.data_locks`、`data_lock_waits`、`sys.innodb_lock_waits` 查看锁等待;5.7 使用 `information_schema.INNODB_LOCKS / LOCK_WAITS`。
- 避免死锁:按固定顺序访问资源、缩短事务、减少大事务、合理索引、降低隔离级别、重试机制。

### 7. 故障处理(思路)
- 通用步骤:止损 → 定位 → 修复 → 复盘。
- 常见场景:
  - CPU/IO 飙高:`show processlist`、慢日志、kill 问题 SQL;
  - 连接数打满:排查连接泄漏、长事务,调大 max_connections、使用连接池;
  - 主从延迟/中断:跳过错误、重做从库、排查大事务;
  - 磁盘满:清理 binlog/ibdata/临时文件、扩容;
  - 误删数据:binlog 闪回(binlog2sql、my2sql)、备份+PITR;
  - MDL 锁阻塞:查询长事务并 kill,`performance_schema.metadata_locks`。
  - 宕机无法启动:查看 error log,`innodb_force_recovery` 导出数据。

### 8. DDL
- Online DDL:`ALGORITHM=INSTANT / INPLACE / COPY`,`LOCK=NONE/SHARED/EXCLUSIVE`;
- 8.0 INSTANT 加列仅修改元数据,秒级完成。
- DDL 需要 MDL 排他锁,遇到长事务会阻塞,并进一步阻塞后续所有查询(排队雪崩)。
- 大表变更工具:pt-online-schema-change、gh-ost(基于 binlog 异步,对主库影响小,可暂停)。
- 注意主从延迟:DDL 在从库串行回放。

### 9. InnoDB 特性(八股)
- 支持事务(ACID)、行级锁、MVCC、外键、崩溃恢复。
- 聚簇索引、Change Buffer、Doublewrite、自适应哈希、预读。
- Buffer Pool 的改进 LRU(young/old 区,避免全表扫描污染)。
- Checkpoint 机制(Sharp / Fuzzy)、脏页刷新策略。
- 对比 MyISAM:事务、锁粒度、崩溃恢复、count(*) 、全文索引。

### 10. B+Tree 索引原理
- 多路平衡查找树,节点大小 = 页大小(16KB),降低磁盘 IO 次数。
- 对比 B 树:B+ 树非叶子节点不存数据,扇出更大、树更矮;叶子有链表,范围扫描更快;查询性能稳定。
- 对比 Hash:不支持范围、排序;对比红黑树/二叉树:树太高、IO 次数多。
- 估算:主键 bigint(8B)+指针(6B)≈14B,一页约 1170 个指针;叶子存 1KB 行约 16 条 → 三层约 1170×1170×16 ≈ 2200 万行。
- 页分裂与页合并;主键建议自增,避免随机插入导致页分裂。
