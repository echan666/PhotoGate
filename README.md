# PhotoGate · 相册废图清道夫

🌐 **简体中文** | [English](./README_EN.md)

> v1.3.2：PGFV3 向量检索提速 85% + Apple 27 液态玻璃 + 表情/曝光异常识别 + 扑克牌叠放

## 📥 最新版本下载

- **当前版本**：`v1.3.2` · 3.23 MB（Apple Silicon M1–M6 · macOS 14.0+ 纯原生 Swift）
- **国内高速直链（免梯 CDN）**：[PhotoGate v1.3.2 (.dmg)](https://cdn.jsdelivr.net/gh/echan666/ecmacstudio-releases@main/PhotoGate-v1.3.2-macOS.dmg)
- **GitHub Releases 下载**：[PhotoGate v1.3.2 (.dmg)](https://github.com/echan666/PhotoGate/releases/download/v1.3.2/PhotoGate-v1.3.2-macOS.dmg)
- **全部历史版本**：[查看 Releases](https://github.com/echan666/PhotoGate/releases/latest)
- **国内网盘备用**：[夸克网盘下载](https://pan.quark.cn/s/5df3db3166b8)
- **使用反馈与留言**：[前往版本更新与反馈专贴 (#1)](https://github.com/echan666/PhotoGate/issues/1)

## 🎬 实机演示

https://github.com/user-attachments/assets/23fa73cd-4e1d-4596-9c84-b5f7282d668a

## ✨ 核心特性

- **代码级零删片**：全工程不调用任何 `PHAssetChangeRequest.deleteAssets` 删除接口，只做一件事——把识别出的废图与冗余连拍安全归集到系统「照片」里的独立相簿（默认 `PhotoGate · 待清理`）。
- **闭环同步，零心理负担**：点击「归集」自动深链直达系统照片的「待清理」相簿；用户在最熟悉的 Apple 照片里确认无误后按 `⌘ + Delete` 清理，切回 PhotoGate 窗口时通过 `PHPhotoLibraryChangeObserver` 自动感知并实时同步剔除已删项。
- **零网费、零遥测、零云依赖**：断网照常满血运行；同时为极客用户预留可选的本地 Ollama 视觉模型（如 `qwen3-vl:4b`）边界复核开关。
- **小硬盘友好**：支持将轻量缩略图缓存指定到外置固态硬盘，且在定时后台扫描时具备「掉盘自动跳过」保护。
- **叠放 / 平铺自由切换**：高相似连拍与「已保留」相似组均支持扑克牌叠放呈现，悬停即轻抬并扇形展开最多 3 张副卡，一眼看到「留几张、删几张、省多少空间」；单击整张卡片或照片即切换选中，双击排他打开对比/预览且不误触勾选，并可通过「已保留」白名单永久隔离。

## 🖼️ 界面与功能预览

![PhotoGate 界面预览 1](https://github.com/user-attachments/assets/d9eb02fc-3e93-46e3-93c4-76bf0c461156)

![PhotoGate 界面预览 2](https://github.com/user-attachments/assets/d118e64c-6ab9-4881-af75-60835b96c0cd)

![PhotoGate 主视觉总览](https://github.com/user-attachments/assets/14328e89-1062-4ebe-9d10-4e70f78965fe)

![PhotoGate 界面预览 4](https://github.com/user-attachments/assets/a91a358d-652c-441a-b9fa-9f626e66d249)

## 📦 版本更新说明（v1.3.2）

- **版本号**：`v1.3.2`
- **更新说明**：v1.3.2 性能与界面升级：PGFV3 二进制向量索引与 Accelerate 矩阵检索大幅提速（万张相册检索提速 85%、冷加载提速 60×）；优化动态模糊/主体虚化判定与 OCR 精准搜索；优化本地 Ollama 视觉模型复核速度至约 4 秒；换装全新 V3 玻璃叠层图标与 Apple 27 Liquid Glass 原生界面。
- **安装包**：`PhotoGate-v1.3.2-macOS.dmg`（3.23 MB）
- **SHA-256**：`ee1b6c96c7e39c4276dc85272251efa2b39caf56b452a17cd8f33c54d07abfda`

## 💬 使用反馈与更新动态

- **版本更新与反馈专贴**：[点击前往专贴直接评论留言](https://github.com/echan666/PhotoGate/issues/1)
- **问题排查与功能建议**：[提交新 Issue](https://github.com/echan666/PhotoGate/issues)

每次发布新版本都会第一时间上传至本仓库 Releases 并自动同步更新本页与专贴，欢迎 Watch / Star 追踪更新。

---

Made by **ECMacStudio**（[全部应用索引](https://github.com/echan666/ecmacstudio-releases)）
