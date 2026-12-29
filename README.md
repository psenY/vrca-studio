# VRCA Studio

[![GitHub Stars](https://img.shields.io/github/stars/psenY/vrca-studio?style=for-the-badge)](https://github.com/psenY/vrca-studio/stargazers)
[![Latest Release](https://img.shields.io/github/v/release/psenY/vrca-studio?style=for-the-badge)](https://github.com/psenY/vrca-studio/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-00b8d4?style=for-the-badge)](#下载--download)

> **⭐ 满 10 Stars 开源完整源码 / Open-Source at 10 Stars**
>
> 当前仓库仅提供 **Windows 单文件预编译版下载**（不包含源码）。
> 当本仓库达到 **10 Stars** 后，将正式公开完整 Rust 源码！觉得好用的话，欢迎点一颗 **Star** ⭐
>
> This repository currently hosts prebuilt **Windows single-file binaries only** (source code not yet published).
> The full Rust source code will be open-sourced once this repository reaches **10 Stars**!

---

## 简介 / Overview

**VRCA Studio** 是一款基于 **纯 Rust + wgpu (DX12 / Vulkan)** 构建的原生 Windows GPU VRChat `.vrca` 模型预览与头像摄影棚工具。

- 无需安装 Python 或任何运行库，单文件 **14.29 MB** 开箱即用
- 进程内原生解析 `.vrca` AssetBundle 与 Crunch BCn 纹理，秒级冷启动
- 还原 VRChat AV3 表情轮盘、BlendShapes、Contact 触碰、Constraints 约束与 60 Hz / 240 Hz PhysBone 动骨物理
- 内置头像拍照摄影棚（2K / 4K 导出、自定义背景、姿态预设、吹风与拖拽定格）

**VRCA Studio** is a native Windows GPU `.vrca` avatar previewer and portrait studio written in **pure Rust + wgpu (DX12 / Vulkan)**.

- Zero Python or runtime dependencies — single portable **14.29 MB** executable
- In-process `.vrca` AssetBundle & Crunch BCn texture decoder
- Full VRChat AV3 Expression Radial Menu, BlendShapes, Contacts, Constraints, and 60 Hz / 240 Hz PhysBones
- Built-in portrait studio with 2K/4K export, custom backgrounds, pose presets, wind control, and interactive 3D grab/pose

---

## 下载 / Download

前往 [Releases](https://github.com/psenY/vrca-studio/releases/latest) 下载最新版本（Windows 10/11 x64，支持 DX12 / Vulkan）。

| 文件 | 大小 | SHA-256 |
| --- | ---: | --- |
| `VRCA-Studio-v6.0-win64.exe` | 14.29 MB | `f2df6d0e23c4ed22fc92e7c0b3bec966a3c38a6e63e1e8c4607b17360850b185` |
| `VRCA-Studio-v6.0-win64.zip` | 6.55 MB | `cf89a4191d950118321b6129bd48e3fc8afa1188af29026108dacf1fc5d652a1` |

完整性校验文件：`SHA256SUMS.txt`

---

## 核心特性 / Features

- **纯 Rust 原生 GPU 引擎 / Pure-Rust Native GPU Engine**：基于 `wgpu`（DX12 / Vulkan），无浏览器前端开销，高帧率丝滑拖动。
- **进程内 `.vrca` 解析与 Crunch BCn 解码 / In-Process Decoder**：零 Python、零外部解包目录，支持大量主流与特殊 `.vrca` 资产格式。
- **VRChat AV3 完整还原 / AV3 Runtime**：还原表情轮盘（Expression Radial Menu）、BlendShapes、手势、Contact 触碰交互与 6 类 Constraints 约束。
- **高稳定动骨物理 / PhysBone Physics & WindZone**：60 Hz 固定步长与 240 Hz 子帧平滑插值，支持防发散约束求解、连续湍流吹风（WindZone）及 3D 拖拽/定格摆拍。
- **头像摄影棚 / Portrait Studio**：支持 2K / 4K 高清拍照导出、纯色/图片自定义背景与姿态预设。
- **五种界面语言 / 5 UI Languages**：`简体中文` · `繁體中文` · `English` · `日本語` · `한국어`

---

## 预览 / Preview

| 头像精拍 / Portrait | Q 版预览 / Chibi |
| :---: | :---: |
| ![Portrait Preview](assets/preview_portrait.png) | ![Chibi Preview](assets/preview_chibi.png) |

| 动骨静止 / PhysBone Idle | 动骨吹风 / PhysBone Wind |
| :---: | :---: |
| ![PhysBone Idle](assets/physbone_idle.png) | ![PhysBone Wind](assets/physbone_wind.png) |

<p align="center">
  <img src="assets/ui_about_v60.png" alt="VRCA Studio v6.0.0 UI & About" width="85%" />
</p>

---

## 免费软件声明 / Free Software Notice

本软件完全**免费公开发布 · 严禁倒卖**。严禁任何个人或商家付费倒卖、二次打包或收费捆绑分发；若您通过付费途径获取本软件，说明遭遇倒卖诈骗，请立即向卖家申请退款并举报。

This software is **free to use and strictly prohibited from resale**. Any paid redistribution, repackaging, or bundling is forbidden.

开发者：**psenY7** · GitHub：[https://github.com/psenY](https://github.com/psenY)
