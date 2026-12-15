# NVIDIA RTX Nodes

[简体中文](README.md) · English

## About

Upscale frames, interpolate motion, or convert footage to HDR with NVIDIA RTX. Each operation runs as a separate node.

**Features**

- RTX video upscaling with adjustable quality and strength
- Scene change detection during frame interpolation
- Independent HDR brightness and saturation controls

<a name="catalog"></a>

[Browse all 3 nodes and wiring diagrams](#ports)

## Examples

<details>
<summary>Upscale video and inspect fine textures</summary>

1. Load the source video frames.
2. Choose the upscale factor.
3. Adjust quality and strength.
4. Inspect textures after upscaling.

Nodes · [RTX Video Super Resolution](#node-2)

![Upscale video and inspect fine textures (Chinese diagram)](docs-cn/art/workflow.svg)

![RTX Video Super Resolution wiring diagram](docs-cn/art/node-002.svg)

</details>

<details>
<summary>Preview RTX HDR</summary>

RTX converts a solid color to HDR with debanding enabled and `luminance` set to `650`.

Example node · [RTX Video HDR](#node-1)

![Preview RTX HDR](docs-cn/art/node-001.svg)

</details>

## ComfyUI workflow

[Preview RTX HDR · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/122-rtx-hdr.json)

The preview should measure `640 × 360` pixels.

RTX effects require a compatible NVIDIA GPU, driver and NVIDIA Video Effects SDK runtime.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install nvidia-rtx-nodes-comfyui-offline@0.2.7 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `RTX Video Super Resolution`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

<a name="ports"></a>

## Parameters and wiring

<a name="node-1"></a>

<details>
<summary>RTX Video HDR</summary>

Workflow ID `RTXTrueHDR` · Menu `image/enhancement`

![RTX Video HDR · wiring diagram](docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `contrast` | `INT` | 0 to 200 |
| Required | `saturation` | `INT` | 0 to 200 |
| Required | `middle_gray` | `INT` | 10 to 100 |
| Required | `luminance` | `INT` | 400 to 2000 |
| Required | `debanding` | `BOOLEAN` | Boolean |
| Required | `output_colorspace` | `COMBO` | Dropdown |
| Output 1 | `hdr_images` | `IMAGE` | Image batch |

</details>

<a name="node-2"></a>

<details>
<summary>RTX Video Super Resolution</summary>

Workflow ID `RTXVideoSuperResolution` · Menu `image/upscaling`

![RTX Video Super Resolution · wiring diagram](docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `resize_type` | `COMFY_DYNAMICCOMBO_V3` | — |
| Required | `quality` | `COMBO` | Dropdown |
| Required | `strength` | `FLOAT` | 0.0 to 1.0 |
| Required | `image_encoding` | `COMBO` | Dropdown |
| Output 1 | `upscaled_images` | `IMAGE` | Image batch |

</details>

<a name="node-3"></a>

<details>
<summary>RTX Video Frame Generation</summary>

Workflow ID `RTXVideoFrameGeneration` · Menu `video`

![RTX Video Frame Generation · wiring diagram](docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `generation_type` | `COMFY_DYNAMICCOMBO_V3` | — |
| Required | `mode` | `COMBO` | Dropdown |
| Required | `automatic_shot_change_detection` | `BOOLEAN` | Boolean |
| Required | `shot_change` | `BOOLEAN` | Boolean |
| Required | `image_encoding` | `COMBO` | Dropdown |
| Output 1 | `interpolated_images` | `IMAGE` | Image batch |

</details>

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
