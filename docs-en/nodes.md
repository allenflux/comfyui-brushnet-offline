# BrushNet · Node index

[Back to README](../README.en.md) · [简体中文](../docs-cn/nodes.md)

Nodes are grouped by ComfyUI menu. Select a node for its wiring diagram, parameters and outputs. Use the exact `class_type` in API workflows.

Solid lines indicate required inputs and outputs. Dashed lines indicate optional inputs. Diagrams show up to four ports per group. The tables list every port in order.

<a name="group-1"></a>

### inpaint

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Blend Inpaint](ports-01.md#node-1) | `BlendInpaint` | 5 / 1 | `IMAGE` · `MASK` |
| [BrushNet](ports-01.md#node-2) | `BrushNet` | 10 / 0 | `MODEL` · `CONDITIONING` · `LATENT` |
| [BrushNet Loader](ports-01.md#node-3) | `BrushNetLoader` | 2 / 0 | `BRMODEL` |
| [Cut For Inpaint](ports-01.md#node-4) | `CutForInpaint` | 4 / 0 | `IMAGE` · `MASK` · `VECTOR` |
| [PowerPaint](ports-01.md#node-5) | `PowerPaint` | 14 / 0 | `MODEL` · `CONDITIONING` · `LATENT` |
| [PowerPaint CLIP Loader](ports-01.md#node-6) | `PowerPaintCLIPLoader` | 2 / 0 | `CLIP` |
| [RAUNet](ports-01.md#node-7) | `RAUNet` | 5 / 0 | `MODEL` |
