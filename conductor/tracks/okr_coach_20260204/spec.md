# OKR 教练工作流 规格说明书 (spec.md)

#### 1. 概述 (Overview)
创建一个名为 `okr-coach` 的新工作流。该工作流旨在扮演一名专业的 OKR 顾问，遵循标准 OKR 方法论（如 John Doerr 的《衡量重要指标》），指导员工制定既具有挑战性又能与公司战略对齐的季度 OKR。

#### 2. 业务需求 (Functional Requirements)
工作流应按以下阶段顺序运行：
- **阶段 1：背景设定 (Context Setting)**
  - 获取当前季度（提供 Q1-Q4 模板）。
  - 获取用户的角色与主要职责（支持文本输入及分类模板）。
  - 输入公司的业务战略（作为后续优化的上下文参考）。
- **阶段 2：互动制定 (Interactive Drafting)**
  - 指导设定目标 (Objectives)：强调定性、激励和野心。
  - 指导定义关键结果 (Key Results)：强调定量、可衡量、有时效性。
- **阶段 3：优化与对齐 (Optimization & Alignment)**
  - **垂直对齐**：验证 OKR 是否支撑阶段 1 输入的业务战略。
  - **质量校验 (SMART)**：检查 KR 是否为真实的结果而非任务，是否符合 SMART 原则。
  - **野心评估**：识别 OKR 是平庸的 (Roofshot) 还是具有挑战性的 (Moonshot)。
  - **资源与障碍识别**：询问达成目标所需的关键资源或潜在挑战。
- **阶段 4：最终输出 (Final Output)**
  - 生成一份结构化的 OKR 报告。

#### 3. 非功能性需求 (Non-Functional Requirements)
- **引导式体验**：教练应采用鼓励性、专业且富有启发性的语气（类似项目中的 `Brainstorming Coach`）。
- **语言支持**：默认支持中文 facilitation。
- **模块对齐**：遵循 `src/workflows` 下的标准结构（YAML 配置、Instructions 引导、CSV 技术库）。

#### 4. 验收标准 (Acceptance Criteria)
- [ ] 在 `src/workflows/` 下成功创建 `okr-coach` 目录。
- [ ] `workflow.yaml` 正确配置了各个阶段。
- [ ] `instructions.md` 包含详细的 OKR 指导逻辑和语气说明。
- [ ] `okr-methods.csv` 包含 OKR 相关的质量检查准则（如 SMART 检查项）。
- [ ] 用户可以通过命令 `workflow okr-coach` 启动并完成整个流程。

#### 5. 超出范围 (Out of Scope)
- 自动将 OKR 写入外部 system（如 Jira, Feishu）。
- 跨团队的大规模 OKR 协同管理（本模块专注于个人/小组的制定引导）。
