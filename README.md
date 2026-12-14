<div align="center">

# KTX-Texture-Tool

简体中文 · [English](README_EN.md)

一个 Android 的 KTX 纹理处理软件

把 KTX 纹理转成 PNG、把 PNG 打回 KTX、从一整张图集里把一个个图标切出来、给切出来的图形换色或转黑白——这些原本要开一堆命令行工具才能做完的事，现在在手机上点几下就完事。

![Android 8+](https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=flat-square&logo=android&logoColor=white&labelColor=2B3245)
![License](https://img.shields.io/badge/%E8%AE%B8%E5%8F%AF%E8%AF%81-AGPL--3.0-4B67B4?style=flat-square&labelColor=2B3245)
[![Star](https://img.shields.io/github/stars/xtianyuandifang/KTX-Texture-Tool?style=flat-square&logo=github&logoColor=white&labelColor=2B3245&color=4B67B4)](https://github.com/xtianyuandifang/KTX-Texture-Tool)

[![Release](https://img.shields.io/badge/Release-v1.0-4B67B4?style=flat-square&logo=github&logoColor=white&labelColor=2B3245)](https://github.com/xtianyuandifang/KTX-Texture-Tool/releases/latest)
[![QQ](https://img.shields.io/badge/QQ%20%E7%BE%A4-704334199-4B67B4?style=flat-square&logo=tencentqq&logoColor=white&labelColor=2B3245)](https://qun.qq.com/universal-share/share?ac=1&authKey=bo78GtR%2FHELBAQZZ4PTNsKNbKtg%2BVxTSBrJGYeTtzE1bepePtyQn2FXx%2B5SopCL7&busi_data=eyJncm91cENvZGUiOiI3MDQzMzQxOTkiLCJ0b2tlbiI6InNJKzl4RWhyWE4xRzVxdGJ5V2FhcGp3bjJHWC9sRlpzZkwvVW1xYktuUEN5a0Rnbm15VVFEWmxyQWZ4OVVwNmwiLCJ1aW4iOiIzNjAwNjU5NTI3In0%3D&data=drA5oacXDtFPZMMGouJQ3K4y159AJKMDMnBsbKl_u-AeEJpJJJtX32thmyZy8T92JEhEBDaUh9kIezkBn_l94A&svctype=4&tempid=h5_group_info)

</div>

## 功能

### 格式互转

KTX 和 PNG 双向批量转换。

选定目录，按一下，整批处理完。KTX 那一步同时兼容手机 GPU 能直接解的格式和解不了的格式，不需要你判断哪张图该用哪种方式。

### 图集裁切

一整张几千像素的大图集里，密密麻麻排着几百个小图标。这功能把它们挨个切出来，各自成为单独的 PNG。

如果你手里有描述图标位置的 LUA 文件，软件按它精确切。没有也能用——打开「非UI图集裁切」，自动识别边界把能切的都切出来。

切出来的文件可以用图标原来的名字，也可以用序号。

### 染色

给纹理换一个颜色，原来的明暗、褶皱、高光全部保留，不是简单粗暴地涂一层色。

四种做法可选：

- 按配置文件里的颜色染
- 先转黑白，再按配置文件染色
- 统一染成你指定的一个颜色
- 先转黑白，再染成你指定的一个颜色

颜色用 HSV 三个值描述，色相、饱和度、亮度，都是常见的刻度。

### 图集裁切染色

把上面两步合成一步：一边从图集里往外切，一边就按配置把颜色染上，切完即是成品。

配置里同一个图标被多个条目共用的情况，软件会为每个条目各出一份，不会只出一份就停。

### 灰度

彩色纹理一键转黑白，透明度原样保留，不会把背景一起变成黑色。

---

## 用起来是什么样

界面从上到下三块。

**第一块：选目录**

设好 KTX 从哪读、结果写到哪。选一次就行，后面反复用。

**第二块：裁切配置**

要按 LUA 切图就选 LUA 文件，要按配置染色就选 JSON 文件。两个都可以不选——不选 LUA 就自动切，不选 JSON 就用默认颜色。

旁边三个开关：「非UI图集裁切」「按名称命名」「图集裁切（不染色）」。

**第三块：干活**

一排按钮，想干哪个点哪个。格式转换两个，图像处理两个，再加上图集裁切染色。

底部是运行日志，处理到哪一张、出了什么错，实时往下滚。批量处理几百张图时，靠它看进度。

---

## 配置文件

### LUA——告诉软件图标在哪

```lua
resource "ImageRegion" "IconName" {
    image = "AtlasName",
    uv = { 100/2048, 200/2048, 356/2048, 456/2048 },
}
```

一行一个图标。`image` 是这张图标属于哪张大图集，`uv` 是它在那张图集里的位置。

### JSON——告诉软件染成什么色

```json
[
  {
    "name": "Item_Name",
    "type": "cape",
    "icon": "IconName",
    "base_hsv": [194, 100, 60],
    "icon_hsv": [194, 100, 60],
    "dyeable_primary": true,
    "dyeable_secondary": false
  }
]
```

- `name`——这个条目叫什么
- `type`——归到哪个文件夹，切完的图会按它分好类
- `icon`——对应 LUA 里的哪个图标
- `base_hsv` / `icon_hsv`——颜色，后者优先
- `dyeable_primary` / `dyeable_secondary`——主色、副色能不能染

---

## 输出

结果按 `type` 自动分文件夹，打开输出目录就能看到一层层排好。

没匹配上任何配置的图标统一放进 `raw_ui/`，不会丢。

---

## 安装

Android 8.0 及以上。从 [Releases](https://github.com/xtianyuandifang/KTX-Texture-Tool/releases) 下载安装包。

需要存储读写权限，用于读写你的纹理目录。

---

- 问题反馈：[Issues](https://github.com/xtianyuandifang/KTX-Texture-Tool/issues)
- QQ 群：704334199

---
