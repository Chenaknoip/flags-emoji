# Flag Template Emoji · 969 旗帜扩展版

基于 `template.png` 波纹旗形制作的 OpenType 彩色旗帜字体。把旗帜代码、区域指示符或 subdivision tag 序列当作 Emoji/图标字符输入，即可在支持彩色字体的浏览器中显示与其它旗帜同尺寸、同轮廓的波纹旗帜。

Visit here to have a view: [Link](https://chenaknoip.github.io/flags-emoji/)
![969 个旗帜条目的预览页](preview.png)

## 内容

本仓库同时提供两套可二选一的字体文件，均包含 **969 个旗帜条目**：

* **259** 个现行国家/地区旗帜
* **3** 个构成国旗帜（英格兰、苏格兰、威尔士）
* **34** 个中国省级行政区旗帜（参考第十四届全运会各代表团旗）
* **50** 个美国州旗
* **1** 个美国联邦特区：`US-DC`
* **6** 个美国海外领地：`US-AS`、`US-GU`、`US-MP`、`US-PR`、`US-UM`、`US-VI`
* **604** 个 ISO 3166-2 一级行政区旗帜（`iso3166-2-flag`，本轮新增；37 个国家/地区；含 195 个带数字的 tag 代码）
* **12** 个历史/弃用地区代码

各版本均提供高保真 **CBDT/CBLC 位图版**（126 ppem，970 张内嵌位图：969 面旗帜 + 五色旗缺省）与 **COLRv0/CPAL 矢量版**，均是 TTF + WOFF2。

未收录的 **405 个**双区域指示符组合通过 GSUB 回退显示五色旗；271 个已收录组合仍显示各自旗帜。新增的 ISO 3166-2 级别代码使用 `U+1F3F4` + 小写字母/数字 tag 字符（去掉连字符）+ `U+E007F`；不属于 Unicode RGI Emoji。

## 两个字体版本

|目录|版本|特性|
|-|-|-|
|`fonts/current/`|标准版|`TW` 与 `CN-TW` 使用原有标准版图案；其余与替换版相同|
|`fonts/alternate/`|TW 替换版|仅 `TW` 的图案不同，使用既有 ROC 旗图；其余 968 个条目（包括 `CN-TW`）与标准版相同|

两套字体内部家族名相同（与旧标准版也相同），只有 `TW` 字形不同；三者（旧365项标准版、扩展标准版、扩展TW替换版）不能在同一系统同时安装。TW 替换版中 `TW` 使用中华民国（1912–1949）国旗图案；`CN-TW` 保留标准版图案。

## 文件清单

|路径|说明|
|-|-|
|`fonts/current/`|扩展标准版四个字体文件（Bitmap TTF/WOFF2、COLR TTF/WOFF2），969项|
|`fonts/alternate/`|扩展 TW 替换版四个字体文件，969项|
|`preview.html` / `index.html`|完整离线预览页：可切换标准版/TW替换版及 Bitmap/COLR × TTF/WOFF2；含全部969张旗卡|
|`preview.png`|预览页首屏截图|
|`flags.tsv`|969 条旗帜的代码、名称、Emoji/tag 序列及 Unicode 码点；原365条沿用旧表，新增604条第5列中文名暂沿用来源英文/当地名|
|`assets/`|969 个旗帜模板资材 + `Default.png`、`ROC.png`（共971张PNG）|

## 字体家族名

两套字体保持以下与旧标准版相同的内部名称（无 Extended 后缀）：

* `Flag Template Emoji Bitmap`（PostScript 名 `FlagTemplateEmojiBitmap-Regular`）
* `Flag Template Emoji COLR`（PostScript 名 `FlagTemplateEmojiCOLR-Regular`）

因此安装扩展版会替换同名旧版；Windows 等系统不能同时安装多份。也可只在网页中用不同目录的 `@font-face` 分别引用。

## 文件校验值（SHA-256）

|文件|字节|SHA-256|
|-|-:|-|
|`fonts/current/FlagEmoji-Bitmap.ttf`|9,554,064|`d5a160f7beef2d93b8e8ec51b972a62a9d1c1ce892544aad501fd6fa97d25077`|
|`fonts/current/FlagEmoji-Bitmap.woff2`|8,842,416|`76b639f750d403e34f18177190b23ef1f2641267dcad4a1467ba86980ba7dbb9`|
|`fonts/current/FlagEmoji-COLR.ttf`|26,017,592|`36b5f488d116804a9bb88f2c3ccf6fc29eccafcb155bff269452ba7b1ac7775d`|
|`fonts/current/FlagEmoji-COLR.woff2`|5,752,352|`a06db5c9dcb409b37043dc6dfff263da5057875cf2b2ec6760b4215b4740a13a`|
|`fonts/alternate/FlagEmoji-Bitmap.ttf`|9,549,208|`1dfd0daa7beab27435fce95631258bd7fb8b92dfc59f99f24d7d91c4e0cf0489`|
|`fonts/alternate/FlagEmoji-Bitmap.woff2`|8,849,628|`78f1057594bfde82086b5277ae9fccdccbb6c3086c98c27b40f920d2e898d713`|
|`fonts/alternate/FlagEmoji-COLR.ttf`|25,997,272|`db415c8e35f0b04df6d144a937f354178c2a028ca4efda36cb83576d5702c7b8`|
|`fonts/alternate/FlagEmoji-COLR.woff2`|5,754,768|`0dae5164de114f29f05fc3fc07455d40d269b3bb094e1d36ddeaf940368b79ba`|

## 校验摘要

* HarfBuzz：两版四个字体文件均 **969/969** 个声明正确合字；Bitmap与COLR的TTF/WOFF2均分别整轮校验。
* Bitmap：1,036 glyph / 970 bitmap glyph；两版仅 `TW` 位图载荷不同。
* COLR：标准版 **49,713 glyph / 48,677 颜色层 / 3,998 调色板颜色**；TW替换版 **49,827 glyph / 48,791 颜色层 / 4,020 颜色**。均在65,535 glyph上限内。
* 两个版本仅 `TW` 的颜色层/字形内容不同；Bitmap和COLR位图/颜色层比较均已验证。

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
<span class="flag">🇨🇳 🇺🇸 🇦🇦</span>
```

上面依次为 `CN`、`US`，以及一个未收录的区域指示符组合（回退五色旗）。如需 TW 替换版，将 CSS 的 `fonts/current/` 改为 `fonts/alternate/`。

自定义行政区旗帜使用 tag 序列：`U+1F3F4` + ISO 代码小写并去掉连字符的 tag 字符 + `U+E007F`。例如 `US-DC` 对应 `usdc`，`CN-TW` 对应 `cntw`，`CA-ON` 对应 `caon`，`AT-1` 对应 `at1`；完整码点见 [flags.tsv](flags.tsv)。

```text
US-DC → U+1F3F4 U+E0075 U+E0073 U+E0064 U+E0063 U+E007F
```

### Windows 桌面

可安装任一版本目录下的 `FlagEmoji-Bitmap.ttf`（高保真）或 `FlagEmoji-COLR.ttf`（紧凑矢量兼容版）。同名版本互斥；安装新版前请卸载原有同名版本并重启应用。

## 兼容性

* **Microsoft Edge / Chromium**：已验证可用（位图、COLR 与两个版本均可渲染）。
* **WPS 文字**：会忽略 `CBDT/CBLC` 与 `COLR/CPAL`，只使用单色 `glyf` 轮廓；彩色显示请用Chromium/Edge。
* **其他软件**：取决于其 OpenType 彩色字体支持。COLR版可缩放但细节较少；Bitmap版细节更接近模板成品图。

