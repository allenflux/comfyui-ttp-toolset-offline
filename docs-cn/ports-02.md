# Comfyui\_TTP\_Toolset · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)　·　[下一页](ports-03.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [TTP Smart Tile Composite Override](#node-11) | `TTP_Smart_Tile_Composite_Override_Experimental` | 16 / 0 | `TTP_SMART_TILE_SET` · `STRING` |
| [TTP Smart Tile Image Upscale Prep](#node-12) | `TTP_Smart_Tile_Image_Upscale_Prep_Experimental` | 6 / 1 | `IMAGE` · `STRING` |
| [TTP Smart Tile Interactive Crop](#node-13) | `TTP_Smart_Tile_Interactive_Crop_Experimental` | 14 / 5 | `IMAGE` · `TTP_SMART_TILE_SET` · `TTP_SMART_TILE_META` … |
| [TTP Smart Tile Loop Collect](#node-14) | `TTP_Smart_Tile_Loop_Collect_Experimental` | 2 / 0 | `TTP_SMART_TILE_SET` · `BOOLEAN` · `INT` … |
| [TTP Smart Tile Loop Source](#node-15) | `TTP_Smart_Tile_Loop_Source_Experimental` | 4 / 1 | `IMAGE` · `TTP_SMART_TILE_TASK` · `INT` … |
| [TTP Smart Tile Output Size Estimate](#node-16) | `TTP_Smart_Tile_Output_Size_Estimate_Experimental` | 2 / 2 | `FLOAT` · `INT` · `STRING` |
| [TTP Smart Tile Prompt Override](#node-17) | `TTP_Smart_Tile_Prompt_Override_Experimental` | 9 / 0 | `TTP_SMART_TILE_SET` · `STRING` |
| [TTP Smart Tile QwenVL Prompt Set Builder](#node-18) | `TTP_Smart_Tile_QwenVL_Prompt_Set_Builder_Experimental` | 14 / 3 | `TTP_SMART_TILE_SET` · `STRING` |
| [TTP Smart Tile Save Final Image](#node-19) | `TTP_Smart_Tile_Save_Final_Image_Experimental` | 3 / 0 | 执行终点 |
| [TTP Smart Tile Semantic Rank](#node-20) | `TTP_Smart_Tile_Semantic_Rank_Experimental` | 8 / 0 | `TTP_SMART_TILE_SET` · `STRING` |

<a name="node-11"></a>

### TTP Smart Tile Composite Override

工作流标识 `TTP_Smart_Tile_Composite_Override_Experimental`　·　菜单 `TTP/Smart Tile`

```mermaid
flowchart LR
    N["TTP Smart Tile Composite Override"]
    A["tile_set · TTP_SMART_TILE_SET<br/>selector_type · COMBO<br/>selector · STRING<br/>unmatched_mode · COMBO<br/>另有 12 项"] -->|必填| N
    N -->|输出| Z["tile_set · TTP_SMART_TILE_SET<br/>composite_json · STRING<br/>summary · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `tile_set` | `TTP_SMART_TILE_SET` | 接线输入 |
| 必填 | `selector_type` | `COMBO` | 下拉选项 |
| 必填 | `selector` | `STRING` | 文本 |
| 必填 | `unmatched_mode` | `COMBO` | 下拉选项 |
| 必填 | `composite_mode` | `COMBO` | 下拉选项 |
| 必填 | `replace_tile_shape` | `COMBO` | 下拉选项 |
| 必填 | `layer_mode` | `COMBO` | 下拉选项 |
| 必填 | `layer` | `FLOAT` | -1000000.0 ～ 1000000.0 |
| 必填 | `priority_mode` | `COMBO` | 下拉选项 |
| 必填 | `priority` | `FLOAT` | -1000000.0 ～ 1000000.0 |
| 必填 | `occlusion_priority_mode` | `COMBO` | 下拉选项 |
| 必填 | `occlusion_priority` | `FLOAT` | -1000000.0 ～ 1000000.0 |
| 必填 | `blend_mode` | `COMBO` | `keep` / `set` / `add` / `max` / `min` |
| 必填 | `blend` | `INT` | 0 ～ 2048 |
| 必填 | `importance_mode` | `COMBO` | 下拉选项 |
| 必填 | `importance` | `FLOAT` | 0.0 ～ 10.0 |
| 输出 1 | `tile_set` | `TTP_SMART_TILE_SET` | — |
| 输出 2 | `composite_json` | `STRING` | 文本 |
| 输出 3 | `summary` | `STRING` | 文本 |

<a name="node-12"></a>

### TTP Smart Tile Image Upscale Prep

工作流标识 `TTP_Smart_Tile_Image_Upscale_Prep_Experimental`　·　菜单 `TTP/Smart Tile`

```mermaid
flowchart LR
    N["TTP Smart Tile Image Upscale Prep"]
    A["image · IMAGE<br/>scale · FLOAT<br/>round_to · INT<br/>resampling · COMBO<br/>另有 2 项"] -->|必填| N
    B["upscale_model · UPSCALE_MODEL"] -->|可选| N
    N -->|输出| Z["image · IMAGE<br/>info · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `scale` | `FLOAT` | 0.1 ～ 16.0 |
| 必填 | `round_to` | `INT` | 1 ～ 256 |
| 必填 | `resampling` | `COMBO` | 下拉选项 |
| 必填 | `max_megapixels` | `FLOAT` | 0.0 ～ 64.0 |
| 必填 | `use_upscale_model` | `BOOLEAN` | 布尔值 |
| 可选 | `upscale_model` | `UPSCALE_MODEL` | — |
| 输出 1 | `image` | `IMAGE` | 图像批次 |
| 输出 2 | `info` | `STRING` | 文本 |

<a name="node-13"></a>

### TTP Smart Tile Interactive Crop

工作流标识 `TTP_Smart_Tile_Interactive_Crop_Experimental`　·　菜单 `TTP/Smart Tile`

```mermaid
flowchart LR
    N["TTP Smart Tile Interactive Crop"]
    A["image · COMBO<br/>layout_json · STRING<br/>default_pad · INT<br/>default_blend · INT<br/>另有 10 项"] -->|必填| N
    B["source_image · IMAGE<br/>vision_model · MODEL<br/>vision_conditioning · CONDITIONING<br/>clip · CLIP<br/>另有 1 项"] -->|可选| N
    N -->|输出| Z["source_image · IMAGE<br/>tiles · IMAGE<br/>tile_set · TTP_SMART_TILE_SET<br/>tile_meta · TTP_SMART_TILE_META<br/>另有 3 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `COMBO` | 下拉选项 |
| 必填 | `layout_json` | `STRING` | 文本 |
| 必填 | `default_pad` | `INT` | 0 ～ 2048 |
| 必填 | `default_blend` | `INT` | 0 ～ 1024 |
| 必填 | `include_full_image` | `BOOLEAN` | 布尔值 |
| 必填 | `round_to` | `INT` | 1 ～ 128 |
| 必填 | `auto_detect_mode` | `COMBO` | 下拉选项 |
| 必填 | `auto_detect_request` | `INT` | 整数 |
| 必填 | `auto_prompt` | `STRING` | 文本 |
| 必填 | `allow_object_overlap` | `BOOLEAN` | 布尔值 |
| 必填 | `auto_object_padding` | `INT` | 0 ～ 2048 |
| 必填 | `auto_mask_expand` | `INT` | 0 ～ 2048 |
| 必填 | `auto_max_tiles` | `INT` | 1 ～ 64 |
| 必填 | `auto_paint_mask` | `STRING` | 文本 |
| 可选 | `source_image` | `IMAGE` | 图像批次 |
| 可选 | `vision_model` | `MODEL` | 扩散模型 |
| 可选 | `vision_conditioning` | `CONDITIONING` | 条件数据 |
| 可选 | `clip` | `CLIP` | 文本编码器 |
| 可选 | `qwen_vl_model` | `TTP_QWENVL3_MODEL` | — |
| 输出 1 | `source_image` | `IMAGE` | 图像批次 |
| 输出 2 | `tiles` | `IMAGE` | 图像批次 |
| 输出 3 | `tile_set` | `TTP_SMART_TILE_SET` | — |
| 输出 4 | `tile_meta` | `TTP_SMART_TILE_META` | — |
| 输出 5 | `positions` | `LIST` | — |
| 输出 6 | `preview` | `IMAGE` | 图像批次 |
| 输出 7 | `layout_json` | `STRING` | 文本 |

可作为工作流执行终点。

<a name="node-14"></a>

### TTP Smart Tile Loop Collect

工作流标识 `TTP_Smart_Tile_Loop_Collect_Experimental`　·　菜单 `TTP/Smart Tile`

```mermaid
flowchart LR
    N["TTP Smart Tile Loop Collect"]
    A["tile_task · TTP_SMART_TILE_TASK<br/>processed_image · IMAGE"] -->|必填| N
    N -->|输出| Z["tile_set · TTP_SMART_TILE_SET<br/>done · BOOLEAN<br/>next_index · INT<br/>status · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `tile_task` | `TTP_SMART_TILE_TASK` | 接线输入 |
| 必填 | `processed_image` | `IMAGE` | 图像批次 |
| 输出 1 | `tile_set` | `TTP_SMART_TILE_SET` | — |
| 输出 2 | `done` | `BOOLEAN` | 布尔值 |
| 输出 3 | `next_index` | `INT` | 整数 |
| 输出 4 | `status` | `STRING` | 文本 |

<a name="node-15"></a>

### TTP Smart Tile Loop Source

工作流标识 `TTP_Smart_Tile_Loop_Source_Experimental`　·　菜单 `TTP/Smart Tile`

```mermaid
flowchart LR
    N["TTP Smart Tile Loop Source"]
    A["tile_set · TTP_SMART_TILE_SET<br/>session_id · STRING<br/>restart_request · INT<br/>loop_request · INT"] -->|必填| N
    B["clip · CLIP"] -->|可选| N
    N -->|输出| Z["image · IMAGE<br/>tile_task · TTP_SMART_TILE_TASK<br/>index · INT<br/>count · INT<br/>另有 9 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `tile_set` | `TTP_SMART_TILE_SET` | 接线输入 |
| 必填 | `session_id` | `STRING` | 文本 |
| 必填 | `restart_request` | `INT` | 整数 |
| 必填 | `loop_request` | `INT` | 整数 |
| 可选 | `clip` | `CLIP` | 文本编码器 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |
| 输出 2 | `tile_task` | `TTP_SMART_TILE_TASK` | — |
| 输出 3 | `index` | `INT` | 整数 |
| 输出 4 | `count` | `INT` | 整数 |
| 输出 5 | `done` | `BOOLEAN` | 布尔值 |
| 输出 6 | `status` | `STRING` | 文本 |
| 输出 7 | `prompt` | `STRING` | 文本 |
| 输出 8 | `negative` | `STRING` | 文本 |
| 输出 9 | `caption` | `STRING` | 文本 |
| 输出 10 | `label` | `STRING` | 文本 |
| 输出 11 | `prompt_tag` | `STRING` | 文本 |
| 输出 12 | `positive_conditioning` | `CONDITIONING` | 条件数据 |
| 输出 13 | `negative_conditioning` | `CONDITIONING` | 条件数据 |

<a name="node-16"></a>

### TTP Smart Tile Output Size Estimate

工作流标识 `TTP_Smart_Tile_Output_Size_Estimate_Experimental`　·　菜单 `TTP/Smart Tile`

```mermaid
flowchart LR
    N["TTP Smart Tile Output Size Estimate"]
    A["tile_set · TTP_SMART_TILE_SET<br/>scale_strategy · COMBO"] -->|必填| N
    B["source_image · IMAGE<br/>done · BOOLEAN"] -->|可选| N
    N -->|输出| Z["output_scale · FLOAT<br/>width · INT<br/>height · INT<br/>scale_x · FLOAT<br/>另有 2 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `tile_set` | `TTP_SMART_TILE_SET` | — |
| 必填 | `scale_strategy` | `COMBO` | 下拉选项 |
| 可选 | `source_image` | `IMAGE` | 图像批次 |
| 可选 | `done` | `BOOLEAN` | 接线输入 |
| 输出 1 | `output_scale` | `FLOAT` | 浮点数 |
| 输出 2 | `width` | `INT` | 整数 |
| 输出 3 | `height` | `INT` | 整数 |
| 输出 4 | `scale_x` | `FLOAT` | 浮点数 |
| 输出 5 | `scale_y` | `FLOAT` | 浮点数 |
| 输出 6 | `info` | `STRING` | 文本 |

<a name="node-17"></a>

### TTP Smart Tile Prompt Override

工作流标识 `TTP_Smart_Tile_Prompt_Override_Experimental`　·　菜单 `TTP/Smart Tile`

```mermaid
flowchart LR
    N["TTP Smart Tile Prompt Override"]
    A["tile_set · TTP_SMART_TILE_SET<br/>selector_type · COMBO<br/>selector · STRING<br/>unmatched_mode · COMBO<br/>另有 5 项"] -->|必填| N
    N -->|输出| Z["tile_set · TTP_SMART_TILE_SET<br/>override_json · STRING<br/>summary · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `tile_set` | `TTP_SMART_TILE_SET` | 接线输入 |
| 必填 | `selector_type` | `COMBO` | 下拉选项 |
| 必填 | `selector` | `STRING` | 文本 |
| 必填 | `unmatched_mode` | `COMBO` | 下拉选项 |
| 必填 | `prompt_mode` | `COMBO` | 下拉选项 |
| 必填 | `prompt_text` | `STRING` | 文本 |
| 必填 | `negative_mode` | `COMBO` | 下拉选项 |
| 必填 | `negative_text` | `STRING` | 文本 |
| 必填 | `find_text` | `STRING` | 文本 |
| 输出 1 | `tile_set` | `TTP_SMART_TILE_SET` | — |
| 输出 2 | `override_json` | `STRING` | 文本 |
| 输出 3 | `summary` | `STRING` | 文本 |

<a name="node-18"></a>

### TTP Smart Tile QwenVL Prompt Set Builder

工作流标识 `TTP_Smart_Tile_QwenVL_Prompt_Set_Builder_Experimental`　·　菜单 `TTP/Smart Tile`

```mermaid
flowchart LR
    N["TTP Smart Tile QwenVL Prompt Set Builder"]
    A["reference_image_mode · COMBO<br/>system_prompt · STRING<br/>tile_instruction · STRING<br/>global_prompt · STRING<br/>另有 10 项"] -->|必填| N
    B["tile_set · TTP_SMART_TILE_SET<br/>reference_image · IMAGE<br/>qwen_vl_model · TTP_QWENVL3_MODEL"] -->|可选| N
    N -->|输出| Z["tile_set · TTP_SMART_TILE_SET<br/>prompt_set_json · STRING<br/>summary · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `reference_image_mode` | `COMBO` | 下拉选项 |
| 必填 | `system_prompt` | `STRING` | 文本 |
| 必填 | `tile_instruction` | `STRING` | 文本 |
| 必填 | `global_prompt` | `STRING` | 文本 |
| 必填 | `prompt_merge_mode` | `COMBO` | 下拉选项 |
| 必填 | `output_language` | `COMBO` | 下拉选项 |
| 必填 | `max_new_tokens` | `INT` | 32 ～ 4096 |
| 必填 | `temperature` | `FLOAT` | 0.0 ～ 2.0 |
| 必填 | `prompt_preset` | `COMBO` | 下拉选项 |
| 必填 | `qwen_max_side` | `INT` | 0 ～ 4096 |
| 必填 | `qwen_max_pixels` | `INT` | 0 ～ 16777216 |
| 必填 | `use_tile_cache` | `BOOLEAN` | 布尔值 |
| 必填 | `global_negative` | `STRING` | 文本 |
| 必填 | `qwen_seed` | `INT` | 整数 |
| 可选 | `tile_set` | `TTP_SMART_TILE_SET` | 接线输入 |
| 可选 | `reference_image` | `IMAGE` | 图像批次 |
| 可选 | `qwen_vl_model` | `TTP_QWENVL3_MODEL` | — |
| 输出 1 | `tile_set` | `TTP_SMART_TILE_SET` | — |
| 输出 2 | `prompt_set_json` | `STRING` | 文本 |
| 输出 3 | `summary` | `STRING` | 文本 |

<a name="node-19"></a>

### TTP Smart Tile Save Final Image

工作流标识 `TTP_Smart_Tile_Save_Final_Image_Experimental`　·　菜单 `TTP/Smart Tile`

```mermaid
flowchart LR
    N["TTP Smart Tile Save Final Image"]
    A["images · IMAGE<br/>done · BOOLEAN<br/>filename_prefix · STRING"] -->|必填| N
    N --> Z["执行终点"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `done` | `BOOLEAN` | 布尔值 |
| 必填 | `filename_prefix` | `STRING` | 文本 |

可作为工作流执行终点。

<a name="node-20"></a>

### TTP Smart Tile Semantic Rank

工作流标识 `TTP_Smart_Tile_Semantic_Rank_Experimental`　·　菜单 `TTP/Smart Tile`

```mermaid
flowchart LR
    N["TTP Smart Tile Semantic Rank"]
    A["tile_set · TTP_SMART_TILE_SET<br/>rank_policy · COMBO<br/>apply_composite_rank · BOOLEAN<br/>face_bias · FLOAT<br/>另有 4 项"] -->|必填| N
    N -->|输出| Z["tile_set · TTP_SMART_TILE_SET<br/>semantic_report · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `tile_set` | `TTP_SMART_TILE_SET` | — |
| 必填 | `rank_policy` | `COMBO` | 下拉选项 |
| 必填 | `apply_composite_rank` | `BOOLEAN` | 布尔值 |
| 必填 | `face_bias` | `FLOAT` | 0.1 ～ 4.0 |
| 必填 | `detail_bias` | `FLOAT` | 0.1 ～ 4.0 |
| 必填 | `text_bias` | `FLOAT` | 0.1 ～ 4.0 |
| 必填 | `background_weight` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `small_tile_bias` | `FLOAT` | 0.0 ～ 2.0 |
| 输出 1 | `tile_set` | `TTP_SMART_TILE_SET` | — |
| 输出 2 | `semantic_report` | `STRING` | 文本 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)　·　[下一页](ports-03.md)
