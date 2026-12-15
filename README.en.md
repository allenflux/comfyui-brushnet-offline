# BrushNet

[简体中文](README.md) · English

## About

Inpaint selected areas with BrushNet or PowerPaint, then blend the edited crop back into the original image.

**Features**

- Inpaint with BrushNet or PowerPaint
- Adjust inpainting strength and the active sampling range
- Crop masked regions and control blending at the seams

<details>
<summary>Supported options for common parameters</summary>

- [BrushNet Loader](docs-en/ports-01.md#node-3) · `dtype`  
  `float16` · `bfloat16` · `float32` · `float64`

</details>

<a name="catalog"></a>

[Browse all 7 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Inpaint a crop and blend it back</summary>

1. Prepare the image and mask.
2. Crop the area to edit.
3. Inpaint it with BrushNet.
4. Blend the crop into the original.

Nodes · [Cut For Inpaint](docs-en/ports-01.md#node-4) · [BrushNet Loader](docs-en/ports-01.md#node-3) · [BrushNet](docs-en/ports-01.md#node-2) · [Blend Inpaint](docs-en/ports-01.md#node-1)

![Inpaint a crop and blend it back (Chinese diagram)](docs-cn/art/workflow.svg)

![Cut For Inpaint wiring diagram](docs-cn/art/node-004.svg)

</details>

<details>
<summary>Masked image blend</summary>

Two solid images blend through a uniform `0.5` mask with `kernel=3` and `sigma=1.0`.

Example node · [Blend Inpaint](docs-en/ports-01.md#node-1)

![Masked image blend](docs-cn/art/node-001.svg)

</details>

<details>
<summary>Replace a pineapple with a vase using SDXL</summary>

![Replace a pineapple with a vase using SDXL](example/BrushNet_SDXL_basic.png)

</details>

<details>
<summary>Extend a scene with PowerPaint</summary>

![Extend a scene with PowerPaint](example/PowerPaint_outpaint.png)

</details>

## ComfyUI workflow

[Masked image blend · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/015-blend-inpaint.json)

The preview should measure `96 × 64` pixels.

[Replace a pineapple with a vase using SDXL · JSON](example/BrushNet_SDXL_basic.json) · [Extend a scene with PowerPaint · JSON](example/PowerPaint_outpaint.json)

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-brushnet-offline@1.0.7 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `BrushNet`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
