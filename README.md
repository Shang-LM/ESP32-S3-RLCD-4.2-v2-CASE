# ESP32-S3-RLCD-4.2 V2 外壳 / Case

[![License: CC BY-NC 4.0](https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg)](LICENSE)

专为 **Waveshare ESP32-S3-RLCD-4.2 V2** 设计的前后两件式 3D 打印外壳。
A snap-fit two-piece 3D-printable enclosure for the **Waveshare ESP32-S3-RLCD-4.2 V2**.

📄 硬件官方文档 / Official documentation: <https://docs.waveshare.net/ESP32-S3-RLCD-4.2/>

## 实物展示 / Gallery

| 正面 / Front | 背面与支架 / Back & Stand | USB-C 开口 / USB-C Cutout |
| :---: | :---: | :---: |
| ![正面](images/01-front.jpg) | ![背面与支架](images/03-back-stand.jpg) | ![USB-C 开口](images/02-usb-c.jpg) |

更多角度见 [`images/`](images/)（按键侧、侧边厚度等实物照片）。

## 文件结构 / Files

| 路径 | 说明 / Description |
| --- | --- |
| [`models/CASE-FRONT.stl`](models/CASE-FRONT.stl) | 前盖（侧壁围框），约 76.8 × 100.2 × 12.35 mm |
| [`models/CASE-BACK.stl`](models/CASE-BACK.stl) | 后盖（底板 + 内圈定位凸台 + 支撑柱），约 76.8 × 100.2 × 9.75 mm |
| [`models/KEY.stl`](models/KEY.stl) | 侧按键键帽 ×3，约 5.4 × 6.5 × 4.2 mm |
| [`models/CASE.3mf`](models/CASE.3mf) | 3MF 打包打印文件 |
| [`models/CASE.stl`](models/CASE.stl) | 整机合并预览（前盖 + 后盖 + 键帽），**仅供查看装配效果，勿直接作为单件打印** |
| [`source/ESP32-S3-RLCD-4.2-Case_v1.1.sc`](source/ESP32-S3-RLCD-4.2-Case_v1.1.sc) | SolidCraft 原始建模源文件（内含通用 STEP 数据，便于二次修改） |
| [`images/`](images/) | 3D 打印实物照片 |

## 特点 / Features

- **两件式卡扣结构**：前盖（侧壁围框）与后盖（底板 + 内圈定位凸台）通过四边卡扣咬合，免螺丝装配。
- **四边咬合**：左右两条长边与上下两条短边均设有卡扣凸起与对应卡筋；凸起径向凸出 0.4 mm，与卡筋咬合量约 0.3 mm，径向留 0.05 mm 装配间隙、轴向留 0.2 mm 间隙。
- **接口避让**：底部 USB-C 接口处后盖侧壁与卡扣同步中断（8 × 4.3 mm 避让口）；另有 SD 卡 / LED 排线出口、3 个侧按键孔（源文件内附键帽）、双麦克风孔、双 LED 导光孔、喇叭出音孔及电池仓检修口。
- **主板支撑**：4 根 Ø4 mm 支撑柱；其中靠近主板芯片的一根高 6 mm，其余三根高 7.3 mm，为芯片留出避让空间。
- **尺寸参考**：外轮廓约 76.8 × 100.2 mm，四角 R5.2 mm；前盖高 12.35 mm、壁厚 2 mm；后盖底板厚 2.75 mm。

## 打印建议 / Print Settings (Recommended)

| 项目 | 建议值 |
| --- | --- |
| 材料 | PLA |
| 层高 | 0.2 mm |
| 喷嘴 | 0.4 mm |
| 填充 | 10%–20% |
| 支撑 | 建议开启支撑，平放打印 |
| 公差提示 | 卡扣为紧配合，不同机器/材料可能需微调；建议先打印小样试配 |

装配时仅需打印 `CASE-FRONT.stl`、`CASE-BACK.stl` 及 3 个 `KEY.stl`；`CASE.stl` 为整体预览模型。

## 装配 / Assembly

1. 将 ESP32-S3-RLCD-4.2 V2 主板对准 4 根支撑柱放入后盖，确认 USB-C、按键与屏幕位置对齐。
2. 盖上前盖，四边卡扣依次按压到位（USB-C 处卡扣已分段，不会挡住接口）。
3. 装上 3 个键帽，检查按键手感与各开孔；如需长期固定可在隐蔽处点少量胶。

## 许可与署名 / License & Attribution

本项目全部内容（模型文件、源文件、图片与文档）采用
**[CC BY-NC 4.0 署名-非商业性使用 4.0 国际](LICENSE)** 许可：

- ✅ **允许**：个人自用打印、学习研究、非商业性分享与修改；
- ❌ **禁止商用**：不得将本模型、其修改版或打印成品用于销售、付费代打印、商业量产等以获取商业利益或金钱报酬为目的的用途；
- 📌 **传播须注明出处**：转发、再发布、二次修改或引用本项目文件时，必须保留作者署名、原始项目链接、许可协议声明，并说明是否作了修改。

署名模板 / Attribution template：

```text
ESP32-S3-RLCD-4.2 V2 外壳 / Case
作者 / Author: Shang-LM
出处 / Source: https://github.com/Shang-LM/ESP32-S3-RLCD-4.2-v2-CASE
许可 / License: CC BY-NC 4.0 (https://creativecommons.org/licenses/by-nc/4.0/)
修改说明 / Modifications: （如有修改请在此注明 / state changes here, if any）
```

> 注：CC BY-NC 4.0 并非 OSI 定义的「开源软件许可证」，因其明确限制商业使用；完整法律条款以 [`LICENSE`](LICENSE) 为准。
> Waveshare、ESP32 等商标归各自所有者所有，本项目与其无关联；使用前请查阅官方硬件文档确认接口与尺寸。

## 赞赏 / Donate

如果这个项目帮到了你，欢迎通过微信赞赏码请作者喝杯咖啡（完全自愿，金额不限）：

<img src="images/donate-wechat.jpg" width="220" alt="微信赞赏码 / WeChat Donate QR Code">

> 赞赏属于自愿赠与，不构成任何商业授权；本项目仍按 [CC BY-NC 4.0](LICENSE) 提供，打赏不换取商用许可。

## 说明 / Notes

- 本模型为第三方 DIY 外壳，仅包含前后盖打印件，不含电路板、屏幕及任何电子元件。
- 版本：v1.1（源文件版本）— 按项目发布整理。
