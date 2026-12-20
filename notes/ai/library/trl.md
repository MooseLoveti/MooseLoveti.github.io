---
title: trl（LLM の追加学習ループを実行するライブラリ）と SFTTrainer
date: 2026-12-09
category: AI
topic: ライブラリ
tags: [ai, huggingface, trl, fine-tuning, llm]
summary: trl は SFT や DPO などの LLM の追加学習を、Trainer に渡すだけで回せる Hugging Face 製のライブラリ。会話形式のデータを SFTTrainer に渡すのが基本
---

## 概要

trl（Transformer Reinforcement Learning）は、LLM の追加学習の学習ループ（データを流して損失を計算し、重みを更新する繰り返し）を実行するための Hugging Face 製のライブラリ。自分で PyTorch の学習ループを書かなくても、モデルとデータセットを Trainer に渡すだけで学習できる。

| Trainer | 学習の種類 |
|---|---|
| `SFTTrainer` | SFT（教師ありファインチューニング）。入力と、それに対する理想の応答の組を学習させる |
| `DPOTrainer` | DPO。同じ入力に対する「良い応答」と「悪い応答」の組から、好ましい応答の傾向を学習させる |
| `GRPOTrainer` | 強化学習の一種。報酬関数の点数が高くなるように学習させる |

口調や出力の形式を変えたいだけなら、まず SFT を使う。

## SFT の例

データは 1 行 1 件の JSONL で、会話形式（`messages`）にする。

```json
{"messages": [{"role": "user", "content": "自己紹介して"}, {"role": "assistant", "content": "ボクはアシスタントなのだ。よろしくなのだ。"}]}
```

```python
from datasets import load_dataset
from peft import LoraConfig
from trl import SFTConfig, SFTTrainer

dataset = load_dataset("json", data_files="train.jsonl", split="train")

trainer = SFTTrainer(
    model="<model_id>",               # モデル名か、読み込み済みのモデル
    train_dataset=dataset,
    args=SFTConfig(
        output_dir="<output_dir>",
        num_train_epochs=3,
        per_device_train_batch_size=2,
        learning_rate=2e-4,
    ),
    peft_config=LoraConfig(r=16, lora_alpha=32, task_type="CAUSAL_LM"),  # LoRA で学習する場合
)
trainer.train()
trainer.save_model("<output_dir>")
```

## 注意点

- 会話形式のデータは、モデルのチャットテンプレート（`<|user|>` などの区切りの付け方）に従って自動で 1 本の文字列に変換される。チャットテンプレートを持たないベースモデルでは、この変換がうまくいかないことがある。
- `peft_config` を渡すと LoRA で学習し、保存されるのはアダプターだけになる。渡さなければ全パラメータを更新する（フルファインチューニング）。
- 語尾や口調の変更のような単純なタスクは、少ないデータでも効果が出やすい。ただし件数が少ないのにエポック数を増やしすぎると、学習データの文をそのまま返すようになる（過学習）。
