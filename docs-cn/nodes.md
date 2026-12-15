# BrushNet · 节点索引

[返回项目首页](../README.md) · [English](../docs-en/nodes.md)

按 ComfyUI 菜单分组。点击节点名查看接线图、参数和输出。导入 API 工作流时请使用 `class_type` 列中的标识。

接线图用实线表示必填输入和输出，虚线表示可选输入。每组最多画出四个端口，完整顺序见图下方的表格。

<a name="group-1"></a>

### inpaint

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Blend Inpaint](ports-01.md#node-1) | `BlendInpaint` | 5 / 1 | `IMAGE` · `MASK` |
| [BrushNet](ports-01.md#node-2) | `BrushNet` | 10 / 0 | `MODEL` · `CONDITIONING` · `LATENT` |
| [BrushNet Loader](ports-01.md#node-3) | `BrushNetLoader` | 2 / 0 | `BRMODEL` |
| [Cut For Inpaint](ports-01.md#node-4) | `CutForInpaint` | 4 / 0 | `IMAGE` · `MASK` · `VECTOR` |
| [PowerPaint](ports-01.md#node-5) | `PowerPaint` | 14 / 0 | `MODEL` · `CONDITIONING` · `LATENT` |
| [PowerPaint CLIP Loader](ports-01.md#node-6) | `PowerPaintCLIPLoader` | 2 / 0 | `CLIP` |
| [RAUNet](ports-01.md#node-7) | `RAUNet` | 5 / 0 | `MODEL` |
