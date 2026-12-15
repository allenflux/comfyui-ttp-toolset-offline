# TTP Toolset · Node reference

[Node index](nodes.md) · [Previous](ports-02.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [TTP Smart Tile Set Preview](#node-21) | `TTP_Smart_Tile_Set_Preview_Experimental` | 6 / 0 | `IMAGE` · `STRING` |
| [TTP Smart Tile Stack Order](#node-22) | `TTP_Smart_Tile_Stack_Order_Experimental` | 5 / 0 | `TTP_SMART_TILE_SET` · `STRING` |
| [TTP Tile Preprocessor Simple](#node-23) | `TTPlanet_Tile_Preprocessor_Simple` | 3 / 0 | `IMAGE` |
| [TTP\_text\_mix](#node-24) | `TTP_text_mix` | 4 / 0 | `STRING` |
| [LTX First Last Frame Control (TTP)](#node-25) | `LTXVFirstLastFrameControl_TTP` | 4 / 2 | `LATENT` |
| [LTX Middle Frame (TTP)](#node-26) | `LTXVMiddleFrame_TTP` | 3 / 1 | `*` |
| [LTX Video Context (TTP)](#node-27) | `LTXVContext_TTP` | 4 / 1 | `LATENT` |
| [TTP\_TeaCache HunyuanVideo Sampler](#node-28) | `TeaCacheHunyuanVideoSampler` | 8 / 0 | `LATENT` |

<a name="node-21"></a>

### TTP Smart Tile Set Preview

Workflow ID `TTP_Smart_Tile_Set_Preview_Experimental` · Menu `TTP/Smart Tile`

![TTP Smart Tile Set Preview · wiring diagram](../docs-cn/art/node-021.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `tile_set` | `TTP_SMART_TILE_SET` | Connected input |
| Required | `mode` | `COMBO` | `contact_sheet` / `selected_tile` |
| Required | `selected_index` | `INT` | 0 to 63 |
| Required | `thumbnail_size` | `INT` | 64 to 1024 |
| Required | `columns` | `INT` | 1 to 8 |
| Required | `show_labels` | `BOOLEAN` | Boolean |
| Output 1 | `image` | `IMAGE` | Image batch |
| Output 2 | `info` | `STRING` | Text |

<a name="node-22"></a>

### TTP Smart Tile Stack Order

Workflow ID `TTP_Smart_Tile_Stack_Order_Experimental` · Menu `TTP/Smart Tile`

![TTP Smart Tile Stack Order · wiring diagram](../docs-cn/art/node-022.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `tile_set` | `TTP_SMART_TILE_SET` | Connected input |
| Required | `tile_order` | `STRING` | Text |
| Required | `top_order` | `COMBO` | Dropdown |
| Required | `composite_mode` | `COMBO` | Dropdown |
| Required | `replace_tile_shape` | `COMBO` | Dropdown |
| Output 1 | `tile_set` | `TTP_SMART_TILE_SET` | — |
| Output 2 | `order_json` | `STRING` | Text |
| Output 3 | `summary` | `STRING` | Text |

<a name="node-23"></a>

### TTP Tile Preprocessor Simple

Workflow ID `TTPlanet_Tile_Preprocessor_Simple` · Menu `TTP/TILE`

![TTP Tile Preprocessor Simple · wiring diagram](../docs-cn/art/node-023.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `scale_factor` | `FLOAT` | 1.0 to 8.0 |
| Required | `blur_strength` | `FLOAT` | 1.0 to 20.0 |
| Output 1 | `image_output` | `IMAGE` | Image batch |

<a name="node-24"></a>

### TTP\_text\_mix

Workflow ID `TTP_text_mix` · Menu `TTP/text`

![TTP_text_mix · wiring diagram](../docs-cn/art/node-024.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `text1` | `STRING` | Text |
| Required | `text2` | `STRING` | Text |
| Required | `text3` | `STRING` | Text |
| Required | `template` | `STRING` | Text |
| Output 1 | `text1` | `STRING` | Text |
| Output 2 | `text2` | `STRING` | Text |
| Output 3 | `text3` | `STRING` | Text |
| Output 4 | `final_text` | `STRING` | Text |

<a name="node-25"></a>

### LTX First Last Frame Control (TTP)

Workflow ID `LTXVFirstLastFrameControl_TTP` · Menu `conditioning/video_models`

![LTX First Last Frame Control (TTP) · wiring diagram](../docs-cn/art/node-025.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `vae` | `VAE` | VAE |
| Required | `latent` | `LATENT` | Latent samples |
| Required | `first_strength` | `FLOAT` | 0.0 to 1.0 |
| Required | `last_strength` | `FLOAT` | 0.0 to 1.0 |
| Optional | `first_image` | `IMAGE` | Image batch |
| Optional | `last_image` | `IMAGE` | Image batch |
| Output 1 | `latent` | `LATENT` | Latent samples |

<a name="node-26"></a>

### LTX Middle Frame (TTP)

Workflow ID `LTXVMiddleFrame_TTP` · Menu `conditioning/video_models`

![LTX Middle Frame (TTP) · wiring diagram](../docs-cn/art/node-026.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `position` | `FLOAT` | 0.0 to 1.0 |
| Required | `strength` | `FLOAT` | 0.0 to 1.0 |
| Optional | `middle_frames` | `*` | Wildcard |
| Output 1 | `middle_frames` | `*` | Wildcard |

<a name="node-27"></a>

### LTX Video Context (TTP)

Workflow ID `LTXVContext_TTP` · Menu `conditioning/video_models`

![LTX Video Context (TTP) · wiring diagram](../docs-cn/art/node-027.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `previous_video` | `IMAGE` | Image batch |
| Required | `vae` | `VAE` | VAE |
| Required | `latent` | `LATENT` | Latent samples |
| Required | `context_latent_frames` | `INT` | 2 to 20 |
| Optional | `context_strength` | `FLOAT` | 0.0 to 1.0 |
| Output 1 | `latent` | `LATENT` | Latent samples |

<a name="node-28"></a>

### TTP\_TeaCache HunyuanVideo Sampler

Workflow ID `TeaCacheHunyuanVideoSampler` · Menu `sampling/custom_sampling`

![TTP_TeaCache HunyuanVideo Sampler · wiring diagram](../docs-cn/art/node-028.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `noise` | `NOISE` | — |
| Required | `guider` | `GUIDER` | — |
| Required | `sampler` | `SAMPLER` | Sampler |
| Required | `sigmas` | `SIGMAS` | Sigma schedule |
| Required | `latent_image` | `LATENT` | Latent samples |
| Required | `speedup` | `COMBO` | Dropdown |
| Required | `enable_custom_speed` | `BOOLEAN` | Boolean |
| Required | `custom_speed` | `FLOAT` | 1.0 to 4.4 |
| Output 1 | `output` | `LATENT` | Latent samples |
| Output 2 | `denoised_output` | `LATENT` | Latent samples |

[Node index](nodes.md) · [Previous](ports-02.md)
