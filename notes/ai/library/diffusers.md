---
title: diffusers（Hugging Face の画像生成ライブラリ）
date: 2026-12-09
category: AI
topic: ライブラリ
tags: [ai, huggingface, diffusers, diffusion, image-generation]
summary: diffusers は transformers の画像生成版。拡散モデルの画像生成パイプラインと、LoRA などの公式学習スクリプトを提供する
---

## 概要

diffusers は、transformers の画像生成版にあたる Hugging Face 製の Python ライブラリ。拡散モデル（Diffusion モデル）で画像を生成するパイプラインと、追加学習のための公式の学習スクリプトを提供する。

## 画像を生成する

```
$ pip install diffusers transformers accelerate
```

```python
import torch
from diffusers import DiffusionPipeline

pipe = DiffusionPipeline.from_pretrained("<model_id>", torch_dtype=torch.float16)
pipe = pipe.to("cuda")

image = pipe(
    "a cat sitting on a desk, watercolor",
    num_inference_steps=30,  # ノイズを削る回数。多いほど丁寧だが遅い
    guidance_scale=7.0,      # プロンプトにどれだけ強く従わせるか
).images[0]
image.save("out.png")
```

`DiffusionPipeline` はモデルに合ったパイプラインのクラスを自動で選ぶ。

## 追加学習する

diffusers のリポジトリの `examples/` に、公式の学習スクリプトがある。

| スクリプト | 用途 |
|---|---|
| `examples/text_to_image/train_text_to_image_lora.py` | 画像と説明文の組で LoRA を学習 |
| `examples/dreambooth/train_dreambooth_lora.py` | 数枚の画像で特定の人物・物・画風を覚えさせる（DreamBooth） |

これらは accelerate で起動する。

```
$ accelerate launch train_text_to_image_lora.py \
    --pretrained_model_name_or_path=<model_id> \
    --train_data_dir=<data_dir> \
    --output_dir=<output_dir>
```

## 注意点

- 学習スクリプトは、インストールした diffusers と同じバージョンのものを使う。バージョンがずれると引数や内部の関数が合わずに動かない。
- 学習スクリプトごとに追加で必要なパッケージが `requirements.txt` にまとめられている。
