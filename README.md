# TTP Toolset

简体中文 · [English](README.en.md)

## 简介

将大图切成图块，逐块处理后按坐标拼回画布。

**主要功能**

- 用 `tile_width` 和 `tile_height` 分别设置分块尺寸
- 保留每块在原图中的位置和网格信息
- 通过 `padding` 设置拼接时的边缘留白

<a name="catalog"></a>

[查看全部 28 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>分块处理大图并拼回原位</summary>

将大图切成图块时，同时保留坐标、网格和原始尺寸。分批细化后按记录的位置拼回画布，再检查相邻图块交界处的纹理是否连贯。

相关节点　[TTP\_Image\_Tile\_Batch](docs-cn/ports-01.md#node-7) · [TTP\_Image\_Assy](docs-cn/ports-01.md#node-6)

![分块处理大图并拼回原位](docs-cn/art/workflow.svg)

![TTP_Image_Tile_Batch 接线图](docs-cn/art/node-007.svg)

</details>

<details>
<summary>计算无重叠分块宽度</summary>

将 `128 × 128` 画面按 `2 × 2` 网格划分，重叠率设为 `0`，读取单块宽度。

示例节点　[TTP\_Tile\_image\_size](docs-cn/ports-01.md#node-8)

![计算无重叠分块宽度](docs-cn/art/node-008.svg)

</details>

<details>
<summary>预览智能分块到图像重组的完整流程</summary>

![预览智能分块到图像重组的完整流程](docs/images/smart_tile_workflow_chrome_overview.png)

</details>

<details>
<summary>在编辑器中调整分块区域</summary>

![在编辑器中调整分块区域](docs/images/smart_tile_chrome_interactive_editor.png)

</details>

## ComfyUI 工作流

[计算无重叠分块宽度 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/099-tile-size.json)

预览文本应包含 `64`。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-ttp-toolset-offline@1.1.0 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `TTP_Image_Tile_Batch`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-ttp-toolset-offline

Offline-ready, memory-guarded repackaging of [Comfyui_TTP_Toolset](https://github.com/TTPlanetPig/Comfyui_TTP_Toolset.git) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`12` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
