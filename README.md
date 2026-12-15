# Krea 2 Edit

简体中文 · [English](README.en.md)

## 简介

为 Krea 2 图像编辑准备两路输入。

**主要功能**

- 编辑指令可同时参考两张图像
- 可分别控制两路原图潜变量的参考强度
- 用 `ref_boost_mask` 限定增强参考的区域

<details>
<summary>常用参数的可选值</summary>

- [Krea2 Edit (source patch)](#node-2) · `fit_mode`  
  `fit` · `crop (legacy)`

</details>

<a name="catalog"></a>

[查看全部 2 个节点及接线图](#ports)

## 示例

<details>
<summary>控制编辑时原图的保留程度</summary>

相关节点　[Krea2 Edit (grounded encode)](#node-1) · [Krea2 Edit (source patch)](#node-2)

![控制编辑时原图的保留程度](docs-cn/art/workflow.svg)

![Krea2 Edit (grounded encode) 接线图](docs-cn/art/node-001.svg)

</details>

## ComfyUI 工作流

在画布上添加 [Krea2 Edit (grounded encode)](#node-1)。

一路把原图和编辑指令一起编码，另一路把原图的潜变量接入模型。调整参考权重时，可以重点观察修改区域之外的构图和纹理。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-krea2edit-offline@1.2.9 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `Krea2 Edit (source patch)`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

<a name="ports"></a>

## 参数与接线图

<a name="node-1"></a>

<details>
<summary>Krea2 Edit (grounded encode)</summary>

工作流标识 `Krea2EditGroundedEncode`　·　菜单 `krea2edit`

![Krea2 Edit (grounded encode) · 接线图](docs-cn/art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `clip` | `CLIP` | 文本编码器 |
| 必填 | `prompt` | `STRING` | 文本 |
| 可选 | `image` | `IMAGE` | 图像批次 |
| 可选 | `image_b` | `IMAGE` | 图像批次 |
| 可选 | `grounding_px` | `INT` | 0 ～ 4096 |
| 可选 | `system_prompt` | `STRING` | 文本 |
| 输出 1 | `CONDITIONING` | `CONDITIONING` | 条件数据 |

</details>

<a name="node-2"></a>

<details>
<summary>Krea2 Edit (source patch)</summary>

工作流标识 `Krea2EditModelPatch`　·　菜单 `krea2edit`

![Krea2 Edit (source patch) · 接线图](docs-cn/art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `source_latent` | `LATENT` | 潜空间样本 |
| 可选 | `source_latent_b` | `LATENT` | 潜空间样本 |
| 可选 | `ref_boost` | `FLOAT` | 0.0 ～ 1000.0 |
| 可选 | `ref_boost_a` | `FLOAT` | 0.0 ～ 1000.0 |
| 可选 | `fit_mode` | `COMBO` | 下拉选项 |
| 可选 | `ref_boost_mask` | `MASK` | 遮罩 |
| 可选 | `vae` | `VAE` | 图像编解码器 |
| 可选 | `source_image` | `IMAGE` | 图像批次 |
| 可选 | `source_image_b` | `IMAGE` | 图像批次 |
| 可选 | `target_latent` | `LATENT` | 潜空间样本 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

</details>

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-krea2edit-offline

Offline-ready, memory-guarded repackaging of [comfyui-krea2edit](https://github.com/lbouaraba/comfyui-krea2edit.git) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`1` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
