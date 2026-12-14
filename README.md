# krea2edit

为 Krea 2 图像编辑准备两路输入。一路结合原图编码编辑指令，另一路将源图潜变量注入模型，用参考权重控制原始内容的保留程度。

[节点索引](#catalog)　·　[打包说明](PACKAGING.md)　·　[许可协议](LICENSE)　·　[原版说明](#original)

## 使用示例

```mermaid
flowchart LR
    A["准备原图与修改指令"] --> B["结合原图编码指令"] --> C["注入源图潜变量"] --> D["采样检查内容保留程度"]
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style C fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style D fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

## 安装与定位

接口参考版本 **1.2.9**　·　**2** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

在已配置对应 Registry 的 ComfyUI 环境中，使用以下命令安装指定版本。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-krea2edit-offline@1.2.9 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **Krea2 Edit (grounded encode)**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。蓝色表示必填项，橙色表示可选项，绿色表示输出。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Krea2 Edit (grounded encode)](#node-1) | `Krea2EditGroundedEncode` | 2 / 4 | `CONDITIONING` |
| [Krea2 Edit (source patch)](#node-2) | `Krea2EditModelPatch` | 2 / 9 | `MODEL` |

<a name="node-1"></a>

### Krea2 Edit (grounded encode)

工作流标识 `Krea2EditGroundedEncode`　·　菜单 `krea2edit`

```mermaid
flowchart LR
    N["Krea2 Edit (grounded encode)"]
    A["clip · CLIP<br/>prompt · STRING"] -->|必填| N
    B["image · IMAGE<br/>image_b · IMAGE<br/>grounding_px · INT<br/>system_prompt · STRING"] -->|可选| N
    N -->|输出| Z["CONDITIONING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["Krea2 Edit (source patch)"]
    A["model · MODEL<br/>source_latent · LATENT"] -->|必填| N
    B["source_latent_b · LATENT<br/>ref_boost · FLOAT<br/>ref_boost_a · FLOAT<br/>fit_mode · COMBO<br/>另有 5 项"] -->|可选| N
    N -->|输出| Z["MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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
