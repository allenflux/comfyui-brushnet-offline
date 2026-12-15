# BrushNet · Node reference

[Node index](nodes.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Blend Inpaint](#node-1) | `BlendInpaint` | 5 / 1 | `IMAGE` · `MASK` |
| [BrushNet](#node-2) | `BrushNet` | 10 / 0 | `MODEL` · `CONDITIONING` · `LATENT` |
| [BrushNet Loader](#node-3) | `BrushNetLoader` | 2 / 0 | `BRMODEL` |
| [Cut For Inpaint](#node-4) | `CutForInpaint` | 4 / 0 | `IMAGE` · `MASK` · `VECTOR` |
| [PowerPaint](#node-5) | `PowerPaint` | 14 / 0 | `MODEL` · `CONDITIONING` · `LATENT` |
| [PowerPaint CLIP Loader](#node-6) | `PowerPaintCLIPLoader` | 2 / 0 | `CLIP` |
| [RAUNet](#node-7) | `RAUNet` | 5 / 0 | `MODEL` |

<a name="node-1"></a>

### Blend Inpaint

Workflow ID `BlendInpaint` · Menu `inpaint`

![Blend Inpaint · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `inpaint` | `IMAGE` | Image batch |
| Required | `kernel` | `INT` | 1 to 1000 |
| Required | `mask` | `MASK` | Mask |
| Required | `original` | `IMAGE` | Image batch |
| Required | `sigma` | `FLOAT` | 0.01 to 1000 |
| Optional | `origin` | `VECTOR` | — |
| Output 1 | `image` | `IMAGE` | Image batch |
| Output 2 | `MASK` | `MASK` | Mask |

<a name="node-2"></a>

### BrushNet

Workflow ID `BrushNet` · Menu `inpaint`

![BrushNet · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `brushnet` | `BRMODEL` | — |
| Required | `end_at` | `INT` | 0 to 10000 |
| Required | `image` | `IMAGE` | Image batch |
| Required | `mask` | `MASK` | Mask |
| Required | `model` | `MODEL` | Diffusion model |
| Required | `negative` | `CONDITIONING` | Conditioning |
| Required | `positive` | `CONDITIONING` | Conditioning |
| Required | `scale` | `FLOAT` | 0.0 to 10.0 |
| Required | `start_at` | `INT` | 0 to 10000 |
| Required | `vae` | `VAE` | VAE |
| Output 1 | `model` | `MODEL` | Diffusion model |
| Output 2 | `positive` | `CONDITIONING` | Conditioning |
| Output 3 | `negative` | `CONDITIONING` | Conditioning |
| Output 4 | `latent` | `LATENT` | Latent samples |

<a name="node-3"></a>

### BrushNet Loader

Workflow ID `BrushNetLoader` · Menu `inpaint`

![BrushNet Loader · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `brushnet` | `COMBO` | Dropdown |
| Required | `dtype` | `COMBO` | `float16` / `bfloat16` / `float32` / `float64` |
| Output 1 | `brushnet` | `BRMODEL` | — |

<a name="node-4"></a>

### Cut For Inpaint

Workflow ID `CutForInpaint` · Menu `inpaint`

![Cut For Inpaint · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `height` | `INT` | 64 to 2048 |
| Required | `image` | `IMAGE` | Image batch |
| Required | `mask` | `MASK` | Mask |
| Required | `width` | `INT` | 64 to 2048 |
| Output 1 | `image` | `IMAGE` | Image batch |
| Output 2 | `mask` | `MASK` | Mask |
| Output 3 | `origin` | `VECTOR` | — |

<a name="node-5"></a>

### PowerPaint

Workflow ID `PowerPaint` · Menu `inpaint`

![PowerPaint · wiring diagram](../docs-cn/art/node-005.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `clip` | `CLIP` | Text encoder |
| Required | `end_at` | `INT` | 0 to 10000 |
| Required | `fitting` | `FLOAT` | 0.3 to 1.0 |
| Required | `function` | `COMBO` | Dropdown |
| Required | `image` | `IMAGE` | Image batch |
| Required | `mask` | `MASK` | Mask |
| Required | `model` | `MODEL` | Diffusion model |
| Required | `negative` | `CONDITIONING` | Conditioning |
| Required | `positive` | `CONDITIONING` | Conditioning |
| Required | `powerpaint` | `BRMODEL` | — |
| Required | `save_memory` | `COMBO` | Dropdown |
| Required | `scale` | `FLOAT` | 0.0 to 10.0 |
| Required | `start_at` | `INT` | 0 to 10000 |
| Required | `vae` | `VAE` | VAE |
| Output 1 | `model` | `MODEL` | Diffusion model |
| Output 2 | `positive` | `CONDITIONING` | Conditioning |
| Output 3 | `negative` | `CONDITIONING` | Conditioning |
| Output 4 | `latent` | `LATENT` | Latent samples |

<a name="node-6"></a>

### PowerPaint CLIP Loader

Workflow ID `PowerPaintCLIPLoader` · Menu `inpaint`

![PowerPaint CLIP Loader · wiring diagram](../docs-cn/art/node-006.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `base` | `COMBO` | Dropdown |
| Required | `powerpaint` | `COMBO` | Dropdown |
| Output 1 | `clip` | `CLIP` | Text encoder |

<a name="node-7"></a>

### RAUNet

Workflow ID `RAUNet` · Menu `inpaint`

![RAUNet · wiring diagram](../docs-cn/art/node-007.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `du_end` | `INT` | 0 to 10000 |
| Required | `du_start` | `INT` | 0 to 10000 |
| Required | `model` | `MODEL` | Diffusion model |
| Required | `xa_end` | `INT` | 0 to 10000 |
| Required | `xa_start` | `INT` | 0 to 10000 |
| Output 1 | `model` | `MODEL` | Diffusion model |

[Node index](nodes.md)
