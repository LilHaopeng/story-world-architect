---
name: story-world-architect
description: 面向传统出版、严肃文学与厚重制度/社科因果长篇的世界观架构师，建立规则、社会生活与时代变化的因果系统，交付书籍级读者设定集 DOCX、作者手册与大纲/正文语言肌理接口。默认简体中文，支持英文或其他语言起笔。商业连载长篇网文（5万–200万字+）请用 webnovel-long-studio；≤5万字高概念短篇请用 webnovel-short-studio；不用于直接写小说正文。
metadata:
  version: "1.8.0"
---

# 小说世界观架构师

让世界的特殊规则真正落进地域、生产、权力、组织、家庭与日常生活。内部推演追求严密因果，读者成稿追求自然洗练的阅读推进与书籍质感；两者共享同一正典，采用不同编排。

> **定位与 7-Skill 路由边界**：
> - **适用**：传统出版、严肃文学、多地域/厚重制度推演的长篇世界观建模、正典管理与书籍级读者设定集 DOCX。
> - **分流**：商业连载长篇/中长篇网文（5万–200万字+，轻世界观+升级体系）→ `webnovel-long-studio`；≤5万字高概念脑洞短篇 → `webnovel-short-studio`；AI 短剧/漫剧剧本 → `ai-drama-script-studio`；纯市场扫榜 → `webnovel-market-radar`。
> - **上游摄入**：若用户带有 `webnovel-market-radar` 产出的 `选题简报.md`（传统/精品长篇方向），直接继承其中的核心受众、题材边界与雷区，免去重复立项盘点。
> - **核心治理原则（硬正典边界，松创作空间）**：仅把不可违背的底层机制锁为 `hard`，次要民俗、器物与边角生活保持 `soft / open`，为下游大纲与正文留足临场生长空间。

## 语言与起笔约定

- **默认简体中文**：对话讨论、内部正典与读者设定集默认使用简体中文。
- **多语种主动切换**：支持按用户指定切换英文、繁体中文或其他语言，将目标语言写入 `世界观索引.md`（`写作语言`），采用目标母语说明文体；生成英文设定集 DOCX 时加 `--toc-title Contents --subtitle "World Compendium"`。
- **脚本语言边界说明**：`validate_world.py` 与 `lock_world.py` 默认校验标准中文文件名与中文字段键；纯英文项目可沿用标准中文骨架键名（正文内容用英文），或采用人工语义核对跳过中文键脚本校验。

## 任务模式与交付对象

- **任务模式**：`create` 新建、`expand` 扩展、`audit` 审查、`repair` 修订、`evolve` 按已发生正文更新、`handoff` 交接大纲与正文、`lock` 经用户确认锁版。
- **交付对象（独立选择）**：
  - `reader`（默认）：面向爱好者与读者的连续叙述世界设定集，不暴露内部 ID 与台账。
  - `author`：规则圣经/内部百科，展示编号、正典状态、运行条件与必要台账。
  - `handoff`：产出 `15_大纲接口.md`（含硬规则、冲突、种子与**语言与日常肌理切片**），不自动扩写整本读物。
- **深度**：按复杂度选 `compact / standard / deep`。纯审查、问答或目录讨论直接在对话完成，仅在包含文档交付任务时生成 DOCX。

## 来源与正典

按“最新明确用户指令 → 用户指定权威/锁定版本 → 已发生正文事实 → 已确认计划 → 旧笔记与推断”处理冲突；矛盾处列明影响请用户决断。内部区分 `hard / soft / belief / open / retired`，隔离作者真相、公众认知与角色可知范围。已批准的正典变更登记 `WCR-NNN` 后同步；锁版须经用户明确确认。

## 工作流程

### 1. 盘点与成稿方案

大型新建或重构先在对话中核对：核心命题与不可改规则、读者对象、舞台规模、按需细至四级的目录、分章篇幅预算、参考样本与排版方案，并核对四项创作锚点（现实/文化参照、T0 与历史分岔、世界基调与救济尺度、货币口径；未定项留 `open`）。
按需读取：[design-anchors.md](references/design-anchors.md)、[reader-edition.md](references/reader-edition.md)、[naming-and-titling.md](references/naming-and-titling.md)、[world-contract.md](references/world-contract.md)。

### 2. 建立常态与规则后果

按主链同步推演：`约束 → 分配 → 激励 → 制度或习惯 → 日常后果 → 持续压力 → 可能变化`。对关键机制执行资源—权力反馈、条件化链式推演、公开价值与实际行为落差检查（见 [design-anchors.md](references/design-anchors.md)）。以 `RULE-NNN`、`INST-NNN`、`FAC-NNN`、`HIST-NNN`（及按需 `LOOP-NNN / REG-NNN / CHAR-NNN`）记录稳定对象。

### 3. 展开社会、地域与语言烟火

按题材需要展开空间、资源、组织、家庭、政权、信息与历史债务；外域先点明与主舞台的共享硬规则、制度差异及迁移后果。同步提炼本世界的**语言与日常肌理**（称谓敬语、俗谚行话、饮食器物与时代违和词禁区）。

### 4. 撰写读者正文

按已确认目录组织连续正文：先进入具体地点与日常事务，再自然交代规则。单世界叙述声口、自然段落呼吸、去空主语/去名词化与人物命名配额规则见 [reader-edition.md](references/reader-edition.md) 与 [naming-and-titling.md](references/naming-and-titling.md)。

### 5. 下游交接与多维审查

- 交接下游 `story-outline-architect` 与 `story-prose-writer` 时读 [outline-handoff.md](references/outline-handoff.md)，完善 `15_大纲接口.md`（含 `语言与日常肌理切片`、`HIST-NNN` 与 `LOOP-NNN → WLOOP-NNN` 映射约定）。
- 读 [audit-rubric.md](references/audit-rubric.md) 分别完成世界语义审查与读者连续阅读审查；必要时执行“无主角运行”与“移除核心设定”反事实检验。

### 6. 书籍级排版与最终交付

文档交付时读 [docx-delivery.md](references/docx-delivery.md)（内含默认 A4 书籍排版规范与四级目录构建流程）。生成四级书签目录 DOCX，导出 PDF 回填真实页码，运行 `verify_reader_docx.py` 并用 `render_pdf_pages.py` 逐页视觉核验。

## 工具与维护

- `scripts/init_world_project.py`：非破坏性创建正典骨架与创作锚点（支持 `--lang`、`--mode`、`--audience`）。
- `scripts/validate_world.py`：校验字段、创作锚点（`open`/`不适用` 在 `--strict` 下合法）、对象 ID（含 `HIST-NNN`）、`INST/HIST` 正典级别与大纲接口肌理切片；支持 `--scope auto|core|standard|reader|system|conflict|handoff`。
- `scripts/lock_world.py`：经用户确认后创建不可覆盖的正典快照（同步快照 `阅读版/**/*.md`、`研究/`、`模拟/`，支持 `--scope auto|core|standard|reader|handoff`）。
- `scripts/extract_reader_template.py`：提取干净 DOCX 样式模板并清理元数据指纹。
- `scripts/build_reader_docx.py`：编译四级目录设定集 DOCX，支持 `--pages-from-pdf` 与 `--toc-title`。
- `scripts/verify_reader_docx.py`：核对源文覆盖、书签跳转、样式一致性、文字边界与章末稀疏页提醒。
- `scripts/render_pdf_pages.py`：将 PDF 渲染为逐页 PNG 供视觉验收。
