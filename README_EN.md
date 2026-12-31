# PhotoGate

🌐 [简体中文](https://github.com/echan666/PhotoGate#readme) | **English**

> v2.0.0: Built-in on-device AI (People, Objects & Text search), local preference learning, moody-photo false-positive protection, and full-stack stability upgrades.

## 📥 Download Latest Release

- **Latest Version**: `v2.0.0` · 70.20 MB (Apple Silicon M1–M6 · macOS 14.0+ · 100% Native Swift)
- **Direct Installer (.dmg)**: [PhotoGate v2.0.0 (.dmg)](https://github.com/echan666/PhotoGate/releases/download/v2.0.0/PhotoGate-v2.0.0-macOS.dmg)
- **All Releases**: [GitHub Releases](https://github.com/echan666/PhotoGate/releases/latest)
- **Quark Drive Mirror (No Passcode)**: [Download Mirror](https://pan.quark.cn/s/863ec3324581)
- **Feedback & Discussions**: [Feedback & Release Thread (#1)](https://github.com/echan666/PhotoGate/issues/1)

> Note: Starting with `v2.0.0`, PhotoGate bundles 8 Core ML models (~71 MB) directly inside the app so People, Objects, and Text search work offline out of the box with no extra download required.

## 🎬 Live Demo

https://github.com/user-attachments/assets/23fa73cd-4e1d-4596-9c84-b5f7282d668a

## ✨ Key Highlights

- **Built-in Offline AI Search (People / Objects / Text)**: Bundles ArcFace FP16 and MobileCLIP-S0 (Image FP16 / Text INT8) with foreground subject cutout, bilingual mixed-query tokenization, and a zero-copy FP16 V4 vector index.
- **On-Device Preference Learning**: Learns your keep vs. cleanup choices strictly locally, routing high-confidence suggestions to **Needs Review** (never silent deletion), with one-click reset.
- **Ultra-Conservative Guard & Moody Photo Protection**: Detects QR codes/receipts, text screenshots (copyable OCR), blur, exposure anomalies, awkward expressions, casual snaps, and bursts while protecting favorites and sharp low-light aesthetic photos.
- **Zero-Deletion Safety**: Never deletes originals directly; safely collects selected photos into a dedicated `PhotoGate · 待清理` album inside Apple Photos with one-click undo.
- **Native Liquid Glass UI & Menu Bar Control Center**: Stack/grid toggling, bidirectional marquee selection, Retina split inspector with clear triage evidence, and external SSD cache support.

## 🖼️ Screenshots & Overview

![PhotoGate Overview](https://github.com/user-attachments/assets/bb1598ac-9d99-4c52-9a3d-10ef7ca6e730)

![PhotoGate Screenshot 2](https://github.com/user-attachments/assets/aab571ff-36f9-4995-8918-ee03b2b5a2fa)

![PhotoGate Screenshot 3](https://github.com/user-attachments/assets/4fb480e5-f8e3-482c-97cc-270db36f7126)

![PhotoGate Screenshot 4](https://github.com/user-attachments/assets/3a1aa5c0-7d87-489d-84c5-60f61dc55467)

## 📦 Release Notes (v2.0.0)

- **Version**: `v2.0.0`
- **What's New**: Built-in 8 Core ML offline AI models for out-of-the-box People/Objects/Text search; local preference learning (review-only, one-click reset); moody high-sharpness/aesthetic photo protection; lazy text-encoder loading and zero-copy V4 vector index; fixed mode-switch auto re-search, `⌘V` conflict in text search, safe cache clearing, and consistent keep/cleanup button wording.
- **Package**: `PhotoGate-v2.0.0-macOS.dmg` (70.20 MB)
- **SHA-256**: `342a69e7767a351dc17f14cf9e53e5a21c0ac12bc4de19c917a38f88332b8db5`

## 💬 Feedback & Updates

- **Feedback & Release Thread**: [Leave a comment on Issue #1](https://github.com/echan666/PhotoGate/issues/1)
- **Bug Reports & Feature Requests**: [Open a New Issue](https://github.com/echan666/PhotoGate/issues)

Every new release is published directly to GitHub Releases and synced here automatically. Star or Watch this repo to stay updated.

---

Made by **ECMacStudio** ([All macOS Apps](https://github.com/echan666/ecmacstudio-releases/blob/main/README_EN.md))
