# BrushNet

简体中文 · [English](README.en.md)

## 简介

用 BrushNet 或 PowerPaint 对蒙版区域进行局部重绘。

**主要功能**

- 可选 BrushNet 或 PowerPaint 局部重绘
- 设置重绘强度和生效区间
- 用蒙版裁切区域并调节贴回时的融合边缘

<details>
<summary>常用参数的可选值</summary>

- [BrushNet Loader](docs-cn/ports-01.md#node-3) · `dtype`  
  `float16` · `bfloat16` · `float32` · `float64`

</details>

<a name="catalog"></a>

[查看全部 7 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>重绘局部并融回原图</summary>

将原图和蒙版送入裁切节点，留出足够的周边画面作为参考。完成局部重绘后再贴回原图，重点检查接缝处的颜色和纹理。

相关节点　[Cut For Inpaint](docs-cn/ports-01.md#node-4) · [BrushNet Loader](docs-cn/ports-01.md#node-3) · [BrushNet](docs-cn/ports-01.md#node-2) · [Blend Inpaint](docs-cn/ports-01.md#node-1)

![重绘局部并融回原图](docs-cn/art/workflow.svg)

![Cut For Inpaint 接线图](docs-cn/art/node-004.svg)

</details>

<details>
<summary>蒙版混合两张图</summary>

用值为 `0.5` 的均匀蒙版混合两张纯色图，设置 `kernel=3` 和 `sigma=1.0`。

示例节点　[Blend Inpaint](docs-cn/ports-01.md#node-1)

![蒙版混合两张图](docs-cn/art/node-001.svg)

</details>

<details>
<summary>用 SDXL 把菠萝替换成花瓶</summary>

![用 SDXL 把菠萝替换成花瓶](example/BrushNet_SDXL_basic.png)

</details>

<details>
<summary>用 PowerPaint 扩展画面</summary>

![用 PowerPaint 扩展画面](example/PowerPaint_outpaint.png)

</details>

## ComfyUI 工作流

[蒙版混合两张图 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/015-blend-inpaint.json)

预览图尺寸应为 `96 × 64` 像素。

[用 SDXL 把菠萝替换成花瓶 · JSON](example/BrushNet_SDXL_basic.json) · [用 PowerPaint 扩展画面 · JSON](example/PowerPaint_outpaint.json)

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-brushnet-offline@1.0.7 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `BrushNet`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-brushnet-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-BrushNet](https://github.com/nullquant/ComfyUI-BrushNet) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`10` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
