---
title: Unsloth（LLM のファインチューニングを高速・省メモリにするライブラリ）
date: 2026-12-09
category: AI
topic: ライブラリ
tags: [ai, unsloth, fine-tuning, lora, llm]
summary: Unsloth は重い GPU 計算を独自に最適化し、LoRA・QLoRA でのファインチューニングを速く、少ない VRAM で回せるようにするライブラリ。Colab などの小さい GPU で使う
---

## 概要

Unsloth は、LLM のファインチューニングで重い GPU 計算の部分を独自に最適化した高速化ライブラリ。transformers・peft・trl の上で動き、同じ学習を速く、少ない VRAM で回せる。Google Colab の無料枠の GPU のような、計算資源が心もとない環境で使う。

## 使い方

モデルの読み込みと LoRA の設定を Unsloth の関数で行い、学習は trl の `SFTTrainer` に渡す。

```python
from unsloth import FastLanguageModel  # transformers・trl より先に import する

model, tokenizer = FastLanguageModel.from_pretrained(
    model_name="<model_id>",
    max_seq_length=2048,
    load_in_4bit=True,  # 本体を 4 ビットに量子化して読み込む（QLoRA）
)

model = FastLanguageModel.get_peft_model(
    model,
    r=16,
    lora_alpha=16,
    target_modules=["q_proj", "k_proj", "v_proj", "o_proj",
                    "gate_proj", "up_proj", "down_proj"],
)

# 以降は trl の SFTTrainer に model と tokenizer を渡して学習する
```

## 注意点

- `unsloth` は transformers や trl より先に import する。後から import すると最適化が適用されず、警告が出る。
- 主に NVIDIA の GPU が対象。
- Hugging Face Hub の `unsloth/` 配下に、あらかじめ 4 ビットに量子化したモデルが公開されている。これを指定するとダウンロードも読み込みも軽い。
