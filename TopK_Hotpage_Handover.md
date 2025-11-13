# Handover Document: Top-K Hot-Page Prediction Module
**Project Context:** Hot-Page Detection and Rendering Service Optimization  

---

## 1. Overview

The **Top-K Hot-Page Prediction Module** is a subsystem within the Hot-Page Detection framework designed to predict and rank the *K most frequently accessed memory pages* in real-time.  
Its primary goal is to maintain high prediction accuracy while minimizing computational overhead, thereby supporting adaptive caching and rendering services.

This module integrates analytical modeling, algorithmic optimization (based on Heavy-Keeper and Count-Min techniques), and benchmarking within a configurable experimental environment.

---

## 2. Objectives

1. Accurately predict the top-K hot pages within a dynamic memory access stream.  
2. Balance the trade-off between hit-rate improvement and hardware performance overhead.  
3. Provide a scalable framework compatible with different cache configurations (L1, L2, LLC).  
4. Enable cross-validation and visualization of prediction accuracy and cache coverage.

---

## 3. Technical Components

### 3.1 Core Algorithm
- **Base Algorithm:** Heavy-Keeper with Bloom Filter and Count-Min Sketch as baselines.  
- **Enhancements Implemented:**
  - Eliminated redundant hashing operations in address mapping.
  - Introduced **bucket-based frequency estimation** replacing heap-based ranking.
  - Added **frequency decay** mechanism for long-running trace adaptation.
  - Integrated **Top-K maintenance queue** with O(log K) insertion and eviction.
- **Complexity:**  
  - Time: ≈ O(1) per access (amortized)  
  - Space: O(n × w) – configurable by row count and bucket width.

### 3.2 Parameterization (In py scripts I have setup grid search for this)
- Configurable parameters:
  - Number of hash functions 
  - Buckets per row 
  - Top-K size 
  - Frequency decay rate 
  - baselines


### 3.3 Data Input
- **Synthetic trace generator:** Gaussian (normal) distribution–based memory access generator.  
- **Trace format:** There are 2 files required for simulation. One is the trace frequency table. Another is the sampled traces.
- The generator is implemented in Python (see ...) and supports reproducible seeds.

### 3.4 Evaluation & Metrics
- Evaluation scripts benchmark:
  - **Accuracy:** P(hit ∈ Top-K prediction)  
  - **Coverage:** Fraction of real hot pages captured by the model.  
  - **Latency & Overhead:** CPU time per access and memory footprint.
  - **Memory usage**
- Visualization is done in jupyter notebook.

---

## 4. Current Progress

- Completed implementation of Heavy-Keeper with Top-K queue maintenance.  
- Integrated baseline algorithms (Count-Min and Bloom Filter) for comparison.  
- Established experimental framework compatible with all detection variants.  
- Verified correctness on synthetic and real traces.  
- Documentation and parameter notes are available in `/docs/hotpage_notes.md`.

---

## 5. Known Issues / Limitations

1. The frequency decay mechanism can over-attenuate low-frequency pages in bursty workloads; may require adaptive decay adjustment.  
2. No GPU/NPU-level parallelization yet; CPU-only benchmarking environment.  
3. Benchmark traces are synthetic—real hardware traces may show different characteristics.
4. The implementation of `counter` in each bucket could be restricted to fewer bit representation.
---

## 6. Recommended Next Steps

1. **Adaptive Decay Policy:**  
   - Implement workload-aware decay rate tuning based on recent access variance.  

2. **Parallelization:**  
   - Investigate SIMD- or multithreaded updates to Heavy-Keeper counters.  
3. **Trace Diversity:**  
   - Add mixed workload traces (read/write ratios and burst access patterns).  
4. **Theoretical Extension:**  
   - Derive a formal bound on prediction error in terms of sampling rate and hash collisions.  

---

