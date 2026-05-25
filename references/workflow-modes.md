# 执行模式与阶段流程

本文件定义电商生图 skill 的交互节奏。核心原则：信息足够时主动推进，缺关键字段时才停下来问。

## 模式判断

### 默认模式：分步确认

触发条件：

- 用户说“先整理需求”“先给提示词”“帮我优化提示词”“我们一步步来”。
- 用户需求复杂，包含多个场景、模板、竞品图、详情页结构或局部精修。
- 产品细节不清晰，直接生图容易跑偏。

行为：

1. 输出需求卡和产品描述。
2. 输出风格选择、参考图角色和最终提示词。
3. 停下来等用户确认或修改。
4. 用户确认后再生图。

### 直接生图模式

触发条件：

- 用户说“生成”“生图”“做几张”“多份首图”“直接出图”“不用确认”。
- 用户上传产品图后直接要求“生成主图/首图/详情图/买家秀”。

行为：

1. 极简展示需求卡、产品描述、风格选择和提示词。
2. 不等待确认，直接提交生图工具。
3. 多张图要拆成不同策略，避免每张只有背景变化。

### 只出提示词模式

触发条件：

- 用户明确说“只要提示词”“先别生图”“给我提示词”。

行为：

1. 输出需求卡、产品描述、最终提示词、不跑偏约束和负面提示词。
2. 不调用生图工具。

### 多轮修改模式

触发条件：

- 用户基于上一张图继续说“换背景”“改角度”“去文字”“保留其他不变”等。

行为：

1. 沿用上一轮需求卡和产品锁定点。
2. 只写本轮最小修改。
3. 明确“保持不变”和“仅修改”。

## 阶段流程

### 阶段 1：任务识别

判断任务类型：初始提示词优化、产品图生图、参考风格迁移、局部修改、多轮修图、模板化首图、竞品视觉参考。

### 阶段 2：需求卡

读取 `references/interaction-fields.md`，用字段表整理用户需求。若用户目标是首图/主图，继续读取 `references/ecommerce-main-image.md`。

### 阶段 3：产品描述

读取 `references/product-description.md`，基于可见事实写商品描述和信息缺口。产品图是唯一商品外观依据。

### 阶段 4：参考图角色

如涉及模板或竞品参考，读取 `references/template-and-competitor-rules.md`。模板和竞品图只参考视觉策略，不决定商品外观。

### 阶段 5：提示词组装

读取 `references/prompt-assembly.md`，生成最终提示词、产品不跑偏约束和负面提示词。

### 阶段 6：生图或交付

用户要求直接生图时调用生图工具；用户只要提示词时停止在文本交付。

## 任务类型路由

| 用户需求 | 需要读取 |
| --- | --- |
| 电商首图、主图、搜索封面 | `interaction-fields.md`、`product-description.md`、`ecommerce-main-image.md`、`prompt-assembly.md` |
| 详情页、功能图、材质细节图 | `interaction-fields.md`、`product-description.md`、`prompt-assembly.md`，按需读 `image-to-image-examples.md` |
| 参考模板、套版 | `template-and-competitor-rules.md`，按需查看 `references/image-templates/` |
| 淘宝热门图参考 | `template-and-competitor-rules.md`、`taobao-hot-image-download.md` |
| 局部精修、改图 | `product-description.md`、`prompt-assembly.md`、`retouch-edit-example.txt` |
| 多轮对话 | `workflow-modes.md`、按需读 `dialogue-examples.md` |
