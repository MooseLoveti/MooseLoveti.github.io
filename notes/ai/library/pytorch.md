---
title: PyTorch（AI 開発の土台になる Python フレームワーク）
date: 2026-12-09
category: AI
topic: ライブラリ
tags: [ai, pytorch, python, gpu]
summary: PyTorch は GPU を使った数値計算（テンソル演算）と自動微分、モデルの部品をまとめて提供するフレームワーク。transformers などのライブラリはこの上で動く
---

## 概要

PyTorch（パイトーチ）は、Meta が開発した AI 開発用の Python フレームワーク。現在は Linux Foundation 傘下の PyTorch Foundation が管理している。次の土台をまとめて提供する。

- テンソル（多次元配列）の計算を GPU で行う機能（NVIDIA の GPU では CUDA 経由）
- 自動微分（損失から各パラメータの勾配を自動で計算する。誤差逆伝播法）
- 層・損失関数・最適化手法（Adam など）といったモデルの部品

Hugging Face の transformers、diffusers、peft、trl などは PyTorch の上に作られている。

## 基本の書き方

```python
import torch

# GPU が使えるか
print(torch.cuda.is_available())

# テンソルを GPU 上に作る
x = torch.randn(3, 4, device="cuda")

# モデルを GPU に載せる
model = model.to("cuda")
```

学習の 1 ステップは次の形になる（勾配降下法を 1 回進める）。

```python
optimizer = torch.optim.AdamW(model.parameters(), lr=1e-4)

loss = loss_fn(model(inputs), labels)  # 予測して損失を計算
loss.backward()                        # 勾配を計算
optimizer.step()                       # 重みを更新
optimizer.zero_grad()                  # 勾配をリセット（しないと次のステップに足し込まれる）
```

## 注意点

- `pip install torch` で入るビルドが、手元の GPU・CUDA に合っているとは限らない。PyTorch の公式サイトのインストール手順で、OS と CUDA のバージョンを選んで出てくるコマンドを使う。
- テンソルとモデルが CPU と GPU に分かれていると `Expected all tensors to be on the same device` のエラーになる。両方を同じデバイスに載せる。
