# Comfyui\_TTP\_Toolset · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-02.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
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

工作流标识 `TTP_Smart_Tile_Set_Preview_Experimental`　·　菜单 `TTP/Smart Tile`

```mermaid
flowchart LR
    N["TTP Smart Tile Set Preview"]
    A["tile_set · TTP_SMART_TILE_SET<br/>mode · COMBO<br/>selected_index · INT<br/>thumbnail_size · INT<br/>另有 2 项"] -->|必填| N
    N -->|输出| Z["image · IMAGE<br/>info · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `tile_set` | `TTP_SMART_TILE_SET` | 接线输入 |
| 必填 | `mode` | `COMBO` | `contact_sheet` / `selected_tile` |
| 必填 | `selected_index` | `INT` | 0 ～ 63 |
| 必填 | `thumbnail_size` | `INT` | 64 ～ 1024 |
| 必填 | `columns` | `INT` | 1 ～ 8 |
| 必填 | `show_labels` | `BOOLEAN` | 布尔值 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |
| 输出 2 | `info` | `STRING` | 文本 |

<a name="node-22"></a>

### TTP Smart Tile Stack Order

工作流标识 `TTP_Smart_Tile_Stack_Order_Experimental`　·　菜单 `TTP/Smart Tile`

```mermaid
flowchart LR
    N["TTP Smart Tile Stack Order"]
    A["tile_set · TTP_SMART_TILE_SET<br/>tile_order · STRING<br/>top_order · COMBO<br/>composite_mode · COMBO<br/>另有 1 项"] -->|必填| N
    N -->|输出| Z["tile_set · TTP_SMART_TILE_SET<br/>order_json · STRING<br/>summary · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `tile_set` | `TTP_SMART_TILE_SET` | 接线输入 |
| 必填 | `tile_order` | `STRING` | 文本 |
| 必填 | `top_order` | `COMBO` | 下拉选项 |
| 必填 | `composite_mode` | `COMBO` | 下拉选项 |
| 必填 | `replace_tile_shape` | `COMBO` | 下拉选项 |
| 输出 1 | `tile_set` | `TTP_SMART_TILE_SET` | — |
| 输出 2 | `order_json` | `STRING` | 文本 |
| 输出 3 | `summary` | `STRING` | 文本 |

<a name="node-23"></a>

### TTP Tile Preprocessor Simple

工作流标识 `TTPlanet_Tile_Preprocessor_Simple`　·　菜单 `TTP/TILE`

```mermaid
flowchart LR
    N["TTP Tile Preprocessor Simple"]
    A["image · IMAGE<br/>scale_factor · FLOAT<br/>blur_strength · FLOAT"] -->|必填| N
    N -->|输出| Z["image_output · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `scale_factor` | `FLOAT` | 1.0 ～ 8.0 |
| 必填 | `blur_strength` | `FLOAT` | 1.0 ～ 20.0 |
| 输出 1 | `image_output` | `IMAGE` | 图像批次 |

<a name="node-24"></a>

### TTP\_text\_mix

工作流标识 `TTP_text_mix`　·　菜单 `TTP/text`

```mermaid
flowchart LR
    N["TTP_text_mix"]
    A["text1 · STRING<br/>text2 · STRING<br/>text3 · STRING<br/>template · STRING"] -->|必填| N
    N -->|输出| Z["text1 · STRING<br/>text2 · STRING<br/>text3 · STRING<br/>final_text · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text1` | `STRING` | 文本 |
| 必填 | `text2` | `STRING` | 文本 |
| 必填 | `text3` | `STRING` | 文本 |
| 必填 | `template` | `STRING` | 文本 |
| 输出 1 | `text1` | `STRING` | 文本 |
| 输出 2 | `text2` | `STRING` | 文本 |
| 输出 3 | `text3` | `STRING` | 文本 |
| 输出 4 | `final_text` | `STRING` | 文本 |

<a name="node-25"></a>

### LTX First Last Frame Control (TTP)

工作流标识 `LTXVFirstLastFrameControl_TTP`　·　菜单 `conditioning/video_models`

```mermaid
flowchart LR
    N["LTX First Last Frame Control (TTP)"]
    A["vae · VAE<br/>latent · LATENT<br/>first_strength · FLOAT<br/>last_strength · FLOAT"] -->|必填| N
    B["first_image · IMAGE<br/>last_image · IMAGE"] -->|可选| N
    N -->|输出| Z["latent · LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 必填 | `latent` | `LATENT` | 潜空间样本 |
| 必填 | `first_strength` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `last_strength` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `first_image` | `IMAGE` | 图像批次 |
| 可选 | `last_image` | `IMAGE` | 图像批次 |
| 输出 1 | `latent` | `LATENT` | 潜空间样本 |

<a name="node-26"></a>

### LTX Middle Frame (TTP)

工作流标识 `LTXVMiddleFrame_TTP`　·　菜单 `conditioning/video_models`

```mermaid
flowchart LR
    N["LTX Middle Frame (TTP)"]
    A["image · IMAGE<br/>position · FLOAT<br/>strength · FLOAT"] -->|必填| N
    B["middle_frames · *"] -->|可选| N
    N -->|输出| Z["middle_frames · *"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `position` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `strength` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `middle_frames` | `*` | 通配类型 |
| 输出 1 | `middle_frames` | `*` | 通配类型 |

<a name="node-27"></a>

### LTX Video Context (TTP)

工作流标识 `LTXVContext_TTP`　·　菜单 `conditioning/video_models`

```mermaid
flowchart LR
    N["LTX Video Context (TTP)"]
    A["previous_video · IMAGE<br/>vae · VAE<br/>latent · LATENT<br/>context_latent_frames · INT"] -->|必填| N
    B["context_strength · FLOAT"] -->|可选| N
    N -->|输出| Z["latent · LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `previous_video` | `IMAGE` | 图像批次 |
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 必填 | `latent` | `LATENT` | 潜空间样本 |
| 必填 | `context_latent_frames` | `INT` | 2 ～ 20 |
| 可选 | `context_strength` | `FLOAT` | 0.0 ～ 1.0 |
| 输出 1 | `latent` | `LATENT` | 潜空间样本 |

<a name="node-28"></a>

### TTP\_TeaCache HunyuanVideo Sampler

工作流标识 `TeaCacheHunyuanVideoSampler`　·　菜单 `sampling/custom_sampling`

```mermaid
flowchart LR
    N["TTP_TeaCache HunyuanVideo Sampler"]
    A["noise · NOISE<br/>guider · GUIDER<br/>sampler · SAMPLER<br/>sigmas · SIGMAS<br/>另有 4 项"] -->|必填| N
    N -->|输出| Z["output · LATENT<br/>denoised_output · LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `noise` | `NOISE` | — |
| 必填 | `guider` | `GUIDER` | — |
| 必填 | `sampler` | `SAMPLER` | 采样器 |
| 必填 | `sigmas` | `SIGMAS` | 噪声强度序列 |
| 必填 | `latent_image` | `LATENT` | 潜空间样本 |
| 必填 | `speedup` | `COMBO` | 下拉选项 |
| 必填 | `enable_custom_speed` | `BOOLEAN` | 布尔值 |
| 必填 | `custom_speed` | `FLOAT` | 1.0 ～ 4.4 |
| 输出 1 | `output` | `LATENT` | 潜空间样本 |
| 输出 2 | `denoised_output` | `LATENT` | 潜空间样本 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-02.md)
