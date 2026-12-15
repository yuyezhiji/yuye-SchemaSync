# yuye-SchemaSync Roadmap

> 目标：跨环境、跨数据库的 Schema 与数据同步系统 —— 先比对、再同步、可校验、可回滚，避免数据同步导致的数据丢失。

## 版本计划

| 版本 | 时间 | 内容 |
|---|---|---|
| v0.1 | 2027 Q1 | PostgreSQL 11.4：Schema 读取与差异对比、多环境配置（dev/test/staging/prod）、差异报告、CLI、dry-run 预览 |
| v0.2 | 2027 Q1–Q2 | Schema 同步执行（事务、执行前快照、回滚）、对象级选择、表数据全量同步、行数/校验和验证 |
| v0.3 | 2027 Q2–Q3 | 非结构化数据同步（本地文件 / S3 / MinIO）、任务记录与调度 |
| v0.4 | 2027 Q3–Q4 | MySQL 8 / MariaDB 适配、增量同步（WAL/binlog）、断点续传 |
| v0.5 | 2027 Q4–2028 Q1 | Web UI、RBAC、审计日志、告警；SQL Server / Oracle / 国产数据库适配评估 |
| v1.0 | 2028 | 生产可用稳定版；企业版：高可用、审计合规、优先支持、私有化部署 |

## v0.1 任务清单（PostgreSQL 11.4）

- [ ] 配置文件：多环境连接配置（dev / test / staging / prod）
- [ ] PostgreSQL 11.4 连接与连通性检查
- [ ] Schema 读取：表、列、类型、默认值、索引、主键、外键
- [ ] Schema 快照模型（可序列化，便于对比与报告）
- [ ] Schema 差异对比（新增 / 删除 / 变更，含列类型与约束变更）
- [ ] 差异报告输出（文本 / Markdown / JSON）
- [ ] 同步计划预览（dry-run，默认只读不执行）
- [ ] CLI 入口与基本参数
- [ ] 单元测试与集成测试（Docker 起 PostgreSQL 11.4）

## 说明

- 路线图随实际进度调整，优先保证“先比对、可校验、可回滚”的安全边界。
- 资金用途：测试环境与云资源、更多数据库适配、文档与示例、社区维护。
- 赞助 / 支持：https://afdian.com/a/yuyeschemasync
