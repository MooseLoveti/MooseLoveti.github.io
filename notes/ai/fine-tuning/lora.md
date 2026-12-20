---
title: LoRA（本体を固定して小さなアダプターだけ学習するファインチューニング）と peft
date: 2026-12-09
category: AI
topic: ファインチューニング
tags: [ai, fine-tuning, lora, qlora, peft]
summary: LoRA はモデル本体の重みを固定したまま、小さな低ランク行列（アダプター）だけを追加して学習する手法。Hugging Face の peft で使う
---

## 概要

LoRA（Low-Rank Adaptation、低ランク適応）は、モデル本体の巨大なパラメータは固定したまま、ごく小さなアダプターを追加して学習するファインチューニング手法。学習するパラメータが本体の 1% 未満になるので、フルファインチューニングよりずっと少ない VRAM で学習できる。

## 仕組み

重み行列 `W`（d × k）を直接更新する代わりに、2 つの細長い行列 `A`（r × k）と `B`（d × r）を足し、`A` と `B` だけを学習する。

```
W' = W + (α / r) × B A
（r: ランク。d・k よりずっと小さい 8〜64 程度）
```

- 例: d = k = 4096、r = 8 なら、`W` は約 1,677 万個、`A` と `B` は合わせて 8 × (4096 + 4096) = 65,536 個（約 0.4%）。
- `B` は 0 で初期化するので、学習開始時点では元のモデルとまったく同じ出力になる。
- 学習後は `B A` を `W` に足し込める（マージ）ので、推論が遅くなることはない。

QLoRA は、本体を 4 ビットに量子化して読み込んだうえで LoRA を学習する方法。本体の VRAM がさらに減る。

## peft で使う

peft は、モデル本体を固定したまま LoRA などの少数の追加パラメータだけを学習するための Hugging Face 製のライブラリ。

```python
from peft import LoraConfig, get_peft_model

config = LoraConfig(
    r=16,
    lora_alpha=32,
    lora_dropout=0.05,
    target_modules=["q_proj", "v_proj"],  # LoRA を付ける層（アテンションの Q・V など）
    task_type="CAUSAL_LM",
)
model = get_peft_model(model, config)   # model は transformers で読み込んだもの
model.print_trainable_parameters()      # 学習するパラメータの数と割合を表示

# 学習後（保存されるのはアダプターだけで、数十 MB 程度）
model.save_pretrained("<adapter_dir>")
```

```python
from peft import PeftModel

model = PeftModel.from_pretrained(base_model, "<adapter_dir>")  # 本体にアダプターを載せる
model = model.merge_and_unload()                               # 本体に足し込んで 1 つのモデルにする
```

## 注意点

- `target_modules` の層の名前はモデルの構造ごとに違う。`print(model)` で層の名前を確認してから指定する。
- アダプターは学習に使ったベースモデル専用。別のモデルには載せられない。
- 本体を固定するので、モデルが知らない知識を大量に覚えさせるより、口調・出力形式・特定のタスクへの適応のほうが向いている。
