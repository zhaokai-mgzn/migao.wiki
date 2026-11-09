# Wiki 索引

> 本仓 = **观星台 —— 布艺行业 AI 经营平台**。读法：先按「你要做什么」选入口；产品定位先读 [Home](Home) → [Product](Product)。
> 本页只做索引，正文在各自页面。易变现值（工具数 / 版本 / 表数 / workflow 数）一律现取，不抄数（issue #5082）。

## 1. 产品与架构

| 场景 | 先读 |
|------|------|
| 不了解项目整体 | [Home](Home) |
| **产品定位 / 四端 / 能力地图 / 能力边界** | **[Product](Product)** |
| 系统拓扑 / 多租户 / 数据模型 / AI 链路 | [Architecture](Architecture) |
| 四个前端包与路由 | [Frontend](Frontend) |
| AI 服务 / 工具 / Skill / 知识检索 | [AI-Agent](AI-Agent) |
| **Skill / Tool 设计范式** | **[agent-design-standard](agent-design-standard)** |
| **Agent 能力研发范式（声明=投影 / 元守卫 / 现实快照）** | **[agent-capability-paradigm](agent-capability-paradigm)** |
| **B 端 Agent 写操作边界（去留清单 / 补回前提）** | **[agent-write-boundary](agent-write-boundary)** |
| **B 端 Agent 功能设计（能力地图 / 判据来源）** | **[agent-feature-design](https://github.com/zhaokai-mgzn/migao/blob/main/docs/agent-feature-design.md)** |
| 数据库 / 建库脚本 / 迁移 | [Database](Database) |
| 权限 / 认证 | [RBAC](RBAC) |
| **算料 / 计价规则真值源** | **[curtain-fabric-quote-rules](https://github.com/zhaokai-mgzn/migao/blob/main/docs/curtain-fabric-quote-rules.md)**（`curtain_calc` 的公式与常量；漂移守卫 `tests/unit_ci_workflows/test_prose_constant_drift_guard.py`） |
| **生产 / 工序术语真值源** | **[curtain-production-process-standard](https://github.com/zhaokai-mgzn/migao/blob/main/docs/curtain-production-process-standard.md)** · [curtain-production-rules](https://github.com/zhaokai-mgzn/migao/blob/main/docs/curtain-production-rules.md) |

## 2. 研发与质量

| 场景 | 先读 |
|------|------|
| 首次搭建 / 本地运行 | [Quick-Start](Quick-Start) |
| 写代码前确认规范 | [Development](Development) |
| **改了某个面 ⇒ 还该跑哪几条具名判据** | **[Change-Blast-Radius](Change-Blast-Radius)** |
| **写码最少化（防过度建设 / 加依赖前）** | **[Code-Minimalism](Code-Minimalism)** |
| **加表 / 加列 / 加 JSONB 前（防 ERP 化）** | **[Domain-Modeling](Domain-Modeling)** |
| **并行开发 / 契约一致性** | **[CONTRACT-LEDGER](CONTRACT-LEDGER)** + **[DEV-FLOW](DEV-FLOW)** |
| 测试体系 | [Testing](Testing) |
| **测试工程规范（拆分 / ignore / 脱敏 / 分层）** | **[test-engineering-standards](https://github.com/zhaokai-mgzn/migao/blob/main/docs/testing/test-engineering-standards.md)** |
| **冒烟数据质量（空态不得冒充绿 / 必须带 SKU / 清理自证）** | **[smoke-data-quality](https://github.com/zhaokai-mgzn/migao/blob/main/docs/testing/smoke-data-quality.md)** |
| **查全库有没有「测试声明了不存在的用例 id」** | **[case-ids-dangling](https://github.com/zhaokai-mgzn/migao/blob/main/docs/testing/case-ids-dangling.md)**（`python3 .github/case_ids_dangling.py`；报告面列全貌，基线面新增即红） |
| **AI 可执行验收协议（验收 / 评测结论前的必读）** | **[acceptance-protocol](https://github.com/zhaokai-mgzn/migao/blob/main/docs/testing/acceptance-protocol.md)** |
| 评测环境分工 | [eval-environments](https://github.com/zhaokai-mgzn/migao/blob/main/docs/testing/eval-environments.md) |
| 评测流水线性能账 | [eval-pipeline-performance](https://github.com/zhaokai-mgzn/migao/blob/main/docs/testing/eval-pipeline-performance.md) |
| LLM 发现 → 确定性下沉 | [llm-finding-sinking](https://github.com/zhaokai-mgzn/migao/blob/main/docs/testing/llm-finding-sinking.md) |
| C 端对抗评测基线 | [xiaobu-adversarial-baseline](https://github.com/zhaokai-mgzn/migao/blob/main/docs/testing/xiaobu-adversarial-baseline.md) |
| **复杂交互验证机制（契约 / 协议流 / 行为）** | **[interaction-verification](https://github.com/zhaokai-mgzn/migao/blob/main/docs/testing/interaction-verification.md)** |
| **检查功能自洽性（闭环谓词 P0/P1/P2）** | **[self-consistency-checklist](self-consistency-checklist)** |
| **真库 / 现场只读复核包** | **[production-readonly-verification-pack](https://github.com/zhaokai-mgzn/migao/blob/main/docs/testing/production-readonly-verification-pack.md)** |
| **终端壳差异验收矩阵** | **[terminal-shell-capability-matrix](https://github.com/zhaokai-mgzn/migao/blob/main/docs/testing/terminal-shell-capability-matrix.md)**（issue #8609） |

## 3. 运行与部署

| 场景 | 先读 |
|------|------|
| CI/CD 流水线 | [CI-CD](CI-CD) |
| 部署 / 环境变量 / 回滚 | [Deployment](Deployment) |
| 可观测性 / 监控 / ARMS | [Observability](Observability) |
| **合规 / AI 客服新国标 GB/T 47746-2026** | [gb47746-2026-compliance](gb47746-2026-compliance) |
| 遇到问题 | [Troubleshooting](Troubleshooting) |
| **生产最小可观测（5xx / 证书 / 发布失败）** | [observability-minimum](https://github.com/zhaokai-mgzn/migao/blob/main/docs/deployment/observability-minimum.md) |
| TLS 证书续期 | [tls-renewal](https://github.com/zhaokai-mgzn/migao/blob/main/docs/deployment/tls-renewal.md) |
| 终端发布与回滚 | [terminal-release](https://github.com/zhaokai-mgzn/migao/blob/main/docs/deployment/terminal-release.md) |
| 微信扫码打开小程序 | [wechat-mini-program-qr](https://github.com/zhaokai-mgzn/migao/blob/main/docs/deployment/wechat-mini-program-qr.md) |
| 试用客户上线 runbook | [trial-onboarding](https://github.com/zhaokai-mgzn/migao/blob/main/docs/deployment/trial-onboarding.md) |

## 4. 专题台账与归档

| 场景 | 先读 |
|------|------|
| **陈旧快照 / 移动靶的判定（真相源契约）** | **[truth-source-contract](truth-source-contract)**（统一审计入口 `python3 scripts/drift_audit.py`） |
| **门禁豁免口子总账** | **[gate-exemption-ledger](gate-exemption-ledger)**（每个数字附复算命令） |
| 研发模式三维平衡（墙钟 / 质量 / token） | [Dev-Mode-Balance](Dev-Mode-Balance) |
| 审计归档（2026-09-17，冻结快照） | **已迁至私有仓 `migao-internal`** —— 迁出记录见 [internal-assets-migration](internal-assets-migration) |
| 上游框架出处（二郎神 / ershen，已删除） | [upstream-ershen-archive](upstream-ershen-archive) |
| 内部资产迁出公开仓 | [internal-assets-migration](internal-assets-migration) |
| API 参考 | [api-reference](https://github.com/zhaokai-mgzn/migao/blob/main/docs/api/api-reference.md) |
| 建库脚本 | [schema.sql](https://github.com/zhaokai-mgzn/migao/blob/main/backend/admin-api/src/main/resources/db/init/schema.sql)（唯一建库脚本；机制见 [Database](Database)） |
| 部署踩坑 / 检查单 | [swas-migration-lessons](https://github.com/zhaokai-mgzn/migao/blob/main/docs/deployment/swas-migration-lessons.md) · [deployment-checklist](https://github.com/zhaokai-mgzn/migao/blob/main/docs/deployment/deployment-checklist.md) |
