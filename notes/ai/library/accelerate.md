---
title: accelerate（GPU の設定と混合精度をまとめて管理する学習の起動ツール）
date: 2026-12-09
category: AI
topic: ライブラリ
tags: [ai, huggingface, accelerate, gpu, mixed-precision]
summary: accelerate は GPU の数や混合精度の設定をまとめて管理し、同じ学習スクリプトを 1 GPU でも複数 GPU でも起動できるようにする Hugging Face 製の実行ランチャー
---

## 概要

accelerate は、GPU の設定（使う GPU の数、分散学習の方式）や混合精度（FP16・BF16 で計算して速くする設定）をまとめて管理し、学習スクリプトを起動する Hugging Face 製の実行ランチャー。スクリプト側を書き換えずに、1 GPU・複数 GPU・CPU を切り替えられる。

diffusers の公式学習スクリプトなどは、accelerate で起動する前提で書かれている。

## コマンド

```
# 対話形式で環境を設定する（GPU の数、混合精度など）。設定はファイルに保存される
$ accelerate config

# 設定に従ってスクリプトを起動する
$ accelerate launch train.py --<option>=<value>

# 設定を上書きして起動する
$ accelerate launch --mixed_precision=bf16 --num_processes=2 train.py

# 今の環境と設定を表示する
$ accelerate env
```

## 自分のスクリプトで使う

PyTorch の学習ループに数行足すだけで対応できる。

```python
from accelerate import Accelerator

accelerator = Accelerator(mixed_precision="bf16")
model, optimizer, dataloader = accelerator.prepare(model, optimizer, dataloader)

for batch in dataloader:
    loss = model(**batch).loss
    accelerator.backward(loss)  # loss.backward() の代わり
    optimizer.step()
    optimizer.zero_grad()
```

`prepare` に渡したものは、デバイスへの配置や GPU 間の分配を accelerate が自動で行う。

## 注意点

- BF16 は比較的新しい GPU（NVIDIA なら Ampere 世代、RTX 30 シリーズ以降）でないと使えない。古い GPU では FP16 を選ぶ。
