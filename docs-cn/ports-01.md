# BrushNet · 接线图册

[返回节点索引](../README.md#catalog)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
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

工作流标识 `BlendInpaint`　·　菜单 `inpaint`

![Blend Inpaint · 接线图](art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `inpaint` | `IMAGE` | 图像批次 |
| 必填 | `kernel` | `INT` | 1 ～ 1000 |
| 必填 | `mask` | `MASK` | 遮罩 |
| 必填 | `original` | `IMAGE` | 图像批次 |
| 必填 | `sigma` | `FLOAT` | 0.01 ～ 1000 |
| 可选 | `origin` | `VECTOR` | — |
| 输出 1 | `image` | `IMAGE` | 图像批次 |
| 输出 2 | `MASK` | `MASK` | 遮罩 |

<a name="node-2"></a>

### BrushNet

工作流标识 `BrushNet`　·　菜单 `inpaint`

![BrushNet · 接线图](art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `brushnet` | `BRMODEL` | — |
| 必填 | `end_at` | `INT` | 0 ～ 10000 |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `mask` | `MASK` | 遮罩 |
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `negative` | `CONDITIONING` | 条件数据 |
| 必填 | `positive` | `CONDITIONING` | 条件数据 |
| 必填 | `scale` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `start_at` | `INT` | 0 ～ 10000 |
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 输出 1 | `model` | `MODEL` | 扩散模型 |
| 输出 2 | `positive` | `CONDITIONING` | 条件数据 |
| 输出 3 | `negative` | `CONDITIONING` | 条件数据 |
| 输出 4 | `latent` | `LATENT` | 潜空间样本 |

<a name="node-3"></a>

### BrushNet Loader

工作流标识 `BrushNetLoader`　·　菜单 `inpaint`

![BrushNet Loader · 接线图](art/node-003.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `brushnet` | `COMBO` | 下拉选项 |
| 必填 | `dtype` | `COMBO` | `float16` / `bfloat16` / `float32` / `float64` |
| 输出 1 | `brushnet` | `BRMODEL` | — |

<a name="node-4"></a>

### Cut For Inpaint

工作流标识 `CutForInpaint`　·　菜单 `inpaint`

![Cut For Inpaint · 接线图](art/node-004.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `height` | `INT` | 64 ～ 2048 |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `mask` | `MASK` | 遮罩 |
| 必填 | `width` | `INT` | 64 ～ 2048 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |
| 输出 2 | `mask` | `MASK` | 遮罩 |
| 输出 3 | `origin` | `VECTOR` | — |

<a name="node-5"></a>

### PowerPaint

工作流标识 `PowerPaint`　·　菜单 `inpaint`

![PowerPaint · 接线图](art/node-005.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `clip` | `CLIP` | 文本编码器 |
| 必填 | `end_at` | `INT` | 0 ～ 10000 |
| 必填 | `fitting` | `FLOAT` | 0.3 ～ 1.0 |
| 必填 | `function` | `COMBO` | 下拉选项 |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `mask` | `MASK` | 遮罩 |
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `negative` | `CONDITIONING` | 条件数据 |
| 必填 | `positive` | `CONDITIONING` | 条件数据 |
| 必填 | `powerpaint` | `BRMODEL` | — |
| 必填 | `save_memory` | `COMBO` | 下拉选项 |
| 必填 | `scale` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `start_at` | `INT` | 0 ～ 10000 |
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 输出 1 | `model` | `MODEL` | 扩散模型 |
| 输出 2 | `positive` | `CONDITIONING` | 条件数据 |
| 输出 3 | `negative` | `CONDITIONING` | 条件数据 |
| 输出 4 | `latent` | `LATENT` | 潜空间样本 |

<a name="node-6"></a>

### PowerPaint CLIP Loader

工作流标识 `PowerPaintCLIPLoader`　·　菜单 `inpaint`

![PowerPaint CLIP Loader · 接线图](art/node-006.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `base` | `COMBO` | 下拉选项 |
| 必填 | `powerpaint` | `COMBO` | 下拉选项 |
| 输出 1 | `clip` | `CLIP` | 文本编码器 |

<a name="node-7"></a>

### RAUNet

工作流标识 `RAUNet`　·　菜单 `inpaint`

![RAUNet · 接线图](art/node-007.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `du_end` | `INT` | 0 ～ 10000 |
| 必填 | `du_start` | `INT` | 0 ～ 10000 |
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `xa_end` | `INT` | 0 ～ 10000 |
| 必填 | `xa_start` | `INT` | 0 ～ 10000 |
| 输出 1 | `model` | `MODEL` | 扩散模型 |

[返回节点索引](../README.md#catalog)
