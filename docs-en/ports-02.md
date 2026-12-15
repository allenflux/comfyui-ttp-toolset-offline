# TTP Toolset · Node reference

[Node index](nodes.md) · [Previous](ports-01.md) · [Next](ports-03.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [TTP Smart Tile Composite Override](#node-11) | `TTP_Smart_Tile_Composite_Override_Experimental` | 16 / 0 | `TTP_SMART_TILE_SET` · `STRING` |
| [TTP Smart Tile Image Upscale Prep](#node-12) | `TTP_Smart_Tile_Image_Upscale_Prep_Experimental` | 6 / 1 | `IMAGE` · `STRING` |
| [TTP Smart Tile Interactive Crop](#node-13) | `TTP_Smart_Tile_Interactive_Crop_Experimental` | 14 / 5 | `IMAGE` · `TTP_SMART_TILE_SET` · `TTP_SMART_TILE_META` … |
| [TTP Smart Tile Loop Collect](#node-14) | `TTP_Smart_Tile_Loop_Collect_Experimental` | 2 / 0 | `TTP_SMART_TILE_SET` · `BOOLEAN` · `INT` … |
| [TTP Smart Tile Loop Source](#node-15) | `TTP_Smart_Tile_Loop_Source_Experimental` | 4 / 1 | `IMAGE` · `TTP_SMART_TILE_TASK` · `INT` … |
| [TTP Smart Tile Output Size Estimate](#node-16) | `TTP_Smart_Tile_Output_Size_Estimate_Experimental` | 2 / 2 | `FLOAT` · `INT` · `STRING` |
| [TTP Smart Tile Prompt Override](#node-17) | `TTP_Smart_Tile_Prompt_Override_Experimental` | 9 / 0 | `TTP_SMART_TILE_SET` · `STRING` |
| [TTP Smart Tile QwenVL Prompt Set Builder](#node-18) | `TTP_Smart_Tile_QwenVL_Prompt_Set_Builder_Experimental` | 14 / 3 | `TTP_SMART_TILE_SET` · `STRING` |
| [TTP Smart Tile Save Final Image](#node-19) | `TTP_Smart_Tile_Save_Final_Image_Experimental` | 3 / 0 | Output node |
| [TTP Smart Tile Semantic Rank](#node-20) | `TTP_Smart_Tile_Semantic_Rank_Experimental` | 8 / 0 | `TTP_SMART_TILE_SET` · `STRING` |

<a name="node-11"></a>

### TTP Smart Tile Composite Override

Workflow ID `TTP_Smart_Tile_Composite_Override_Experimental` · Menu `TTP/Smart Tile`

![TTP Smart Tile Composite Override · wiring diagram](../docs-cn/art/node-011.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `tile_set` | `TTP_SMART_TILE_SET` | Connected input |
| Required | `selector_type` | `COMBO` | Dropdown |
| Required | `selector` | `STRING` | Text |
| Required | `unmatched_mode` | `COMBO` | Dropdown |
| Required | `composite_mode` | `COMBO` | Dropdown |
| Required | `replace_tile_shape` | `COMBO` | Dropdown |
| Required | `layer_mode` | `COMBO` | Dropdown |
| Required | `layer` | `FLOAT` | -1000000.0 to 1000000.0 |
| Required | `priority_mode` | `COMBO` | Dropdown |
| Required | `priority` | `FLOAT` | -1000000.0 to 1000000.0 |
| Required | `occlusion_priority_mode` | `COMBO` | Dropdown |
| Required | `occlusion_priority` | `FLOAT` | -1000000.0 to 1000000.0 |
| Required | `blend_mode` | `COMBO` | `keep` / `set` / `add` / `max` / `min` |
| Required | `blend` | `INT` | 0 to 2048 |
| Required | `importance_mode` | `COMBO` | Dropdown |
| Required | `importance` | `FLOAT` | 0.0 to 10.0 |
| Output 1 | `tile_set` | `TTP_SMART_TILE_SET` | — |
| Output 2 | `composite_json` | `STRING` | Text |
| Output 3 | `summary` | `STRING` | Text |

<a name="node-12"></a>

### TTP Smart Tile Image Upscale Prep

Workflow ID `TTP_Smart_Tile_Image_Upscale_Prep_Experimental` · Menu `TTP/Smart Tile`

![TTP Smart Tile Image Upscale Prep · wiring diagram](../docs-cn/art/node-012.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `scale` | `FLOAT` | 0.1 to 16.0 |
| Required | `round_to` | `INT` | 1 to 256 |
| Required | `resampling` | `COMBO` | Dropdown |
| Required | `max_megapixels` | `FLOAT` | 0.0 to 64.0 |
| Required | `use_upscale_model` | `BOOLEAN` | Boolean |
| Optional | `upscale_model` | `UPSCALE_MODEL` | — |
| Output 1 | `image` | `IMAGE` | Image batch |
| Output 2 | `info` | `STRING` | Text |

<a name="node-13"></a>

### TTP Smart Tile Interactive Crop

Workflow ID `TTP_Smart_Tile_Interactive_Crop_Experimental` · Menu `TTP/Smart Tile`

![TTP Smart Tile Interactive Crop · wiring diagram](../docs-cn/art/node-013.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `COMBO` | Dropdown |
| Required | `layout_json` | `STRING` | Text |
| Required | `default_pad` | `INT` | 0 to 2048 |
| Required | `default_blend` | `INT` | 0 to 1024 |
| Required | `include_full_image` | `BOOLEAN` | Boolean |
| Required | `round_to` | `INT` | 1 to 128 |
| Required | `auto_detect_mode` | `COMBO` | Dropdown |
| Required | `auto_detect_request` | `INT` | Integer |
| Required | `auto_prompt` | `STRING` | Text |
| Required | `allow_object_overlap` | `BOOLEAN` | Boolean |
| Required | `auto_object_padding` | `INT` | 0 to 2048 |
| Required | `auto_mask_expand` | `INT` | 0 to 2048 |
| Required | `auto_max_tiles` | `INT` | 1 to 64 |
| Required | `auto_paint_mask` | `STRING` | Text |
| Optional | `source_image` | `IMAGE` | Image batch |
| Optional | `vision_model` | `MODEL` | Diffusion model |
| Optional | `vision_conditioning` | `CONDITIONING` | Conditioning |
| Optional | `clip` | `CLIP` | Text encoder |
| Optional | `qwen_vl_model` | `TTP_QWENVL3_MODEL` | — |
| Output 1 | `source_image` | `IMAGE` | Image batch |
| Output 2 | `tiles` | `IMAGE` | Image batch |
| Output 3 | `tile_set` | `TTP_SMART_TILE_SET` | — |
| Output 4 | `tile_meta` | `TTP_SMART_TILE_META` | — |
| Output 5 | `positions` | `LIST` | — |
| Output 6 | `preview` | `IMAGE` | Image batch |
| Output 7 | `layout_json` | `STRING` | Text |

This node can serve as a workflow output.

<a name="node-14"></a>

### TTP Smart Tile Loop Collect

Workflow ID `TTP_Smart_Tile_Loop_Collect_Experimental` · Menu `TTP/Smart Tile`

![TTP Smart Tile Loop Collect · wiring diagram](../docs-cn/art/node-014.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `tile_task` | `TTP_SMART_TILE_TASK` | Connected input |
| Required | `processed_image` | `IMAGE` | Image batch |
| Output 1 | `tile_set` | `TTP_SMART_TILE_SET` | — |
| Output 2 | `done` | `BOOLEAN` | Boolean |
| Output 3 | `next_index` | `INT` | Integer |
| Output 4 | `status` | `STRING` | Text |

<a name="node-15"></a>

### TTP Smart Tile Loop Source

Workflow ID `TTP_Smart_Tile_Loop_Source_Experimental` · Menu `TTP/Smart Tile`

![TTP Smart Tile Loop Source · wiring diagram](../docs-cn/art/node-015.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `tile_set` | `TTP_SMART_TILE_SET` | Connected input |
| Required | `session_id` | `STRING` | Text |
| Required | `restart_request` | `INT` | Integer |
| Required | `loop_request` | `INT` | Integer |
| Optional | `clip` | `CLIP` | Text encoder |
| Output 1 | `image` | `IMAGE` | Image batch |
| Output 2 | `tile_task` | `TTP_SMART_TILE_TASK` | — |
| Output 3 | `index` | `INT` | Integer |
| Output 4 | `count` | `INT` | Integer |
| Output 5 | `done` | `BOOLEAN` | Boolean |
| Output 6 | `status` | `STRING` | Text |
| Output 7 | `prompt` | `STRING` | Text |
| Output 8 | `negative` | `STRING` | Text |
| Output 9 | `caption` | `STRING` | Text |
| Output 10 | `label` | `STRING` | Text |
| Output 11 | `prompt_tag` | `STRING` | Text |
| Output 12 | `positive_conditioning` | `CONDITIONING` | Conditioning |
| Output 13 | `negative_conditioning` | `CONDITIONING` | Conditioning |

<a name="node-16"></a>

### TTP Smart Tile Output Size Estimate

Workflow ID `TTP_Smart_Tile_Output_Size_Estimate_Experimental` · Menu `TTP/Smart Tile`

![TTP Smart Tile Output Size Estimate · wiring diagram](../docs-cn/art/node-016.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `tile_set` | `TTP_SMART_TILE_SET` | — |
| Required | `scale_strategy` | `COMBO` | Dropdown |
| Optional | `source_image` | `IMAGE` | Image batch |
| Optional | `done` | `BOOLEAN` | Connected input |
| Output 1 | `output_scale` | `FLOAT` | Float |
| Output 2 | `width` | `INT` | Integer |
| Output 3 | `height` | `INT` | Integer |
| Output 4 | `scale_x` | `FLOAT` | Float |
| Output 5 | `scale_y` | `FLOAT` | Float |
| Output 6 | `info` | `STRING` | Text |

<a name="node-17"></a>

### TTP Smart Tile Prompt Override

Workflow ID `TTP_Smart_Tile_Prompt_Override_Experimental` · Menu `TTP/Smart Tile`

![TTP Smart Tile Prompt Override · wiring diagram](../docs-cn/art/node-017.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `tile_set` | `TTP_SMART_TILE_SET` | Connected input |
| Required | `selector_type` | `COMBO` | Dropdown |
| Required | `selector` | `STRING` | Text |
| Required | `unmatched_mode` | `COMBO` | Dropdown |
| Required | `prompt_mode` | `COMBO` | Dropdown |
| Required | `prompt_text` | `STRING` | Text |
| Required | `negative_mode` | `COMBO` | Dropdown |
| Required | `negative_text` | `STRING` | Text |
| Required | `find_text` | `STRING` | Text |
| Output 1 | `tile_set` | `TTP_SMART_TILE_SET` | — |
| Output 2 | `override_json` | `STRING` | Text |
| Output 3 | `summary` | `STRING` | Text |

<a name="node-18"></a>

### TTP Smart Tile QwenVL Prompt Set Builder

Workflow ID `TTP_Smart_Tile_QwenVL_Prompt_Set_Builder_Experimental` · Menu `TTP/Smart Tile`

![TTP Smart Tile QwenVL Prompt Set Builder · wiring diagram](../docs-cn/art/node-018.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `reference_image_mode` | `COMBO` | Dropdown |
| Required | `system_prompt` | `STRING` | Text |
| Required | `tile_instruction` | `STRING` | Text |
| Required | `global_prompt` | `STRING` | Text |
| Required | `prompt_merge_mode` | `COMBO` | Dropdown |
| Required | `output_language` | `COMBO` | Dropdown |
| Required | `max_new_tokens` | `INT` | 32 to 4096 |
| Required | `temperature` | `FLOAT` | 0.0 to 2.0 |
| Required | `prompt_preset` | `COMBO` | Dropdown |
| Required | `qwen_max_side` | `INT` | 0 to 4096 |
| Required | `qwen_max_pixels` | `INT` | 0 to 16777216 |
| Required | `use_tile_cache` | `BOOLEAN` | Boolean |
| Required | `global_negative` | `STRING` | Text |
| Required | `qwen_seed` | `INT` | Integer |
| Optional | `tile_set` | `TTP_SMART_TILE_SET` | Connected input |
| Optional | `reference_image` | `IMAGE` | Image batch |
| Optional | `qwen_vl_model` | `TTP_QWENVL3_MODEL` | — |
| Output 1 | `tile_set` | `TTP_SMART_TILE_SET` | — |
| Output 2 | `prompt_set_json` | `STRING` | Text |
| Output 3 | `summary` | `STRING` | Text |

<a name="node-19"></a>

### TTP Smart Tile Save Final Image

Workflow ID `TTP_Smart_Tile_Save_Final_Image_Experimental` · Menu `TTP/Smart Tile`

![TTP Smart Tile Save Final Image · wiring diagram](../docs-cn/art/node-019.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `done` | `BOOLEAN` | Boolean |
| Required | `filename_prefix` | `STRING` | Text |

This node can serve as a workflow output.

<a name="node-20"></a>

### TTP Smart Tile Semantic Rank

Workflow ID `TTP_Smart_Tile_Semantic_Rank_Experimental` · Menu `TTP/Smart Tile`

![TTP Smart Tile Semantic Rank · wiring diagram](../docs-cn/art/node-020.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `tile_set` | `TTP_SMART_TILE_SET` | — |
| Required | `rank_policy` | `COMBO` | Dropdown |
| Required | `apply_composite_rank` | `BOOLEAN` | Boolean |
| Required | `face_bias` | `FLOAT` | 0.1 to 4.0 |
| Required | `detail_bias` | `FLOAT` | 0.1 to 4.0 |
| Required | `text_bias` | `FLOAT` | 0.1 to 4.0 |
| Required | `background_weight` | `FLOAT` | 0.0 to 1.0 |
| Required | `small_tile_bias` | `FLOAT` | 0.0 to 2.0 |
| Output 1 | `tile_set` | `TTP_SMART_TILE_SET` | — |
| Output 2 | `semantic_report` | `STRING` | Text |

[Node index](nodes.md) · [Previous](ports-01.md) · [Next](ports-03.md)
