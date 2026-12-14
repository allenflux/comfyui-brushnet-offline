# ComfyUI-BrushNet · 接线图册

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

```mermaid
flowchart LR
    N["Blend Inpaint"]
    A["inpaint · IMAGE<br/>kernel · INT<br/>mask · MASK<br/>original · IMAGE<br/>另有 1 项"] -->|必填| N
    B["origin · VECTOR"] -->|可选| N
    N -->|输出| Z["image · IMAGE<br/>MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["BrushNet"]
    A["brushnet · BRMODEL<br/>end_at · INT<br/>image · IMAGE<br/>mask · MASK<br/>另有 6 项"] -->|必填| N
    N -->|输出| Z["model · MODEL<br/>positive · CONDITIONING<br/>negative · CONDITIONING<br/>latent · LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["BrushNet Loader"]
    A["brushnet · COMBO<br/>dtype · COMBO"] -->|必填| N
    N -->|输出| Z["brushnet · BRMODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `brushnet` | `COMBO` | 下拉选项 |
| 必填 | `dtype` | `COMBO` | `float16` / `bfloat16` / `float32` / `float64` |
| 输出 1 | `brushnet` | `BRMODEL` | — |

<a name="node-4"></a>

### Cut For Inpaint

工作流标识 `CutForInpaint`　·　菜单 `inpaint`

```mermaid
flowchart LR
    N["Cut For Inpaint"]
    A["height · INT<br/>image · IMAGE<br/>mask · MASK<br/>width · INT"] -->|必填| N
    N -->|输出| Z["image · IMAGE<br/>mask · MASK<br/>origin · VECTOR"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["PowerPaint"]
    A["clip · CLIP<br/>end_at · INT<br/>fitting · FLOAT<br/>function · COMBO<br/>另有 10 项"] -->|必填| N
    N -->|输出| Z["model · MODEL<br/>positive · CONDITIONING<br/>negative · CONDITIONING<br/>latent · LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["PowerPaint CLIP Loader"]
    A["base · COMBO<br/>powerpaint · COMBO"] -->|必填| N
    N -->|输出| Z["clip · CLIP"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `base` | `COMBO` | 下拉选项 |
| 必填 | `powerpaint` | `COMBO` | 下拉选项 |
| 输出 1 | `clip` | `CLIP` | 文本编码器 |

<a name="node-7"></a>

### RAUNet

工作流标识 `RAUNet`　·　菜单 `inpaint`

```mermaid
flowchart LR
    N["RAUNet"]
    A["du_end · INT<br/>du_start · INT<br/>model · MODEL<br/>xa_end · INT<br/>另有 1 项"] -->|必填| N
    N -->|输出| Z["model · MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `du_end` | `INT` | 0 ～ 10000 |
| 必填 | `du_start` | `INT` | 0 ～ 10000 |
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `xa_end` | `INT` | 0 ～ 10000 |
| 必填 | `xa_start` | `INT` | 0 ～ 10000 |
| 输出 1 | `model` | `MODEL` | 扩散模型 |

[返回节点索引](../README.md#catalog)
