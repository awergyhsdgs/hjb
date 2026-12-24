<div align="center">

# 🎄 HJB · 圣诞星河

**拆开礼盒，长出一棵极光圣诞树。**

原生 WebGL2 写的交互式圣诞贺卡 · 单文件 · 零依赖 · 可定制署名

[![Live Demo](https://img.shields.io/badge/%E2%96%B6_%E5%9C%A8%E7%BA%BF%E4%BD%93%E9%AA%8C-Live_Demo-2ea44f?style=for-the-badge)](https://awergyhsdgs.github.io/hjb/)
[![GitHub Stars](https://img.shields.io/github/stars/awergyhsdgs/hjb?style=for-the-badge&logo=github&color=ffd166)](https://github.com/awergyhsdgs/hjb/stargazers)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)
[![WebGL2](https://img.shields.io/badge/WebGL2-GLSL_ES_3.00-5b6cff?style=flat-square)]()
[![Dependencies](https://img.shields.io/badge/dependencies-0-brightgreen?style=flat-square)]()
[![Single file](https://img.shields.io/badge/single_file-HTML-orange?style=flat-square)]()

[在线体验](https://awergyhsdgs.github.io/hjb/) · [定制我的祝福](https://awergyhsdgs.github.io/hjb/) · [反馈 / Issue](https://github.com/awergyhsdgs/hjb/issues)

</div>

![HJB · 圣诞星河](docs/preview.jpg)

## ✨ 这是什么

一个用**原生 WebGL2** 实时渲染的圣诞祝福页面：没有 three.js、没有构建工具、没有图片 / 视频 / 音频素材，整个页面就是 `index.html` 一个文件。打开链接、拆开礼盒，就能看到一棵由数万颗发光粒子长成的极光圣诞树。

## 🎬 打开后会发生什么

1. **礼盒开场**：极光、雪山与冰湖之前，一只系着金色缎带的圣诞礼盒轻轻浮动；右上角「直接看树」可以跳过开场。
2. **拆开礼物**：盒盖飞起、光爆一闪，星尘先散成一团星云，再旋转汇聚成树形。
3. **极光树点亮**：树身自下而上亮起——霜针、金色螺旋灯带、水晶挂饰、树顶星……背景极光也一同被唤醒。
4. **2026 · 圣诞老人与雪橇**：左上亮起 2026 星阵，右侧的圣诞老人带着雪橇出现。
5. **星爆与烟花**：点「星爆」整棵树散成粒子云再聚回；烟花、手写祝福与署名依次出现，八音盒全程伴奏。
6. **湖面倒影**：树、2026、圣诞老人和烟花都会倒映在湖里，并带有一点点水波扰动。

## 🖼️ 画面

| 开场 | 星爆 |
| --- | --- |
| ![开场](docs/landing.jpg) | ![星爆](docs/starburst.jpg) |

## 🎮 操作

- **拖动**旋转视角，**滚轮**缩放，**双击夜空**放烟花
- 底部工具栏：主题 / 星爆 / 烟花 / 音乐 / 重播 / 全屏 / 定制 / GitHub ★
- 右上角：「直接看树」跳过开场

## 🎁 定制祝福

点页面底部的「定制」，填好送给谁、来自谁、年份、祝福语和主题，就能一键复制专属链接发给别人；也可以用 URL 参数：

| 参数 | 说明 | 默认值 |
| --- | --- | --- |
| `to` | 送给谁 | `最特别的你` |
| `from` | 来自谁 | 空 |
| `year` | 天空中的年份星阵（数字） | `2026` |
| `msg` | 主祝福语（花体字） | `Merry Christmas` |
| `theme` | `aurora` 极光青 / `rose` 玫瑰粉 / `gold` 流金（也可用 `0/1/2`） | `aurora` |
| `jump` | `climax` 直接跳到结尾（录屏 / 截图用） | 空 |

示例：

```
https://awergyhsdgs.github.io/hjb/?to=小黄&from=hjb&year=2026&msg=Merry%20Christmas&theme=rose
```

> 查询串和 `#hash` 都支持（同时存在时 hash 优先）。

## 🧑‍💻 自己用 / 二次开发

- 下载 `index.html` 双击就能打开；放到 GitHub Pages、Vercel 或任意静态托管即可上线
- 修改祝福效果最快的方式是上面的 URL 参数；想改效果就直接改 `index.html` 里的着色器和粒子生成
- `canvas-version.html` 是最早的 Canvas 2D 版本，可单独打开备用
- 本仓库使用 MIT 协议，欢迎 Fork、提 Issue / PR

## ⚙️ 技术

- **原生 WebGL2 + GLSL ES 3.00**，无第三方库、无构建步骤
- 背景着色器：极光、星空、远山、冰湖，以及整场景镜面倒影
- 粒子系统：点精灵批渲染，含星尘、菱形水晶、雪花、光环、月牙、星冠、圣诞老人、雪橇等程序化造型
- 后期：HDR 离屏缓冲（RGBA16F，不支持时降级）+ 多级高斯泛光 + 色调映射
- 声音：Web Audio 实时合成八音盒与程序生成混响，无音频文件
- 交互：拆礼盒、点击树身涟漪、点击夜空烟花、星爆、主题切换；自适应分辨率与粒子数量，支持手机

## 📁 文件

```
index.html              # 主页面（单文件）
canvas-version.html     # 备用 Canvas 2D 版本
docs/                   # README 截图与社交预览图
LICENSE                 # MIT
```

## ⭐ 喜欢的话

如果这个页面让你觉得「有点好看」，点个 **Star** 会让更多人看到它；把它发给需要送祝福的人，也很不错。

## 🌐 English

A single-file, dependency-free **WebGL2** interactive Christmas card. Open the gift box and stardust converges into a particle Christmas tree with a golden spiral ribbon, a **2026** constellation, Santa and his sleigh, aurora and mirror-lake reflections; then try the star-burst, fireworks and the synthesized music box. Everything is procedural — shaders, particles, post-processing and Web Audio — in one HTML file.

Customize it with `?to=NAME&from=NAME&year=2026&msg=...&theme=aurora|rose|gold`, or use the on-page **定制** button. Live demo: <https://awergyhsdgs.github.io/hjb/>.

## 📄 License

[MIT](LICENSE) © 2026 hjb
