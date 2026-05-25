# 淘宝热门商品图自动采集与图生图参考流程

用于在用户提供商品图，或表达想做某类商品的电商首图/详情页/场景图时，自动到淘宝搜索该品类热门商品，按销量排序，提取热门商品图片到本地，并将其作为风格/版式/商业表达参考，进一步辅助图生图。

核心原则：网上下载的热门商品图只作为“风格参考图/竞品视觉参考图”，用于学习构图、光影、信息层级、背景、场景、卖点表达和平台视觉习惯；不得复制竞品商品外观、品牌、logo、包装、文案、价格、人物身份或独特版式。若用户提供自己的产品图，用户产品图永远是唯一的产品外观参考。

## 触发条件

当用户出现以下任一意图时，可启用本流程：

1. 用户上传自己的产品图，并要求生成电商主图、详情页图、买家秀图、场景图或图生图。
2. 用户没有上传产品图，但描述了想做某类商品的电商图片，例如“做一张男士钱包主图”“生成机械键盘详情页”。
3. 用户要求“参考淘宝爆款”“找同类销量高的图”“模仿热门商品风格”“自动找参考图”。
4. 当前任务缺少明确风格参考，而品类在淘宝上有明显成熟视觉范式。

如果用户明确不希望联网搜索，或要求不要参考竞品图，不启用本流程。

## 输出目标

执行后应获得：

- 搜索关键词和搜索链接。
- 第一个热门商品详情页链接。
- 下载到本地的商品图路径。
- 下载图的角色说明：竞品视觉参考图，不是产品参考图。
- 可借鉴视觉点：构图、光影、背景、信息层级、文案区、图集结构。
- 禁止复制点：商品外观、品牌、logo、包装、价格、具体文案、人物身份。
- 用于图生图的最终提示词。

推荐保存目录：

```text
references/hot-product-images/
```

推荐命名：

```text
男士钱包_淘宝销量_首图1.webp
男士钱包_淘宝销量_图集2.webp
机械键盘_淘宝销量_首图1.webp
机械键盘_淘宝销量_详情参考1.webp
```

## 浏览器搜索与商品页流程

目标：在浏览器中打开淘宝，搜索指定关键词，按销量排序，进入第一个商品详情页，切换到商品图集，提取并下载商品图片到本地。

### 1. 直接访问搜索结果页

使用以下形式的链接直接访问搜索结果页：

```text
https://s.taobao.com/search?page=1&q=这里填入搜索关键词&sort=sale-desc&tab=all
```

示例：

```text
https://s.taobao.com/search?page=1&q=机械键盘&sort=sale-desc&tab=all
```

若关键词包含中文，应交给浏览器或脚本自动 URL 编码。

### 2. 提取搜索结果第一个商品链接

从当前搜索结果中选择从上往下数的第一个商品。

优先使用商品列表容器选择器：

```css
#content_items_wrapper > div:nth-child(1)
```

不要依赖固定的 `item_id_xxx`，因为不同商品会变化。

从该容器中提取第一个商品链接：

```js
const card = document.querySelector('#content_items_wrapper > div:nth-child(1)');

const link = card?.matches('a[href]')
  ? card
  : card?.querySelector('a[href]');

const href = link
  ? new URL(link.getAttribute('href'), location.href).href
  : null;
```

商品链接可能是 `click.simba.taobao.com` 广告跳转链接，可以直接打开，通常会跳转到真实详情页。

### 3. 新开后台标签页进入商品详情页

规则：

- 不要替换搜索页标签。
- 不要使用用户原本正在浏览的标签页。
- 详情页加载后检查商品媒体区域。
- 页面主图附近可能有“视频 / 图集 / 参数”切换项。
- 如果当前展示的是视频，必须点击“图集”。
- 即使未检测到视频，也建议点击一次“图集”，确保当前展示的是图片。

## 详情页商品图集提取

### 1. 优先提取图集缩略图

优先使用图集根节点：

```css
#picGalleryEle
```

不要写死动态 class 后缀，例如：

```css
.innerWrap--tD6LdQYX
.thumbnailsWrap--kljvw1fs
```

这些后缀可能变化。

推荐使用动态 class 前缀选择器：

```css
#picGalleryEle > div[class^="innerWrap--"] > div[class^="thumbnailsWrap--"] > div > div > div > img
```

如果需要按顺序提取第 1、2、3 张图，可以控制 `nth-child`：

```css
#picGalleryEle > div[class^="innerWrap--"] > div[class^="thumbnailsWrap--"] > div > div:nth-child(1) > div > img
#picGalleryEle > div[class^="innerWrap--"] > div[class^="thumbnailsWrap--"] > div > div:nth-child(2) > div > img
#picGalleryEle > div[class^="innerWrap--"] > div[class^="thumbnailsWrap--"] > div > div:nth-child(3) > div > img
```

批量提取示例：

```js
const imgs = [...document.querySelectorAll(
  '#picGalleryEle > div[class^="innerWrap--"] > div[class^="thumbnailsWrap--"] > div > div > div > img'
)];

const urls = imgs
  .map(img => img.currentSrc || img.src || img.getAttribute('src') || img.getAttribute('data-src'))
  .filter(Boolean);
```

### 2. 兜底提取当前大图

如果 `#picGalleryEle` 不存在，可使用当前大图兜底：

```css
#mainPicImageEl
```

注意：`#mainPicImageEl` 通常只代表当前展示的大主图，不代表完整图集。

如果详情页无法打开，可使用搜索结果第一个商品卡片里的第一张 `img` 作为临时兜底图。

## 图片链接规范化

优先寻找 `alicdn.com/imgextra/` 的图片链接。

缩略图链接可能带有：

```text
_q50.jpg_.webp
```

应规范化为更清晰的：

```text
.jpg_.webp
```

示例：

```text
https://img.alicdn.com/imgextra/i4/2216333074743/O1CN01R8CskC1kuLetvMg1T_!!4611686018427380023-0-item_pic.jpg_q50.jpg_.webp
```

规范化为：

```text
https://img.alicdn.com/imgextra/i4/2216333074743/O1CN01R8CskC1kuLetvMg1T_!!4611686018427380023-0-item_pic.jpg_.webp
```

规范化函数示例：

```js
function normalizeTaobaoImageUrl(src) {
  if (!src) return null;

  let url = src.trim();

  if (url.startsWith('//')) {
    url = 'https:' + url;
  } else {
    url = new URL(url, location.href).href;
  }

  return url
    .replace(/_q\d+\.jpg_\.webp$/i, '_.webp')
    .replace(/_\d+x\d+q\d+\.jpg_\.webp$/i, '_.webp')
    .replace(/_\d+x\d+\.jpg_\.webp$/i, '_.webp');
}
```

提取后需要去重：

```js
const finalUrls = [...new Set(urls.map(normalizeTaobaoImageUrl).filter(Boolean))];
```

## 图片下载

下载图片时不要依赖浏览器右键保存或普通媒体下载。

淘宝图片的 `https://gw.alicdn.com/...` 或 `https://img.alicdn.com/...` 在 Chrome 中可能被拦截，报 `ERR_BLOCKED_BY_CLIENT`。本地直接 `https` 下载也可能失败。

可尝试将图片链接改为 `http://img.alicdn.com/...` 后下载。

PowerShell 示例：

```powershell
Invoke-WebRequest `
  -Uri "http://img.alicdn.com/imgextra/..." `
  -OutFile "目标文件.webp" `
  -Headers @{ "User-Agent" = "Mozilla/5.0"; "Referer" = "https://detail.tmall.com/" }
```

下载完成后必须检查文件大小，并打开图片验证确实是商品图。

验证标准：

- 文件大小不应过小，通常至少大于 10KB。
- 文件扩展名与真实内容相符，能被图片查看器打开。
- 图片内容是商品图，不是 HTML 错误页、店铺 logo、头像、图标、`s.gif` 或评价晒图。
- 若下载到 HTML 或空文件，换 `http`、换 `Referer`，或回到页面提取新的 `imgextra` 链接。

## 图生图参考角色

当用户提供自己的产品图时：

```text
产品参考图：用户上传的产品图，用于锁定商品结构、比例、颜色、材质、纹理、logo/文字、配件、佩戴方式和关键细节。
竞品视觉参考图：从淘宝热门商品下载的图，只参考构图、风格、光影、场景、信息层级、文案区和电商视觉表达，不复制竞品商品外观、品牌、logo、包装、价格和具体文案。
```

当用户没有提供自己的产品图，只描述商品类型时：

```text
竞品视觉参考图只用于分析该品类常见电商图风格。生成时不得声称商品与竞品一致，也不得复制竞品品牌或具体款式。若需要真实商品还原，应提醒用户补充自己的产品图。
```

## 生成提示词模板

### 用户提供产品图 + 淘宝热门图

```text
使用用户上传的产品图作为唯一产品外观依据，保持产品结构、颜色、材质、比例、logo/文字和关键细节真实一致。

同时参考从淘宝销量排序热门商品中下载的竞品视觉参考图，仅借鉴其电商视觉策略：构图方式、背景风格、光影氛围、信息层级、卖点展示方式、文案区域和商业摄影质感。

不得复制竞品图中的商品款式、品牌、logo、包装、价格、促销文案、人物身份或独特版式。最终画面必须展示用户自己的产品，并围绕用户产品的真实卖点生成。
```

### 用户只给品类，未给产品图

```text
根据用户描述的商品品类，参考淘宝销量排序热门商品图的视觉风格和电商表达方式，生成一张通用品类电商图概念稿。

注意：没有用户真实产品图时，不要复刻竞品商品结构、品牌、logo、包装或具体款式。画面应表现该品类的通用商品形态和商业图片风格。若用户需要准确商品图，应补充自己的产品参考图。
```

## 兜底策略

- 如果 `#content_items_wrapper > div:nth-child(1)` 不存在，等待商品列表加载完成后重试。
- 如果搜索页需要登录，优先使用用户已登录的浏览器会话，不要求用户提供账号密码。
- 如果详情页打开失败，可用搜索结果第一个商品卡片里的第一张商品图作为临时参考。
- 如果 `#picGalleryEle` 不存在，使用 `#mainPicImageEl` 兜底。
- 如果下载图片失败，尝试 `https` 转 `http`，添加 `User-Agent` 和 `Referer`。
- 淘宝页面很重，自动化调用可能超时；超时后应重新连接当前标签页继续，不要重头盲目开始。

## 注意事项

- 详情页可能默认展示视频，必须优先处理“图集”切换。
- 图片链接优先选 `imgextra` 下的商品图，不要选店铺 logo、用户头像、评价图、图标、`s.gif`。
- 如果目标保存目录不在当前可写工作区，保存到当前工作区可写目录，并告知实际路径。
- 下载后必须验证文件可打开，避免保存到空文件、HTML 错误页或被拦截页面。
- 竞品图只能用于风格学习和视觉策略提取，不得作为用户产品真实性依据。
