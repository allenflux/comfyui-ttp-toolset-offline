# Comfyui\_TTP\_Toolset · 接线图册

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [TTP\_cond to batch](#node-1) | `TTP_condtobatch` | 1 / 0 | `CONDITIONING` |
| [TTP\_condsetarea\_merge](#node-2) | `TTP_condsetarea_merge` | 3 / 0 | `CONDITIONING` |
| [TTP\_condsetarea\_merge\_test](#node-3) | `TTP_condsetarea_merge_test` | 4 / 0 | `CONDITIONING` |
| [TTP\_CoordinateSplitter](#node-4) | `TTP_CoordinateSplitter` | 1 / 0 | `LIST` |
| [TTP\_Expand\_And\_Mask](#node-5) | `TTP_Expand_And_Mask` | 4 / 8 | `IMAGE` · `MASK` |
| [TTP\_Image\_Assy](#node-6) | `TTP_Image_Assy` | 5 / 0 | `IMAGE` |
| [TTP\_Image\_Tile\_Batch](#node-7) | `TTP_Image_Tile_Batch` | 3 / 0 | `IMAGE` · `LIST` · `TUPLE` |
| [TTP\_Tile\_image\_size](#node-8) | `TTP_Tile_image_size` | 4 / 0 | `INT` |
| [TTP QwenVL3 Local Loader](#node-9) | `TTP_QwenVL3_Local_Loader_Experimental` | 3 / 0 | `TTP_QWENVL3_MODEL` · `STRING` |
| [TTP Smart Tile Assemble](#node-10) | `TTP_Smart_Tile_Assemble_Experimental` | 22 / 7 | `IMAGE` |

<a name="node-1"></a>

### TTP\_cond to batch

工作流标识 `TTP_condtobatch`　·　菜单 `TTP/Conditioning`

```mermaid
flowchart LR
    N["TTP_cond to batch"]
    A["conditionings · CONDITIONING"] -->|必填| N
    N -->|输出| Z["CONDITIONING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `conditionings` | `CONDITIONING` | 接线输入 |
| 输出 1 | `CONDITIONING` | `CONDITIONING` | 条件数据 |

<a name="node-2"></a>

### TTP\_condsetarea\_merge

工作流标识 `TTP_condsetarea_merge`　·　菜单 `TTP/Conditioning`

```mermaid
flowchart LR
    N["TTP_condsetarea_merge"]
    A["conditioning_batch · CONDITIONING<br/>coordinates · LIST<br/>strength · FLOAT"] -->|必填| N
    N -->|输出| Z["CONDITIONING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `conditioning_batch` | `CONDITIONING` | 接线输入 |
| 必填 | `coordinates` | `LIST` | 接线输入 |
| 必填 | `strength` | `FLOAT` | 0.0 ～ 10.0 |
| 输出 1 | `CONDITIONING` | `CONDITIONING` | 条件数据 |

<a name="node-3"></a>

### TTP\_condsetarea\_merge\_test

工作流标识 `TTP_condsetarea_merge_test`　·　菜单 `TTP/Conditioning`

```mermaid
flowchart LR
    N["TTP_condsetarea_merge_test"]
    A["conditioning_batch · CONDITIONING<br/>coordinates · LIST<br/>group_size · INT<br/>strength · FLOAT"] -->|必填| N
    N -->|输出| Z["CONDITIONING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `conditioning_batch` | `CONDITIONING` | 接线输入 |
| 必填 | `coordinates` | `LIST` | 接线输入 |
| 必填 | `group_size` | `INT` | 整数 |
| 必填 | `strength` | `FLOAT` | 0.0 ～ 10.0 |
| 输出 1 | `CONDITIONING` | `CONDITIONING` | 条件数据 |

<a name="node-4"></a>

### TTP\_CoordinateSplitter

工作流标识 `TTP_CoordinateSplitter`　·　菜单 `TTP/Conditioning`

```mermaid
flowchart LR
    N["TTP_CoordinateSplitter"]
    A["Positions · LIST"] -->|必填| N
    N -->|输出| Z["Coordinates · LIST"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `Positions` | `LIST` | 接线输入 |
| 输出 1 | `Coordinates` | `LIST` | — |

<a name="node-5"></a>

### TTP\_Expand\_And\_Mask

工作流标识 `TTP_Expand_And_Mask`　·　菜单 `TTP/Image`

```mermaid
flowchart LR
    N["TTP_Expand_And_Mask"]
    A["image · IMAGE<br/>fill_mode · COMBO<br/>fill_alpha_decision · BOOLEAN<br/>fill_color · STRING"] -->|必填| N
    B["expand_left · BOOLEAN<br/>expand_right · BOOLEAN<br/>expand_top · BOOLEAN<br/>expand_bottom · BOOLEAN<br/>另有 4 项"] -->|可选| N
    N -->|输出| Z["EXPANDED_IMAGE · IMAGE<br/>MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `fill_mode` | `COMBO` | 下拉选项 |
| 必填 | `fill_alpha_decision` | `BOOLEAN` | 布尔值 |
| 必填 | `fill_color` | `STRING` | 文本 |
| 可选 | `expand_left` | `BOOLEAN` | 布尔值 |
| 可选 | `expand_right` | `BOOLEAN` | 布尔值 |
| 可选 | `expand_top` | `BOOLEAN` | 布尔值 |
| 可选 | `expand_bottom` | `BOOLEAN` | 布尔值 |
| 可选 | `num_blocks_left` | `INT` | 0 ～ 3 |
| 可选 | `num_blocks_right` | `INT` | 0 ～ 3 |
| 可选 | `num_blocks_top` | `INT` | 0 ～ 3 |
| 可选 | `num_blocks_bottom` | `INT` | 0 ～ 3 |
| 输出 1 | `EXPANDED_IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `MASK` | `MASK` | 遮罩 |

<a name="node-6"></a>

### TTP\_Image\_Assy

工作流标识 `TTP_Image_Assy`　·　菜单 `TTP/Image`

```mermaid
flowchart LR
    N["TTP_Image_Assy"]
    A["tiles · IMAGE<br/>positions · LIST<br/>original_size · TUPLE<br/>grid_size · TUPLE<br/>另有 1 项"] -->|必填| N
    N -->|输出| Z["RECONSTRUCTED_IMAGE · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `tiles` | `IMAGE` | 图像批次 |
| 必填 | `positions` | `LIST` | — |
| 必填 | `original_size` | `TUPLE` | — |
| 必填 | `grid_size` | `TUPLE` | — |
| 必填 | `padding` | `INT` | 整数 |
| 输出 1 | `RECONSTRUCTED_IMAGE` | `IMAGE` | 图像批次 |

<a name="node-7"></a>

### TTP\_Image\_Tile\_Batch

工作流标识 `TTP_Image_Tile_Batch`　·　菜单 `TTP/Image`

```mermaid
flowchart LR
    N["TTP_Image_Tile_Batch"]
    A["image · IMAGE<br/>tile_width · INT<br/>tile_height · INT"] -->|必填| N
    N -->|输出| Z["IMAGES · IMAGE<br/>POSITIONS · LIST<br/>ORIGINAL_SIZE · TUPLE<br/>GRID_SIZE · TUPLE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `tile_width` | `INT` | 整数 |
| 必填 | `tile_height` | `INT` | 整数 |
| 输出 1 | `IMAGES` | `IMAGE` | 图像批次 |
| 输出 2 | `POSITIONS` | `LIST` | — |
| 输出 3 | `ORIGINAL_SIZE` | `TUPLE` | — |
| 输出 4 | `GRID_SIZE` | `TUPLE` | — |

<a name="node-8"></a>

### TTP\_Tile\_image\_size

工作流标识 `TTP_Tile_image_size`　·　菜单 `TTP/Image`

```mermaid
flowchart LR
    N["TTP_Tile_image_size"]
    A["image · IMAGE<br/>width_factor · INT<br/>height_factor · INT<br/>overlap_rate · FLOAT"] -->|必填| N
    N -->|输出| Z["tile_width · INT<br/>tile_height · INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `width_factor` | `INT` | 1 ～ 10 |
| 必填 | `height_factor` | `INT` | 1 ～ 10 |
| 必填 | `overlap_rate` | `FLOAT` | 0.0 ～ 0.95 |
| 输出 1 | `tile_width` | `INT` | 整数 |
| 输出 2 | `tile_height` | `INT` | 整数 |

<a name="node-9"></a>

### TTP QwenVL3 Local Loader

工作流标识 `TTP_QwenVL3_Local_Loader_Experimental`　·　菜单 `TTP/Smart Tile`

```mermaid
flowchart LR
    N["TTP QwenVL3 Local Loader"]
    A["model_file · COMBO<br/>model_family · COMBO<br/>device · COMBO"] -->|必填| N
    N -->|输出| Z["qwen_vl_model · TTP_QWENVL3_MODEL<br/>info · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model_file` | `COMBO` | 下拉选项 |
| 必填 | `model_family` | `COMBO` | 下拉选项 |
| 必填 | `device` | `COMBO` | `default` / `cpu` |
| 输出 1 | `qwen_vl_model` | `TTP_QWENVL3_MODEL` | — |
| 输出 2 | `info` | `STRING` | 文本 |

<a name="node-10"></a>

### TTP Smart Tile Assemble

工作流标识 `TTP_Smart_Tile_Assemble_Experimental`　·　菜单 `TTP/Smart Tile`

```mermaid
flowchart LR
    N["TTP Smart Tile Assemble"]
    A["blend_multiplier · FLOAT<br/>output_scale · FLOAT<br/>use_priority · BOOLEAN<br/>tile_alignment · COMBO<br/>另有 18 项"] -->|必填| N
    B["sampled_tiles · IMAGE<br/>tile_meta · TTP_SMART_TILE_META<br/>tile_set · TTP_SMART_TILE_SET<br/>base_image · IMAGE<br/>另有 3 项"] -->|可选| N
    N -->|输出| Z["image · IMAGE<br/>weight_preview · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `blend_multiplier` | `FLOAT` | 0.0 ～ 4.0 |
| 必填 | `output_scale` | `FLOAT` | 0.0 ～ 16.0 |
| 必填 | `use_priority` | `BOOLEAN` | 布尔值 |
| 必填 | `tile_alignment` | `COMBO` | 下拉选项 |
| 必填 | `edge_crop_px` | `INT` | 0 ～ 512 |
| 必填 | `color_correction` | `COMBO` | 下拉选项 |
| 必填 | `color_strength` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `mask_blend_mode` | `COMBO` | 下拉选项 |
| 必填 | `pixel_alignment` | `COMBO` | 下拉选项 |
| 必填 | `pixel_alignment_radius` | `INT` | 0 ～ 64 |
| 必填 | `pixel_alignment_device` | `COMBO` | 下拉选项 |
| 必填 | `large_tile_policy` | `COMBO` | 下拉选项 |
| 必填 | `large_tile_area_threshold` | `FLOAT` | 0.05 ～ 1.0 |
| 必填 | `min_tile_scale_ratio` | `FLOAT` | 0.25 ～ 2.0 |
| 必填 | `context_tile_weight` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `assemble_device` | `COMBO` | 下拉选项 |
| 必填 | `assemble_mode` | `COMBO` | 下拉选项 |
| 必填 | `base_canvas_mode` | `COMBO` | 下拉选项 |
| 必填 | `weight_preview_mode` | `COMBO` | 下拉选项 |
| 必填 | `small_tile_on_top` | `BOOLEAN` | 布尔值 |
| 必填 | `auto_composite_policy` | `COMBO` | 下拉选项 |
| 必填 | `replace_tile_shape` | `COMBO` | 下拉选项 |
| 可选 | `sampled_tiles` | `IMAGE` | 图像批次 |
| 可选 | `tile_meta` | `TTP_SMART_TILE_META` | — |
| 可选 | `tile_set` | `TTP_SMART_TILE_SET` | — |
| 可选 | `base_image` | `IMAGE` | 图像批次 |
| 可选 | `source_image` | `IMAGE` | 图像批次 |
| 可选 | `color_reference_image` | `IMAGE` | 图像批次 |
| 可选 | `done` | `BOOLEAN` | 接线输入 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |
| 输出 2 | `weight_preview` | `IMAGE` | 图像批次 |

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)
