---
title: transformers（Hugging Face のモデル実行・学習ライブラリ）と Transformer の違い
date: 2026-12-09
category: AI
topic: ライブラリ
tags: [ai, huggingface, transformers, llm]
summary: Transformer はモデルの構造の名前、transformers はその系統のモデルをダウンロード・実行・学習できる Hugging Face 製の Python ライブラリ
---

## Transformer と transformers

| 名前 | 何か |
|---|---|
| Transformer | 現在の LLM の中身になっているモデルの構造（アーキテクチャ）の名前。アテンションと MLP の層を積み重ねたもの |
| transformers | Transformer 系のモデルを簡単にダウンロード・実行・学習できるようにした、Hugging Face 製の Python ライブラリ |

先頭が大文字で単数形なら構造、小文字で複数形ならライブラリ、と区別する。

## 使い方

Hugging Face Hub のモデル名（`<組織名>/<モデル名>`）を指定すると、重みとトークナイザーをダウンロードして読み込める。

```
$ pip install transformers accelerate
```

```python
from transformers import AutoTokenizer, AutoModelForCausalLM

model_id = "<model_id>"
tokenizer = AutoTokenizer.from_pretrained(model_id)
model = AutoModelForCausalLM.from_pretrained(model_id, device_map="auto")

inputs = tokenizer("今日は雨が", return_tensors="pt").to(model.device)
outputs = model.generate(**inputs, max_new_tokens=50)
print(tokenizer.decode(outputs[0], skip_special_tokens=True))
```

- `AutoModelForCausalLM` は「次のトークンを予測する」型（LLM）のモデルを読み込むクラス。用途ごとに `AutoModelForSequenceClassification`（分類）などがある。
- `device_map="auto"` は、モデルを GPU（足りなければ CPU）に自動で振り分ける。accelerate が必要。

## 注意点

- 中身は PyTorch で動いている。GPU を使うには PyTorch が CUDA 対応のビルドで入っている必要がある。
- ダウンロードしたモデルは `~/.cache/huggingface/` に保存される。大きいモデルはディスクを圧迫する。
- 利用規約への同意が必要なモデル（gated model）は、Hub で同意したうえで `huggingface-cli login`（新しい版では `hf auth login`）でトークンを登録しないと読み込めない。
- ファインチューニングでは、transformers でモデルを読み込み、peft（LoRA）や trl（学習ループ）と組み合わせて使う。
