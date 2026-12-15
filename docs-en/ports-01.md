# TTP Toolset · Node reference

[Node index](nodes.md) · [Next](ports-02.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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

Workflow ID `TTP_condtobatch` · Menu `TTP/Conditioning`

![TTP_cond to batch · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `conditionings` | `CONDITIONING` | Connected input |
| Output 1 | `CONDITIONING` | `CONDITIONING` | Conditioning |

<a name="node-2"></a>

### TTP\_condsetarea\_merge

Workflow ID `TTP_condsetarea_merge` · Menu `TTP/Conditioning`

![TTP_condsetarea_merge · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `conditioning_batch` | `CONDITIONING` | Connected input |
| Required | `coordinates` | `LIST` | Connected input |
| Required | `strength` | `FLOAT` | 0.0 to 10.0 |
| Output 1 | `CONDITIONING` | `CONDITIONING` | Conditioning |

<a name="node-3"></a>

### TTP\_condsetarea\_merge\_test

Workflow ID `TTP_condsetarea_merge_test` · Menu `TTP/Conditioning`

![TTP_condsetarea_merge_test · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `conditioning_batch` | `CONDITIONING` | Connected input |
| Required | `coordinates` | `LIST` | Connected input |
| Required | `group_size` | `INT` | Integer |
| Required | `strength` | `FLOAT` | 0.0 to 10.0 |
| Output 1 | `CONDITIONING` | `CONDITIONING` | Conditioning |

<a name="node-4"></a>

### TTP\_CoordinateSplitter

Workflow ID `TTP_CoordinateSplitter` · Menu `TTP/Conditioning`

![TTP_CoordinateSplitter · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `Positions` | `LIST` | Connected input |
| Output 1 | `Coordinates` | `LIST` | — |

<a name="node-5"></a>

### TTP\_Expand\_And\_Mask

Workflow ID `TTP_Expand_And_Mask` · Menu `TTP/Image`

![TTP_Expand_And_Mask · wiring diagram](../docs-cn/art/node-005.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `fill_mode` | `COMBO` | Dropdown |
| Required | `fill_alpha_decision` | `BOOLEAN` | Boolean |
| Required | `fill_color` | `STRING` | Text |
| Optional | `expand_left` | `BOOLEAN` | Boolean |
| Optional | `expand_right` | `BOOLEAN` | Boolean |
| Optional | `expand_top` | `BOOLEAN` | Boolean |
| Optional | `expand_bottom` | `BOOLEAN` | Boolean |
| Optional | `num_blocks_left` | `INT` | 0 to 3 |
| Optional | `num_blocks_right` | `INT` | 0 to 3 |
| Optional | `num_blocks_top` | `INT` | 0 to 3 |
| Optional | `num_blocks_bottom` | `INT` | 0 to 3 |
| Output 1 | `EXPANDED_IMAGE` | `IMAGE` | Image batch |
| Output 2 | `MASK` | `MASK` | Mask |

<a name="node-6"></a>

### TTP\_Image\_Assy

Workflow ID `TTP_Image_Assy` · Menu `TTP/Image`

![TTP_Image_Assy · wiring diagram](../docs-cn/art/node-006.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `tiles` | `IMAGE` | Image batch |
| Required | `positions` | `LIST` | — |
| Required | `original_size` | `TUPLE` | — |
| Required | `grid_size` | `TUPLE` | — |
| Required | `padding` | `INT` | Integer |
| Output 1 | `RECONSTRUCTED_IMAGE` | `IMAGE` | Image batch |

<a name="node-7"></a>

### TTP\_Image\_Tile\_Batch

Workflow ID `TTP_Image_Tile_Batch` · Menu `TTP/Image`

![TTP_Image_Tile_Batch · wiring diagram](../docs-cn/art/node-007.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `tile_width` | `INT` | Integer |
| Required | `tile_height` | `INT` | Integer |
| Output 1 | `IMAGES` | `IMAGE` | Image batch |
| Output 2 | `POSITIONS` | `LIST` | — |
| Output 3 | `ORIGINAL_SIZE` | `TUPLE` | — |
| Output 4 | `GRID_SIZE` | `TUPLE` | — |

<a name="node-8"></a>

### TTP\_Tile\_image\_size

Workflow ID `TTP_Tile_image_size` · Menu `TTP/Image`

![TTP_Tile_image_size · wiring diagram](../docs-cn/art/node-008.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `width_factor` | `INT` | 1 to 10 |
| Required | `height_factor` | `INT` | 1 to 10 |
| Required | `overlap_rate` | `FLOAT` | 0.0 to 0.95 |
| Output 1 | `tile_width` | `INT` | Integer |
| Output 2 | `tile_height` | `INT` | Integer |

<a name="node-9"></a>

### TTP QwenVL3 Local Loader

Workflow ID `TTP_QwenVL3_Local_Loader_Experimental` · Menu `TTP/Smart Tile`

![TTP QwenVL3 Local Loader · wiring diagram](../docs-cn/art/node-009.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model_file` | `COMBO` | Dropdown |
| Required | `model_family` | `COMBO` | Dropdown |
| Required | `device` | `COMBO` | `default` / `cpu` |
| Output 1 | `qwen_vl_model` | `TTP_QWENVL3_MODEL` | — |
| Output 2 | `info` | `STRING` | Text |

<a name="node-10"></a>

### TTP Smart Tile Assemble

Workflow ID `TTP_Smart_Tile_Assemble_Experimental` · Menu `TTP/Smart Tile`

![TTP Smart Tile Assemble · wiring diagram](../docs-cn/art/node-010.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `blend_multiplier` | `FLOAT` | 0.0 to 4.0 |
| Required | `output_scale` | `FLOAT` | 0.0 to 16.0 |
| Required | `use_priority` | `BOOLEAN` | Boolean |
| Required | `tile_alignment` | `COMBO` | Dropdown |
| Required | `edge_crop_px` | `INT` | 0 to 512 |
| Required | `color_correction` | `COMBO` | Dropdown |
| Required | `color_strength` | `FLOAT` | 0.0 to 1.0 |
| Required | `mask_blend_mode` | `COMBO` | Dropdown |
| Required | `pixel_alignment` | `COMBO` | Dropdown |
| Required | `pixel_alignment_radius` | `INT` | 0 to 64 |
| Required | `pixel_alignment_device` | `COMBO` | Dropdown |
| Required | `large_tile_policy` | `COMBO` | Dropdown |
| Required | `large_tile_area_threshold` | `FLOAT` | 0.05 to 1.0 |
| Required | `min_tile_scale_ratio` | `FLOAT` | 0.25 to 2.0 |
| Required | `context_tile_weight` | `FLOAT` | 0.0 to 1.0 |
| Required | `assemble_device` | `COMBO` | Dropdown |
| Required | `assemble_mode` | `COMBO` | Dropdown |
| Required | `base_canvas_mode` | `COMBO` | Dropdown |
| Required | `weight_preview_mode` | `COMBO` | Dropdown |
| Required | `small_tile_on_top` | `BOOLEAN` | Boolean |
| Required | `auto_composite_policy` | `COMBO` | Dropdown |
| Required | `replace_tile_shape` | `COMBO` | Dropdown |
| Optional | `sampled_tiles` | `IMAGE` | Image batch |
| Optional | `tile_meta` | `TTP_SMART_TILE_META` | — |
| Optional | `tile_set` | `TTP_SMART_TILE_SET` | — |
| Optional | `base_image` | `IMAGE` | Image batch |
| Optional | `source_image` | `IMAGE` | Image batch |
| Optional | `color_reference_image` | `IMAGE` | Image batch |
| Optional | `done` | `BOOLEAN` | Connected input |
| Output 1 | `image` | `IMAGE` | Image batch |
| Output 2 | `weight_preview` | `IMAGE` | Image batch |

[Node index](nodes.md) · [Next](ports-02.md)
