<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="TTP Toolset · 将大图分块处理，再按坐标拼回画布"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a>　<a href="https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/099-tile-size.json"><img src="docs-cn/art/example.svg" alt="示例工作流" width="144"></a></p>

将大图切成图块，逐块处理后按坐标拼回画布。工具集还提供扩图遮罩、交互裁剪和 LTXV 首尾帧控制，适合局部精修与视频条件准备。

## 使用示例

![载入高分辨率图像 → 切成带坐标的图块 → 分批处理图块 → 按原坐标拼回画面](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **1.1.0**　·　**28** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-ttp-toolset-offline@1.1.0 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **TTP\_cond to batch**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [TTP\_cond to batch](docs-cn/ports-01.md#node-1) | `TTP_condtobatch` | 1 / 0 | `CONDITIONING` |
| [TTP\_condsetarea\_merge](docs-cn/ports-01.md#node-2) | `TTP_condsetarea_merge` | 3 / 0 | `CONDITIONING` |
| [TTP\_condsetarea\_merge\_test](docs-cn/ports-01.md#node-3) | `TTP_condsetarea_merge_test` | 4 / 0 | `CONDITIONING` |
| [TTP\_CoordinateSplitter](docs-cn/ports-01.md#node-4) | `TTP_CoordinateSplitter` | 1 / 0 | `LIST` |
| [TTP\_Expand\_And\_Mask](docs-cn/ports-01.md#node-5) | `TTP_Expand_And_Mask` | 4 / 8 | `IMAGE` · `MASK` |
| [TTP\_Image\_Assy](docs-cn/ports-01.md#node-6) | `TTP_Image_Assy` | 5 / 0 | `IMAGE` |
| [TTP\_Image\_Tile\_Batch](docs-cn/ports-01.md#node-7) | `TTP_Image_Tile_Batch` | 3 / 0 | `IMAGE` · `LIST` · `TUPLE` |
| [TTP\_Tile\_image\_size](docs-cn/ports-01.md#node-8) | `TTP_Tile_image_size` | 4 / 0 | `INT` |
| [TTP QwenVL3 Local Loader](docs-cn/ports-01.md#node-9) | `TTP_QwenVL3_Local_Loader_Experimental` | 3 / 0 | `TTP_QWENVL3_MODEL` · `STRING` |
| [TTP Smart Tile Assemble](docs-cn/ports-01.md#node-10) | `TTP_Smart_Tile_Assemble_Experimental` | 22 / 7 | `IMAGE` |
| [TTP Smart Tile Composite Override](docs-cn/ports-02.md#node-11) | `TTP_Smart_Tile_Composite_Override_Experimental` | 16 / 0 | `TTP_SMART_TILE_SET` · `STRING` |
| [TTP Smart Tile Image Upscale Prep](docs-cn/ports-02.md#node-12) | `TTP_Smart_Tile_Image_Upscale_Prep_Experimental` | 6 / 1 | `IMAGE` · `STRING` |
| [TTP Smart Tile Interactive Crop](docs-cn/ports-02.md#node-13) | `TTP_Smart_Tile_Interactive_Crop_Experimental` | 14 / 5 | `IMAGE` · `TTP_SMART_TILE_SET` · `TTP_SMART_TILE_META` … |
| [TTP Smart Tile Loop Collect](docs-cn/ports-02.md#node-14) | `TTP_Smart_Tile_Loop_Collect_Experimental` | 2 / 0 | `TTP_SMART_TILE_SET` · `BOOLEAN` · `INT` … |
| [TTP Smart Tile Loop Source](docs-cn/ports-02.md#node-15) | `TTP_Smart_Tile_Loop_Source_Experimental` | 4 / 1 | `IMAGE` · `TTP_SMART_TILE_TASK` · `INT` … |
| [TTP Smart Tile Output Size Estimate](docs-cn/ports-02.md#node-16) | `TTP_Smart_Tile_Output_Size_Estimate_Experimental` | 2 / 2 | `FLOAT` · `INT` · `STRING` |
| [TTP Smart Tile Prompt Override](docs-cn/ports-02.md#node-17) | `TTP_Smart_Tile_Prompt_Override_Experimental` | 9 / 0 | `TTP_SMART_TILE_SET` · `STRING` |
| [TTP Smart Tile QwenVL Prompt Set Builder](docs-cn/ports-02.md#node-18) | `TTP_Smart_Tile_QwenVL_Prompt_Set_Builder_Experimental` | 14 / 3 | `TTP_SMART_TILE_SET` · `STRING` |
| [TTP Smart Tile Save Final Image](docs-cn/ports-02.md#node-19) | `TTP_Smart_Tile_Save_Final_Image_Experimental` | 3 / 0 | 执行终点 |
| [TTP Smart Tile Semantic Rank](docs-cn/ports-02.md#node-20) | `TTP_Smart_Tile_Semantic_Rank_Experimental` | 8 / 0 | `TTP_SMART_TILE_SET` · `STRING` |
| [TTP Smart Tile Set Preview](docs-cn/ports-03.md#node-21) | `TTP_Smart_Tile_Set_Preview_Experimental` | 6 / 0 | `IMAGE` · `STRING` |
| [TTP Smart Tile Stack Order](docs-cn/ports-03.md#node-22) | `TTP_Smart_Tile_Stack_Order_Experimental` | 5 / 0 | `TTP_SMART_TILE_SET` · `STRING` |
| [TTP Tile Preprocessor Simple](docs-cn/ports-03.md#node-23) | `TTPlanet_Tile_Preprocessor_Simple` | 3 / 0 | `IMAGE` |
| [TTP\_text\_mix](docs-cn/ports-03.md#node-24) | `TTP_text_mix` | 4 / 0 | `STRING` |
| [LTX First Last Frame Control (TTP)](docs-cn/ports-03.md#node-25) | `LTXVFirstLastFrameControl_TTP` | 4 / 2 | `LATENT` |
| [LTX Middle Frame (TTP)](docs-cn/ports-03.md#node-26) | `LTXVMiddleFrame_TTP` | 3 / 1 | `*` |
| [LTX Video Context (TTP)](docs-cn/ports-03.md#node-27) | `LTXVContext_TTP` | 4 / 1 | `LATENT` |
| [TTP\_TeaCache HunyuanVideo Sampler](docs-cn/ports-03.md#node-28) | `TeaCacheHunyuanVideoSampler` | 8 / 0 | `LATENT` |

## 参考资料

[打包说明](PACKAGING.md)　 / 　[许可协议](LICENSE)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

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
