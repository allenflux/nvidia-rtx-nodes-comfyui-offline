# NVIDIA RTX Nodes

简体中文 · [English](README.en.md)

## 简介

利用 NVIDIA RTX 视频处理能力完成超分辨率、补帧或 HDR 转换。

**主要功能**

- 调节 RTX 视频超分的质量档位和增强强度
- 视频插帧时可检测镜头切换
- 可分别调节 HDR 亮度和饱和度

<a name="catalog"></a>

[查看全部 3 个节点及接线图](#ports)

## 示例

<details>
<summary>放大视频并检查纹理细节</summary>

把视频超分辨率、补帧和高动态范围转换分别接入需要的处理阶段。调整超分强度时，可截取含细小纹理的画面，比较放大前后的边缘与细节。

相关节点　[RTX Video Super Resolution](#node-2)

![放大视频并检查纹理细节](docs-cn/art/workflow.svg)

![RTX Video Super Resolution 接线图](docs-cn/art/node-002.svg)

</details>

<details>
<summary>生成 HDR 预览</summary>

将纯色图转换为 HDR，启用去色带功能并将 `luminance` 设为 `650`。

示例节点　[RTX Video HDR](#node-1)

![生成 HDR 预览](docs-cn/art/node-001.svg)

</details>

## ComfyUI 工作流

[生成 HDR 预览 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/122-rtx-hdr.json)

预览图尺寸应为 `640 × 360` 像素。

运行 RTX 效果需要兼容的 NVIDIA 显卡、驱动和 NVIDIA Video Effects SDK 运行库。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install nvidia-rtx-nodes-comfyui-offline@0.2.7 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `RTX Video Super Resolution`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

<a name="ports"></a>

## 参数与接线图

<a name="node-1"></a>

<details>
<summary>RTX Video HDR</summary>

工作流标识 `RTXTrueHDR`　·　菜单 `image/enhancement`

![RTX Video HDR · 接线图](docs-cn/art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `contrast` | `INT` | 0 ～ 200 |
| 必填 | `saturation` | `INT` | 0 ～ 200 |
| 必填 | `middle_gray` | `INT` | 10 ～ 100 |
| 必填 | `luminance` | `INT` | 400 ～ 2000 |
| 必填 | `debanding` | `BOOLEAN` | 布尔值 |
| 必填 | `output_colorspace` | `COMBO` | 下拉选项 |
| 输出 1 | `hdr_images` | `IMAGE` | 图像批次 |

</details>

<a name="node-2"></a>

<details>
<summary>RTX Video Super Resolution</summary>

工作流标识 `RTXVideoSuperResolution`　·　菜单 `image/upscaling`

![RTX Video Super Resolution · 接线图](docs-cn/art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `resize_type` | `COMFY_DYNAMICCOMBO_V3` | — |
| 必填 | `quality` | `COMBO` | 下拉选项 |
| 必填 | `strength` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `image_encoding` | `COMBO` | 下拉选项 |
| 输出 1 | `upscaled_images` | `IMAGE` | 图像批次 |

</details>

<a name="node-3"></a>

<details>
<summary>RTX Video Frame Generation</summary>

工作流标识 `RTXVideoFrameGeneration`　·　菜单 `video`

![RTX Video Frame Generation · 接线图](docs-cn/art/node-003.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `generation_type` | `COMFY_DYNAMICCOMBO_V3` | — |
| 必填 | `mode` | `COMBO` | 下拉选项 |
| 必填 | `automatic_shot_change_detection` | `BOOLEAN` | 布尔值 |
| 必填 | `shot_change` | `BOOLEAN` | 布尔值 |
| 必填 | `image_encoding` | `COMBO` | 下拉选项 |
| 输出 1 | `interpolated_images` | `IMAGE` | 图像批次 |

</details>

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# nvidia-rtx-nodes-comfyui-offline

Offline-ready, memory-guarded repackaging of [Nvidia_RTX_Nodes_ComfyUI](https://github.com/Comfy-Org/ComfyUI_Nvidia_VFX_Nodes.git) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`6` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
