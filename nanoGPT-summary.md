##整理流程
文字輸入
   ↓
Tokenizer 編碼成 token ID
   ↓
Token Embedding + Position Embedding
   ↓
多層 Transformer Block：
   - Self-Attention
   - MLP
   - LayerNorm + 殘差
   ↓
最後 LayerNorm
   ↓
Linear → logits（vocab 大小的分數）
   ↓
[訓練] 和 target 比較 → loss
[推理] 選擇下一個 token → 生成文字

##Self-Attention流程
輸入 x（token embeddings + position embeddings）
   ↓
Linear 投影一次生成 Q, K, V
   ↓
Q @ Kᵀ → 算出 attention score
   ↓
softmax → 注意力分布
   ↓
attention weights @ V → 得到新的資訊

