# TTP Toolset

[简体中文](README.md) · English

## About

Split large images into tiles with recorded positions, process them in batches, and reassemble the original canvas. The toolkit also handles cropping and outpainting masks.

**Features**

- Independent tile width and height controls
- Tile coordinates and grid metadata for reconstruction
- Configurable edge padding for tile assembly

<a name="catalog"></a>

[Browse all 28 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Process and reassemble image tiles</summary>

1. Load a high-resolution image.
2. Split into tiles and record positions.
3. Process tiles in batches.
4. Reassemble at the original coordinates.

Nodes · [TTP\_Image\_Tile\_Batch](docs-en/ports-01.md#node-7) · [TTP\_Image\_Assy](docs-en/ports-01.md#node-6)

![Process and reassemble image tiles (Chinese diagram)](docs-cn/art/workflow.svg)

![TTP_Image_Tile_Batch wiring diagram](docs-cn/art/node-007.svg)

</details>

<details>
<summary>Calculate tile width without overlap</summary>

Calculate tile width for a `128 × 128` image divided into a `2 × 2` grid with zero overlap.

Example node · [TTP\_Tile\_image\_size](docs-en/ports-01.md#node-8)

![Calculate tile width without overlap](docs-cn/art/node-008.svg)

</details>

<details>
<summary>Inspect the workflow from smart tiling to reassembly</summary>

![Inspect the workflow from smart tiling to reassembly](docs/images/smart_tile_workflow_chrome_overview.png)

</details>

<details>
<summary>Adjust tile regions in the editor</summary>

![Adjust tile regions in the editor](docs/images/smart_tile_chrome_interactive_editor.png)

</details>

## ComfyUI workflow

[Calculate tile width without overlap · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/099-tile-size.json)

The preview should contain `64`.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-ttp-toolset-offline@1.1.0 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `TTP_Image_Tile_Batch`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
