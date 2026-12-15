# TTP Toolset · Node index

[Back to README](../README.en.md) · [简体中文](../docs-cn/nodes.md)

Nodes are grouped by ComfyUI menu. Select a node for its wiring diagram, parameters and outputs. Use the exact `class_type` in API workflows.

Solid lines indicate required inputs and outputs. Dashed lines indicate optional inputs. Diagrams show up to four ports per group. The tables list every port in order.

<details>
<summary>Jump to a menu</summary>

- [TTP/Conditioning](#group-1) (4)
- [TTP/Image](#group-2) (4)
- [TTP/Smart Tile](#group-3) (14)
- [TTP/TILE](#group-4) (1)
- [TTP/text](#group-5) (1)
- [conditioning/video_models](#group-6) (3)
- [sampling/custom_sampling](#group-7) (1)

</details>

<a name="group-1"></a>

### TTP/Conditioning

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [TTP\_cond to batch](ports-01.md#node-1) | `TTP_condtobatch` | 1 / 0 | `CONDITIONING` |
| [TTP\_condsetarea\_merge](ports-01.md#node-2) | `TTP_condsetarea_merge` | 3 / 0 | `CONDITIONING` |
| [TTP\_condsetarea\_merge\_test](ports-01.md#node-3) | `TTP_condsetarea_merge_test` | 4 / 0 | `CONDITIONING` |
| [TTP\_CoordinateSplitter](ports-01.md#node-4) | `TTP_CoordinateSplitter` | 1 / 0 | `LIST` |

<a name="group-2"></a>

### TTP/Image

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [TTP\_Expand\_And\_Mask](ports-01.md#node-5) | `TTP_Expand_And_Mask` | 4 / 8 | `IMAGE` · `MASK` |
| [TTP\_Image\_Assy](ports-01.md#node-6) | `TTP_Image_Assy` | 5 / 0 | `IMAGE` |
| [TTP\_Image\_Tile\_Batch](ports-01.md#node-7) | `TTP_Image_Tile_Batch` | 3 / 0 | `IMAGE` · `LIST` · `TUPLE` |
| [TTP\_Tile\_image\_size](ports-01.md#node-8) | `TTP_Tile_image_size` | 4 / 0 | `INT` |

<a name="group-3"></a>

### TTP/Smart Tile

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [TTP QwenVL3 Local Loader](ports-01.md#node-9) | `TTP_QwenVL3_Local_Loader_Experimental` | 3 / 0 | `TTP_QWENVL3_MODEL` · `STRING` |
| [TTP Smart Tile Assemble](ports-01.md#node-10) | `TTP_Smart_Tile_Assemble_Experimental` | 22 / 7 | `IMAGE` |
| [TTP Smart Tile Composite Override](ports-02.md#node-11) | `TTP_Smart_Tile_Composite_Override_Experimental` | 16 / 0 | `TTP_SMART_TILE_SET` · `STRING` |
| [TTP Smart Tile Image Upscale Prep](ports-02.md#node-12) | `TTP_Smart_Tile_Image_Upscale_Prep_Experimental` | 6 / 1 | `IMAGE` · `STRING` |
| [TTP Smart Tile Interactive Crop](ports-02.md#node-13) | `TTP_Smart_Tile_Interactive_Crop_Experimental` | 14 / 5 | `IMAGE` · `TTP_SMART_TILE_SET` · `TTP_SMART_TILE_META` … |
| [TTP Smart Tile Loop Collect](ports-02.md#node-14) | `TTP_Smart_Tile_Loop_Collect_Experimental` | 2 / 0 | `TTP_SMART_TILE_SET` · `BOOLEAN` · `INT` … |
| [TTP Smart Tile Loop Source](ports-02.md#node-15) | `TTP_Smart_Tile_Loop_Source_Experimental` | 4 / 1 | `IMAGE` · `TTP_SMART_TILE_TASK` · `INT` … |
| [TTP Smart Tile Output Size Estimate](ports-02.md#node-16) | `TTP_Smart_Tile_Output_Size_Estimate_Experimental` | 2 / 2 | `FLOAT` · `INT` · `STRING` |
| [TTP Smart Tile Prompt Override](ports-02.md#node-17) | `TTP_Smart_Tile_Prompt_Override_Experimental` | 9 / 0 | `TTP_SMART_TILE_SET` · `STRING` |
| [TTP Smart Tile QwenVL Prompt Set Builder](ports-02.md#node-18) | `TTP_Smart_Tile_QwenVL_Prompt_Set_Builder_Experimental` | 14 / 3 | `TTP_SMART_TILE_SET` · `STRING` |
| [TTP Smart Tile Save Final Image](ports-02.md#node-19) | `TTP_Smart_Tile_Save_Final_Image_Experimental` | 3 / 0 | Output node |
| [TTP Smart Tile Semantic Rank](ports-02.md#node-20) | `TTP_Smart_Tile_Semantic_Rank_Experimental` | 8 / 0 | `TTP_SMART_TILE_SET` · `STRING` |
| [TTP Smart Tile Set Preview](ports-03.md#node-21) | `TTP_Smart_Tile_Set_Preview_Experimental` | 6 / 0 | `IMAGE` · `STRING` |
| [TTP Smart Tile Stack Order](ports-03.md#node-22) | `TTP_Smart_Tile_Stack_Order_Experimental` | 5 / 0 | `TTP_SMART_TILE_SET` · `STRING` |

<a name="group-4"></a>

### TTP/TILE

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [TTP Tile Preprocessor Simple](ports-03.md#node-23) | `TTPlanet_Tile_Preprocessor_Simple` | 3 / 0 | `IMAGE` |

<a name="group-5"></a>

### TTP/text

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [TTP\_text\_mix](ports-03.md#node-24) | `TTP_text_mix` | 4 / 0 | `STRING` |

<a name="group-6"></a>

### conditioning/video_models

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [LTX First Last Frame Control (TTP)](ports-03.md#node-25) | `LTXVFirstLastFrameControl_TTP` | 4 / 2 | `LATENT` |
| [LTX Middle Frame (TTP)](ports-03.md#node-26) | `LTXVMiddleFrame_TTP` | 3 / 1 | `*` |
| [LTX Video Context (TTP)](ports-03.md#node-27) | `LTXVContext_TTP` | 4 / 1 | `LATENT` |

<a name="group-7"></a>

### sampling/custom_sampling

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [TTP\_TeaCache HunyuanVideo Sampler](ports-03.md#node-28) | `TeaCacheHunyuanVideoSampler` | 8 / 0 | `LATENT` |
