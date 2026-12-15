# Krea 2 Edit

[简体中文](README.md) · English

## About

Encode image-aware editing instructions for Krea 2 and inject the source latent into the model to control how much original content survives.

**Features**

- Ground editing instructions in up to two images
- Adjust reference strength for each source latent
- Restrict reference boosting to regions defined by `ref_boost_mask`

<details>
<summary>Supported options for common parameters</summary>

- [Krea2 Edit (source patch)](#node-2) · `fit_mode`  
  `fit` · `crop (legacy)`

</details>

<a name="catalog"></a>

[Browse all 2 nodes and wiring diagrams](#ports)

## Examples

<details>
<summary>Control how much of the source survives an edit</summary>

Nodes · [Krea2 Edit (grounded encode)](#node-1) · [Krea2 Edit (source patch)](#node-2)

![Control how much of the source survives an edit (Chinese diagram)](docs-cn/art/workflow.svg)

![Krea2 Edit (grounded encode) wiring diagram](docs-cn/art/node-001.svg)

</details>

## ComfyUI workflow

Start with [Krea2 Edit (grounded encode)](#node-1).

1. Prepare the image and instructions.
2. Encode the instructions with the image.
3. Inject the source latent.
4. Sample and check preserved details.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-krea2edit-offline@1.2.9 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `Krea2 Edit (source patch)`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

<a name="ports"></a>

## Parameters and wiring

<a name="node-1"></a>

<details>
<summary>Krea2 Edit (grounded encode)</summary>

Workflow ID `Krea2EditGroundedEncode` · Menu `krea2edit`

![Krea2 Edit (grounded encode) · wiring diagram](docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `clip` | `CLIP` | Text encoder |
| Required | `prompt` | `STRING` | Text |
| Optional | `image` | `IMAGE` | Image batch |
| Optional | `image_b` | `IMAGE` | Image batch |
| Optional | `grounding_px` | `INT` | 0 to 4096 |
| Optional | `system_prompt` | `STRING` | Text |
| Output 1 | `CONDITIONING` | `CONDITIONING` | Conditioning |

</details>

<a name="node-2"></a>

<details>
<summary>Krea2 Edit (source patch)</summary>

Workflow ID `Krea2EditModelPatch` · Menu `krea2edit`

![Krea2 Edit (source patch) · wiring diagram](docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `source_latent` | `LATENT` | Latent samples |
| Optional | `source_latent_b` | `LATENT` | Latent samples |
| Optional | `ref_boost` | `FLOAT` | 0.0 to 1000.0 |
| Optional | `ref_boost_a` | `FLOAT` | 0.0 to 1000.0 |
| Optional | `fit_mode` | `COMBO` | Dropdown |
| Optional | `ref_boost_mask` | `MASK` | Mask |
| Optional | `vae` | `VAE` | VAE |
| Optional | `source_image` | `IMAGE` | Image batch |
| Optional | `source_image_b` | `IMAGE` | Image batch |
| Optional | `target_latent` | `LATENT` | Latent samples |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

</details>

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
