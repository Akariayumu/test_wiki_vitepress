---
title: AI 性能实测（Orin NX 16GB Super）
outline: deep
---

# AI 性能实测（Orin NX 16GB Super）

本页汇总 **NVIDIA Jetson Orin NX 16GB Super** 在 `MAXN_SUPER`（40W）满频模式下的 **11 个主流 AI 模型**实测数据，覆盖 **计算机视觉（5 款）**、**大语言 / 视觉语言模型（4 款）** 与 **具身智能 VLA（2 款）**。为便于选型对比，每个模型均筛选展示 **1 组性能、延迟、显存与精度最平衡的推荐部署配置**。

<div class="bm-env-strip">
  <span class="bm-env-pill"><strong>模组</strong>Orin NX 16GB Super (157 TOPS)</span>
  <span class="bm-env-pill"><strong>功耗模式</strong>MAXN_SUPER + 满风锁频</span>
  <span class="bm-env-pill"><strong>系统</strong>JetPack 7.2.2 (R39.2.1) / CUDA 13.2</span>
  <span class="bm-env-pill"><strong>推理栈</strong>TensorRT 11.4.1 · llama.cpp · PyTorch 2.15</span>
  <span class="bm-env-pill"><strong>功耗口径</strong>ina3221 整板 VDD_IN</span>
</div>

<div class="bm-kpi-grid">
  <div class="bm-kpi-card">
    <div class="bm-kpi-tag">视觉分类 · TensorRT INT8</div>
    <div class="bm-kpi-val">968 → 1792 FPS</div>
    <div class="bm-kpi-model">ResNet-50 (BS=1 / 并发 BS=16)</div>
    <div class="bm-kpi-sub">单帧 1.03 ms · 并发能效 64.2 FPS/W（双 DLA 716 FPS）</div>
  </div>
  <div class="bm-kpi-card">
    <div class="bm-kpi-tag">目标检测 · TensorRT INT8</div>
    <div class="bm-kpi-val">130 → 152 FPS</div>
    <div class="bm-kpi-model">YOLO11m-det (BS=1 / 并发 BS=8)</div>
    <div class="bm-kpi-sub">单帧 7.69 ms · YOLOv8n 385 → 525 FPS</div>
  </div>
  <div class="bm-kpi-card">
    <div class="bm-kpi-tag">单目深度 · TensorRT FP16</div>
    <div class="bm-kpi-val">47.5 → 51.5 FPS</div>
    <div class="bm-kpi-model">Depth Anything V2 Small</div>
    <div class="bm-kpi-sub">518×686 · 单帧 21.1 ms · BS=4 并发 30.6 W</div>
  </div>
  <div class="bm-kpi-card">
    <div class="bm-kpi-tag">端侧大模型 · GGUF Q4_K_M</div>
    <div class="bm-kpi-val">29.3 tok/s</div>
    <div class="bm-kpi-model">Llama-3.2-3B-Instruct</div>
    <div class="bm-kpi-sub">Qwen3-4B 21.6 tok/s · Qwen3-8B 14.8 tok/s</div>
  </div>
  <div class="bm-kpi-card">
    <div class="bm-kpi-tag">具身导航 VLA · W8A8 闭环</div>
    <div class="bm-kpi-val">1.27 Hz</div>
    <div class="bm-kpi-model">Alpamayo2-Edge (2.63B)</div>
    <div class="bm-kpi-sub">8 帧滑动缓存 789 ms · 仅 3.92 GiB 显存 · ΔXY 0.11 cm</div>
  </div>
  <div class="bm-kpi-card">
    <div class="bm-kpi-tag">机械臂 VLA · W4A16 Triton</div>
    <div class="bm-kpi-val">0.66 Hz</div>
    <div class="bm-kpi-model">OpenVLA-7B (7.54B)</div>
    <div class="bm-kpi-sub">端到端 1.52 s · 仅 5.38 GiB 显存 · 7-DoF 动作</div>
  </div>
</div>

::: tip 适用控元载板说明
本组数据基于公版兼容载板（P3768）在 `MAXN_SUPER`（40W）下实测，同样适用于控元科技支持 **Orin NX 40W SUPER 模式**的载板与套件：**[C1902 V2](/c1902v2/c1902v2)**、**[C1903](/c1903/c1903)**、**[C2401](/c2401/c2401)** 及 **[C1902（V1.1+）](/c1902/c1902)**（请搭配 `≥ 60W` 直流电源与主动散热）。详见 [产品选型对比](/products/compare)。
:::

---

## 1. 视觉模型实测（TensorRT 11.4.1）

5 款视觉模型均采用各自最优精度（CNN 类强类型 INT8，Transformer 类 FP16），同时展示 **`BS=1` 实时单流**（最低单帧延迟）与 **`2 Streams` 高 Batch 多流并发**（峰值吞吐）两档实测表现。

<div class="bm-chart">
  <div class="bm-chart-title">实时单流（BS=1）vs 多流并发峰值吞吐对比（FPS，越高越好）</div>
  <div class="bm-bar-row">
    <div class="bm-bar-label">ResNet-50<small>224×224 · INT8</small></div>
    <div class="bm-bar-track">
      <div class="bm-bar-seg seg-single" style="width: 54.0%" title="BS=1 单流: 968.4 FPS (1.03 ms)"></div>
      <div class="bm-bar-seg seg-batch" style="width: 46.0%" title="BS=16 × 2 Streams 并发: 1792.2 FPS"></div>
    </div>
    <div class="bm-bar-val">968 → 1792 FPS<small>BS=1 1.03 ms · BS=16 并发</small></div>
  </div>
  <div class="bm-bar-row">
    <div class="bm-bar-label">YOLOv8n-det<small>640×640 · INT8</small></div>
    <div class="bm-bar-track">
      <div class="bm-bar-seg seg-single" style="width: 21.5%" title="BS=1 单流: 385.1 FPS (2.60 ms)"></div>
      <div class="bm-bar-seg seg-batch" style="width: 7.8%" title="BS=16 × 2 Streams 并发: 524.8 FPS"></div>
    </div>
    <div class="bm-bar-val">385 → 525 FPS<small>BS=1 2.60 ms · BS=16 并发</small></div>
  </div>
  <div class="bm-bar-row">
    <div class="bm-bar-label">ViT-B/16<small>224×224 · FP16</small></div>
    <div class="bm-bar-track">
      <div class="bm-bar-seg seg-single" style="width: 12.0%" title="BS=1 单流: 215.7 FPS (4.63 ms)"></div>
      <div class="bm-bar-seg seg-batch" style="width: 6.1%" title="BS=16 × 2 Streams 并发: 324.9 FPS"></div>
    </div>
    <div class="bm-bar-val">216 → 325 FPS<small>BS=1 4.63 ms · BS=16 并发</small></div>
  </div>
  <div class="bm-bar-row">
    <div class="bm-bar-label">YOLO11m-det<small>640×640 · INT8</small></div>
    <div class="bm-bar-track">
      <div class="bm-bar-seg seg-single" style="width: 7.3%" title="BS=1 单流: 130.1 FPS (7.69 ms)"></div>
      <div class="bm-bar-seg seg-batch" style="width: 1.2%" title="BS=8 × 2 Streams 并发: 152.2 FPS"></div>
    </div>
    <div class="bm-bar-val">130 → 152 FPS<small>BS=1 7.69 ms · BS=8 并发</small></div>
  </div>
  <div class="bm-bar-row">
    <div class="bm-bar-label">Depth Anything V2 S<small>518×686 · FP16</small></div>
    <div class="bm-bar-track">
      <div class="bm-bar-seg seg-single" style="width: 2.7%" title="BS=1 单流: 47.5 FPS (21.05 ms)"></div>
      <div class="bm-bar-seg seg-batch" style="width: 0.4%" title="BS=4 × 2 Streams 并发: 51.5 FPS"></div>
    </div>
    <div class="bm-bar-val">47.5 → 51.5 FPS<small>BS=1 21.1 ms · BS=4 并发</small></div>
  </div>
  <div class="bm-legend">
    <span class="bm-legend-item"><span class="bm-legend-dot seg-single"></span>单流实时（BS=1，单帧最低延迟）</span>
    <span class="bm-legend-item"><span class="bm-legend-dot seg-batch"></span>多流并发增量（2 Streams + 高 Batch 峰值吞吐）</span>
  </div>
</div>

| 模型 | 输入尺寸 | 精度 | 单流实时 (`BS=1`) | 单帧延迟 | 并发峰值 (`2 Streams`) | 并发功耗 / 能效 |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| **ResNet-50** | `224×224` | GPU INT8 | **968.4 FPS** *(21.8 W)* | **1.03 ms** | **1792.2 FPS** *(`BS=16`)* | 27.9 W / **64.2 FPS/W** |
| **YOLOv8n-det** | `640×640` | GPU INT8 | **385.1 FPS** *(20.2 W)* | **2.60 ms** | **524.8 FPS** *(`BS=16`)* | 23.6 W / **22.2 FPS/W** |
| **ViT-B/16** | `224×224` | GPU FP16 | **215.7 FPS** *(29.0 W)* | **4.63 ms** | **324.9 FPS** *(`BS=16`)* | 33.9 W / **9.60 FPS/W** |
| **YOLO11m-det** | `640×640` | GPU INT8 | **130.1 FPS** *(23.5 W)* | **7.69 ms** | **152.2 FPS** *(`BS=8`)* | 26.5 W / **5.74 FPS/W** |
| **Depth Anything V2 Small** | `518×686` | GPU FP16 | **47.5 FPS** *(28.8 W)* | **21.05 ms** | **51.5 FPS** *(`BS=4`)* | 30.6 W / **1.68 FPS/W** |

> **工程补充**：
> - **INT8 提速且降耗**：相比同配置 FP16，ResNet-50 提速 **+49.4%** 且降耗 `3.2 W`，YOLO11m-det 提速 **+37.7%** 且降耗 `4.0 W`。
> - **双 DLA 异构卸载**：Orin NX 内置 2 颗 NVDLA v2.0，可在 **GPU 闲置率 >98%** 的情况下独立并行承担 **716 FPS ResNet-50**（整板 `18.9 W`）或 **373 FPS YOLOv8n**（整板 `22.0 W`），把 GPU 完整留给深度估计或大模型。

---

## 2. 大语言模型（LLM）与视觉语言模型（VLM）实测

基于 `llama.cpp b13171`（CUDA 13.2 `sm_87`，全层卸载 GPU + FlashAttention，权重 **GGUF `Q4_K_M`**）。纯文本模型统一取 **`n=512 → 256t`** 典型中等上下文档位；视觉语言模型取 **`448×448` 图像多模态推理**档位。

<div class="bm-chart">
  <div class="bm-chart-title">文本生成速度对比（Decode tok/s，越高越好）</div>
  <div class="bm-bar-row">
    <div class="bm-bar-label">Llama-3.2-3B<small>1.88 GiB · n=512</small></div>
    <div class="bm-bar-track"><div class="bm-bar-fill is-llm" style="width: 100%"></div></div>
    <div class="bm-bar-val">29.3 tok/s<small>TTFT 488 ms · 24.4 W</small></div>
  </div>
  <div class="bm-bar-row">
    <div class="bm-bar-label">Qwen3-VL-4B (图像)<small>2.33+0.78 GiB · 448²</small></div>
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

| 模型（GGUF 体积） | 类型 / 场景 | Prefill (tok/s) | 首字延迟 TTFT | Decode 速度 | 整板功耗 | 有效带宽 |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| **Llama-3.2-3B-Instruct** (`1.88 GiB`) | LLM (`n=512 → 256t`) | **1048.3** | **488 ms** | **29.3 tok/s** | 24.4 W | 59.2 GB/s |
| **Qwen3-4B** (`2.33 GiB`) | LLM (`n=512 → 256t`) | **811.9** | **631 ms** | **21.6 tok/s** | 23.3 W | 54.0 GB/s |
| **Qwen3-8B** (`4.68 GiB`) | LLM (`n=512 → 256t`) | **453.8** | **1128 ms** | **14.8 tok/s** | 26.3 W | **74.3 GB/s** |
| **Qwen3-VL-4B-Instruct** (`2.33 + 0.78 GiB`) | VLM（`448×448` 图像） | — | **624 ms** *(稳态 613 ms)* | **21.8 tok/s** | **22.0 W** | 54.5 GB/s |

> **工程补充**：
> - **Qwen3-VL-4B 图像推理拆分**：ViT 视觉编码 `268 ms`（稳态 `258 ms`）+ 多模态 Prefill `356 ms` = 约 **0.61–0.62 s** 出首字，随后以 `21.8 tok/s` 流畅输出。
> - **高带宽利用率与低衰减**：Qwen3-8B 实测有效带宽达 **74.3–75.0 GB/s**（达 LPDDR5 102.4 GB/s 理论峰值的 **73.2%**）；上下文从 `n=128` 增至 `n=1024` 时，四款模型 Decode 衰减仅 **1.8%–3.2%**。

---

## 3. 具身智能 VLA 模型实测（Alpamayo 2 & OpenVLA-7B）

基于 PyTorch 2.15 + CUDA 13.2 + `torchao` / Triton（关闭 Swap，15.23 GiB 可用统一内存）。两款模型分别展示各自在 16GB Orin NX 上兼顾**控制频率、显存余量与动作/轨迹精度**的推荐部署档位。

<div class="bm-chart">
  <div class="bm-chart-title">端到端分阶段延迟拆分（ms，越短越好）</div>
  <div class="bm-bar-row">
    <div class="bm-bar-label">Alpamayo2-Edge<small>W8A8 · 8帧缓存 · 10步</small></div>
    <div class="bm-bar-track">
      <div class="bm-bar-seg seg-pre" style="width: 2.3%" title="预处理 pack 35.2 ms"></div>
      <div class="bm-bar-seg seg-sample" style="width: 49.7%" title="GPU sample 753.9 ms"></div>
    </div>
    <div class="bm-bar-val">789.2 ms<small>1.27 Hz · 3.92 GiB</small></div>
  </div>
  <div class="bm-bar-row">
    <div class="bm-bar-label">OpenVLA-7B<small>W4A16 Triton · 零编译</small></div>
    <div class="bm-bar-track">
      <div class="bm-bar-seg seg-pre" style="width: 4.9%" title="预处理+视觉 74.9 ms"></div>
      <div class="bm-bar-seg seg-prefill" style="width: 43.0%" title="Prefill 276t 651.3 ms"></div>
      <div class="bm-bar-seg seg-decode" style="width: 52.1%" title="Decode 6t 789.3 ms"></div>
    </div>
    <div class="bm-bar-val">1515.6 ms<small>0.66 Hz · 5.38 GiB</small></div>
  </div>
  <div class="bm-legend">
    <span class="bm-legend-item"><span class="bm-legend-dot seg-pre"></span>预处理 / 视觉编码</span>
    <span class="bm-legend-item"><span class="bm-legend-dot seg-sample"></span>VLM + 扩散采样（Alpamayo2）</span>
    <span class="bm-legend-item"><span class="bm-legend-dot seg-prefill"></span>Prefill 276t（OpenVLA）</span>
    <span class="bm-legend-item"><span class="bm-legend-dot seg-decode"></span>Decode 6t（OpenVLA）</span>
  </div>
</div>

| 模型（参数量） | 推荐部署配置 | 任务与输出 | 端到端中位延迟 | 控制频率 | CUDA 峰值显存 | 整板功耗 | 精度校验 |
| --- | --- | --- | ---: | ---: | ---: | ---: | --- |
| **Alpamayo2-Edge-Robotics** (`2.63B`) | `W8A8 VLM` + `fast_sdpa` + `compile`（8 帧滑动缓存 / 10 步扩散） | `416×576` 导航轨迹（单次 **8×3 路径点**） | **789.2 ms** | **1.27 Hz** *(10.1 wp/s)* | **3.92 GiB** | 24.8 W | 相对 BF16 均值轨迹偏差仅 **0.106 cm** |
| **OpenVLA-7B** (`7.54B`) | `W4A16 Triton`（逐层流式量化，零编译） | `224×224` 机械臂策略（**7-DoF 动作**） | **1515.6 ms** | **0.66 Hz** | **5.38 GiB** | 25.6 W | 7 个输出 token 全部落入合法动作 bin |

> **工程补充**：
> - **Alpamayo2 提速与显存收益**：仅对 VLM 语言层启用 `W8A8`，视觉与 Action Expert 保持 BF16，相比原生 BF16 Eager 提速 **2.36×**（`1863 → 789 ms`）、显存降低 **24.6%**（`5.20 → 3.92 GiB`）；若需更高频率，单帧冷启可达 **2.45 Hz**（`408 ms`），8 帧 5 步扩散可达 **1.48 Hz**（`677 ms`，轨迹偏差 `0.252 cm`）。
> - **OpenVLA-7B 显存与精度权衡**：原生 BF16 权重达 `14.05 GiB` 会直接 OOM，必须采用 4/8-bit 逐层流式量化；`W4A16 Triton` 延迟最低且仅占 `5.38 GiB` CUDA 显存（为相机与 ROS2 留出充足余量）；若更看重动作数值精度，可选 `W8A8 cuBLAS`（`0.54 Hz / 1859 ms`，`8.23 GiB`，相对 W8A16 归一化 L1 差仅 `0.0409`）。

---

## 4. 典型应用落地参考

| 应用形态 | 推荐模型组合 | Orin NX 16GB Super 实测能力 |
| --- | --- | --- |
| **机器人 3D 感知与避障** | Depth Anything V2 Small (FP16) + Dual DLA YOLOv8n (INT8) | GPU **47.5 FPS**（`21 ms`）深度估计与双 DLA **373 FPS** 目标检测并行运行 |
| **多路高清视觉检测 / 质检** | YOLOv8n / YOLO11m (TRT INT8) + Dual DLA ResNet-50 | YOLO11m 单帧 `7.69 ms`（**130 FPS**）、YOLOv8n 单帧 `2.60 ms`（**385 FPS**），双 DLA 另担 **716 FPS** 分类 |
| **具身导航 / 轨迹规划（VLA）** | Alpamayo2-Edge-Robotics (`W8A8 VLM + compile`) | 8 帧闭环 **1.27 Hz**（单次输出 8 路径点），CUDA 仅 **3.92 GiB**，适配高层导航 + 下位机高速跟踪 |
| **端侧机械臂 VLA（原型验证）** | OpenVLA-7B (`W4A16 Triton` / `W8A8 cuBLAS`) | 7-DoF 控制 **0.54–0.66 Hz**，`W4A16` 显存仅 **5.38 GiB**，适合准静态抓取与桌面原型验证 |
| **端侧语音 / 文本智能助手** | Llama-3.2-3B / Qwen3-4B / Qwen3-8B (`Q4_K_M`) | 3B 约 **29.3 tok/s**、4B 约 **21.6 tok/s**、8B 约 **14.8 tok/s**，1K 上下文内几乎无衰减 |
| **端侧视觉理解（VLM）** | Qwen3-VL-4B-Instruct (`Q4_K_M` + `mmproj-F16`) | `448×448` 图像约 **0.61 s** 出首字、**21.8 tok/s** 流畅输出，整板功耗仅 **~22 W** |

---

## 5. 测试环境与完整数据下载

::: details 查看完整软硬件测试基线
| 配置项 | 视觉 / LLM / VLM 实测环境 | VLA（Alpamayo 2 / OpenVLA-7B）实测环境 |
| --- | --- | --- |
| **硬件模组** | NVIDIA Jetson Orin NX 16GB Super（P3768 载板） | 同左（15.23 GiB Linux 可见统一内存，Swap 关闭） |
| **AI 加速架构** | Ampere GA10B（1024 CUDA / 32 Tensor Cores）+ 2× NVDLA v2.0 | 同左 |
| **频率与功耗模式** | `MAXN_SUPER` + `jetson_clocks --fan`（PWM=255）：CPU `1.984 GHz` / GPU `1.173 GHz` / EMC `3.199 GHz` / Dual DLA `1.229 GHz` | 同左 |
| **内存与理论带宽** | 16 GB LPDDR5（128-bit @ 3.199 GHz），理论峰值 **102.4 GB/s** | 同左 |
| **系统与 SDK** | JetPack **7.2.2**（L4T `R39.2.1` / Linux `6.8.12-1021-tegra`）、CUDA **13.2** | 同左 |
| **推理框架** | TensorRT **11.4.1.31**（Strongly Typed）/ `llama.cpp b13171`（CUDA 13.2 `sm_87`） | PyTorch **2.15.0+cu132**、Transformers **5.17.0**、torchao **0.18.0**、Triton **3.9.0** |
| **功耗监测口径** | 板载 `ina3221` 10 Hz 采样整板 `VDD_IN`（锁频满风空载 `7.97–8.28 W`） | 板载 `ina3221` 10 Hz 采样整板 `VDD_IN`（锁频满风空载 `7.72–7.80 W`） |
:::

<div class="bm-download-box">
  <div>
    <div class="bm-download-title">完整全档位实测数据表（Excel）</div>
    <div class="bm-download-desc">包含全部 11 个模型的 47 组测试档位（含高 Batch 峰值吞吐、双 DLA、128–1024 上下文、P95/P99、分轨功耗与温度明细），方便方案评审与二次制图。</div>
  </div>
  <a class="dl-btn is-primary" href="https://www.linkzeelabs.com/wiki-new/downloads/benchmarks/orin_nx_ai_models_benchmark.xlsx" target="_blank" rel="noopener">⬇ 下载完整 Excel 数据 (.xlsx)</a>
</div>

## 下一步

- 查看各载板硬件规格与 40W SUPER 支持矩阵：[产品选型对比](/products/compare)
- 了解 Orin NX 模组规格与供电散热要求：[Orin NX 系列说明](/orin-nx-series/intro)
- 动手在 Jetson 上部署推理引擎：[TensorRT 加速](/orin-nano-series/tensorrt) · [安装使用 Ollama](/orin-nano-series/ollama)
