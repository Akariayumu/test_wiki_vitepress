---
title: AI Benchmarks (Orin NX 16GB Super)
outline: deep
---

# AI Benchmarks (Orin NX 16GB Super)

Real-world end-to-end benchmarks of **11 mainstream AI models** on **NVIDIA Jetson Orin NX 16GB Super** running in `MAXN_SUPER` (40W) mode — spanning **5 Computer Vision models**, **4 LLM / VLM models**, and **2 Embodied AI (VLA) models**. For quick evaluation, each model is presented with **one balanced production configuration** optimizing latency, accuracy, VRAM, and board power.

<div class="bm-env-strip">
  <span class="bm-env-pill"><strong>Module</strong>Orin NX 16GB Super (157 TOPS)</span>
  <span class="bm-env-pill"><strong>Power Mode</strong>MAXN_SUPER + Locked Clocks</span>
  <span class="bm-env-pill"><strong>OS / SDK</strong>JetPack 7.2.2 (R39.2.1) / CUDA 13.2</span>
  <span class="bm-env-pill"><strong>Runtimes</strong>TensorRT 11.4.1 · llama.cpp · PyTorch 2.15</span>
  <span class="bm-env-pill"><strong>Power</strong>Onboard ina3221 VDD_IN</span>
</div>

<div class="bm-kpi-grid">
  <div class="bm-kpi-card">
    <div class="bm-kpi-tag">Classification · TensorRT INT8</div>
    <div class="bm-kpi-val">968 → 1792 FPS</div>
    <div class="bm-kpi-model">ResNet-50 (BS=1 / Concurrent BS=16)</div>
    <div class="bm-kpi-sub">1.03 ms single-stream · 64.2 FPS/W peak (Dual DLA 716 FPS)</div>
  </div>
  <div class="bm-kpi-card">
    <div class="bm-kpi-tag">Detection · TensorRT INT8</div>
    <div class="bm-kpi-val">130 → 152 FPS</div>
    <div class="bm-kpi-model">YOLO11m-det (BS=1 / Concurrent BS=8)</div>
    <div class="bm-kpi-sub">7.69 ms single-stream · YOLOv8n 385 → 525 FPS</div>
  </div>
  <div class="bm-kpi-card">
    <div class="bm-kpi-tag">Monocular Depth · TensorRT FP16</div>
    <div class="bm-kpi-val">47.5 → 51.5 FPS</div>
    <div class="bm-kpi-model">Depth Anything V2 Small</div>
    <div class="bm-kpi-sub">518×686 · 21.1 ms single-stream · BS=4 peak 30.6 W</div>
  </div>
  <div class="bm-kpi-card">
    <div class="bm-kpi-tag">Edge LLM · GGUF Q4_K_M</div>
    <div class="bm-kpi-val">29.3 tok/s</div>
    <div class="bm-kpi-model">Llama-3.2-3B-Instruct</div>
    <div class="bm-kpi-sub">Qwen3-4B 21.6 tok/s · Qwen3-8B 14.8 tok/s</div>
  </div>
  <div class="bm-kpi-card">
    <div class="bm-kpi-tag">Navigation VLA · W8A8 Closed-Loop</div>
    <div class="bm-kpi-val">1.27 Hz</div>
    <div class="bm-kpi-model">Alpamayo2-Edge (2.63B)</div>
    <div class="bm-kpi-sub">8-frame cache 789 ms · 3.92 GiB VRAM · ΔXY 0.11 cm</div>
  </div>
  <div class="bm-kpi-card">
    <div class="bm-kpi-tag">Manipulation VLA · W4A16 Triton</div>
    <div class="bm-kpi-val">0.66 Hz</div>
    <div class="bm-kpi-model">OpenVLA-7B (7.54B)</div>
    <div class="bm-kpi-sub">1.52 s E2E · 5.38 GiB VRAM · 7-DoF Actions</div>
  </div>
</div>

::: tip Compatible KYtech Carrier Boards
These measurements were collected on a P3768 reference-compatible carrier in `MAXN_SUPER` (40W) mode and apply to KYtech carrier boards supporting **Orin NX 40W SUPER mode**: **[C1902 V2](/en/c1902v2/c1902v2)**, **[C1903](/en/c1903/c1903)**, **[C2401](/en/c2401/c2401)**, and **[C1902 (V1.1+)](/en/c1902/c1902)** (use a `≥ 60W` DC power supply with active cooling). See [Product Comparison](/en/products/compare).
:::

---

## 1. Computer Vision Benchmarks (TensorRT 11.4.1)

All five vision models run at their optimal precision (strongly typed INT8 for CNNs, FP16 for Transformers), showing both **`BS=1` real-time single-stream** (lowest per-frame latency) and **`2 Streams` high-batch concurrent** (peak throughput) results.

<div class="bm-chart">
  <div class="bm-chart-title">Real-Time Single-Stream (BS=1) vs Concurrent Peak Throughput (FPS, Higher Is Better)</div>
  <div class="bm-bar-row">
    <div class="bm-bar-label">ResNet-50<small>224×224 · INT8</small></div>
    <div class="bm-bar-track">
      <div class="bm-bar-seg seg-single" style="width: 54.0%" title="BS=1 single-stream: 968.4 FPS (1.03 ms)"></div>
      <div class="bm-bar-seg seg-batch" style="width: 46.0%" title="BS=16 × 2 Streams concurrent: 1792.2 FPS"></div>
    </div>
    <div class="bm-bar-val">968 → 1792 FPS<small>BS=1 1.03 ms · BS=16 peak</small></div>
  </div>
  <div class="bm-bar-row">
    <div class="bm-bar-label">YOLOv8n-det<small>640×640 · INT8</small></div>
    <div class="bm-bar-track">
      <div class="bm-bar-seg seg-single" style="width: 21.5%" title="BS=1 single-stream: 385.1 FPS (2.60 ms)"></div>
      <div class="bm-bar-seg seg-batch" style="width: 7.8%" title="BS=16 × 2 Streams concurrent: 524.8 FPS"></div>
    </div>
    <div class="bm-bar-val">385 → 525 FPS<small>BS=1 2.60 ms · BS=16 peak</small></div>
  </div>
  <div class="bm-bar-row">
    <div class="bm-bar-label">ViT-B/16<small>224×224 · FP16</small></div>
    <div class="bm-bar-track">
      <div class="bm-bar-seg seg-single" style="width: 12.0%" title="BS=1 single-stream: 215.7 FPS (4.63 ms)"></div>
      <div class="bm-bar-seg seg-batch" style="width: 6.1%" title="BS=16 × 2 Streams concurrent: 324.9 FPS"></div>
    </div>
    <div class="bm-bar-val">216 → 325 FPS<small>BS=1 4.63 ms · BS=16 peak</small></div>
  </div>
  <div class="bm-bar-row">
    <div class="bm-bar-label">YOLO11m-det<small>640×640 · INT8</small></div>
    <div class="bm-bar-track">
      <div class="bm-bar-seg seg-single" style="width: 7.3%" title="BS=1 single-stream: 130.1 FPS (7.69 ms)"></div>
      <div class="bm-bar-seg seg-batch" style="width: 1.2%" title="BS=8 × 2 Streams concurrent: 152.2 FPS"></div>
    </div>
    <div class="bm-bar-val">130 → 152 FPS<small>BS=1 7.69 ms · BS=8 peak</small></div>
  </div>
  <div class="bm-bar-row">
    <div class="bm-bar-label">Depth Anything V2 S<small>518×686 · FP16</small></div>
    <div class="bm-bar-track">
      <div class="bm-bar-seg seg-single" style="width: 2.7%" title="BS=1 single-stream: 47.5 FPS (21.05 ms)"></div>
      <div class="bm-bar-seg seg-batch" style="width: 0.4%" title="BS=4 × 2 Streams concurrent: 51.5 FPS"></div>
    </div>
    <div class="bm-bar-val">47.5 → 51.5 FPS<small>BS=1 21.1 ms · BS=4 peak</small></div>
  </div>
  <div class="bm-legend">
    <span class="bm-legend-item"><span class="bm-legend-dot seg-single"></span>Single-Stream Real-Time (BS=1, Lowest Latency)</span>
    <span class="bm-legend-item"><span class="bm-legend-dot seg-batch"></span>Multi-Stream Concurrent Gain (2 Streams + High Batch Peak)</span>
  </div>
</div>

| Model | Input Size | Precision | Single-Stream (`BS=1`) | Median Latency | Concurrent Peak (`2 Streams`) | Peak Power / Eff. |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| **ResNet-50** | `224×224` | GPU INT8 | **968.4 FPS** *(21.8 W)* | **1.03 ms** | **1792.2 FPS** *(`BS=16`)* | 27.9 W / **64.2 FPS/W** |
| **YOLOv8n-det** | `640×640` | GPU INT8 | **385.1 FPS** *(20.2 W)* | **2.60 ms** | **524.8 FPS** *(`BS=16`)* | 23.6 W / **22.2 FPS/W** |
| **ViT-B/16** | `224×224` | GPU FP16 | **215.7 FPS** *(29.0 W)* | **4.63 ms** | **324.9 FPS** *(`BS=16`)* | 33.9 W / **9.60 FPS/W** |
| **YOLO11m-det** | `640×640` | GPU INT8 | **130.1 FPS** *(23.5 W)* | **7.69 ms** | **152.2 FPS** *(`BS=8`)* | 26.5 W / **5.74 FPS/W** |
| **Depth Anything V2 Small** | `518×686` | GPU FP16 | **47.5 FPS** *(28.8 W)* | **21.05 ms** | **51.5 FPS** *(`BS=4`)* | 30.6 W / **1.68 FPS/W** |

> **Engineering Notes**:
> - **INT8 gains speed and cuts power**: Compared to FP16 at `BS=1`, INT8 accelerates ResNet-50 by **+49.4%** (`-3.2 W`) and YOLO11m-det by **+37.7%** (`-4.0 W`).
> - **Dual DLA offload**: Orin NX's two NVDLA v2.0 engines independently run **716 FPS ResNet-50** (`18.9 W`) or **373 FPS YOLOv8n** (`22.0 W`) while keeping the **GPU >98% idle** for concurrent depth estimation or foundation models.

---

## 2. LLM & VLM Benchmarks (`llama.cpp` GGUF `Q4_K_M`)

Measured with `llama.cpp b13171` (CUDA 13.2 `sm_87`, full GPU offload + FlashAttention, **GGUF `Q4_K_M`**). Text LLMs show the balanced **`n=512 → 256t`** context profile; Qwen3-VL-4B shows real **`448×448` image inference**.

<div class="bm-chart">
  <div class="bm-chart-title">Token Generation Speed (Decode tok/s, Higher Is Better)</div>
  <div class="bm-bar-row">
    <div class="bm-bar-label">Llama-3.2-3B<small>1.88 GiB · n=512</small></div>
    <div class="bm-bar-track"><div class="bm-bar-fill is-llm" style="width: 100%"></div></div>
    <div class="bm-bar-val">29.3 tok/s<small>TTFT 488 ms · 24.4 W</small></div>
  </div>
  <div class="bm-bar-row">
    <div class="bm-bar-label">Qwen3-VL-4B (Image)<small>2.33+0.78 GiB · 448²</small></div>
    <div class="bm-bar-track"><div class="bm-bar-fill is-vlm" style="width: 74.4%"></div></div>
    <div class="bm-bar-val">21.8 tok/s<small>TTFT 624 ms · 22.0 W</small></div>
  </div>
  <div class="bm-bar-row">
    <div class="bm-bar-label">Qwen3-4B<small>2.33 GiB · n=512</small></div>
    <div class="bm-bar-track"><div class="bm-bar-fill is-llm" style="width: 73.7%"></div></div>
    <div class="bm-bar-val">21.6 tok/s<small>TTFT 631 ms · 23.3 W</small></div>
  </div>
  <div class="bm-bar-row">
    <div class="bm-bar-label">Qwen3-8B<small>4.68 GiB · n=512</small></div>
    <div class="bm-bar-track"><div class="bm-bar-fill is-llm" style="width: 50.4%"></div></div>
    <div class="bm-bar-val">14.8 tok/s<small>TTFT 1128 ms · 26.3 W</small></div>
  </div>
</div>

| Model (GGUF Size) | Workload | Prefill (tok/s) | TTFT | Decode Speed | Board Power | Eff. Bandwidth |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| **Llama-3.2-3B-Instruct** (`1.88 GiB`) | LLM (`n=512 → 256t`) | **1048.3** | **488 ms** | **29.3 tok/s** | 24.4 W | 59.2 GB/s |
| **Qwen3-4B** (`2.33 GiB`) | LLM (`n=512 → 256t`) | **811.9** | **631 ms** | **21.6 tok/s** | 23.3 W | 54.0 GB/s |
| **Qwen3-8B** (`4.68 GiB`) | LLM (`n=512 → 256t`) | **453.8** | **1128 ms** | **14.8 tok/s** | 26.3 W | **74.3 GB/s** |
| **Qwen3-VL-4B-Instruct** (`2.33 + 0.78 GiB`) | VLM (`448×448` image) | — | **624 ms** *(steady 613 ms)* | **21.8 tok/s** | **22.0 W** | 54.5 GB/s |

> **Engineering Notes**:
> - **Qwen3-VL-4B image breakdown**: `268 ms` ViT vision encoding (`258 ms` steady-state) + `356 ms` multimodal prefill = **~0.61–0.62 s** end-to-end TTFT, followed by `21.8 tok/s` generation.
> - **High bandwidth & minimal context decay**: Qwen3-8B sustains **74.3–75.0 GB/s** effective memory bandwidth (**73.2%** of LPDDR5 peak). Across `n=128 → 1024`, decode speed drops by only **1.8%–3.2%**.

---

## 3. Embodied AI / VLA Benchmarks (Alpamayo 2 & OpenVLA-7B)

Measured with PyTorch 2.15 + CUDA 13.2 + `torchao` / Triton (Swap disabled, 15.23 GiB Linux-visible unified memory). Each model shows its balanced deployment configuration for 16GB Orin NX.

<div class="bm-chart">
  <div class="bm-chart-title">End-to-End Stage Latency Breakdown (ms, Lower Is Better)</div>
  <div class="bm-bar-row">
    <div class="bm-bar-label">Alpamayo2-Edge<small>W8A8 · 8-frame · 10-step</small></div>
    <div class="bm-bar-track">
      <div class="bm-bar-seg seg-pre" style="width: 2.3%" title="Pack 35.2 ms"></div>
      <div class="bm-bar-seg seg-sample" style="width: 49.7%" title="GPU sample 753.9 ms"></div>
    </div>
    <div class="bm-bar-val">789.2 ms<small>1.27 Hz · 3.92 GiB</small></div>
  </div>
  <div class="bm-bar-row">
    <div class="bm-bar-label">OpenVLA-7B<small>W4A16 Triton · Zero-compile</small></div>
    <div class="bm-bar-track">
      <div class="bm-bar-seg seg-pre" style="width: 4.9%" title="Preprocess + Vision 74.9 ms"></div>
      <div class="bm-bar-seg seg-prefill" style="width: 43.0%" title="Prefill 276t 651.3 ms"></div>
      <div class="bm-bar-seg seg-decode" style="width: 52.1%" title="Decode 6t 789.3 ms"></div>
    </div>
    <div class="bm-bar-val">1515.6 ms<small>0.66 Hz · 5.38 GiB</small></div>
  </div>
  <div class="bm-legend">
    <span class="bm-legend-item"><span class="bm-legend-dot seg-pre"></span>Preprocess / Vision</span>
    <span class="bm-legend-item"><span class="bm-legend-dot seg-sample"></span>VLM + Diffusion (Alpamayo2)</span>
    <span class="bm-legend-item"><span class="bm-legend-dot seg-prefill"></span>Prefill 276t (OpenVLA)</span>
    <span class="bm-legend-item"><span class="bm-legend-dot seg-decode"></span>Decode 6t (OpenVLA)</span>
  </div>
</div>

| Model (Params) | Balanced Deployment Config | Task & Output | E2E Median Latency | Control Rate | Peak CUDA VRAM | Board Power | Accuracy Validation |
| --- | --- | --- | ---: | ---: | ---: | ---: | --- |
| **Alpamayo2-Edge-Robotics** (`2.63B`) | `W8A8 VLM` + `fast_sdpa` + `compile` (8-frame sliding cache / 10-step) | `416×576` robot navigation (**8×3 waypoints**) | **789.2 ms** | **1.27 Hz** *(10.1 wp/s)* | **3.92 GiB** | 24.8 W | Mean XY drift vs BF16 only **0.106 cm** |
| **OpenVLA-7B** (`7.54B`) | `W4A16 Triton` (layer-wise streaming quant, zero compile) | `224×224` manipulation (**7-DoF actions**) | **1515.6 ms** | **0.66 Hz** | **5.38 GiB** | 25.6 W | All 7 action tokens pass valid bin check |

> **Engineering Notes**:
> - **Alpamayo2 speedup & VRAM savings**: Quantizing only the VLM language layers to `W8A8` (keeping Vision & Action Expert in BF16) achieves **2.36×** speedup over BF16 eager (`1863 → 789 ms`) and cuts CUDA VRAM by **24.6%** (`5.20 → 3.92 GiB`). Single-frame cold inference reaches **2.45 Hz** (`408 ms`), and 8-frame 5-step diffusion reaches **1.48 Hz** (`677 ms`, `0.252 cm` drift).
> - **OpenVLA-7B memory & precision trade-off**: Unquantized BF16 (`14.05 GiB`) OOMs on 16GB Orin NX. `W4A16 Triton` delivers the lowest latency (`1.52 s`) and lowest CUDA footprint (`5.38 GiB`, leaving ample headroom for cameras/ROS2). For tighter action precision, `W8A8 cuBLAS` runs at `0.54 Hz` (`1859 ms`, `8.23 GiB`, normalized L1 diff `0.0409` vs W8A16).

---

## 4. Reference Deployment Recipes

| Use Case | Recommended Model Stack | Measured Orin NX 16GB Super Capability |
| --- | --- | --- |
| **3D Robotics Perception & Avoidance** | Depth Anything V2 Small (FP16) + Dual DLA YOLOv8n (INT8) | Concurrent **47.5 FPS** (`21 ms`) depth on GPU + **373 FPS** detection on Dual DLA |
| **Multi-Stream Industrial Vision / QA** | YOLOv8n / YOLO11m (TRT INT8) + Dual DLA ResNet-50 | YOLO11m at `7.69 ms` (**130 FPS**), YOLOv8n at `2.60 ms` (**385 FPS**), plus **716 FPS** Dual DLA classification |
| **Embodied Navigation / Planning (VLA)** | Alpamayo2-Edge-Robotics (`W8A8 VLM + compile`) | **1.27 Hz** 8-frame closed-loop (8 waypoints/step), **3.92 GiB** CUDA, ideal for high-level planning + fast low-level controller |
| **Desktop Manipulation VLA (Prototyping)** | OpenVLA-7B (`W4A16 Triton` / `W8A8 cuBLAS`) | **0.54–0.66 Hz** 7-DoF control at **5.38 GiB** VRAM (`W4A16`), suitable for quasi-static grasping & prototyping |
| **Edge Voice / Text Assistant** | Llama-3.2-3B / Qwen3-4B / Qwen3-8B (`Q4_K_M`) | **29.3 tok/s** (3B), **21.6 tok/s** (4B), **14.8 tok/s** (8B) with minimal decay up to 1K context |
| **Edge Visual Understanding (VLM)** | Qwen3-VL-4B-Instruct (`Q4_K_M` + `mmproj-F16`) | **~0.61 s** image TTFT (`448×448`) and **21.8 tok/s** output at **~22 W** total board power |

---

## 5. Test Baseline & Full Dataset Download

::: details Full Hardware & Software Test Baseline
| Parameter | Vision / LLM / VLM Environment | VLA (Alpamayo 2 / OpenVLA-7B) Environment |
| --- | --- | --- |
| **Module** | NVIDIA Jetson Orin NX 16GB Super (P3768 carrier) | Same (15.23 GiB Linux-visible unified memory, Swap off) |
| **Accelerators** | Ampere GA10B (1024 CUDA / 32 Tensor Cores) + 2× NVDLA v2.0 | Same |
| **Clocks & Power** | `MAXN_SUPER` + `jetson_clocks --fan` (PWM=255): CPU `1.984 GHz`, GPU `1.173 GHz`, EMC `3.199 GHz`, Dual DLA `1.229 GHz` | Same |
| **Memory** | 16 GB LPDDR5 (128-bit @ 3.199 GHz), **102.4 GB/s** peak | Same |
| **OS & SDK** | JetPack **7.2.2** (L4T `R39.2.1` / Linux `6.8.12-1021-tegra`), CUDA **13.2** | Same |
| **Frameworks** | TensorRT **11.4.1.31** (Strongly Typed) / `llama.cpp b13171` (CUDA 13.2 `sm_87`) | PyTorch **2.15.0+cu132**, Transformers **5.17.0**, torchao **0.18.0**, Triton **3.9.0** |
| **Power Metering** | Onboard `ina3221` 10 Hz `VDD_IN` (idle `7.97–8.28 W` locked/full fan) | Onboard `ina3221` 10 Hz `VDD_IN` (idle `7.72–7.80 W` locked/full fan) |
:::

<div class="bm-download-box">
  <div>
    <div class="bm-download-title">Full Multi-Profile Benchmark Workbook (Excel)</div>
    <div class="bm-download-desc">Includes all 47 tested configurations across the 11 models (high-batch peak throughput, Dual DLA, 128–1024 contexts, P95/P99 latency, per-rail power, and thermal logs).</div>
  </div>
  <a class="dl-btn is-primary" href="https://www.linkzeelabs.com/wiki-new/downloads/benchmarks/orin_nx_ai_models_benchmark.xlsx" target="_blank" rel="noopener">⬇ Download Full Excel (.xlsx)</a>
</div>

## Next Steps

- Compare carrier boards and 40W SUPER support: [Product Comparison](/en/products/compare)
- Review Orin NX module specs and thermal/power guidelines: [Orin NX Series Overview](/en/orin-nx-series/intro)
- Deploy inference engines on Jetson: [TensorRT Acceleration](/en/orin-nano-series/tensorrt) · [Install & Use Ollama](/en/orin-nano-series/ollama)
