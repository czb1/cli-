# 第一章 需求背景

## 1.1 业务背景与痛点

Code Agent 每天产生海量"对话链路"——用户提出编码诉求，Agent 通过推理与工具调用（读写文件、执行命令、调用 MCP 等）逐步完成任务。这些链路里**沉淀着大量"如何把某类任务做对"的隐性知识**：踩过的坑、有效的工具调用序列、特定框架/环境下的注意事项。但这些知识目前"用完即弃"：

- **知识不可复用**：成功经验只活在那一条链路里，下一次会话无法受益，Agent 反复"重新踩坑"。
- **依赖人工沉淀**：固化为可复用 Skill 主要靠人工编写，规模化瓶颈明显——写得慢、覆盖窄、更新滞后。
- **价值未被回收**：真实使用数据是最贴近线上分布的高价值语料，却没有自动化通路把它转化为能力资产。

因此需要一条**自动化"飞轮"**：把链路日志沉淀为会话摘要，自动归纳出可复用 Skill 并上传扶摇市场供调用，让"使用 → 沉淀 → 复用 → 再使用"正向循环。

## 1.2 项目目标与预期价值

### 1.2.1 总体目标

构建一条从 **链路日志 → 会话摘要 → Skill → 扶摇市场** 的自动化流水线，**无需人工编写**即可从真实使用数据中持续产出可复用的 Code Agent Skill。

### 1.2.2 能力演进路线（提取 → 进化 → 合并）

系统的长期形态是一个完整的 Skill 生命周期管理能力，分三阶段演进：

| 阶段 | 能力 | 解决的问题 | 本期范围 |
|------|------|-----------|----------|
| **提取（Extract）** | 从单次会话归纳出新的候选 Skill | 从 0 到 1，把链路知识沉淀成 Skill | **本期实现** |
| 进化（Evolve） | 用新的会话经验持续修订、增强已有 Skill | 让 Skill 随使用越用越好（补充失败防护、强化有效策略） | 后续迭代 |
| 合并（Merge） | 把同域、重叠的多个 Skill 归并去重为一个权威 Skill | 防止 Skill 库碎片化、检索困难 | 后续迭代 |

### 1.2.3 预期价值

- **规模化**：把人工沉淀变为自动沉淀，Skill 产能不再受限于人力。
- **贴近线上分布**：Skill 直接来源于真实使用链路，覆盖的是用户真正高频遇到的问题。
- **可复用闭环**：上传扶摇市场后被 Code Agent 调用，形成"使用产生数据、数据反哺能力"的飞轮。

## 1.3 业界能力洞察

对照业界"从 Agent 经验自动沉淀 Skill"的代表工作，明确哪些可借鉴、哪些前提在编码场景不成立，据此确定"如何提取"与"如何保证质量"。

### 1.3.1 业界路径概览

| 代表工作 | 提出方 | 核心思路 | 开源 | 关键前提 |
|----------|--------|----------|------|----------|
| **Trace2Skill**（2026.03） | 阿里 Qwen + ETH Zürich / 北大 / 浙大等 | 并行分析**大量同域轨迹**，多 Agent 提 patch，层级化"无冲突合并"成单一 Skill | 论文公开 | 同质任务 + 可复现评测 |
| **Voyager**（2023） | NVIDIA / MineDojo | Minecraft 中以可执行代码为 Skill，探索 + 自验证后入库 | 是 | 环境可复现、可自动验证 |
| **ACE**（2025.10） | SambaNova + Stanford + UC Berkeley | 把上下文当作"持续演化的 playbook"，生成→反思→治理增量更新 | 是 | **无需标注监督**，靠执行反馈 |
| **Anthropic Agent Skills / skill-creator** | Anthropic（agentskills.io） | 定义 `SKILL.md + scripts/ + references/` 物料格式；走"评测驱动开发" | 是 | 有评测集度量触发/效果 |

### 1.3.2 编码场景的两点关键差异

与最接近的 Trace2Skill（并行分析大量同域轨迹、按频率加权归纳、合并成单一 Skill）相比，编码场景缺两个前提：

- **任务异质性**：Trace2Skill 依赖同质任务（整池都是 Excel 操作）才能靠频率归纳出共性；编码会话跨语言/框架/代码库/任务类型，共性稀薄，频率归纳难奏效。→ **本系统以单次会话为提取单元，不做多轨迹合并**（合并留待后续 Merge 阶段）。
- **评测不可复现**：Trace2Skill / Voyager / skill-creator 的质量保证都依赖可复现评测（成败标签、重放、benchmark）；而用户本地依赖、私有库、运行时状态难以还原，拿不到成败标签、无法重放。→ **本系统改用两道"无需执行"的质量闸门**：① LLM 准入（任务是否完成、是否含可复用知识）；② SubAgent 四维评分（去实体化 / 适用广度 / 增量价值 / 可操作性），不合格则有限次重生成。

### 1.3.3 可借鉴的开源实现

- **ACE（已开源）**：证明无标注监督、仅靠执行反馈即可蒸馏高质量 playbook；其"生成→反思→治理"与本系统"生成→审查→重生成/丢弃"同构。**佐证：无可复现评测 ≠ 无法提取高质量知识。**
- **Voyager**：印证"以脚本为技能载体 + 审查闸门"的有效性。
- **Trace2Skill**：作为后续 Merge 阶段的方法蓝本。

### 1.3.4 对本方案的启示

综合业界洞察，本期"提取"方案的关键取舍及依据：

| 设计决策 | 取舍理由 | 业界依据 |
|----------|----------|----------|
| 以**单次会话**为提取单元，不做多轨迹合并 | 编码任务异质，跨轨迹共性稀薄，频率归纳难奏效 | Trace2Skill 同质前提的反面 |
| 质量保证用 **LLM 准入 + 四维规则评审**，不做评测驱动优化 | 编码环境不可复现，拿不到成败标签、无法重放/建 benchmark | ACE 证明无标注监督可行；区别于 Trace2Skill/Voyager/skill-creator 的评测依赖 |
| 评审强制 **"去实体化"** 维度 | 单会话提取易过拟合该任务的具体实体（路径、库名、变量名）；无法靠"多轨迹频率"自然过滤偶发细节，必须显式约束 | Trace2Skill 所警示的"轨迹局部过拟合" |
| "进化 / 合并"延后，飞轮先跑"提取"主干 | 进化/合并需更充分的同域积累与冲突处理 | ACE（进化）、Trace2Skill（合并）提供后续蓝本 |

## 1.4 项目范围与边界

### 1.4.1 范围内（本期）

- 阶段一：链路日志 ETL，聚合还原会话历史，产出会话摘要表。
- 阶段二：从会话摘要中筛选候选、LLM 准入判定、Master Agent 生成 Skill、SubAgent 四维审查、合格后上传扶摇 Skill 市场。
- 阶段三：前端"我的发布"页面的用户审批与发布、下载、自助上传。
- 按日批次的定时调度编排（采集 → ETL → 提取，天级解耦）。

### 1.4.2 范围外（未来计划）

- **Skill 进化**：用新会话修订/增强已有 Skill。
- **Skill 合并**：跨候选/已上线 Skill 的去重归并。
- **评测驱动优化**：构建可复现评测环境、按跑分迭代 Skill（受环境不可复现约束，本期不纳入）。
- **Skill 被调用后的效果回收闭环**（线上 A/B、收益度量等）。
- 扶摇 Skill 市场自身的实现（本系统仅作为上游生产方对接其上传接口）。

---

# 第二章 需求分析

## 2.1 功能需求

按三个阶段组织。下表中"输入/输出/约束"对应第三章流程设计的实现。

### 2.1.1 阶段一：会话数据 ETL

| 编号 | 功能 | 功能描述 | 输入 / 输出 | 约束条件 |
|------|------|----------|-------------|----------|
| F1-1 | 圈定目标会话 | 取处理批次日（业务日 N）当天出现过的 distinct `session_id` 作为处理范围 | 入：`datalog_gui`；出：目标会话集 | 以 `session_action_time` 前缀匹配圈定当天 |
| F1-2 | 回捞会话全量明细 | 对目标会话**不限日期**回捞全部链路明细，仅保留 10 类关键属性 | 入：目标会话集；出：明细子集 | 保留 `prompt/function_name/function_args/skill_name/response_text/response_body/mcp_server_name/reasoning_text/request_text/result_status`；跨天会话不得被截断 |
| F1-3 | span 级聚合 | 同一 `trace_id+span_id` 内属性按语义优先级拼成 span 块 | 入：明细；出：span 块 | 优先级：prompt→function_name→skill_name→response_text→function_args→response_body |
| F1-4 | session 级聚合 | 同一会话的 span 块按时间拼成 `conversation_history` | 入：span 块；出：会话历史文本 | 排序叠加 `pk_id` 作次级稳定键 |
| F1-5 | 计算会话元数据 | 求 `first_trace_time`；判定 `used_skill`（是否存在非空 `skill_name`） | 入：会话历史；出：元数据字段 | —— |
| F1-6 | 派生问题标记 | `is_problem` = 会话历史是否非 `[PROMPT]` 开头 | 入：会话历史；出：布尔位 | 正常会话应由用户 prompt 起始 |
| F1-7 | 幂等写入摘要 | 以 `session_id` 为主键写入 `session_summary` | 入：摘要记录；出：`session_summary` | 同批次重跑覆盖、结果幂等 |

### 2.1.2 阶段二：Skill 提取

| 编号 | 功能 | 功能描述 | 输入 / 输出 | 约束条件 |
|------|------|----------|-------------|----------|
| F2-1 | 拉取候选轨迹 | 取 `used_skill=false` 的会话作为候选 | 入：`session_summary`；出：候选集 | 优先未沉淀过 skill 的轨迹 |
| F2-2 | 规则过滤 | 剔除 `is_problem`、过短、无实质工具调用等明显不合格会话 | 入：候选集；出：精筛候选 | 规则可配置 |
| F2-3 | LLM 准入判定 | 判定能否产出 skill，判据须**全部满足**：① 任务是否完成 ② 是否含可复用知识 | 入：会话历史；出：通过 / `NO_SKILL`+原因 | 不通过即终止该会话并记录 |
| F2-4 | 生成 Skill | Master Agent 据会话历史归纳生成 Skill 物料 | 入：会话历史；出：`SKILL.md`+`scripts/`+`references/` | 物料对齐 agentskills.io 标准 |
| F2-5 | SubAgent 四维审查 | 从 去实体化 / 适用广度 / 增量价值 / 可操作性 四维各 1–5 分评审 | 入：候选 Skill；出：合格 / 不合格+意见 | 不合格→按意见有限次重生成；超上限→丢弃并记录评分 |
| F2-6 | 上传扶摇市场 | 合格 Skill 经"上传 Skill"推送至扶摇 Skill 市场 | 入：合格 Skill；出：上传结果 | 上传失败重试；多次失败告警并保留物料 |

### 2.1.3 阶段三：Skill 审批与发布

| 编号 | 功能 | 功能描述 | 输入 / 输出 | 约束条件 |
|------|------|----------|-------------|----------|
| F4-1 | 拉取待审列表 | 在待审核界面仅展示本人轨迹产出的待审批 Skill | 入：`user_id`；出：PENDING 列表 | 已通过/已驳回不在此显示 |
| F4-2 | 审批通过 | 通过则置 `APPROVED` 并发布为个人级 Skill | 入：`skill_id`；出：发布结果 | 仅 PENDING 可审批 |
| F4-3 | 审批驳回 | 驳回则置 `REJECTED`，任何页面不再展示 | 入：`skill_id`+意见；出：驳回结果 | 仅 PENDING 可审批 |
| F4-4 | 下载归档 | 对可见 Skill 下载归档包，`download_count` 原子 +1 | 入：`skill_id`；出：归档流 | 已驳回不可下载 |
| F4-5 | 自助上传 | 本地修改后自行上传，生成新的待审批记录 | 入：归档；出：新 PENDING 记录 | 复用上传接口 |

## 2.2 非功能需求

| 维度 | 需明确的内容 | 设计取向 |
|------|--------------|----------|
| **性能** | `datalog_gui` 为超大表，"圈定当天 + 回捞全量"两类查询不能全表扫描 | 在 `(session_id)`、`(session_action_time)` 上建索引（湖仓语境下为分区键+排序/聚簇键）；ETL 错峰跑在凌晨低峰 |
| **可靠性** | 各环节失败可恢复、不互相拖垮 | ETL 以 `session_id` 主键幂等覆盖，可安全重跑；提取按会话粒度隔离，单会话失败不影响其他；上传失败重试+告警保留物料 |
| **可扩展性** | 后续要支持"进化 / 合并"等新阶段 | 各阶段以 `session_summary`、`skill_upload` 为解耦界面，各自独立调度与重跑；上传动作由独立"上传 Skill"承担，便于替换上传目标 |
| **质量可控性** | 环境不可复现，无法靠评测把关 | 双闸门：LLM 准入（粗筛）+ SubAgent 四维评审（细评）+ 有限次重生成；评审显式约束"去实体化"以抑制单会话过拟合；最终由阶段三人工把关 |
| **可维护性** | 多 Agent 协作复杂度需收敛 | 阶段二仅 3 个角色：Master Agent（主控）+ SubAgent（审查）+ 上传 Skill；生成/审查/上传职责分离 |
| **可观测性** | 需可追溯每个会话的处理结局 | 记录 `NO_SKILL`/丢弃原因与四维评分；`session_date` 支持按批次重跑与回溯 |
| **安全性** | 前端接口防越权、归档下载受控 | 除上传走服务间鉴权外，列表/下载/审批需登录态并校验 `user_id` 归属；已驳回不可见、不可下载、不可再审批 |
| **兼容性** | 产出物需被扶摇市场与主流 harness 消费 | Skill 物料对齐 `SKILL.md + scripts/ + references/` 开放标准 |
| **数据时效** | 端到端时延可接受 | 业务日 N 的数据 N+3 日产出 Skill，约 3 天时延；批次每日滚动推进 |

## 2.3 需求优先级

| 优先级 | 需求 | 说明 |
|--------|------|------|
| **高** | F1-1～F1-7（ETL 全流程）、F2-3（准入判定）、F2-4（生成）、F2-5（审查）、F2-6（上传） | 飞轮"提取"主干，缺一不可 |
| **高** | 性能（大表索引/分区）、质量可控性（双闸门） | 直接决定系统能否跑通且产出可用 |
| **中** | F2-1/F2-2（候选拉取与规则过滤）、F4-1～F4-5（审批与发布）、调度编排 | 影响产能与可用闭环，可分批完善规则 |
| **中** | 可靠性（幂等/重试/告警）、可观测性（结局记录） | 保障可运维，可随上线逐步增强 |
| **低** | Skill 进化、Skill 合并、评测驱动优化、效果回收闭环 | 本期范围外，后续迭代（业界蓝本见 1.3.3） |

## 2.4 设计原则与工程约束

### 2.4.1 核心抽象与组件划分

阶段二（Skill 提取）的逻辑被拆分为一组**职责单一、面向接口**的组件，由编排器（Master Agent）协调，而非由单一"上帝类"承担全部逻辑。各组件只依赖抽象、互不直接耦合，可独立替换与测试。

```plantuml
@startuml 阶段二核心抽象与策略接口
skinparam backgroundColor white
skinparam classAttributeIconSize 0
skinparam linetype ortho

interface SessionRepository {
  + listCandidates(date): List<Session>
}
interface SkillRepository {
  + save(record): void
  + findByUser(user, status): List<Skill>
}
interface SessionFilter {
  + accept(session): bool
}
interface AdmissionJudge {
  + judge(history): AdmissionResult
}
interface SkillGenerator {
  + generate(history): SkillArtifact
  + regenerate(artifact, comments): SkillArtifact
}
interface ReviewDimension {
  + name(): string
  + score(skill): int   ' 1..5
}
interface SkillUploader {
  + upload(skill): UploadResult
}
interface PipelineObserver {
  + onEvent(event): void
}

class QualityReviewer {
  - dimensions: List<ReviewDimension>
  + review(skill): ReviewResult
}
class ExtractionOrchestrator <<Master Agent>> {
  + run(session): void
  # filter() / admit() / generate() / review() / upload()
}

ExtractionOrchestrator ..> SessionRepository
ExtractionOrchestrator ..> SessionFilter
ExtractionOrchestrator ..> AdmissionJudge
ExtractionOrchestrator ..> SkillGenerator
ExtractionOrchestrator ..> QualityReviewer
ExtractionOrchestrator ..> SkillUploader
ExtractionOrchestrator ..> SkillRepository
ExtractionOrchestrator ..> PipelineObserver
QualityReviewer o--> "4" ReviewDimension

note right of ExtractionOrchestrator
  · 模板方法：固化提取骨架
  · 中介者：协调 SubAgent 与上传
  · 仅依赖抽象接口(DIP)
end note
note bottom of ReviewDimension
  策略：去实体化 / 适用广度 /
  增量价值 / 可操作性 各为一个实现；
  新增维度即新增实现(OCP)，
  QualityReviewer 与流水线不变
end note
@enduml
```

### 2.4.2 单一职责原则（SRP）

- 每个模块仅承担一个清晰、可描述的职责。
- 核心职责拆分为：
  - 会话取数与聚合（阶段一 ETL）
  - 候选规则过滤（`SessionFilter`）
  - LLM 准入判定（`AdmissionJudge`）
  - Skill 物料生成（`SkillGenerator`）
  - 四维质量审查（`QualityReviewer` + `ReviewDimension`）
  - 上传扶摇市场（`SkillUploader`）
  - 审批状态流转（审批状态机，见 3.4.3）
- 避免"上帝类"：提取流程由 **Master Agent 编排器**协调，编排器只负责"调度顺序与重试控制"，不内嵌生成、审查、上传的具体逻辑。

### 2.4.3 开闭原则（OCP）

- 系统对新增 **过滤规则 / 准入判据 / 审查维度 / 降级重试策略 / 上传目标** 保持开放；对现有提取流水线主链路保持封闭。
- 新能力通过 **新实现类 + 配置注入 + 策略注册** 接入，无需修改原有代码与编排骨架。
- 例：要增加第五个质量维度，只需实现一个新的 `ReviewDimension` 并注册到 `QualityReviewer`，`QualityReviewer` 与 `ExtractionOrchestrator` 均无须改动；要把上传目标从"扶摇市场"切到"内部测试市场"，新增一个 `SkillUploader` 实现即可。

### 2.4.4 里氏替换原则（LSP）

- 所有策略型组件（`SessionFilter`、`AdmissionJudge`、`SkillGenerator`、`ReviewDimension`、`SkillUploader`）均通过接口定义行为契约。
- 任一实现可无缝替换、不影响系统正确性：
  - 把 LLM 准入从模型 A 换成模型 B；
  - 把 Skill 生成换成另一套 prompt/Agent 实现；
  - 把存储从数据湖换成关系库——调用方逻辑保持不变。

### 2.4.5 接口隔离原则（ISP）

- 面向调用方定义**最小必要接口**，避免"胖接口"。
- 生成 / 审查 / 上传 / 存储访问分别定义独立接口：
  - SubAgent 只依赖 `ReviewDimension`，不感知上传与存储；
  - 上传器只依赖 `SkillUploader`，不感知会话取数；
  - 各角色只看到自己需要的方法，互不牵连。

### 2.4.6 依赖倒置原则（DIP）

- 高层模块（`ExtractionOrchestrator`、审批服务）**仅依赖抽象接口**。
- 具体实现（数据湖 / MySQL、ES、LLM SDK、扶摇市场客户端）通过**依赖注入或工厂**方式提供。
- 业务逻辑不感知具体存储或模型实现，便于在不同引擎（Hive / Iceberg / PG）与不同模型间切换（呼应 2.2 兼容性与可扩展性）。

### 2.4.7 设计模式应用一览

把上述原则落到具体实现时，采用如下设计模式；每个模式都对应系统中一处真实的可变点：

| 设计模式 | 应用位置 | 解决的问题 |
|----------|----------|------------|
| **模板方法（Template Method）** | `ExtractionOrchestrator` 固化"拉候选 → 过滤 → 准入 → 生成 → 审查 → 上传"骨架 | 主干流程稳定、各步骤可重写，保证流程一致性同时允许局部定制 |
| **责任链（Chain of Responsibility）** | 多级质量闸门：规则过滤 → LLM 准入 → SubAgent 审查串成链 | 任一闸门否决即短路终止（标记 `NO_SKILL`/丢弃），新增闸门只需插入链节点 |
| **策略（Strategy）** | 过滤规则、四个审查维度、降级/重试策略、上传目标各自可插拔 | 让"会变的算法族"独立于使用它的流程，支撑 OCP |
| **工厂（Factory）** | 按配置创建 LLM 客户端 / 存储适配器 / 上传器 | 隔离对象创建细节，支撑 DIP 的依赖注入 |
| **观察者（Observer）** | `PipelineObserver` 订阅 `NO_SKILL` 原因、四维评分、丢弃/上传结果等事件 | 可观测性与业务逻辑解耦，便于持续调参与回归分析（呼应 2.2 可观测性） |
| **中介者（Mediator）** | Master Agent 作为 SubAgent 与上传动作之间的协调者 | 组件间不直接相互调用，降低多 Agent 协作复杂度 |
| **状态（State）** | 审批状态机 `PENDING / APPROVED / REJECTED`（见 3.4.3） | 集中约束合法状态跃迁，避免重复审批或非法回跳 |

### 2.4.8 工程约束

- **配置外部化**：触发阈值、过滤规则、重试上限、四维评分合格线、上传目标等均可配置，不硬编码，便于灰度与调参。
- **幂等与可重跑**：`session_summary` 以 `session_id`、`skill_upload` 以 `skill_id` 主键幂等覆盖，各阶段可安全重跑（呼应 2.2 可靠性）。
- **可测试性**：面向接口 + 依赖注入，使 LLM、存储、扶摇市场均可被 mock，核心编排逻辑可在不依赖外部环境的情况下单元测试（呼应 1.3.2「环境不可复现」）。
- **关注点分离**：阶段一/二/三以数据表（`session_summary`、`skill_upload`）为解耦界面，跨阶段不共享内存态，单阶段演进不影响其余阶段。

---

# 第三章 流程设计

## 3.1 整体流程概览

整体分三个阶段串联：**阶段一** 把散落在埋点表里、以 `attribute_key / attribute_value` 形式存储的链路明细，还原成一段可读的会话历史；**阶段二** 在会话历史的基础上做质量筛选与知识归纳，把合格内容固化为 Skill 上传到扶摇市场（落地为待审批记录）；**阶段三** 由用户在前端"我的发布"页面人工审批，通过则发布为个人级 Skill，驳回则不再展示。

```plantuml
@startuml 整体流程概览
skinparam backgroundColor white
skinparam activity {
  BackgroundColor White
  BorderColor #555555
  DiamondBackgroundColor #FFF6DD
}

start
partition "阶段一：会话数据 ETL（批处理）" {
  :原始链路日志
  (datalog_gui，属性键值对明细);
  :按 session 聚合还原会话历史;
  :写入会话摘要表
  (session_summary);
}
partition "阶段二：Skill 提取流水线（Master Agent 编排）" {
  :筛选候选会话
  (未使用过 skill 的轨迹);
  :LLM 准入判定 + Master Agent 生成 + SubAgent 审查;
  :上传至扶摇 Skill 市场
  (落地 skill_upload，状态=待审批);
}
partition "阶段三：Skill 审批与发布（前端触发）" {
  :用户在"我的发布"页面审批;
  if (通过?) then (是)
    :发布为个人级 Skill
    (转个人级页面);
  else (否)
    :驳回，任何页面不展示;
  endif
}
stop
@enduml
```

三个阶段以数据表为衔接界面、彼此解耦：阶段一产出 `session_summary`，阶段二消费它并产出 `skill_upload`（待审批），阶段三消费待审批记录产出已发布 Skill。上传后的 Skill 不直接生效，需用户审批后才发布。

## 3.2 阶段一：会话数据 ETL 流程

### 3.2.1 流程描述

原始埋点表 `datalog_gui` 是 OpenTelemetry 风格明细表：**一行一个属性**，通过 `session_id / trace_id / span_id` 三级标识串联。ETL 把碎片**按时间与层级拼回完整会话**并派生筛选标记，按处理日期分批执行：

1. **圈定目标会话**：取当天 distinct `session_id`。
2. **回捞全量明细**：对这些会话**不限日期**拉全部链路，仅保留 10 类关键属性（`prompt`/`function_name`/`function_args`/`skill_name`/`response_text`/`response_body`/`mcp_server_name`/`reasoning_text`/`request_text`/`result_status`），避免跨天截断。
3. **span 级聚合**：同 `trace_id+span_id` 内属性按语义优先级（`prompt`→`function_name`→`skill_name`→`response_text`→`function_args`→`response_body`）拼成 span 块。
4. **session 级聚合**：span 块按时间拼成 `conversation_history`。
5. **会话元数据**：算 `first_trace_time`；`used_skill` = 是否存在非空 `skill_name`。
6. **问题标记**：`is_problem` = 会话历史是否不以 `[PROMPT]` 开头（正常会话应由 prompt 起始）。
7. **幂等写入**：以 `session_id` 主键写入 `session_summary`，同批次重跑覆盖。

### 3.2.2 流程图

```plantuml
@startuml 会话ETL流程
skinparam backgroundColor white
skinparam activity {
  BackgroundColor White
  BorderColor #555555
  DiamondBackgroundColor #FFF6DD
}

start
:确定目标会话集
(当天出现过的 distinct session_id);
:回捞目标会话全部链路明细
(不限日期，过滤 10 类 attribute_key);
note right
  保留键：prompt / function_name /
  function_args / skill_name /
  response_text / response_body /
  mcp_server_name / reasoning_text /
  request_text / result_status
end note

:span 级聚合
(同一 trace+span 内属性按语义优先级拼接为 span 块);
:session 级聚合
(span 块按时间拼成 conversation_history);

fork
  :计算 first_trace_time
  (会话最早时间);
fork again
  :计算 used_skill
  (是否存在非空 skill_name);
end fork

:派生 is_problem
(conversation_history 是否非 [PROMPT] 开头);

:按 session_id 写入 session_summary
(主键覆盖，幂等);
stop
@enduml
```

### 3.2.3 关键设计点

- **"圈定当天、回捞全量"** 的两段式取数：用当天活跃会话作为处理范围，但取数时不限日期，避免跨天会话被截断。
- **属性优先级排序**：决定了 `conversation_history` 的可读性，是后续 LLM 判定质量的基础。
- **`is_problem` 是廉价的前置过滤信号**：不以 prompt 开头往往意味着会话上下文残缺，可在阶段二优先排除。

### 3.2.4 异常处理

| 异常场景 | 处理方式 |
|----------|----------|
| 会话明细跨天/跨批次 | 取数不限日期，按 `session_id` 回捞全量，避免上下文截断 |
| 某会话缺失任一关键属性 | 用 `COALESCE` 兜空字符串，拼接不中断；缺 prompt 则自然落入 `is_problem=true` |
| `session_action_time` 为文本、排序异常 | 排序时叠加 `pk_id` 作为次级稳定排序键 |
| 同批次重复执行 | 主键 `session_id` 覆盖写入，结果幂等 |
| 目标会话当天无任何明细 | 不产出该会话记录（target 集合为空即跳过） |

## 3.3 阶段二：Skill 提取流水线

### 3.3.1 流程描述

阶段二从 `session_summary` 挑选"未沉淀过 skill 的轨迹"，经规则过滤与 LLM 准入后，把对话历史交给 Master Agent 生成 Skill、调 SubAgent 审查，合格后上传扶摇市场，落地为 `skill_upload`（状态=待审批）。涉及模块：

| 模块 | 职责 |
|------|------|
| **Master Agent** | 主控：生成 Skill、调度 SubAgent 审查、合格后调用上传接口 |
| **SubAgent（审查）** | 从四维（去实体化 / 适用广度 / 增量价值 / 可操作性）打分 |
| **扶摇 Skill 市场** | 接收上传、落地 `skill_upload` 记录 |

核心步骤：

1. **拉取候选**：取 `used_skill = false` 的会话。
2. **规则过滤**：剔除 `is_problem`、过短、无实质工具调用等。
3. **LLM 准入**：判据须**全部满足**——① 任务完成；② 含可复用知识。不通过则标记 `NO_SKILL` 记录原因并终止。
4. **生成 Skill**：Master Agent 据对话历史生成物料（SKILL.md + scripts/ + references/）。
5. **SubAgent 审查**：四维 1–5 打分。不合格→按意见有限次重生成；超上限→丢弃并记录；合格→上传。
6. **上传扶摇市场**：写入 `skill_upload`（待审批）。

### 3.3.2 流程图

```plantuml
@startuml Skill提取流水线
title 对话轨迹 → Skill 提取流水线
skinparam backgroundColor white
skinparam activity {
  BackgroundColor White
  BorderColor #555555
  DiamondBackgroundColor #FFF6DD
}
skinparam note {
  BackgroundColor #FDF7E3
  BorderColor #C9B26B
}

start
:从 session_summary 拉取候选会话
(used_skill = false 的轨迹);
:数据库治理 / 规则过滤;
note right
  剔除 is_problem、过短、
  无实质工具调用等
end note

:LLM 判定能否产生 skill;
note right
  判据（须全部满足）：
  · 任务是否完成
  · 是否包含可复用知识
end note

if (通过判定?) then (否)
  :标记 NO_SKILL 并记录原因;
  stop
else (是)
endif

:将对话历史发送给 Agent Center 的 Master Agent;
:Master Agent 根据对话历史生成 skill;

repeat
  :调用 SubAgent 检查 skill 是否合格;
  note right
    四维评分（1–5 分）：
    · 去实体化
    · 适用广度
    · 增量价值
    · 可操作性
  end note
  if (合格?) then (否)
    :Master Agent 按审查意见重新生成 skill
    (有限次重试);
  else (是)
  endif
repeat while (需重新生成且未超上限?) is (是) not (否)

if (最终合格?) then (否)
  :丢弃候选并记录评分与原因;
  stop
else (是)
endif

:Master Agent 上传 skill 至扶摇市场
(调用上传接口);
:扶摇市场写入 skill_upload
(状态 = 待审批);
stop
@enduml
```

### 3.3.3 Master Agent 协作时序

```plantuml
@startuml Skill生成与上传时序
skinparam backgroundColor white

participant "Master Agent" as M
participant "SubAgent\n(审查)" as Sub
participant "扶摇 Skill 市场" as Market
database "skill_upload\n(数据库)" as DB

M -> M: 根据对话历史生成 skill
loop 直到合格或超重试上限
  M -> Sub: 审查 skill(四维评分)
  activate Sub
  Sub --> M: 合格 / 不合格 + 修改意见
  deactivate Sub
  alt 不合格且未超上限
    M -> M: 按意见重新生成 skill
  end
end

M -> Market: 上传 skill
activate Market
Market -> DB: 写入上传记录(skill_status = 待审批)
DB --> Market: ok
Market --> M: 上传成功(返回 skill_id)
deactivate Market
@enduml
```

### 3.3.4 关键设计点

- **两道质量闸门**：LLM 准入判定（粗筛"值不值得提"）+ SubAgent 审查（机器细评"提得好不好"），前者省算力，后者保质量；最终发布与否由阶段三人工把关。
- **Master Agent 一体化编排**：生成、审查调度、上传调用集中在 Master Agent；"上传 skill" 退化为一次接口调用动作，不再作为独立角色，降低协作复杂度。
- **生成—审查可迭代**：不合格时由 Master Agent 按意见重新生成（有限次），以重试上限防止死循环。
- **上传留痕**：每次上传都在 `skill_upload` 落地一条记录，初始状态为待审批，移交阶段三处理。

### 3.3.5 异常处理

| 步骤 | 异常场景 | 处理方式 |
|------|----------|----------|
| 准入判定 | 任务未完成 / 不含可复用知识 | 标记 `NO_SKILL`，记录原因并终止该会话 |
| SubAgent 审查 | 判定不合格 | Master Agent 按意见重新生成（有限次重试） |
| 生成—审查循环 | 超过重试上限仍不合格 | 丢弃候选，记录四维评分与原因 |
| 上传扶摇市场 | 上传失败 | 重试；多次失败则告警并保留候选物料，不影响其他会话处理 |

## 3.4 阶段三：Skill 审批与发布

### 3.4.1 流程描述

阶段二上传的 Skill 落库后为**待审批**，不直接生效。用户进入**待审核界面**（只展示本人待审批 Skill），做出决定：

- **通过**：置已通过，发布为**个人级 Skill**，转入**个人级页面**。
- **驳回**：置已驳回，任何页面都不再展示。
- **下载**：待审批与已通过的 Skill 均可下载归档（`download_count` 累加），本地修改后可**自行上传**生成新的待审批记录；已驳回不可下载。

### 3.4.2 审批时序

```plantuml
@startuml Skill审批时序
skinparam backgroundColor white

actor "用户" as User
participant "前端\n(我的发布)" as FE
participant "扶摇 Skill 市场" as Market
database "skill_upload\n(数据库)" as DB

User -> FE: 登录,进入待审核界面
activate FE
FE -> Market: 查询待审核列表
Market -> DB: 查询本人 skill(仅待审批)
DB --> Market: 待审批 skill 列表
Market --> FE: 列表
FE --> User: 展示待审批 skill
deactivate FE

alt 审批通过
  User -> FE: 点击「通过」
  FE -> Market: 审批通过
  activate Market
  Market -> DB: 更新 skill_status = 已通过
  Market -> Market: 发布为个人级 skill(转入个人级页面)
  Market --> FE: 发布成功(从待审核界面移除)
  deactivate Market
else 审批驳回
  User -> FE: 点击「拒绝」
  FE -> Market: 审批驳回
  activate Market
  Market -> DB: 更新 skill_status = 已驳回(任何页面不展示)
  Market --> FE: 已驳回
  deactivate Market
end

opt 下载并自行修改后上传(待审核界面的待审批可下载)
  User -> FE: 点击下载
  FE -> Market: 下载归档(skill_id)
  activate Market
  Market -> DB: download_count += 1; 读取 archive_data
  DB --> Market: 归档内容
  Market --> FE: 返回归档包
  deactivate Market
  User -> User: 本地修改
  User -> FE: 自行上传(生成新的待审批记录)
end
@enduml
```

### 3.4.3 Skill 审批状态机

```plantuml
@startuml Skill审批状态机
skinparam backgroundColor white
[*] --> PENDING : Agent 上传成功(待审批)
PENDING --> APPROVED : 用户审批通过\n(发布为个人级 Skill)
PENDING --> REJECTED : 用户驳回
APPROVED --> [*]
note right of PENDING
  只出现在【待审核界面】；
  可下载归档(download_count +1)，
  本地修改后自行上传 → 新的 PENDING 记录
end note
note right of APPROVED
  从待审核界面消失，
  在【个人级页面】作为个人级 Skill 查看；
  可下载
end note
note right of REJECTED
  任何页面都不展示，
  无法下载或再操作
end note
@enduml
```

### 3.4.4 关键设计点

- **机器筛选 + 人工把关**：阶段二的 LLM/SubAgent 负责省人力的粗筛细评，阶段三的用户审批负责最终是否发布，可控且责任清晰。
- **页面与状态对应**：待审核界面只显示待审批 Skill；审批通过后转入个人级页面（作为个人级 Skill），驳回则任何页面都不再展示。下载、审批等动作均以"在某页面可见"为前提，已驳回的 Skill 不能下载或再操作。
- **下载可计量**：`download_count` 记录每条 Skill 的被下载次数，可用于度量哪些沉淀更受欢迎、复用率更高。
- **用户自助闭环**：对可见 Skill，用户可下载、本地修改后自行上传，生成新的待审批记录，形成"机器产出 + 人工微调"的协作闭环。

### 3.4.5 异常处理

| 步骤 | 异常场景 | 处理方式 |
|------|----------|----------|
| 待审核列表 | 含非待审批记录 | 待审核界面仅返回待审批；已通过转个人级页面、已驳回任何页面不展示 |
| 用户审批 | 重复审批已处理记录 | 仅 `PENDING` 可审批，已处理记录的审批请求被拒绝 |
| 用户审批 | 用户驳回 | `skill_status` 置已驳回并记录意见；前端不再展示 |
| 下载 | 对已驳回 Skill 发起下载 | 拒绝（前端本不展示，接口侧亦做状态校验） |
| 下载 | 计数并发更新 | `download_count` 用原子自增，避免并发丢更新 |
| 发布个人级 Skill | 通过后发布失败 | 告警并重试；保留待审批/中间态，避免状态不一致 |

## 3.5 定时调度与时序编排

整条链路以**按日批次定时任务**驱动。对业务日 **N**，数据从生成到产出 Skill 按固定天级偏移依次触发；用户审批为前端触发，不在批次内。

| 触发时点 | 环节 | 处理对象 | 说明 |
|----------|------|----------|------|
| **N+1 日 01:00** | 数据采集 | N 日数据 | 采集 N 日链路数据，落入 `datalog_gui` |
| **N+2 日 凌晨** | 阶段一 ETL | N 日数据 | 聚合还原成会话摘要，写入 `session_summary` |
| **N+3 日** | 阶段二 Skill 提取 | N 日数据 | 筛选/生成/审查，上传扶摇市场写入 `skill_upload`（待审批） |
| **N+3 日起** | 阶段三 用户审批 | 待审批 Skill | 用户随时在前端审批，通过即发布个人级 Skill |

即业务日 N 的数据约 **N+3 日**产出 Skill（端到端约 3 天），每天一个新批次以相同偏移滚动推进。

```plantuml
@startgantt
Project starts 2026-06-01
[N 日：业务产生数据] starts 2026-06-01 and lasts 1 day
[N+1 日 01:00：采集 N 日数据 → datalog_gui] starts 2026-06-02 and lasts 1 day
[N+2 日 凌晨：阶段一 ETL（处理 N 日）→ session_summary] starts 2026-06-03 and lasts 1 day
[N+3 日：阶段二 Skill 提取 → 扶摇市场（待审批）] starts 2026-06-04 and lasts 1 day
[N+3 日起：阶段三 用户审批 → 发布个人级 Skill] starts 2026-06-04 and lasts 2 days
@endgantt
```

> 上图以 N = 2026-06-01 为例。阶段一处理 N 日数据时，正对应 ETL 中 `session_action_time LIKE 'N%'` 的圈定条件与 `session_date = 'N'` 的批次标记。

**调度设计要点**

- **天级解耦、互不阻塞**：采集、ETL、提取分属不同日的定时任务，各自独立调度；某一环节延迟或重跑不会连锁阻塞上游采集。
- **批次对齐**：三个环节始终围绕同一业务日 N 的数据流转，`session_date` 作为批次锚点贯穿全程，便于按日重跑与回溯。
- **错峰执行**：采集与 ETL 安排在凌晨低峰，避开大表在业务高峰期的资源争用。
- **审批解耦于调度**：用户审批由前端按需触发，与批处理调度无耦合，待审批 Skill 可长期保留直至用户处理。

---

# 第四章 架构设计（4+1 视图）

## 4.1 总体架构

```plantuml
@startuml 总体架构
skinparam componentStyle rectangle
skinparam backgroundColor white
skinparam linetype ortho

component "调度层" as Sched {
  [采集任务 (N+1)]
  [ETL 任务 (N+2)]
  [提取任务 (N+3)]
}

component "数据层 (数据湖/库)" as DataLayer {
  database "datalog_gui\n(原始链路明细)" as GUI
  database "session_summary\n(会话摘要)" as SUM
  database "skill_upload\n(Skill 上传记录)" as UP
}

component "提取层 (Agent Center)" as Extract {
  [ExtractionOrchestrator\n(Master Agent)] as Orch
  [SessionFilter] as Filter
  [AdmissionJudge] as Judge
  [SkillGenerator] as Gen
  [QualityReviewer\n(SubAgent 四维)] as Rev
  [SkillUploader] as Up
  [PipelineObserver] as Obs
}

component "市场与前端层" as Front {
  [扶摇 Skill 市场] as Market
  [我的发布 (前端)] as FE
}

actor "用户" as User

[采集任务 (N+1)] --> GUI : 落原始链路
[ETL 任务 (N+2)] --> GUI : 读
[ETL 任务 (N+2)] --> SUM : 写摘要
[提取任务 (N+3)] --> Orch : 触发
Orch --> SUM : 拉候选
Orch ..> Filter
Orch ..> Judge
Orch ..> Gen
Orch ..> Rev
Orch ..> Up
Orch ..> Obs
Up --> Market : 上传 Skill
Market --> UP : 落待审批记录
FE --> Market : 列表/下载/审批
Market --> UP : 读写状态
User --> FE : 审批/下载/自助上传

note right of Orch
  仅依赖抽象接口(DIP)
  模板方法固化提取骨架
  中介者协调 SubAgent 与上传
end note
@enduml
```

各层职责：

- **调度层**：以业务日 N 为锚点，按 N+1 采集、N+2 ETL、N+3 提取的固定偏移触发批处理任务（详见 3.5）。
- **数据层**：持久化三张核心表，承担阶段间解耦界面与幂等重跑的载体（结构见第六章数据库设计）。
- **提取层（Agent Center）**：以 Master Agent 为编排器，协调过滤、准入、生成、审查、上传等单一职责组件，是系统的核心智能逻辑所在。
- **市场与前端层**：扶摇市场承接上传并落待审批记录；前端「我的发布」承担人工审批、下载与自助上传。

## 4.2 逻辑视图

### 4.2.1 核心类图

```plantuml
@startuml 核心类图
skinparam backgroundColor white
skinparam classAttributeIconSize 0
skinparam linetype ortho

interface SessionRepository {
  + listCandidates(date): List<Session>
}
interface SkillRepository {
  + save(record): void
  + findByUser(user, status): List<Skill>
}
interface SessionFilter {
  + accept(session): bool
}
interface AdmissionJudge {
  + judge(history): AdmissionResult
}
interface SkillGenerator {
  + generate(history): SkillArtifact
  + regenerate(artifact, comments): SkillArtifact
}
interface ReviewDimension {
  + name(): string
  + score(skill): int
}
interface SkillUploader {
  + upload(skill): UploadResult
}
interface PipelineObserver {
  + onEvent(event): void
}

class QualityReviewer {
  - dimensions: List<ReviewDimension>
  + review(skill): ReviewResult
}

class DeEntityDimension
class BreadthDimension
class IncrementalValueDimension
class ActionabilityDimension

class ExtractionOrchestrator <<Master Agent>> {
  - maxRetries: int
  + run(session): void
  # filter() / admit() / generate() / review() / upload()
}

ReviewDimension <|.. DeEntityDimension
ReviewDimension <|.. BreadthDimension
ReviewDimension <|.. IncrementalValueDimension
ReviewDimension <|.. ActionabilityDimension

ExtractionOrchestrator ..> SessionRepository
ExtractionOrchestrator ..> SessionFilter
ExtractionOrchestrator ..> AdmissionJudge
ExtractionOrchestrator ..> SkillGenerator
ExtractionOrchestrator ..> QualityReviewer
ExtractionOrchestrator ..> SkillUploader
ExtractionOrchestrator ..> SkillRepository
ExtractionOrchestrator ..> PipelineObserver
QualityReviewer o--> "4" ReviewDimension

note right of ExtractionOrchestrator
  S：只负责调度顺序与重试控制
  O：新增过滤/判据/维度/上传目标
     仅加实现，不改骨架
  D：仅依赖抽象接口
end note
note bottom of ReviewDimension
  策略：去实体化 / 适用广度 /
  增量价值 / 可操作性 各为一实现；
  新增维度即新增实现(OCP)
end note
@enduml
```

设计原则：

- **单一职责（S）**：过滤、准入、生成、审查、上传各为一类一职；编排器只管调度顺序与重试控制，不内嵌具体逻辑。
- **开闭（O）**：新增审查维度只需实现 `ReviewDimension` 并注册到 `QualityReviewer`，切换上传目标只需新增 `SkillUploader` 实现，骨架不变。
- **里氏替换（L）**：换模型、换生成 prompt、换存储引擎，调用方逻辑不变。
- **接口隔离（I）**：SubAgent 只依赖 `ReviewDimension`，上传器只依赖 `SkillUploader`，互不牵连。
- **依赖倒置（D）**：高层 `ExtractionOrchestrator` 与审批服务仅依赖抽象，具体实现由工厂/注入提供。

### 4.2.2 核心执行流程

提取层一次会话处理的完整调用链——以「生成 → 审查 → 有限次重生成」为核心循环，任一闸门否决即短路。

```plantuml
@startuml 核心执行流程
skinparam backgroundColor white

participant "ExtractionOrchestrator\n(Master Agent)" as Orch
participant "SessionFilter" as Filter
participant "AdmissionJudge" as Judge
participant "SkillGenerator" as Gen
participant "QualityReviewer\n(SubAgent)" as Rev
participant "SkillUploader" as Up
participant "PipelineObserver" as Obs
database "session_summary" as SUM
database "skill_upload" as UP

Orch -> SUM: listCandidates(used_skill=false)
SUM --> Orch: 候选会话集

Orch -> Filter: accept(session)
alt 规则不通过
  Filter --> Orch: false
  Orch -> Obs: onEvent(FILTERED)
  note right of Orch: 短路终止该会话
end

Orch -> Judge: judge(history)
alt 准入不通过
  Judge --> Orch: NO_SKILL + 原因
  Orch -> Obs: onEvent(NO_SKILL)
  note right of Orch: 短路终止该会话
end

Orch -> Gen: generate(history)
Gen --> Orch: SkillArtifact

loop 直到合格或超重试上限
  Orch -> Rev: review(skill) 四维 1-5 分
  Rev --> Orch: 合格 / 不合格 + 意见
  alt 不合格且未超上限
    Orch -> Gen: regenerate(artifact, comments)
    Gen --> Orch: 新 SkillArtifact
  end
end

alt 最终不合格
  Orch -> Obs: onEvent(DISCARDED + 评分)
  note right of Orch: 丢弃候选
else 最终合格
  Orch -> Up: upload(skill)
  Up --> UP: 写记录(skill_status=PENDING)
  Up --> Orch: skill_id
  Orch -> Obs: onEvent(UPLOADED)
end
@enduml
```

## 4.3 开发视图

### 4.3.1 包/模块依赖图

```plantuml
@startuml 包依赖图
skinparam backgroundColor white
skinparam componentStyle rectangle

package "flywheel" {
  package "etl (阶段一)" {
    [session_collector]
    [span_aggregator]
    [session_aggregator]
    [summary_writer]
  }

  package "extraction (阶段二)" {
    [orchestrator]
    [filters]
    [admission]
    [generator]
    [review]
    [uploader]
    [observer]
  }

  package "approval (阶段三)" {
    [skill_query_service]
    [approval_service]
    [download_service]
  }

  package "repository (数据访问)" {
    [session_repo]
    [skill_repo]
    [datalog_repo]
  }

  package "infra (基础设施)" {
    [llm_client]
    [market_client]
    [storage_adapter]
    [config]
  }
}

etl ..> repository
extraction ..> repository
approval ..> repository
repository ..> infra
extraction ..> infra
approval ..> infra

note bottom of repository
  各业务模块只依赖数据访问层与基础设施，
  彼此不直接调用 → 高内聚低耦合
end note
@enduml
```

### 4.3.2 组件结构图

代码目录与组件的对应关系全景：编排器位于提取模块中心，向上依赖数据访问与基础设施，向外不感知具体存储与模型实现。

```plantuml
@startuml 组件结构图
skinparam backgroundColor white
skinparam componentStyle rectangle

package "提取层" {
  [ExtractionOrchestrator] as Orch
  component "策略族 (可插拔)" {
    [RuleFilters]
    [AdmissionJudge]
    [SkillGenerator]
    [ReviewDimensions x4]
    [SkillUploader]
  }
  [QualityReviewer] as Rev
  [PipelineObserver] as Obs
}

package "数据访问层" {
  [SessionRepository] as SR
  [SkillRepository] as KR
  [DatalogRepository] as DR
}

package "基础设施 (Factory 创建)" {
  [LLM 客户端]
  [扶摇市场客户端]
  [存储适配器\n(Hive/Iceberg/PG/OSS)]
  [配置中心]
}

Orch --> RuleFilters
Orch --> AdmissionJudge
Orch --> SkillGenerator
Orch --> Rev
Rev --> [ReviewDimensions x4]
Orch --> SkillUploader
Orch --> Obs
Orch --> SR
Orch --> KR

AdmissionJudge --> [LLM 客户端]
SkillGenerator --> [LLM 客户端]
SkillUploader --> [扶摇市场客户端]
SR --> [存储适配器\n(Hive/Iceberg/PG/OSS)]
KR --> [存储适配器\n(Hive/Iceberg/PG/OSS)]
DR --> [存储适配器\n(Hive/Iceberg/PG/OSS)]
Orch --> [配置中心]
@enduml
```

## 4.4 进程视图

### 4.4.1 批次调度时序

```plantuml
@startuml 批次调度时序
skinparam backgroundColor white

participant "调度器" as Scheduler
participant "采集任务" as Collect
participant "ETL 任务" as ETL
participant "提取任务" as Extract
database "datalog_gui" as GUI
database "session_summary" as SUM
database "skill_upload" as UP

note over Scheduler: 业务日 N 的数据，按固定天级偏移推进

Scheduler -> Collect: N+1 日 01:00 触发
activate Collect
Collect -> GUI: 落 N 日链路明细
deactivate Collect

Scheduler -> ETL: N+2 日 凌晨触发
activate ETL
ETL -> GUI: 圈定当天会话 + 回捞全量明细
ETL -> SUM: 幂等写入会话摘要 (session_id 主键覆盖)
deactivate ETL

Scheduler -> Extract: N+3 日触发
activate Extract
Extract -> SUM: 拉候选 (used_skill=false)
Extract -> UP: 合格 Skill 落待审批 (skill_id 主键覆盖)
deactivate Extract

note over Scheduler, UP
  天级解耦：三任务分属不同日，互不阻塞；
  session_date 作批次锚点，可按日重跑/回溯
end note
@enduml
```

### 4.4.2 提取层并发模型

批内多个候选会话相互独立，可并发处理；单会话内部以 `asyncio` 风格异步调用 LLM 与扶摇市场，生成—审查为有限次同步循环；单会话失败被隔离，不影响其他会话。

```plantuml
@startuml 并发模型
skinparam backgroundColor white

box "提取任务进程" #LightBlue
  participant "Orchestrator" as Orch
  participant "Worker(会话A)" as WA
  participant "Worker(会话B)" as WB
end box

box "外部服务" #LightGreen
  participant "LLM" as LLM
  participant "扶摇市场" as Market
end box

note over Orch: 会话级隔离，单会话失败不波及其他

par 候选会话并发处理
  Orch ->> WA: 处理会话 A
  activate WA
  WA -> LLM: 准入判定 / 生成 / 审查 (异步)
  LLM --> WA: 结果
  WA -> Market: 上传 (失败则重试)
  Market --> WA: skill_id
  deactivate WA
also
  Orch ->> WB: 处理会话 B
  activate WB
  WB -> LLM: 准入判定 / 生成 / 审查 (异步)
  LLM --> WB: 结果
  note right of WB: 若该会话异常\n仅记录并跳过
  deactivate WB
end

note right of Market
  上传失败：重试；
  多次失败告警并保留物料
end note
@enduml
```

**并发与同步要点**

- **会话级隔离**：以会话为最小并发与失败隔离单元，单会话异常只记录并跳过。
- **有限次同步重试**：生成—审查循环受 `maxRetries` 约束，防止死循环；超限即丢弃并记录四维评分。
- **幂等并发安全**：`session_summary` 按 `session_id`、`skill_upload` 按 `skill_id` 主键覆盖；`download_count` 用原子自增避免并发丢更新。
- **批间无锁**：不同业务日批次以 `session_date` 隔离，重跑某日不影响其他日。

## 4.5 物理视图

### 4.5.1 部署图

```plantuml
@startuml 部署图
skinparam backgroundColor white

node "调度节点" {
  [定时调度器]
}

node "数据湖 / 数仓" as Lake {
  database "datalog_gui"
  database "session_summary"
  database "skill_upload"
}

node "ETL 计算集群" {
  [批处理 SQL 作业]
}

node "Agent Center" {
  [Master Agent\n(Orchestrator)]
  [SubAgent\n(审查)]
}

cloud "LLM 服务" {
  [模型 API]
}

node "扶摇 Skill 市场" {
  [上传/列表/下载/审批 服务]
}

node "前端 (浏览器)" {
  [我的发布 页面]
}

actor "用户" as User

[定时调度器] --> [批处理 SQL 作业] : 触发 (N+2)
[定时调度器] --> [Master Agent\n(Orchestrator)] : 触发 (N+3)
[批处理 SQL 作业] --> Lake : 读写
[Master Agent\n(Orchestrator)] --> session_summary : 拉候选
[Master Agent\n(Orchestrator)] --> [模型 API] : HTTPS
[SubAgent\n(审查)] --> [模型 API] : HTTPS
[Master Agent\n(Orchestrator)] --> [SubAgent\n(审查)] : 进程内/RPC
[Master Agent\n(Orchestrator)] --> [上传/列表/下载/审批 服务] : 上传(服务间鉴权)
[上传/列表/下载/审批 服务] --> skill_upload : 读写
[我的发布 页面] --> [上传/列表/下载/审批 服务] : HTTPS(登录态)
User --> [我的发布 页面]

note right of skill_upload
  archive_data 大字段建议存
  对象存储(OSS/S3)，库内留 URL
end note
@enduml
```

### 4.5.2 技术栈图

```plantuml
@startuml 技术栈图
skinparam backgroundColor white

package "数据与计算" {
  [数据湖: Hive / Iceberg / PG] as DataEngine
  [批处理 SQL / ETL 调度] as ETLTech
  [对象存储 OSS/S3] as OSS
}

package "智能提取" {
  [Agent 编排 (Master/SubAgent)] as AgentTech
  [LLM 模型 API] as LLMTech
  [SKILL.md + scripts/ + references/\n(agentskills.io 标准物料)] as SkillFmt
}

package "服务与接入" {
  [扶摇市场服务 HTTPS+JSON] as MarketTech
  [前端 Web] as WebTech
  [服务间鉴权 / 登录态鉴权] as AuthTech
}

ETLTech --> DataEngine : 读写
AgentTech --> LLMTech : 推理调用
AgentTech --> SkillFmt : 产出物料
AgentTech --> MarketTech : 上传(服务间鉴权)
MarketTech --> DataEngine : 落 skill_upload
MarketTech --> OSS : 归档物料
WebTech --> MarketTech : 列表/下载/审批
WebTech --> AuthTech : 登录态
@enduml
```

## 4.6 用例视图

### 4.6.1 核心用例图

```plantuml
@startuml 核心用例图
skinparam backgroundColor white
left to right direction

actor "调度器" as Scheduler
actor "用户" as User
actor "Agent Center" as AC
actor "扶摇市场" as Market

rectangle "Skill 提取系统" {
  usecase "UC1 采集链路数据" as UC1
  usecase "UC2 ETL 聚合会话摘要" as UC2
  usecase "UC3 筛选候选会话" as UC3
  usecase "UC4 LLM 准入判定" as UC4
  usecase "UC5 生成 Skill" as UC5
  usecase "UC6 四维审查" as UC6
  usecase "UC7 上传扶摇市场" as UC7
  usecase "UC8 审批 (通过/驳回)" as UC8
  usecase "UC9 下载归档" as UC9
  usecase "UC10 自助上传" as UC10
}

Scheduler --> UC1
Scheduler --> UC2
Scheduler --> UC3
AC --> UC5
AC --> UC6
AC --> UC7
User --> UC8
User --> UC9
User --> UC10
Market --> UC7

UC3 ..> UC4 : <<include>>
UC4 ..> UC5 : <<include>>
UC5 ..> UC6 : <<include>>
UC6 ..> UC7 : <<include>>
UC10 ..> UC7 : <<extend>>
@enduml
```

### 4.6.2 典型场景一：端到端自动提取并上传

从批处理触发到 Skill 落待审批的完整链路。

```plantuml
@startuml 场景一 端到端提取
skinparam backgroundColor white

actor "调度器" as Sched
participant "ETL 作业" as ETL
participant "Master Agent" as M
participant "SubAgent" as Sub
participant "扶摇市场" as Market
database "session_summary" as SUM
database "skill_upload" as UP

Sched -> ETL: N+2 触发
ETL -> SUM: 写会话摘要
Sched -> M: N+3 触发提取
M -> SUM: 拉候选(used_skill=false)
M -> M: 规则过滤 + LLM 准入
M -> M: 生成 Skill
loop 直到合格或超上限
  M -> Sub: 四维审查
  Sub --> M: 合格/不合格+意见
  opt 不合格未超上限
    M -> M: 按意见重生成
  end
end
M -> Market: 上传合格 Skill
Market -> UP: 落记录(PENDING)
Market --> M: skill_id
@enduml
```

### 4.6.3 典型场景二：用户审批并自助回流

用户在前端处理待审批 Skill，并通过下载—修改—上传形成「机器产出 + 人工微调」闭环。

```plantuml
@startuml 场景二 审批与自助回流
skinparam backgroundColor white

actor "用户" as User
participant "前端\n(我的发布)" as FE
participant "扶摇市场" as Market
database "skill_upload" as UP

User -> FE: 进入待审核界面
FE -> Market: 查列表(status=PENDING)
Market -> UP: 查本人待审批
UP --> Market: 列表
Market --> FE: 列表
FE --> User: 展示

alt 通过
  User -> FE: 点击「通过」
  FE -> Market: 审批(APPROVE)
  Market -> UP: status=APPROVED
  Market --> FE: 已发布(移出待审核)
else 驳回
  User -> FE: 点击「驳回」
  FE -> Market: 审批(REJECT)
  Market -> UP: status=REJECTED(任何页面不展示)
end

opt 下载并自助回流
  User -> FE: 下载
  FE -> Market: 下载归档(skill_id)
  Market -> UP: download_count += 1
  Market --> FE: 归档包
  User -> User: 本地修改
  User -> FE: 自助上传
  FE -> Market: 上传 → 新 PENDING 记录
end
@enduml
```

---

# 第五章 前端设计

## 5.1 页面结构与导航

```plantuml
@startuml 前端页面导航
skinparam backgroundColor white
skinparam componentStyle rectangle

actor "用户" as U
rectangle "我的发布" as Mine {
  component "待审核界面\n(PENDING)" as Pending
  component "个人级页面\n(APPROVED)" as Personal
}

U --> Pending : 默认进入
Pending --> Personal : 审批「通过」后\n该 Skill 转入
Pending --> Pending : 「拒绝」后\n从本页消失(不再展示)
Pending --> Pending : 下载/本地修改/自助上传\n→ 生成新的 PENDING

note bottom of Personal
  仅展示已通过 Skill，可下载；
  已驳回 Skill 任何页面均不展示
end note
@enduml
```

## 5.2 待审核界面（PENDING）

待审核界面是用户审批的主入口，**仅列出本人 `PENDING` 状态的 Skill**。每条记录展示：技能名称、描述（取自 SKILL.md 概述）、来源会话标识、会话产生时间、当前状态；并提供「通过」「拒绝」「下载」操作。

![image](https://wiki.huawei.com/vision-file-storage/api/file/download/upload-v2/WIKI2026061511464427/45876789/db133d523d8f4bd4b01b60b934e3213c.png?appKey=56f69231-0ee9-11ed-8d72-fa163ecf9d11)

![image](https://wiki.huawei.com/vision-file-storage/api/file/download/upload-v2/WIKI2026061511464427/45847247/9c2e706e4a304de99ca417d4ae41be2f.png?appKey=56f69231-0ee9-11ed-8d72-fa163ecf9d11)

## 5.3 交互与状态映射

前端的每个动作都对应一次后端接口调用与一次潜在的状态跃迁，操作的可用性由记录当前所在页面（即状态）决定：

| 用户动作 | 触发接口（见第七章） | 前置状态 | 结果 |
|----------|----------------------|----------|------|
| 进入待审核界面 | 查询 Skill 列表（`skill_status=PENDING`） | —— | 展示本人待审批列表 |
| 进入个人级页面 | 查询 Skill 列表（`skill_status=APPROVED`） | —— | 展示本人已发布列表 |
| 点击「通过」 | 审批 Skill（`action=APPROVE`） | `PENDING` | 置 `APPROVED`，发布个人级、移出待审核界面 |
| 点击「拒绝」 | 审批 Skill（`action=REJECT`） | `PENDING` | 置 `REJECTED`，任何页面不再展示 |
| 点击「下载」 | 下载 Skill 归档 | `PENDING` / `APPROVED` | 返回归档包，`download_count` 原子 +1 |

---

# 第六章 数据库设计

本系统在库内持久化三张表：原始链路日志表 `datalog_gui`、会话摘要表 `session_summary`、Skill 上传记录表 `skill_upload`。其中 Skill 候选物料（SKILL.md + scripts/ + references/ 打包）随上传动作落入 `skill_upload`，并通过状态字段跟踪用户审批结果。

## 6.1 ER 图

三张核心表以 `session_id` 为主线串联：`session_summary` 是 `datalog_gui` 按 `session_id` 聚合的结果；`skill_upload` 则是某条会话提炼出 Skill 后的上传记录。

```plantuml
@startuml ER图
skinparam backgroundColor white
hide circle
skinparam linetype ortho

entity "datalake_code_agent_flywheel_datalog_gui\n(原始链路日志 · 属性键值明细)" as gui {
  * pk_id : text <<PK>>
  --
  session_id : text
  trace_id : text
  span_id : text
  event_name : text
  attribute_key : text
  attribute_value : text
  session_action_time : text
  service_name / user_id / ... : text
}

entity "datalake_code_agent_flywheel_session_summary\n(会话摘要)" as summary {
  * session_id : text <<PK>>
  --
  first_trace_time : text
  conversation_history : text
  used_skill : boolean
  is_problem : boolean
  session_date : text
  etl_load_time : timestamp
}

entity "datalake_code_agent_flywheel_skill_upload\n(Skill 上传记录)" as upload {
  * skill_id : text <<PK>>
  --
  skill_name : text
  description : text
  user_id : text
  archive_data : bytea
  archive_size : bigint
  session_id : text <<FK>>
  session_create_time : text
  skill_generate_time : timestamp
  skill_status : text
  download_count : bigint
}

summary ||..o{ gui : "按 session_id 聚合\n(1 会话 ↔ N 条明细)"
summary ||..o{ upload : "1 会话 → 0..N 个上传 Skill\n(按 session_id 关联)"
@enduml
```

> 关系说明：
> 
> - `session_summary` 是 `datalog_gui` 按 `session_id` 聚合的结果（逻辑关系，物理上为 ETL 聚合，非数据库强约束）。
> - `skill_upload.session_id` 指向其来源会话；一条会话可能不产出 Skill，也可能产出一个或多个 Skill，故为 0..N 关系。

## 6.2 表结构设计

### 6.2.1 `datalake_code_agent_flywheel_datalog_gui` — 原始链路日志表

OpenTelemetry 风格的明细表，**一行一个属性键值对**，是整条流水线的数据源头。

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| pk_id | text | 唯一标识 | 行主键，用于稳定排序与去重 |
| period_id | text | | 周期/分区标识 |
| service_name | text | | 服务名 |
| user_id | text | | 用户标识 |
| service_version | text | | 服务版本 |
| session_action_time | text | | 事件发生时间（文本存储） |
| session_id | text | | 会话标识（聚合主线） |
| trace_id | text | | 链路标识 |
| span_id | text | | span 标识 |
| event_name | text | | 事件名 |
| attribute_key | text | | 属性键（如 prompt / function_name） |
| attribute_value | text | | 属性值 |
| input_time | text | | 入库时间 |
| dwi_impdate | text | | 数仓导入日期 |

### 6.2.2 `datalake_code_agent_flywheel_session_summary` — 会话摘要表

阶段一的产出、阶段二的输入，是两阶段之间的衔接界面。

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| session_id | text | **PRIMARY KEY** | 会话唯一标识 |
| first_trace_time | text | | 会话真正的最早时间 |
| conversation_history | text | | 聚合还原后的完整会话文本 |
| used_skill | boolean | | 是否使用过 skill（存在非空 skill_name） |
| is_problem | boolean | | 会话历史非 `[PROMPT]` 开头则为 true |
| session_date | text | | 处理批次日期 |
| etl_load_time | timestamp | | ETL 写入时间 |

### 6.2.3 `datalake_code_agent_flywheel_skill_upload` — Skill 上传记录表

阶段二上传动作的产出表、阶段三审批的操作对象。Master Agent 调用上传接口将合格 Skill 推送至扶摇市场时，在此落一条记录，并以 `skill_status` 跟踪用户审批状态、以 `download_count` 累计被下载次数。

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| skill_id | text | **PRIMARY KEY** | 技能唯一标识，生成/上传时分配 |
| skill_name | text | NOT NULL | 技能名称 |
| description | text | NOT NULL| 技能描述（取自 SKILL.md 概述） |
| user_id | text | NOT NULL| 来源会话的用户标识（即审批人） |
| archive_data | bytea / blob |NOT NULL | 技能归档物料（SKILL.md + scripts/ + references/ 打包）。也可存对象存储路径/URL，视引擎而定 |
| archive_size | bigint | | 归档包大小（字节） |
| session_id | text | FK → session_summary | 来源会话标识，可回溯对话历史 |
| session_create_time | text | | 来源会话产生时间（对应 `session_summary.first_trace_time`） |
| skill_generate_time | timestamp | | Skill 生成时间（Master Agent 产出时刻） |
| skill_status | text | NOT NULL | 审批状态：`PENDING`(待审批) / `APPROVED`(已通过) / `REJECTED`(已驳回) |
| download_count | bigint | NOT NULL，默认 0 | 被下载次数，每次下载接口调用原子 +1 |

## 6.3 索引设计

`datalog_gui` 是**超大表**，按 `session_id` 回捞、按 `session_action_time` 圈定批次若无索引将触发全表扫描。因此**已实际建立两个索引**支撑阶段一最重的两类查询：

| 表 | 索引/键 | 设计理由 |
|----|---------|----------|
| **datalog_gui** | **(session_id)** | 阶段一按 session 回捞全量明细的核心条件；大表下避免全表扫描 |
| **datalog_gui** | **(session_action_time)** | 圈定批次活跃会话（`LIKE 'N%'` 前缀匹配可命中 B-Tree 索引）；大表下避免全表扫描 |
| datalog_gui | (session_id, trace_id, span_id) | 进一步加速 span 级聚合的分组与排序 |
| datalog_gui | (attribute_key) | 按 10 类关键属性过滤，缩小扫描范围 |
| session_summary | session_id | 幂等写入与点查 |
| session_summary | (used_skill, is_problem) | 阶段二快速筛选候选轨迹 |
| session_summary | (session_date) | 按批次日期重跑/回溯 |
| skill_upload | skill_id | 幂等写入与点查（下载/审批接口的点查路径） |
| skill_upload | (user_id, skill_status) | 前端"我的发布"按用户 + 状态拉取列表的核心查询 |
| skill_upload | (session_id) | 按来源会话回溯/去重 |

## 6.4 数据流转小结

```plantuml
@startuml 数据流转
skinparam backgroundColor white
left to right direction

database "datalog_gui\n(明细 · text)" as G
database "session_summary\n(会话摘要)" as S
database "skill_upload\n(上传记录)" as U
actor "用户\n(前端审批)" as User
collections "个人级 Skill\n(扶摇市场)" as M

G --> S : 阶段一 ETL\n(按 session 聚合还原会话)
S --> U : 阶段二提取\n(筛选→生成→审查→上传，待审批)
User --> U : 阶段三审批\n(通过/驳回，更新 skill_status)
U --> M : 审批通过\n(发布为个人级 Skill)
@enduml
```

- **写入方向单一**：明细 → 摘要 → 上传记录（待审批）→ 用户审批 → 发布个人级 Skill，逐级提纯。
- **库内持久化三张表**：Skill 候选随上传动作落入 `skill_upload`，并以状态字段跟踪审批结果。
- **幂等性贯穿**：摘要表以 `session_id` 覆盖写入、上传记录表以 `skill_id` 覆盖写入，保证各阶段均可安全重跑。

---

# 第七章 接口设计

## 7.1 接口一：上传 Skill（Agent → 扶摇市场）

Master Agent 在 SubAgent 审查通过后调用，将合格 Skill 推送至扶摇市场并落地为待审批记录。

```
接口名称：上传 Skill 到扶摇市场
请求方式：POST
Content-Type：multipart/form-data（归档包大时）或 application/json（base64 内联）
```

**请求参数**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| skill_name | string | 是 | 技能名称 |
| description | string | 否 | 技能描述（取自 SKILL.md 概述） |
| user_id | string | 是 | 来源会话用户标识（即后续审批人） |
| session_id | string | 是 | 来源会话标识 |
| session_create_time | string | 是 | 来源会话产生时间 |
| skill_generate_time | string | 是 | Skill 生成时间 |
| archive | file / string | 是 | 归档包文件（multipart）或 base64 字符串（json） |
| archive_size | long | 是 | 归档包大小（字节） |

**响应参数**

| 参数 | 类型 | 说明 |
|------|------|------|
| skill_id | string | 服务端分配的技能唯一标识 |
| skill_status | string | 落库初始状态，固定为 `PENDING` |
| upload_time | string | 上传入库时间 |

## 7.2 接口二：查询 Skill 列表（前端展示）

供前端按页面拉取当前用户的 Skill：**待审核界面**传 `skill_status=PENDING`（默认），**个人级页面**传 `skill_status=APPROVED`；**已驳回不返回**。

```
接口名称：查询 Skill 列表（待审核 / 个人级）
请求方式：GET
```

**请求参数**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| user_id | string | 是 | 当前登录用户（与登录态校验一致） |
| skill_status | string | 否 | 状态过滤：`PENDING`（待审核界面，默认）/ `APPROVED`（个人级页面）；**不返回已驳回**，传 `REJECTED` 视为非法 |
| page | int | 否 | 页码，默认 1 |
| page_size | int | 否 | 每页条数，默认 20 |

**响应参数**

| 参数 | 类型 | 说明 |
|------|------|------|
| total | int | 总条数 |
| list | array | Skill 列表，元素见下 |
| list[].skill_id | string | 技能标识 |
| list[].skill_name | string | 技能名称 |
| list[].description | string | 技能描述 |
| list[].session_id | string | 来源会话标识 |
| list[].session_create_time | string | 会话产生时间 |
| list[].skill_generate_time | string | Skill 生成时间 |
| list[].archive_size | long | 归档包大小（字节） |
| list[].skill_status | string | 当前审批状态 |
| list[].download_count | long | 被下载次数 |

## 7.3 接口三：下载 Skill 归档（用户下载）

用户下载可见 Skill 的归档包到本地，便于查看或自行修改后重新上传；每次成功下载使该 Skill 的 `download_count` 原子 +1

```
接口名称：下载 Skill 归档包
请求方式：GET
```

**请求参数**

| 参数 | 类型 | 位置 | 必填 | 说明 |
|------|------|------|------|------|
| skill_id | string | path | 是 | 技能标识 |
| user_id | string | query | 是 | 当前登录用户，用于归属校验 |

**响应**

- 成功：返回归档文件二进制流（`Content-Type: application/zip` 或 `application/octet-stream`，附 `Content-Disposition` 文件名），同时服务端将 `download_count` 原子 +1。

## 7.4 接口四：审批 Skill（用户同意 / 拒绝）

用户在前端对待审批 Skill 做出决定：通过则发布为个人级 Skill，驳回则不再展示。

```
接口名称：审批 Skill（通过 / 驳回）
请求方式：POST
Content-Type：application/json
```

**请求参数**

| 参数 | 类型 | 位置 | 必填 | 说明 |
|------|------|------|------|------|
| skill_id | string | path | 是 | 技能标识 |
| user_id | string | body | 是 | 审批人，须与记录 `user_id` 一致 |
| action | string | body | 是 | 审批动作：`APPROVE`（通过）/ `REJECT`（驳回） |

**响应参数**

| 参数 | 类型 | 说明 |
|------|------|------|
| skill_id | string | 技能标识 |
| skill_status | string | 审批后状态：`APPROVED` / `REJECTED` |
| review_time | string | 审批时间 |

# 第八章 DFX 设计

## 8.1 DFX 风险与对策总览

| DFX 问题            | 问题类别    | 问题描述                                                           | 解决方案                                                                                       | 备注            |
| --------------------- | ------------- | -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ | ----------------- |
| 大表全表扫描        | 性能        | `datalog_gui`超大，"圈定当天 + 回捞全量"两类查询易触发全表扫描 | `(session_id)`、`(session_action_time)`已建索引；湖仓下用分区键+聚簇键；ETL 错峰凌晨跑 | 见 6.3、3.5     |
| 跨天会话截断        | 可靠性      | 会话可能跨多个业务日，按天取数会截断上下文                         | "圈定当天、回捞全量"两段式取数，回捞不限日期                                                   | 见 3.2.3        |
| LLM/市场调用失败    | 可靠性      | 外部 LLM、扶摇市场不可用会中断单会话提取                           | 会话级隔离 + 上传失败重试 + 多次失败告警保留物料                                               | 见 3.3.5、4.4.2 |
| 生成-审查死循环     | 可靠性      | Skill 反复不合格可能无限重生成                                     | `maxRetries`上限约束，超限丢弃并记录四维评分                                               | 见 3.3.2        |
| 重复审批 / 状态回跳 | 可靠性/安全 | 用户对已处理记录重复审批导致状态错乱                               | 审批状态机仅允许`PENDING→APPROVED/REJECTED`                                               | 见 3.4.3        |
| 单会话过拟合        | 质量        | 单会话提取易固化具体路径/库名/变量名                               | 四维评审强制"去实体化"维度，不合格重生成                                                       | 见 1.3.4        |
| 下载计数并发丢更新  | 可靠性      | 并发下载导致`download_count`计数丢失                           | `download_count`原子自增                                                                   | 见 3.4.5        |
| 前端越权访问        | 安全        | 列表/下载/审批可能被越权调用                                       | 登录态 +`user_id`归属校验；已驳回不可见/不可下载                                           | 见 2.2、7 章    |
| 归档大字段拖慢库    | 性能        | `archive_data`大字段入库影响读写                               | 大字段存对象存储(OSS/S3)，库内留 URL                                                           | 见 4.5.1、6.2.3 |
| 处理结局不可追溯    | 可观测性    | 大量会话被过滤/丢弃，无法定位原因                                  | `PipelineObserver`记录`NO_SKILL`/丢弃原因与四维评分                                    | 见 2.4.7        |

## 8.2 可靠性

| 方面           | 现状分析                                                                   | 设计考量                                                                                                                          |
| ---------------- | ---------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| 错误处理       | ETL 中单条会话缺失关键属性、时间字段为文本排序异常等局部异常，不应中断整批 | 缺值用`COALESCE`兜空字符串拼接不中断；排序叠加`pk_id`作次级稳定键；缺 prompt 自然落入`is_problem=true`由阶段二过滤    |
| 容错能力       | 提取阶段单会话失败（LLM 超时、生成异常）不应波及其他候选                   | 以会话为最小失败隔离单元，单会话异常只记录并跳过（见 4.4.2 并发模型）                                                             |
| 重试机制       | 生成-审查不合格、上传失败均需重试，但需防止无限循环                        | 生成-审查受`maxRetries`有限次约束，超限丢弃；上传失败有限次重试，多次失败告警并保留候选物料                                   |
| 状态恢复       | 任一批次中断后需可安全重跑，不产生重复或脏数据                             | `session_summary`以`session_id`、`skill_upload`以`skill_id`主键幂等覆盖；`session_date`作批次锚点支持按日重跑 |
| 数据一致性     | 上传成功但发布个人级失败等中间态会造成不一致                               | 审批通过后发布失败则告警并重试，保留待审批/中间态，避免状态不一致（见 3.4.5）                                                     |
| 外部依赖不可用 | LLM 服务、扶摇市场为关键外部依赖                                           | 调用失败计入重试与告警；批次天级解耦，某环节延迟不连锁阻塞上游采集                                                                |

## 8.3 性能

| 方面       | 现状分析                                                                                                     | 设计考量                                                                                                                  |
| ------------ | -------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| 大表查询   | `datalog_gui`超大，"圈定当天"按`session_action_time`前缀、"回捞全量"按`session_id`是两类最重查询 | 已建`(session_action_time)`、`(session_id)`索引（`LIKE 'N%'`前缀可命中 B-Tree）；湖仓语境用分区键+排序/聚簇键 |
| 聚合开销   | span 级、session 级聚合需大量分组排序                                                                        | 建`(session_id, trace_id, span_id)`复合索引加速分组排序；`(attribute_key)`缩小 10 类属性扫描范围                  |
| 吞吐量     | 批内候选会话数量大，串行处理时延高                                                                           | 候选会话级并发处理，单会话内 LLM/市场为异步调用（见 4.4.2）                                                               |
| 大字段读写 | `archive_data`归档物料体积大，入库拖慢读写                                                               | 建议归档存对象存储，库内仅留 URL，列表接口只返回`archive_size`不返回本体                                              |
| 资源争用   | 大表 ETL 在业务高峰争用资源                                                                                  | 采集与 ETL 错峰排在凌晨低峰执行                                                                                           |
| 端到端时延 | 飞轮整体时延需可接受                                                                                         | 业务日 N 数据约 N+3 日产出 Skill，约 3 天，批次每日滚动推进                                                               |

## 8.4 可扩展性

| 方面         | 现状分析                                      | 设计考量                                                                                                |
| -------------- | ----------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| 阶段扩展     | 长期需支持"进化 / 合并"等新阶段（见 1.2.2）   | 各阶段以`session_summary`、`skill_upload`数据表为解耦界面，独立调度与重跑，新增阶段不改既有链路 |
| 策略扩展     | 过滤规则/准入判据/审查维度/上传目标会持续增补 | 策略模式 + 配置注入：新增维度只需实现`ReviewDimension`注册到`QualityReviewer`，骨架不变（OCP）  |
| 上传目标切换 | 未来可能从扶摇市场切到内部测试市场            | 新增一个`SkillUploader`实现即可，调用方无感（LSP/DIP）                                              |
| 数据引擎切换 | 存储引擎可能在 Hive/Iceberg/PG 间切换         | `storage_adapter`抽象 + 工厂创建，业务逻辑不感知具体引擎                                            |
| 水平扩展     | 候选量增长需横向扩容提取能力                  | 会话级隔离天然可分片，批内 Worker 可水平扩展；批间以`session_date`无锁隔离                          |

## 8.5 可维护性

| 方面       | 现状分析                         | 设计考量                                                                                                         |
| ------------ | ---------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| 模块解耦   | 多 Agent 协作易演变为"上帝类"    | 阶段二仅 3 角色（Master Agent / SubAgent / 上传动作）；编排器只管调度顺序与重试，不内嵌生成/审查/上传逻辑（SRP） |
| 配置外部化 | 阈值、规则、合格线频繁调参       | 触发阈值、过滤规则、重试上限、四维合格线、上传目标均可配置，不硬编码，便于灰度调参                               |
| 关注点分离 | 跨阶段耦合会让单阶段演进牵连全局 | 阶段一/二/三以数据表为界，跨阶段不共享内存态，单阶段演进互不影响                                                 |
| 代码规范   | 策略族实现需统一契约             | 所有策略组件面向接口定义行为契约，遵循 SOLID                                                                     |
| 文档完善度 | 设计需可被后续维护者理解         | 4+1 视图 + 设计模式一览（见 2.4.7）说明每处可变点的模式选择理由                                                  |

## 8.6 安全性

| 方面         | 现状分析                                   | 设计考量                                                                 |
| -------------- | -------------------------------------------- | -------------------------------------------------------------------------- |
| 访问控制     | 前端列表/下载/审批接口面向用户             | 登录态校验 +`user_id`归属校验，仅本人轨迹产出可见可操作              |
| 越权防护     | 已驳回 Skill 不应被任何方式触达            | 已驳回不可见、不可下载、不可再审批；接口侧再做状态与归属二次校验         |
| 服务间鉴权   | Agent 上传走服务间链路                     | 上传接口走服务间鉴权，区别于前端登录态                                   |
| 状态合法性   | 重复/非法审批跃迁存在风险                  | 审批状态机仅允许`PENDING→APPROVED/REJECTED`，已处理记录审批请求被拒 |
| 文件下载管控 | 归档下载需受控                             | 下载校验状态与归属；对象存储场景用临时签名链接并设过期时间               |
| 输入校验     | 查询接口`skill_status`等参数可能被滥用 | `skill_status`传`REJECTED`视为非法；参数白名单校验               |

## 8.7 可观测性

| 方面      | 现状分析                                           | 设计考量                                                                                                                 |
| ----------- | ---------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| 日志/事件 | 大量会话被过滤、`NO_SKILL`、丢弃，需可追溯结局 | `PipelineObserver`（观察者）订阅`FILTERED`/`NO_SKILL`/`DISCARDED`/`UPLOADED`等事件并落原因与四维评分 |
| 指标度量  | 需度量哪些沉淀更受欢迎                             | `download_count`累计被下载次数，作为复用热度的轻量信号                                                               |
| 批次回溯  | 需按批次重跑与回溯                                 | `session_date`贯穿全程作批次锚点，支持按日重跑/回溯                                                                  |
| 链路追踪  | 单会话处理跨多组件                                 | `session_id`串联 ETL→提取→上传全链路，`skill_upload.session_id`可回溯来源会话历史                              |

## 8.8 兼容性与可测试性

| 维度     | 方面               | 设计考量                                                                                       |
| ---------- | -------------------- | ------------------------------------------------------------------------------------------------ |
| 兼容性   | 产物格式           | Skill 物料对齐`SKILL.md + scripts/ + references/`开放标准，可被扶摇市场与主流 harness 消费 |
| 兼容性   | 引擎兼容           | 存储适配器隔离 Hive/Iceberg/PG，模型可在不同 LLM 间切换                                        |
| 可测试性 | 依赖可 mock        | 面向接口 + 依赖注入，LLM、存储、扶摇市场均可被 mock                                            |
| 可测试性 | 核心逻辑可独立测试 | 编排逻辑可在不依赖外部环境下单元测试（呼应 1.3.2「环境不可复现」），测试策略详见第九章         |

---

# 第九章 测试设计

## 9.1 测试策略

​**测试层次**​：

1. 单元测试：ETL 聚合、各策略组件（过滤/准入/生成/审查/上传）、状态机、数据访问层。
2. 集成测试：阶段内多组件协作（如生成-审查-重生成循环）、阶段间数据表衔接。
3. 系统测试：端到端飞轮（采集→ETL→提取→审批）功能正确性。
4. 性能测试：大表查询、批量并发提取、下载并发计数。
5. 安全测试：越权访问、状态机非法跃迁、参数注入。

## 9.2 单元测试

### 9.2.1 阶段一 ETL 测试

| 测试点               | 测试内容                                                   | 测试方法                                                               |
| ---------------------- | ------------------------------------------------------------ | ------------------------------------------------------------------------ |
| 圈定目标会话         | 验证仅取当天 distinct`session_id`                      | 构造跨多日明细，断言目标集只含当天活跃会话                             |
| 回捞不限日期         | 验证跨天会话回捞全量、不被截断                             | 造一条横跨 N-1/N/N+1 的会话，断言`conversation_history`含全部 span |
| span 级聚合优先级    | 验证属性按`prompt→function_name→skill_name→...`拼接 | 同一 trace+span 注入乱序属性，断言输出顺序符合语义优先级               |
| session 级排序稳定性 | 验证时间相同时叠加`pk_id`稳定排序                      | 造同`session_action_time`的多 span，断言排序确定                   |
| `used_skill`判定 | 验证存在非空`skill_name`即为 true                      | 分别造含/不含 skill_name 的会话，断言布尔位                           |
| `is_problem`判定 | 验证非`[PROMPT]`开头标 true                            | 造缺 prompt 起始的会话，断言`is_problem=true`                      |
| 缺值兜底             | 验证缺关键属性时`COALESCE`不中断拼接                   | 删除某属性值，断言拼接成功且不抛异常                                   |
| 幂等写入             | 验证同批次重跑结果一致                                     | 连续两次执行 ETL，断言`session_summary`记录一致无重复              |

### 9.2.2 阶段二 策略组件测试

| 测试点             | 测试内容                                        | 测试方法                                                             |
| -------------------- | ------------------------------------------------- | ---------------------------------------------------------------------- |
| 候选拉取           | 验证仅取`used_skill=false`                  | mock`SessionRepository`，断言候选集过滤正确                      |
| 规则过滤           | 验证剔除`is_problem`/过短/无工具调用        | 构造各类不合格会话，断言`SessionFilter.accept`返回 false         |
| LLM 准入（两判据） | 验证须任务完成且含可复用知识才通过              | mock`AdmissionJudge`返回各组合，断言不通过即`NO_SKILL`+原因  |
| Skill 生成         | 验证产出`SKILL.md+scripts/+references/`物料 | mock`SkillGenerator`，断言产物结构完整                           |
| 四维评审           | 验证去实体化/广度/增量价值/可操作性各 1–5 分   | 注入四个`ReviewDimension`mock，断言`QualityReviewer`汇总评分 |
| 去实体化维度       | 验证含硬编码路径/库名的 Skill 被扣分            | 造含具体路径的物料，断言该维度低分触发不合格                         |
| 有限次重生成       | 验证不合格按意见重生成、超`maxRetries`丢弃  | mock 审查持续返回不合格，断言重试次数受限并最终丢弃记录评分          |
| 上传成功           | 验证合格 Skill 落`skill_upload`(PENDING)    | mock`SkillUploader`，断言返回`skill_id`且状态为 PENDING      |

### 9.2.3 阶段三 审批状态机测试

| 测试点         | 测试内容                                            | 测试方法                                   |
| ---------------- | ----------------------------------------------------- | -------------------------------------------- |
| 合法跃迁       | 验证`PENDING→APPROVED`/`PENDING→REJECTED` | 对 PENDING 记录分别审批，断言状态正确变更  |
| 非法跃迁拦截   | 验证已处理记录不可再审批                            | 对 APPROVED/REJECTED 发起审批，断言被拒    |
| 通过即发布     | 验证 APPROVED 同时发布个人级 Skill                  | 断言`published=true`且从待审核界面移除 |
| 驳回隐藏       | 验证 REJECTED 任何页面不展示                        | 断言列表查询不返回该记录                   |
| 下载计数原子性 | 验证每次下载`download_count`原子 +1             | 单线程多次下载，断言计数精确递增           |

### 9.2.4 数据访问层测试

| 测试点         | 测试内容                                                 | 测试方法                                                        |
| ---------------- | ---------------------------------------------------------- | ----------------------------------------------------------------- |
| 列表查询过滤   | 验证按`(user_id, skill_status)`拉取且不返回 REJECTED | mock 存储，断言`REJECTED`被排除、`REJECTED`入参视为非法 |
| 幂等覆盖       | 验证`skill_id`主键覆盖写入                           | 重复 save 同`skill_id`，断言无重复行                        |
| 存储引擎可替换 | 验证切换存储适配器调用方不变                             | 注入不同`storage_adapter`mock，断言上层逻辑一致（LSP/DIP）  |

## 9.3 集成测试

### 9.3.1 生成-审查-重生成循环集成测试

| 测试点     | 测试内容                         | 测试方法                                                             |
| ------------ | ---------------------------------- | ---------------------------------------------------------------------- |
| 一次合格   | 首次审查即合格直接上传           | 装配真实`QualityReviewer`+ mock LLM 返回合格，断言无重试直接上传 |
| 重试后合格 | 不合格按意见重生成后合格         | mock 审查前 N 次不合格、第 N+1 次合格，断言上传成功                  |
| 超限丢弃   | 持续不合格超`maxRetries`丢弃 | mock 审查恒不合格，断言丢弃并落四维评分与原因                        |
| 短路终止   | 准入不通过不进入生成             | mock 准入返回 NO_SKILL，断言不调用`SkillGenerator`              |

### 9.3.2 阶段间数据表衔接集成测试

| 测试点         | 测试内容                                       | 测试方法                                              |
| ---------------- | ------------------------------------------------ | ------------------------------------------------------- |
| ETL→提取衔接  | 验证`session_summary`产出被提取正确消费    | 跑 ETL 产出摘要后触发提取，断言候选来源正确           |
| 提取→审批衔接 | 验证`skill_upload`(PENDING) 被前端正确拉取 | 上传后查询待审核列表，断言记录可见且仅本人            |
| 上传失败重试   | 验证扶摇市场失败时重试与告警保留物料           | mock 市场前几次失败，断言重试成功或失败告警且物料保留 |

## 9.4 系统测试

### 9.4.1 端到端功能测试

| 测试点         | 测试内容                                 | 测试方法                                                   |
| ---------------- | ------------------------------------------ | ------------------------------------------------------------ |
| 完整飞轮       | 采集→ETL→提取→上传→审批→发布全链路  | 注入一条含可复用知识的真实链路，断言最终发布为个人级 Skill |
| 无效会话过滤   | 问题/过短会话不产出 Skill                | 注入`is_problem`会话，断言被过滤无上传记录             |
| 跨天会话完整性 | 跨多业务日会话上下文不丢                 | 注入跨天会话，断言会话历史完整且能产出 Skill               |
| 自助回流闭环   | 下载→本地修改→自助上传生成新 PENDING   | 模拟下载后重新上传，断言新增一条 PENDING 记录              |
| 批次幂等回溯   | 按`session_date`重跑某日不影响其他日 | 重跑指定批次，断言其他批次数据不变、本批次幂等             |

### 9.4.2 性能测试

| 测试点       | 测试内容                                  | 验收标准                                              |
| -------------- | ------------------------------------------- | ------------------------------------------------------- |
| 大表圈定查询 | `session_action_time`前缀圈定当天会话 | 命中索引/分区裁剪，避免全表扫描，耗时在批窗口内可接受 |
| 大表回捞查询 | 按`session_id`回捞全量明细            | 命中`(session_id)`索引，无全表扫描                |
| 批量并发提取 | 大量候选会话并发处理吞吐                  | 达到目标吞吐且单会话失败不波及其他                    |
| 端到端时延   | 业务日 N 到产出 Skill 的时延              | 约 N+3 日产出（≈3 天），符合数据时效目标             |
| 下载并发计数 | 高并发下载`download_count`准确性      | 原子自增无丢更新，计数与下载次数一致                  |

### 9.4.3 安全测试

| 测试点          | 测试内容                                    | 测试方法                                       |
| ----------------- | --------------------------------------------- | ------------------------------------------------ |
| 越权访问        | 非本人无法查看/下载/审批他人 Skill          | 用 B 用户身份访问 A 的`skill_id`，断言被拒 |
| 已驳回不可触达  | REJECTED 不可见/不可下载/不可再审批         | 对 REJECTED 发起列表/下载/审批，断言全部被拒   |
| 状态机非法跃迁  | 已处理记录拒绝重复审批                      | 对 APPROVED 再次审批，断言拒绝且状态不变       |
| 参数注入/白名单 | `skill_status=REJECTED`等非法入参被拦截 | 传非法状态值，断言接口返回非法参数             |
| 服务间鉴权      | 上传接口无有效服务凭证被拒                  | 去除服务间鉴权凭证调用上传，断言被拒           |
