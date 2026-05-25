# ecommerce-image-prompt skill

电商生图提示词 Skill，用于把产品图和电商生图需求整理成需求卡、产品描述、最终提示词、产品不跑偏约束和负面提示词。

## 内容

- `SKILL.md`：轻量入口文件，负责触发、流程路由和核心规则。
- `agents/openai.yaml`：Codex UI 展示元数据。
- `references/`：按需读取的细化规则、案例和模板说明。

## 当前结构重点

主 `SKILL.md` 已被收瘦为入口文件，详细规则拆分到：

- `references/interaction-fields.md`
- `references/workflow-modes.md`
- `references/product-description.md`
- `references/prompt-assembly.md`
- `references/ecommerce-main-image.md`
- `references/template-and-competitor-rules.md`

这样可以让 Codex 在触发 skill 时先加载轻量流程，再根据任务类型按需读取具体规则。
