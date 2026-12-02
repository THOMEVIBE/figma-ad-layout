# Figma Ad Layout · Figma 广告图文排版

面向产品广告、社交媒体素材及营销海报的 Agent Skill。从 Brief、现有图片与 Figma 参考画布出发，构建可编辑的图文排版，并适配多种尺寸。

An Agent Skill for designing editable, image-led advertisements in Figma from a brief, supplied product images, and existing design references.

## 能做什么 / Features

- 解析 Brief，匹配每组图片、文案、型号、经核对的参数及优惠条件。
- 按场景、产品功能、参数、促销或对比目标确定阅读层级。
- 适配 1:1（1080×1080）、4:5（1080×1350）、9:16（1080×1920）及其他尺寸。
- 在有编辑权限的 Figma 文件内制作独立 Frame 和可编辑图层。
- 根据渲染效果检查文案、裁切、产品可见性、品牌与尺寸的一致性。

## 使用 / Usage

需要可用的 Figma 连接器以及目标设计文件的访问和编辑权限。若在其他环境使用，按该环境支持的技能安装方式导入本仓库的 `figma-ad-layout/` 目录。

在支持个人技能上传的 ChatGPT 界面，可下载本仓库，压缩其中 `figma-ad-layout/` 文件夹，再通过个人技能目录的上传入口导入。

示例提示词：

> 使用 $figma-ad-layout，根据我提供的 Brief 和目标 Figma 链接，先完成第一组 1080×1080 与 1080×1920 广告图。使用已有场景底图与品牌素材，文字保留为可编辑图层。完成后检查并给出画板链接。

## 文件结构 / Structure

```text
figma-ad-layout/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    └── training-layouts.md
```

公开版本的排版案例已经匿名化。实践时以当前 Brief 与有权限使用的参考资源为准。
