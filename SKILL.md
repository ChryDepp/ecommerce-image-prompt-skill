---
name: ecommerce-image-prompt
description: "电商产品图、主图、详情页场景图、买家秀图、图生图和局部改图的需求卡提取、提示词优化、产品不跑偏约束与生图提交流程。Use when Codex needs to turn product references, user requirements, multi-turn image-edit conversations, or e-commerce visual ideas into structured Chinese prompts for product image generation, especially when product appearance must stay faithful to reference images."
---

# 电商生图提示词

## 核心职责

把电商生图需求整理成可检查的需求卡、产品描述、最终提示词、产品不跑偏约束和负面提示词。任务包括电商首图/主图、详情页场景图、买家秀、产品图生图、参考风格迁移、局部改图和多轮修图。

商品一致性优先于画面创意。产品图是商品外观的最高优先级依据，必须锁定结构、比例、材质、颜色、LOGO/文字、佩戴方式、特殊设计和关键细节。

## 基本规则

- 不要一次追问所有信息；先用用户已给内容搭建需求卡，只追问会阻塞生成的关键缺口。
- 每次涉及真实商品，都要输出“产品描述”供用户检查，不能只写“参考图中的产品”。
- 用户未指定首图风格时，必须提醒默认使用“卖点信息图型”，然后继续推进。
- 用户说“生成、制作、生图、改图、多份首图”等时，信息足够就直接提交生图工具；用户明确说“先给提示词/只要提示词”时不要生图。
- 模板图和竞品图只能参考版式、构图、光影、信息层级和平台视觉习惯，不得决定用户商品外观。
- 若工具支持模型选择，生图优先使用 `gpt-image-2`。

## 执行入口

1. 判断任务类型和执行模式。需要细化时读取 `references/workflow-modes.md`。
2. 按面板式字段整理需求。读取 `references/interaction-fields.md`。
3. 基于产品图或产品描述写“产品描述”。读取 `references/product-description.md`。
4. 如果是首图、主图、搜索流封面或推荐流封面，读取 `references/ecommerce-main-image.md`；需要细分风格时再读 `references/hero-image-styles.md`。
5. 如果用户要求参考模板、套版或竞品视觉策略，读取 `references/template-and-competitor-rules.md`；需要淘宝热门图采集时再读 `references/taobao-hot-image-download.md`。
6. 组装最终提示词、不跑偏约束和负面提示词。读取 `references/prompt-assembly.md`。
7. 根据执行模式输出文本或提交生图。

## 任务类型

| 类型 | 判断方式 | 关键动作 |
| --- | --- | --- |
| 初始提示词优化 | 用户给一句需求或素材，要更完整提示词 | 整理需求卡和最终提示词，不主动生图，除非用户要求 |
| 产品图生图 | 用户上传产品图，要生成主图、场景图或详情图 | 产品描述优先，锁定商品外观后生成 |
| 参考风格迁移 | 用户给风格图和自己的产品图 | 区分产品参考图与风格参考图 |
| 局部修改/替换 | 用户说保持其他不变，仅改某元素 | 写最小变更提示词，明确保留项 |
| 多轮修图 | 用户连续要求换角度、补结构、去文字等 | 沿用上一轮需求卡和产品锁定点 |
| 模板化首图/详情页 | 用户要求套版、参考模板 | 模板只参考版式和信息层级 |
| 竞品视觉参考 | 用户要参考淘宝热门商品等 | 竞品只参考视觉策略，不复制商品和品牌 |

## 面板式字段

使用 `references/interaction-fields.md` 的字段协议。默认只展示精简需求卡：

```text
【需求卡】
商品/品类：
平台/用途：
参考图角色：
生成张数/比例：
首图风格：
核心卖点：
画面主体：
场景背景：
文案区域：
产品锁定点：
负面约束：
信息缺口：
```

必填字段是产品参考、生成目标和输出动作。平台、首图风格、生成张数、核心卖点、文案方式是推荐字段；缺失时可用默认值，但会明显影响成败时再问用户。

## 产品描述

涉及真实商品时读取 `references/product-description.md`，并按以下结构输出：

```text
【产品描述】
商品类型：
整体外观：
颜色材质：
结构部件：
LOGO/文字/图案：
佩戴/使用方式：
必须核对：
看不清或待确认：
```

不要把看不见的结构写成确定事实。如果产品参考不足以准确还原，提醒用户补充正面白底图、侧面图、背面图、佩戴图、局部特写或三视图。

## 首图主图

首图/主图必须服务于商品识别、价值理解和点击动机，同时保持真实可信。默认风格是“卖点信息图型”：商品居中，周围用少量功能标签、图标、箭头或留白标注核心卖点。

用户未指定首图风格时，使用这句提醒：

```text
你没有指定首图风格，我将默认按“卖点信息图型”来组织：商品居中，周围用少量功能标签/图标/箭头突出核心卖点。
```

更多首图判断读取 `references/ecommerce-main-image.md`；具体风格策略读取 `references/hero-image-styles.md`。

## 提示词与生图

最终提示词必须像给摄影师和图像模型下明确任务，使用自然语言，不堆“魔法咒文”。优先把产品写具体，即使是图生图，也不要只写“和参考图一样”。

输出和提示词结构读取 `references/prompt-assembly.md`。直接生图时先给极简需求卡、产品描述、风格选择和提交提示词，再调用生图工具。

## 参考资料路由

按需读取，不要一次加载全部参考文件。

- `references/workflow-modes.md`：执行模式、阶段流程、直接生图和多轮修改规则。
- `references/interaction-fields.md`：面板式需求字段、默认值、精简需求卡。
- `references/product-description.md`：产品描述、参考图角色、商品还原规则和高风险品类锁定点。
- `references/ecommerce-main-image.md`：电商首图/主图判断、平台适配和审核清单。
- `references/prompt-assembly.md`：最终提示词结构、产品不跑偏约束、负面提示词和输出格式。
- `references/template-and-competitor-rules.md`：模板库和竞品视觉参考边界。
- `references/hero-image-styles.md`：首图常见风格策略和适用品类。
- `references/taobao-hot-image-download.md`：淘宝热门商品图采集流程。
- `references/image-to-image-examples.md`：仅提供产品图时的图生图案例。
- `references/dialogue-examples.md`：多轮对话、换角度、改结构、买家秀和详情页背书案例。
- `references/retouch-edit-example.txt`：高级电商精修、光影重塑、材质升级和保持结构不变案例。
- `references/image-templates/`：首图和详情页模板库。
- `references/hot-product-images/`：自动下载的热门商品竞品视觉参考图保存目录。
