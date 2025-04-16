# Transformer 架構總覽（以 nanoGPT 為例）

## 🎯 簡介
本頁說明 Transformer 在 nanoGPT 中的運作流程，從輸入文字到輸出預測 token 的步驟，並解釋每個模組的功能與對應程式實作。

---

## 🧭 模型推論流程總覽

```text
文字輸入
   ↓
Tokenizer 編碼成 token ID
   ↓
Token Embedding + Position Embedding
   ↓
多層 Transformer Block：
   - Causal Self-Attention
   - MLP 前饋網路
   - LayerNorm + 殘差連接
   ↓
最終 LayerNorm
   ↓
Linear → logits（vocab 大小的預測分數）
   ↓
[訓練] 計算 loss
[推理] 選擇下一個 token → 產生文字
