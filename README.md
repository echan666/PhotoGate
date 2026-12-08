# PhotoGate · 相册废图清道夫

🌐 **简体中文** | [English](./README_EN.md)

> 纯本地 Apple Vision 扫描揪出付款码/工作截图/糊片/>85%相似连拍，一键归集待清理相簿

## 📥 最新版本下载

- **当前版本**：`v1.1.0` · 2.18 MB（Apple Silicon M1–M6 · macOS 14.0+ 纯原生 Swift）
- **GitHub Releases 下载**：[PhotoGate v1.1.0 (.dmg)](https://github.com/echan666/PhotoGate/releases/download/v1.1.0/PhotoGate-v1.1.0-macOS.dmg)
- **全部历史版本**：[查看 Releases](https://github.com/echan666/PhotoGate/releases/latest)
- **国内网盘备用**：[夸克网盘下载](https://pan.quark.cn/s/7d885157d524)
- **使用反馈与留言**：[前往版本更新与反馈专贴 (#1)](https://github.com/echan666/PhotoGate/issues/1)

## 🎬 实机演示

https://github.com/user-attachments/assets/3ebb8dff-d1fe-4be1-b803-7778a56a4dae

## ✨ 核心特性与动态

### PhotoGate v1.1.0 · 免费版支持无限扫描 + 归集前 20 张；内置直跳砖块儿收款链接与离线 Ed25519 验签

纯本地 Apple Vision 扫描揪出付款码/工作截图/糊片/>85%相似连拍，一键归集待清理相簿

- **本次亮点**：免费版支持无限扫描 + 归集前 20 张；内置直跳砖块儿收款链接与离线 Ed25519 验签
- **轻量原生**：安装包约 2.18MB，纯本地离线运行
- **下载与更新**：https://github.com/echan666/PhotoGate/releases/latest

- **代码级零删片**：全工程不调用任何 `PHAssetChangeRequest.deleteAssets` 删除接口，只做一件事——把识别出的废图与冗余连拍安全归集到系统「照片」里的独立相簿（默认 `PhotoGate · 待清理`）。
- **闭环同步，零心理负担**：点击「归集」自动深链直达系统照片的「待清理」相簿；用户在最熟悉的 Apple 照片里确认无误后按 `⌘ + Delete` 清理，切回 PhotoGate 窗口时通过 `PHPhotoLibraryChangeObserver` 自动感知并实时同步剔除已删项。
- **端侧 Vision 引擎**：全程依托 macOS 原生 `PhotoKit` + `Vision` + `CoreGraphics` 在本机完成四类精准识别：
- **零网费、零遥测、零云依赖**：断网照常满血运行；同时为极客用户预留可选的本地 Ollama 视觉模型（如 `qwen3-vl:4b`）边界复核开关。
- **小硬盘友好**：支持将轻量缩略图缓存指定到外置固态硬盘，且在定时后台扫描时具备「掉盘自动跳过」保护。

## 🖼️ 界面与功能预览

![PhotoGate · Apple27主视觉横幅](https://github.com/user-attachments/assets/f34c655e-24ee-41b9-acff-289edb1062d7)

![PhotoGate · 实机Bento拆解](https://github.com/user-attachments/assets/93723ef7-3025-458f-8525-e3be9c8c3944)

![PhotoGate 主视觉总览](https://github.com/user-attachments/assets/14328e89-1062-4ebe-9d10-4e70f78965fe)

![PhotoGate 界面预览 4](https://github.com/user-attachments/assets/aab571ff-36f9-4995-8918-ee03b2b5a2fa)

## 📦 版本更新说明（v1.1.0）

- **版本号**：`v1.1.0`
- **更新说明**：免费版支持无限扫描 + 归集前 20 张；内置直跳砖块儿收款链接与离线 Ed25519 验签
- **安装包**：`PhotoGate-v1.1.0-macOS.dmg`（2.18 MB）
- **SHA-256**：`b7a343fee2ed99b2c993d3d28d17f70efe6dec7cd53c6865535bc025a726d8cd`

## 💬 使用反馈与更新动态

- **版本更新与反馈专贴**：[点击前往专贴直接评论留言](https://github.com/echan666/PhotoGate/issues/1)
- **问题排查与功能建议**：[提交新 Issue](https://github.com/echan666/PhotoGate/issues)

每次发布新版本都会第一时间上传至本仓库 Releases 并自动同步更新本页与专贴，欢迎 Watch / Star 追踪更新。

---

Made by **ECMacStudio**（[全部应用索引](https://github.com/echan666/ecmacstudio-releases)）
