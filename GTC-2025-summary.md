以下是整理後的演講內容重點-by ChatGPT

---

### **NVIDIA GTC 2025 – AI 計算革命**
#### **演講者：NVIDIA 創辦人兼 CEO 黃仁勳**

#### **1. AI 變革：從 GeForce 到 Blackwell**
- 25 年前，NVIDIA 推出 GeForce，如今 GeForce 5090（Blackwell 架構）全球熱銷。
- 5090 相較 4090：
  - 體積減少 30%
  - 能量效率提升 30%
  - AI 強化的繪圖技術：每計算 1 個像素，AI 預測額外 15 個像素。

#### **2. AI 計算模式的演進**
- **過去：檢索式計算（Retrieval Computing）**
  - 先建立內容，存儲後根據需求調用。
- **現在：生成式計算（Generative Computing）**
  - AI 根據理解即時生成內容，並能檢索資訊來增強回答。
- **未來：Agentic AI（具主動性的 AI）**
  - 具備**推理（Reasoning）**與**規劃（Planning）**能力，能自主學習與執行任務。

#### **3. AI 推理需求成長 100 倍**
- **AI 計算需求呈指數增長**
  - 推理（Inference）所需的計算量是去年預測的 **100 倍**。
  - AI 需進行**逐步推理（Chain of Thought）**，每步產生大量 token，計算量劇增。
  - AI 訓練方式轉向 **自我強化學習（Reinforcement Learning）**，需要**數兆級 token**。

#### **4. NVIDIA Blackwell：AI 超級電腦**
- **Blackwell 架構**
  - 8 顆 GPU，內建 NVLink 8 互連技術。
  - FP8 精度帶來巨大效能提升。
  - 透過 **FP4（4-bit floating point）** 進一步提升能效。
  - **相較 Hopper 架構，推理效能提升 40 倍。**
- **Blackwell AI 工廠**
  - **1 ExaFLOPS（百萬兆次運算）**級 AI 超算。
  - 內部 **NVLink 72 互連**，確保 GPU 間高速通訊。
  - **記憶體頻寬 570 TB/s**，比傳統架構快數十倍。
- **推理效能對比**
  - Hopper（H100）：每個用戶生成 **100 tokens/s**。
  - Blackwell（B200）：最多提升 **25 倍** 效能。
  - **在 1 兆 tokens/s 級別推理時，AI 工廠的收益與能源效率成為關鍵因素。**

#### **5. AI 工廠與運算基礎設施**
- **AI 工廠建設**
  - **1 Gigawatt AI 工廠** 需要 **5 億個元件**，超過 **20 萬英里** 光纖連接（等於地球到月球的距離）。
  - **NVIDIA Omniverse** 提供數字孿生（Digital Twin）模擬，減少施工錯誤，加速 AI 基礎建設。
- **推動 NVLink 72 架構**
  - **NVLink 72：單機架 120kW，擁有 600,000 個零件。**
  - AI 工廠內將**全面液冷**，提升能源效率。

#### **6. 生成 AI 的未來**
- AI 計算模式將從「檢索」變為「推理 + 生成」。
- **企業 IT 轉型**
  - **AI 進入邊緣設備（Edge AI）**，T-Mobile、Cisco 等公司將構建 AI RAN（無線電網）。
  - 企業將開始建立自己的「**AI 工廠**」，類似於過去數據中心的變革。

#### **7. NVIDIA Roadmap：未來 AI 計算架構**
- **2025（下半年）：Blackwell Ultra**
  - NVLink 72，運算力提升 1.5 倍，記憶體頻寬提升 2 倍。
- **2026：Vera Rubin 架構**
  - **NVLink 144，使用 HBM4 記憶體**，全新 Grace CPU，CX9 SmartNIC。
- **2027：Vera Rubin Ultra**
  - **NVLink 576，單機架 600kW**，可達 **15 ExaFLOPS** 運算能力。

#### **8. 矽光子技術（Silicon Photonics）**
- **NVIDIA 推出全球首款 1.6 Tbps 共封裝矽光子（CPO）技術**
  - **相較傳統光模組（30W / 1000美元）能耗降低 10 倍**。
  - 目標解決數據中心 **180MW 光通訊能耗瓶頸**。

---

NVIDIA GTC 2025 技術細節整理  

1. Blackwell 架構技術細節  
Blackwell GPU（B200）採用雙 GPU 設計（2 顆 GPU die），內建 NVLink 72 互連，單機架可擴展至 570 TB/s 記憶體頻寬，具備 FP8 計算精度以提升推理效能，並引入 FP4 量化技術以降低推理能耗。標準配置為 8 GPU 設計，透過 NVLink 8 互連。  

Blackwell Ultra 預計 2025 Q4 推出，搭載 NVLink 72 + FP4 進一步提升推理效能，記憶體容量增強 1.5 倍，相較 Hopper，推理效能提升 40 倍。  

Vera Rubin（2026）將導入 NVLink 144，記憶體頻寬翻倍，使用 HBM4 記憶體，搭載 CX9 SmartNIC 並整合全新 Grace CPU（效能提升 2 倍）。  

Vera Rubin Ultra（2027）將進一步升級至 NVLink 576，記憶體頻寬達 4.6 PB/s，推理效能相較 Blackwell 提升 15 倍，單機架功耗達 600kW，專為超大規模 AI 計算設計。  

2. AI 工廠架構（AI Factories）  
AI 工廠採用 NVLink 72 架構，使所有 GPU 共享記憶體頻寬（570 TB/s），降低推理計算延遲。Omniverse Blueprint 數字孿生模擬技術用於 AI 工廠建設，提升冷卻效率與網路拓撲最佳化。  

AI 工廠與傳統數據中心相比，Hopper AI 工廠（100MW）推理產能約 300M tokens/s，而 Blackwell AI 工廠（100MW）推理產能提升 25 倍，NVLink 72 與 FP4 進一步降低 AI 計算能耗。  

3. AI 推理加速技術  
Blackwell 架構在 AI 推理市場的需求預計 2027 年將超越 AI 訓練市場。Dynamo 推理最佳化技術可自動調整 NVLink 72 記憶體分配，並實現動態資源調度（Prefill + Decode 分離），使推理效能相較 Hopper 提升 40 倍。  

FP4（4-bit Floating Point）技術能效比 FP8 更高，推理效能增長 25 倍，有效降低資料中心功耗。AI 推理架構透過 Tensor Parallel、Expert Parallel 與 Pipeline Parallel 組合方式，提升大模型推理速度與計算效率。  

4. 矽光子技術（Silicon Photonics）  
NVIDIA 推出全球首款 1.6 Tbps 矽光子 CPO（Co-Packaged Optics），搭載微環諧振調變器（MRM），比傳統 Alexander 矽光子技術更節能，能耗降低 10 倍，解決 AI 數據中心 180MW 光通訊瓶頸。  

NVIDIA CX9 SmartNIC 整合矽光子技術，支援 800G Ethernet，降低 AI 工廠內部數據傳輸功耗，進一步提升 AI 計算與數據交換效率。  

5. AI 計算市場影響  
AI 晶片市場規模在 2024 年約為 650 億美元，預計 2027 年增長至 1500 億美元，年均增長率（CAGR）約 35%。AI 訓練市場雖然仍在成長，但推理市場 2027 年將超越訓練市場，市場規模預計達 800 億美元。  

6. 投資與技術結論  
Blackwell GPU 在 AI 推理市場領先，推理效能相較 Hopper 提升 40 倍。NVLink 72 架構降低 AI 工廠推理延遲，矽光子技術（1.6 Tbps CPO）有效解決 AI 數據中心能耗問題。AI 工廠技術提升使企業 IT 預算逐漸轉向 AI 領域。  

預計 2027 年 AI 推理市場將超越 AI 訓練市場，推動 AI 伺服器需求增長。NVIDIA 在 AI 推理、AI 工廠與矽光子技術領域的技術領先地位明確，未來 3-5 年內仍將主導 AI 計算市場。


