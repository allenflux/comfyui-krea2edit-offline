<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="Krea 2 Edit · 按文字指令编辑图像并控制原图保留程度"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a></p>

为 Krea 2 图像编辑准备两路输入。一路结合原图编码编辑指令，另一路将源图潜变量注入模型，用参考权重控制原始内容的保留程度。

## 使用示例

![准备原图与修改指令 → 结合原图编码指令 → 注入源图潜变量 → 采样检查内容保留程度](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **1.2.9**　·　**2** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-krea2edit-offline@1.2.9 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **Krea2 Edit (grounded encode)**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Krea2 Edit (grounded encode)](#node-1) | `Krea2EditGroundedEncode` | 2 / 4 | `CONDITIONING` |
| [Krea2 Edit (source patch)](#node-2) | `Krea2EditModelPatch` | 2 / 9 | `MODEL` |

<a name="node-1"></a>

### Krea2 Edit (grounded encode)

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

<a name="node-2"></a>

### Krea2 Edit (source patch)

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

## 参考资料

[打包说明](PACKAGING.md)　 / 　[许可协议](LICENSE)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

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
