---
title: ファインチューニングに使うツールの選び方
date: 2026-12-09
category: AI
topic: ファインチューニング
tags: [ai, fine-tuning, huggingface, unsloth, llama-factory]
summary: LLM なら transformers、画像なら diffusers を土台にし、計算資源が足りなければ Unsloth、GUI で済ませたければ LLaMA-Factory を使う
---

## 選び方

| 状況 | 使うもの |
|---|---|
| LLM を追加学習したい | transformers でモデルを読み込み、peft（LoRA）と trl（学習ループ）で学習 |
| 画像生成モデルを追加学習したい | diffusers の公式学習スクリプトを accelerate で起動 |
| 計算資源（VRAM）が心もとない | Unsloth で最適化・高速化し、4 ビット量子化 + LoRA（QLoRA）で学習 |
| コードを書かず GUI でやりたい | LLaMA-Factory |

## ライブラリの関係

```
PyTorch（GPU での計算・自動微分の土台）
 ├─ transformers（LLM などのモデルの読み込み・実行）
 ├─ diffusers（画像生成モデルの読み込み・実行・学習スクリプト）
 ├─ peft（LoRA などの少数のパラメータだけを学習）
 ├─ trl（SFT などの学習ループ）
 ├─ accelerate（GPU・混合精度の管理と学習の起動）
 └─ Unsloth（transformers・peft・trl での学習を高速・省メモリにする）
```

GPU 側では、PyTorch が CUDA を通して NVIDIA の GPU（CUDA コア・Tensor コア）を使う。

## LLaMA-Factory

LLaMA-Factory は、多数の LLM のファインチューニング（LoRA、QLoRA、フルファインチューニングなど）を Web の画面や設定ファイルから実行できるツール。

```
$ llamafactory-cli webui              # Web の画面を起動
$ llamafactory-cli train <config.yaml>  # 設定ファイルから学習
```

## 補足

- 各ライブラリの詳細は「PyTorch」「transformers」「diffusers」「trl」「accelerate」「Unsloth」「LoRA と peft」「フルファインチューニング」のノートを参照。
