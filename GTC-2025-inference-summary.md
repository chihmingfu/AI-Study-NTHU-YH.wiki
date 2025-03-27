# NVIDIA 在 AI 推論市場的最大優勢：彈性

## NVIDIA 面臨的挑戰

- 訓練（Training）與推論（Inference）需求不同：
  - 訓練：需要大量 GPU 串接與通訊，NVIDIA 擅長。
  - 推論：運算單純，適合使用 ASIC，如 Google TPU、AWS Inferentia。

- 兩大技術挑戰：
  - **Latency（延遲） vs Throughput（吞吐量）**
    - 延遲低：用戶體驗佳。
    - 吞吐高：資料中心成本效率高。
    - 無法兼得，需動態平衡。
  - **Prefill vs Decode**
    - Prefill 吃算力（Attention 運算）。
    - Decode 吃頻寬（KV cache 傳輸）。
    - 傳統 GPU 難以同時兼顧。

## NVIDIA 的解法：Dynamo 軟體庫

- 功能概覽：
  - **Dynamic Batching**：根據流量動態調整 batch size。
  - **Disaggregated Serving**：GPU 分工處理 prefill / decode。
  - **Smart Router**：避免重複計算 KV cache。
  - **Distributed KV Cache Manager**：動態移除冷門 KV cache，騰出 GPU 記憶體。

- 效益：
  - 開啟 Dynamo 可使處理量提升至 **30 倍**。
  - 自動優化 latency / throughput tradeoff。
  - 支援多種推論引擎（例如 TensorRT-LLM、vLLM、SkyPilot 等）。

## 硬體佈局與發展藍圖

- 最新機櫃架構：
  - GB200 → GP300 → Vera Rubin
  - 以 FP4 為主，提升推論效率。
  - GP300 比 GB200 增加 50% 記憶體與算力。
  - Vera Rubin 比 GP300 快 3 倍以上。

- Blackwell 相比 Hopper：
  - 在相同功耗下，throughput 提升 **25 倍**。
  - 示意圖中表現出不同 latency 設定下的 throughput 曲線。

## 關鍵優勢：彈性（Flexibility）

- GPU 是可編程架構（Programmable Architecture）：
  - 每顆 GPU 都是「homogeneously fungible」：可依需求分工協作。
  - 支援訓練與推論雙需求、不同 workload 動態調整。
  - 不同於 ASIC，能因應多樣應用場景與彈性需求。

- 黃仁勳總結語：
  > "You want a programmable architecture that is homogeneously fungible, as fungible as possible, because workload changes so dramatically across the entire frontier."

