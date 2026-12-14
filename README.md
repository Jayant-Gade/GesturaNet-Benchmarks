# GesturaNet — Public Runtime Performance Showcase

> **Notice:** This public repository contains **runtime compute performance benchmarks (CPU latency, FPS throughput, and model footprint) only**. Proprietary model source code, weights, firmware, dataset files, and accuracy evaluations are excluded.

---

## 1. Overview

**GesturaNet** is a real-time multimodal hand gesture recognition system combining standard **RGB** frames with **8×8 Time-of-Flight (ToF)** depth matrices, engineered for low-latency CPU execution on edge devices without requiring a discrete GPU.

---

## 2. Sequential CPU Inference Performance

All inference timings were measured sequentially (single-sample, batch size `1`, `224×224 RGB + 8×8 ToF`) on an **AMD Ryzen 7 7730U (8 Physical Cores / 16 Logical Threads, PyTorch 8 Threads)**.

| Model Variant | Parameter Count | Mean CPU Latency | Median Latency | P95 Latency | Sustained Throughput |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **GesturaNet Small (Edge)** | 1.68M | **16.33 ms** | 15.68 ms | 21.61 ms | **61.2 FPS** |
| **GesturaNet Large (Flagship)** | 3.98M | **27.24 ms** | 25.94 ms | 34.95 ms | **36.7 FPS** |

Both variants run faster than the **30 FPS real-time video budget (33.3 ms)** and the **15 Hz VL53L5CX ToF sensor period (66.7 ms)** on CPU alone.

![CPU Inference Latency & Throughput](figures/poster_cpu_performance_square.png)

---

## 3. Cross-Model CPU Latency Comparison

Comparison of mean single-frame CPU inference latency (ms) and throughput (FPS) against common vision and edge gesture baselines:

![Inference Latency & Throughput Comparison](figures/latency_horizontal_bar_chart.png)
