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

```
## 🧠 Transformer 推理流程示意 (nanoGPT 為例)

```python
# 假設輸入為 token ID（batch_size, T）
idx = ...  

# Step 1: 位置編碼
pos = torch.arange(0, idx.size(1), dtype=torch.long, device=idx.device)

# Step 2: Token + Position Embedding（形狀：B x T x n_embd）
tok_emb = self.wte(idx)         # Token embedding
pos_emb = self.wpe(pos)         # Positional embedding
x = self.transformer.drop(tok_emb + pos_emb)

# Step 3: 通過多層 Transformer Block
for block in self.transformer.h:
    x = block(x)

# Step 4: 最終 LayerNorm
x = self.transformer.ln_f(x)

# Step 5: 線性層輸出 logits（B, T, vocab_size）
logits = self.lm_head(x)

# Step 6: 若有目標 target，計算 cross-entropy loss
if targets is not None:
    loss = F.cross_entropy(logits.view(-1, logits.size(-1)), targets.view(-1), ignore_index=-1)
else:
    # 若為推理階段，只回傳最後一個位置的預測 logits
    logits = logits[:, [-1], :]
    loss = None

return logits, loss


```

---
## 自注意力中 Q, K, V 的生成
```python
# x 的形狀為 (B, T, n_embd)
# Step 1: 線性映射一次生成 Q, K, V（每個為 B x T x n_embd）
q, k, v = self.c_attn(x).split(self.n_embd, dim=2)

# Step 2: 重整為多頭注意力格式 (B, n_head, T, d_k)
q = q.view(B, T, n_head, d_k).transpose(1, 2)
k = k.view(B, T, n_head, d_k).transpose(1, 2)
v = v.view(B, T, n_head, d_k).transpose(1, 2)

# Step 3: 計算注意力分數 (B, n_head, T, T)
att = (q @ k.transpose(-2, -1)) / sqrt(d_k)
att = att.masked_fill(causal_mask == 0, -inf)
att = softmax(att, dim=-1)

# Step 4: 加權輸出 (B, n_head, T, d_k) → 合併 heads → (B, T, n_embd)
y = att @ v
y = y.transpose(1, 2).contiguous().view(B, T, n_embd)

# Step 5: Output projection + dropout
y = self.resid_dropout(self.c_proj(y))

return y
```