---
title: .com 拡張子の実行ファイル
date: 2026-12-17
category: Windows
topic: 実行ファイル
tags: [windows, executable, ms-dos, pathext]
summary: .com は MS-DOS の時代からある実行ファイルの拡張子。今の Windows では中身が PE 形式のものも多く、拡張子を省くと .exe より先に実行される
---

## 概要

`.com` は実行ファイルの拡張子の一つで、MS-DOS の時代からある。元の COM 形式はヘッダーを持たない機械語の並びで、メモリの 1 つのセグメント（64KB）にそのまま読み込まれ、オフセット `0x100` から実行される。そのためサイズは 64KB 未満に限られる。

## 今の Windows での扱い

- Windows は拡張子ではなく中身でファイルの形式を判断する。先頭が `MZ` なら、拡張子が `.com` でも `.exe` と同じ PE 形式の実行ファイルとして起動する。Windows に付属する `more.com`、`tree.com`、`chcp.com` なども中身は PE 形式。
- 本来の 16 ビットの COM プログラムは、64 ビット版の Windows では動かない（16 ビットのプログラムを動かす NTVDM がない）。

## 注意点

- 環境変数 `PATHEXT` の既定値は `.COM;.EXE;.BAT;.CMD;.VBS;.VBE;.JS;.JSE;.WSF;.WSH;.MSC` で、`.COM` が `.EXE` より先にある。拡張子を省いてコマンドを打つと、同じフォルダに `<name>.com` と `<name>.exe` があれば `.com` の方が実行される。
- `<name>.com` というファイル名は、ドメイン名（`example.com`）と見分けにくい。ログやメールに出てきたときは、ファイル名なのか URL なのかを確かめる。
