<div align="center">

# KTX Texture Tool

[简体中文](README.md) · English


A KTX texture processing app that runs on Android phones.

Convert KTX to PNG, pack PNG back into KTX, cut individual sprites out of a packed atlas, recolor those sprites or turn them black and white — work that normally takes a stack of command-line tools, now done with a few taps on your phone.

![Android 8+](https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=flat-square&logo=android&logoColor=white&labelColor=2B3245)
![License](https://img.shields.io/badge/License-AGPL--3.0-4B67B4?style=flat-square&labelColor=2B3245)
[![Star](https://img.shields.io/github/stars/xtianyuandifang/KTX-Texture-Tool?style=flat-square&logo=github&logoColor=white&labelColor=2B3245&color=4B67B4)](https://github.com/xtianyuandifang/KTX-Texture-Tool)

[![Release](https://img.shields.io/badge/Release-v1.0-4B67B4?style=flat-square&logo=github&logoColor=white&labelColor=2B3245)](https://github.com/xtianyuandifang/KTX-Texture-Tool/releases/latest)
[![QQ](https://img.shields.io/badge/QQ%20%E7%BE%A4-704334199-4B67B4?style=flat-square&logo=tencentqq&logoColor=white&labelColor=2B3245)](https://qun.qq.com/universal-share/share?ac=1&authKey=bo78GtR%2FHELBAQZZ4PTNsKNbKtg%2BVxTSBrJGYeTtzE1bepePtyQn2FXx%2B5SopCL7&busi_data=eyJncm91cENvZGUiOiI3MDQzMzQxOTkiLCJ0b2tlbiI6InNJKzl4RWhyWE4xRzVxdGJ5V2FhcGp3bjJHWC9sRlpzZkwvVW1xYktuUEN5a0Rnbm15VVFEWmxyQWZ4OVVwNmwiLCJ1aW4iOiIzNjAwNjU5NTI3In0%3D&data=drA5oacXDtFPZMMGouJQ3K4y159AJKMDMnBsbKl_u-AeEJpJJJtX32thmyZy8T92JEhEBDaUh9kIezkBn_l94A&svctype=4&tempid=h5_group_info)
</div>

---

## Features

### Format conversion

Two-way batch conversion between KTX and PNG.

Point it at a folder, tap once, the whole batch is done. The KTX side handles both the formats your phone's GPU decodes directly and the ones it can't — no need to figure out which image needs which path.

### Atlas slicing

A single atlas image a few thousand pixels wide can hold hundreds of small icons packed together. This feature cuts them out one by one, each becoming its own PNG.

If you have a LUA file describing where each icon sits, it slices precisely by that. If you don't, it still works — turn on *Non-UI atlas slicing* and it detects boundaries and cuts out everything it can.

Output files can keep the original icon names or use sequential numbers.

### Recolor

Changes the color of a texture while keeping all the original shading, folds and highlights — not a flat layer of paint on top.

Four ways to do it:

- Color from a config file
- Grayscale first, then color from a config file
- One uniform color you pick
- Grayscale first, then one uniform color you pick

Colors are described in HSV — hue, saturation, value, on the usual scales.

### Slice & recolor

The two steps above combined into one: sprites are cut from the atlas and colored by the config in the same pass, ready the moment they come out.

When several entries in the config share one icon, each entry gets its own output rather than stopping at the first.

### Grayscale

One tap turns color textures black and white, alpha preserved as-is — backgrounds won't go black along with it.

---

## What it looks like

Three sections, top to bottom.

**1. Folders**

Set where KTX is read from and where results go. Pick once, reuse afterwards.

**2. Slice config**

Pick a LUA file to slice by UV, pick a JSON file to color by config. Both are optional — no LUA means auto-slicing, no JSON means default colors.

Three switches alongside: *Non-UI atlas slicing*, *Name by icon*, *Slice without recolor*.

**3. Do the work**

A row of buttons — two for conversion, two for image processing, plus slice & recolor.

A run log at the bottom scrolls live with progress and errors. On batches of hundreds of images, that's how you keep track.

---

## Config files

### LUA — where the icons are

```lua
resource "ImageRegion" "IconName" {
    image = "AtlasName",
    uv = { 100/2048, 200/2048, 356/2048, 456/2048 },
}
```

One entry per icon. `image` is which atlas it belongs to, `uv` is its position inside that atlas.

### JSON — what color to make it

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

- `name` — what this entry is called
- `type` — which folder it belongs to; sliced images are grouped by this
- `icon` — which icon in the LUA file it maps to
- `base_hsv` / `icon_hsv` — the color; the latter wins
- `dyeable_primary` / `dyeable_secondary` — whether primary and secondary colors are dyeable

---

## Output

Results are grouped into subfolders by `type` — open the output folder and it's already organized.

Icons that match no config go into `raw_ui/` rather than being dropped.

---

## Install

Android 8.0 or newer. Download the APK from [Releases](https://github.com/xtianyuandifang/KTX-Texture-Tool/releases).

Storage read/write permission is required to read and write your texture folders.

---

- Feedback: [Issues](https://github.com/xtianyuandifang/KTX-Texture-Tool/issues)
- QQ group: 704334199

---