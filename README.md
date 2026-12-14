# Nvidia RTX Nodes ComfyUI

利用 NVIDIA RTX 视频处理能力完成超分辨率、补帧或 HDR 转换。三个处理环节可独立接入，分别用于提升空间分辨率、运动流畅度和亮度表现。

[节点索引](#catalog)　·　[示例工作流 ↗](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/122-rtx-hdr.json)　·　[打包说明](PACKAGING.md)　·　[许可协议](LICENSE)　·　[原版说明](#original)

## 使用示例

```mermaid
flowchart LR
    A["载入原视频帧"] --> B["选择超分倍率"] --> C["调整画质和强度"] --> D["检查放大后的纹理"]
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style C fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style D fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

## 安装与定位

接口参考版本 **0.2.7**　·　**3** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

在已配置对应 Registry 的 ComfyUI 环境中，使用以下命令安装指定版本。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install nvidia-rtx-nodes-comfyui-offline@0.2.7 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **RTX Video HDR**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。蓝色表示必填项，橙色表示可选项，绿色表示输出。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [RTX Video HDR](#node-1) | `RTXTrueHDR` | 7 / 0 | `IMAGE` |
| [RTX Video Super Resolution](#node-2) | `RTXVideoSuperResolution` | 5 / 0 | `IMAGE` |
| [RTX Video Frame Generation](#node-3) | `RTXVideoFrameGeneration` | 6 / 0 | `IMAGE` |

<a name="node-1"></a>

### RTX Video HDR

工作流标识 `RTXTrueHDR`　·　菜单 `image/enhancement`

```mermaid
flowchart LR
    N["RTX Video HDR"]
    A["images · IMAGE<br/>contrast · INT<br/>saturation · INT<br/>middle_gray · INT<br/>另有 3 项"] -->|必填| N
    N -->|输出| Z["hdr_images · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

<a name="node-2"></a>

### RTX Video Super Resolution

工作流标识 `RTXVideoSuperResolution`　·　菜单 `image/upscaling`

```mermaid
flowchart LR
    N["RTX Video Super Resolution"]
    A["images · IMAGE<br/>resize_type · COMFY_DYNAMICCOMBO_V3<br/>quality · COMBO<br/>strength · FLOAT<br/>另有 1 项"] -->|必填| N
    N -->|输出| Z["upscaled_images · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `resize_type` | `COMFY_DYNAMICCOMBO_V3` | — |
| 必填 | `quality` | `COMBO` | 下拉选项 |
| 必填 | `strength` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `image_encoding` | `COMBO` | 下拉选项 |
| 输出 1 | `upscaled_images` | `IMAGE` | 图像批次 |

<a name="node-3"></a>

### RTX Video Frame Generation

工作流标识 `RTXVideoFrameGeneration`　·　菜单 `video`

```mermaid
flowchart LR
    N["RTX Video Frame Generation"]
    A["images · IMAGE<br/>generation_type · COMFY_DYNAMICCOMBO_V3<br/>mode · COMBO<br/>automatic_shot_change_detection · BOOLEAN<br/>另有 2 项"] -->|必填| N
    N -->|输出| Z["interpolated_images · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `generation_type` | `COMFY_DYNAMICCOMBO_V3` | — |
| 必填 | `mode` | `COMBO` | 下拉选项 |
| 必填 | `automatic_shot_change_detection` | `BOOLEAN` | 布尔值 |
| 必填 | `shot_change` | `BOOLEAN` | 布尔值 |
| 必填 | `image_encoding` | `COMBO` | 下拉选项 |
| 输出 1 | `interpolated_images` | `IMAGE` | 图像批次 |

<a name="original"></a>

## 原版说明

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
