# PhotoGate · 相册废图清道夫

🌐 **简体中文** | [English](./README_EN.md)

> v2.0.0：内置 8 项离线 Core ML AI 模型（找人 / 找物 / 搜词）+ 本机偏好学习 + 暗调高美学防误杀保护 + 双端稳定性重构

## 📥 最新版本下载

- **当前版本**：`v2.0.0` · 70.20 MB（Apple Silicon M1–M6 · macOS 14.0+ 纯原生 Swift）
- **GitHub Releases 直下**：[PhotoGate v2.0.0 (.dmg)](https://github.com/echan666/PhotoGate/releases/download/v2.0.0/PhotoGate-v2.0.0-macOS.dmg)
- **全部历史版本**：[查看 Releases](https://github.com/echan666/PhotoGate/releases/latest)
- **国内网盘备用**：[夸克网盘免口令直达](https://pan.quark.cn/s/863ec3324581)
- **使用反馈与留言**：[前往版本更新与反馈专贴 (#1)](https://github.com/echan666/PhotoGate/issues/1)

> 注：自 `v2.0.0` 起内置全套 8 项离线 Core ML AI 模型（约 71 MB），安装包由轻巧壳包升级为开箱即用的 70.20 MB 离线完整包，免去手动下载模型包步骤。

## 🎬 实机演示

https://github.com/user-attachments/assets/23fa73cd-4e1d-4596-9c84-b5f7282d668a

## ✨ 核心特性

- **内置离线 AI 多模态检索（找人 / 找物 / 搜词）**：集成 ArcFace FP16 人脸识别与 MobileCLIP-S0 Image FP16 / Text INT8 模型，支持前景抠图搜物、中英文混合语义搜词与 V4 零拷贝高速索引，断网同样满血运行。
- **本机偏好学习（仅转待复核）**：仅在本机学习你的保留与待清习惯，将高置信度建议转入「待复核」，绝不静默误删，支持一键重置。
- **极保守防误杀与暗调摄影保护**：自动识别二维码/票据、文字截图（可复制 OCR）、糊片、曝光异常、表情异常、随手拍与高相似连拍；保护高质量暗光氛围摄影与红心收藏照片，并在预览与详情页直接展示判据。
- **代码级零删片**：全工程不调用任何删片 API，仅安全归集至苹果「照片」独立相簿「PhotoGate · 待清理」，支持一键撤回。
- **叠放 / 平铺与菜单栏控制中心**：支持扑克牌叠放扇开、双向拖拽框选、Retina 分栏预览、外置硬盘缓存与菜单栏快捷控制。

## 🖼️ 界面与功能预览

![PhotoGate 界面预览 1](https://github.com/user-attachments/assets/d9eb02fc-3e93-46e3-93c4-76bf0c461156)

![PhotoGate 界面预览 2](https://github.com/user-attachments/assets/d118e64c-6ab9-4881-af75-60835b96c0cd)

![PhotoGate 主视觉总览](https://github.com/user-attachments/assets/14328e89-1062-4ebe-9d10-4e70f78965fe)

![PhotoGate 界面预览 4](https://github.com/user-attachments/assets/a91a358d-652c-441a-b9fa-9f626e66d249)

## 📦 版本更新说明（v2.0.0）

- **版本号**：`v2.0.0`
- **更新说明**：内置 8 项离线 Core ML AI 模型，开箱即用「找人 / 找物 / 搜词」离线检索；新增本机偏好学习（仅转待复核、一键重置）与暗调高清晰/高美学防误杀保护；文本编码器懒加载与 V4 零拷贝索引提速；修复切模式/物体模式不自动重搜、搜词框 `⌘V` 冲突、清缓存误删偏好与预览/详情按钮语义不一致等问题。
- **安装包**：`PhotoGate-v2.0.0-macOS.dmg`（70.20 MB）
- **SHA-256**：`342a69e7767a351dc17f14cf9e53e5a21c0ac12bc4de19c917a38f88332b8db5`

## 💬 使用反馈与更新动态

- **版本更新与反馈专贴**：[点击前往专贴直接评论留言](https://github.com/echan666/PhotoGate/issues/1)
- **问题排查与功能建议**：[提交新 Issue](https://github.com/echan666/PhotoGate/issues)

每次发布新版本都会第一时间上传至本仓库 Releases 并自动同步更新本页与专贴，欢迎 Watch / Star 追踪更新。

---

Made by **ECMacStudio**（[全部应用索引](https://github.com/echan666/ecmacstudio-releases)）
