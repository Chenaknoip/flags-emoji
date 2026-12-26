# Flag Template Emoji

基于 `template.png` 波纹旗形制作的 OpenType 彩色旗帜字体。把旗帜代码、区域指示符或 subdivision tag 序列当作 Emoji/图标字符输入，即可在支持彩色字体的浏览器中显示与其它旗帜同尺寸、同轮廓的波纹旗帜。

!\[365 个旗帜条目的预览页](preview.png)

## 内容

本仓库同时提供两套可二选一的字体文件，均包含 **365 个旗帜条目**：

* **259** 个现行国家/地区旗帜
* **3** 个构成国旗帜（英格兰、苏格兰、威尔士）
* **34** 个中国省级行政区旗帜（参考第十四届全运会各代表团旗）
* **50** 个美国州旗
* **1** 个美国联邦特区：`US-DC`（华盛顿哥伦比亚特区）
* **6** 个美国海外领地：`US-AS` 美属萨摩亚、`US-GU` 关岛、`US-MP` 北马里亚纳群岛、`US-PR` 波多黎各、`US-UM` 美国本土外小岛屿、`US-VI` 美属维尔京群岛
* **12** 个历史/弃用地区代码

两套文件各自提供高保真 **CBDT/CBLC 位图版**（126 ppem，366 张内嵌位图：365 面旗帜 + 五色旗缺省）与 **COLRv0/CPAL 矢量版**，均是 TTF + WOFF2。

未收录的 **405 个**双区域指示符组合会通过 GSUB 回退显示五色旗；271 个已收录组合仍显示各自旗帜，缺省效果可直接在预览页查看。使用时请遵守您所在国家和地区的相关法律法规。

## 两个字体版本

|目录|版本|特性|
|-|-|-|
|`fonts/current/`|标准版|使用中华台北奥林匹克委员会会旗作为 `TW` 和 `CN-TW` 的旗帜|
|`fonts/alternate/`|TW 替换版|仅 `TW` 的旗帜不同，其余 364 个条目（包括 `CN-TW`）与标准版相同|

说明：TW 替换版的 `TW` 图案使用中华民国（1912 - 1949）国旗。两套字体内部家族名相同，只是 `TW` 字形不同；不可在同一系统同时安装两套。

## 文件清单

|路径|说明|
|-|-|
|`fonts/current/`|标准版四个字体文件（Bitmap TTF/WOFF2、COLR TTF/WOFF2）|
|`fonts/alternate/`|TW 替换版四个字体文件（文件名、内部字体名与标准版相同）|
|`preview.html` / `index.html`|完整离线预览页：可切换两个版本、四个字体格式，浏览全部 365 个条目与缺省效果；`index.html` 可用于 GitHub Pages|
|`preview.png`|预览页首屏截图|
|`flags.tsv`|365 条旗帜的代码、名称、Emoji/tag 序列及 Unicode 码点|
|`assets/`|字体中各旗帜采用的图像（PNG 格式）|

## 字体家族名

两套字体保持以下内部名称不变（无后缀）：

* `Flag Template Emoji Bitmap`（PostScript 名 `FlagTemplateEmojiBitmap-Regular`）
* `Flag Template Emoji COLR`（PostScript 名 `FlagTemplateEmojiCOLR-Regular`）

由于家族名相同，Windows 等系统不能同时安装两份；请先卸载其中一个版本并重启应用再安装另一个。如果两套都不想安装，也可只在网页中通过 `@font-face` 分别引用不同目录的 WOFF2/TTF。

## 文件校验值（SHA-256）

|文件|字节|SHA-256|
|-|-:|-|
|`fonts/current/FlagEmoji-Bitmap.ttf`|3,603,056|`3517a6b7096c3c3e0137196d7ca012358fa303ee990a6422dfc0064a4bc32438`|
|`fonts/current/FlagEmoji-Bitmap.woff2`|3,289,596|`3525433de7ceb9b2ca46eb324639d066d094ffe0221abb42d13ef7c5b8c58046`|
|`fonts/current/FlagEmoji-COLR.ttf`|5,704,216|`2a4ab0240782ef517a5e93ed68f6a3388187275826e58829130df705ad600a80`|
|`fonts/current/FlagEmoji-COLR.woff2`|1,063,664|`d278c000ca787b925d0a3e019b0a91838e4275be948714dfe7c2ae74d3cba888`|
|`fonts/alternate/FlagEmoji-Bitmap.ttf`|3,598,200|`562c72fe84952c4bef8c7aab1d148cf8358ad65c4442f7b6f2490082f2b76257`|
|`fonts/alternate/FlagEmoji-Bitmap.woff2`|3,296,404|`138f1316a031bcbb6bf90ac4adb79b9da4dd4fc519147a12bc3f3a4a0e902558`|
|`fonts/alternate/FlagEmoji-COLR.ttf`|5,698,000|`abc7707d275bbb91efae1a1f8326f6ad7e4768ed565ed359439415c6c50a0125`|
|`fonts/alternate/FlagEmoji-COLR.woff2`|1,060,392|`5bffccd951d0e628325f5e4296eb73e0529b63f890b7f962840a43a36a91930d`|

HarfBuzz 校验：两版四个字体文件均为 **365/365** 个声明正确合字；271 个有效区域指示符对保持原旗；405 个未收录区域指示符对均回退五色旗。逐项位图比较显示，除了 `flag\\\\\\\_TW` 以外，365 个条目的位图载荷在两版中完全一致；解析 COLR 颜色后也只有 `flag\\\\\\\_TW` 的图层不同。标准版 COLR 为 62,297 个字形、61,875 个颜色层；TW 替换版为 62,251 个字形、61,829 个颜色层。

## 用法

### 网页

```css
@font-face {
  font-family: "FlagEmojiBitmap";
  src: url("./fonts/current/FlagEmoji-Bitmap.woff2") format("woff2");
}

.flag {
  font-family: "FlagEmojiBitmap", "Segoe UI Emoji", sans-serif;
}
```

```html
<span class="flag">🇹🇼 🇨🇳 🇺🇸 🇦🇦</span>
```

上面依次为 `TW`、`CN`、`US`，以及一个未收录的区域指示符组合（回退五色旗）。如需 TW 替换版，将 CSS 的 `fonts/current/` 改为 `fonts/alternate/`。

自定义行政区旗帜使用 tag 序列（英格兰旗帜写法）：`U+1F3F4` + ISO 代码小写并去掉连字符的 tag 字符 + `U+E007F`。例如 `US-DC` 对应 `usdc`，`CN-TW` 对应 `cntw`；完整码点见 [flags.tsv](flags.tsv)。下面以 `US-DC` 为例：

```text
U+1F3F4 U+E0075 U+E0073 U+E0064 U+E0063 U+E007F
```

### Windows 桌面

可安装任一版本目录下的 `FlagEmoji-Bitmap.ttf`（高保真）或 `FlagEmoji-COLR.ttf`（矢量兼容版）。同名的两版二选一；安装新版前请卸载原有同名版本。

## 兼容性

* **Microsoft Edge / Chromium**：已验证可用（位图、COLR 与两个版本均可渲染）。
* **WPS 文字 12.1.0.17150**：实测会忽略 `CBDT/CBLC` 与 `COLR/CPAL`，只渲染单色 `glyf` 轮廓，位图版显示为旗形黑色块。WPS 中请插入 PNG 图片，彩色显示请使用 Chromium/Edge 或升级 WPS 后另行验证。
* **其他软件**：取决于其 OpenType 彩色字体支持。`COLR` 版通常兼容面更广，`Bitmap` 版细节更接近 `flags\\\\\\\_shaped/` 成品图。

