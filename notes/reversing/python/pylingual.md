---
title: PyLingual（.pyc から .py のソースを復元する）
date: 2026-11-20
category: Reversing
topic: Python
tags: [reversing, python, pyc, decompiler, pylingual]
summary: PyLingual は Python のバイトコード（.pyc）をソースコードに戻すデコンパイラ。uncompyle6 などが対応していない新しいバージョンの Python でも使える
---

## 概要

`.pyc` は、Python がソースコードをコンパイルしたバイトコードのファイル。PyInstaller で `.exe` にまとめられたツールやマルウェアの中身もこれになっている。PyLingual は `.pyc` を `.py` のソースコードに戻すデコンパイラで、Web サービス（https://pylingual.io ）とオープンソースのツールとして公開されている。

バイトコードの形式は Python のバージョンごとに変わる。昔からある uncompyle6 や decompyle3 は Python 3.8 までしか対応していないので、それより新しいバージョンの `.pyc` では PyLingual を使う。PyLingual は機械学習のモデルでバイトコードをソースに変換し、出てきたソースを再コンパイルして元のバイトコードと一致するかを確かめている。

## 手順

1. PyInstaller で固めた `.exe` なら、pyinstxtractor で中の `.pyc` を取り出す。
2. `.pyc` の先頭のマジックナンバーで、どのバージョンの Python で作られたかを確認する。
3. PyLingual に `.pyc` を渡して復元する。

## コマンド

```
$ python pyinstxtractor.py <target.exe>     # <target.exe>_extracted/ に .pyc が展開される
$ xxd -l 16 <file.pyc>                       # 先頭 4 バイトがマジックナンバー（バージョンごとに違う 2 バイト + 0d 0a）
$ python3 -c "import importlib.util; print(importlib.util.MAGIC_NUMBER.hex())"   # 手元の Python のマジックナンバー（比較用）
```

復元結果が怪しいところは、同じバージョンの Python で逆アセンブルして元のバイトコードと見比べる（Python 3.7 以降の `.pyc` はヘッダーが 16 バイト）。

```python
import dis, marshal
with open("<file.pyc>", "rb") as f:
    f.seek(16)
    dis.dis(marshal.load(f))
```

## 注意点

- pyinstxtractor は、対象と同じバージョンの Python で動かさないと、PYZ アーカイブの中身（ライブラリ側の `.pyc`）を展開できない。
- Web 版はファイルをアップロードする。外部に出せないファイルは、ローカルでツールを動かす。
- 再コンパイルの結果が元と一致しなかった部分は、復元されたソースが元のコードと違う可能性がある。
