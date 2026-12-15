# yuye-SchemaSync 架构设计（草案）

> 状态：早期草案。技术选型与模块划分会随 v0.1 实现持续调整。

## 1. 目标

跨环境、跨数据库的 Schema 与数据同步：

- **先比对**：读取源/目标 Schema，输出差异报告
- **再同步**：按同步计划执行变更
- **可校验**：行数、校验和、对象级检查
- **可回滚**：执行前快照 + 失败回退
- 优先结构化数据（Schema + 表数据），非结构化数据后续支持

## 2. 非目标（v0.1）

- 不做实时 CDC / 双向同步（v0.4 评估增量同步）
- 不覆盖异构数据库之间的字段类型自动映射（先支持同构 PostgreSQL）
- 不提供 Web UI（v0.5）

## 3. 核心概念

| 概念 | 说明 |
|---|---|
| Environment | 一个环境（dev / test / staging / prod）的连接配置 |
| Connection Profile | 主机、端口、库名、用户、SSL 等连接信息 |
| Schema Snapshot | 某一时刻 Schema 的完整只读快照（表、列、索引、约束等） |
| Diff | 两个 Schema Snapshot 的差异集合 |
| Plan | 基于 Diff 生成的同步计划（可预览、可 dry-run） |
| Apply | 执行同步计划（事务 + 快照 + 失败回滚） |
| Verify | 同步后的校验（对象/行数/校验和） |
| Audit Log | 操作记录（谁、何时、对哪个环境做了什么） |

## 4. 安全原则

1. 默认只读：v0.1 只做 Schema 读取与差异对比，不执行变更
2. 显式确认：执行变更需要明确指定目标环境与 dry-run 预览
3. 先快照后执行：执行前保存 Schema/数据快照
4. 事务与回滚：变更尽可能在事务内完成，失败自动回滚
5. 可验证：执行后校验并输出报告
6. 敏感信息不入库：连接密码从环境变量或本地密钥配置读取，不写入仓库

## 5. 初步模块划分（技术栈待定）

```
yuye-SchemaSync/
├── docs/                  # 文档（路线图、架构、赞助）
├── .github/FUNDING.yml    # 赞助链接
├── LICENSE
├── README.md
├── src/ (或 cmd/ 等)      # 代码入口（待技术选型确定后创建）
│   ├── cli/               # 命令行入口
│   ├── config/            # 多环境配置加载
│   ├── connector/         # 数据库连接与 Schema 读取
│   │   └── postgres/      # PostgreSQL 11.4 适配
│   ├── diff/              # Schema 差异对比
│   ├── plan/              # 同步计划与 dry-run
│   ├── apply/             # 执行与回滚（v0.2）
│   └── report/            # 差异报告输出
└── tests/                 # 单元测试与集成测试
```

## 6. 数据流

```
配置(多环境) ──> 连接源/目标库 ──> 读取 Schema Snapshot
                                        │
                                        ▼
                                  Diff 差异计算
                                        │
                                        ▼
                            差异报告 + 同步计划(dry-run)
                                        │
                                (人确认，v0.2 起)
                                        ▼
                            快照 → 事务执行 → 校验 → 回滚/完成
```

## 7. 支持范围

- 首个版本：PostgreSQL 11.4
- 后续兼容：MySQL / MariaDB、SQL Server、Oracle、国产数据库（达梦 / 金仓 / openGauss）、SQLite 等
- 详见 [ROADMAP.md](ROADMAP.md)
