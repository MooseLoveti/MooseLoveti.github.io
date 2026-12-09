---
title: AGL（Automotive Grade Linux）
date: 2026-11-20
category: Automotive
topic: IVI
tags: [automotive, agl, ivi, linux]
summary: AGL は Linux Foundation のプロジェクトとして開発されている、車載向けのオープンソースの Linux ベースのプラットフォーム。主にカーナビなどの IVI に使われる
---

## 概要

AGL（Automotive Grade Linux）は、Linux Foundation のプロジェクトとして開発されている、車載システム向けのオープンソースの Linux ベースのプラットフォーム。カーナビ専用の OS というより、IVI（In-Vehicle Infotainment：カーナビ、オーディオ、車載ディスプレイなどの情報系システム）を中心に、メーターやテレマティクス（車の外との通信機能）にも使える共通の土台として作られている。Yocto Project でビルドする組み込み Linux になっている。

## 攻撃の観点

- IVI は Bluetooth、Wi-Fi、USB、携帯回線など外部との接点が多く、車への入口になりやすい。
- 中身は Linux なので、Linux の権限昇格や組み込み Linux の解析の知識がそのまま使える。
- IVI は CAN にもつながっていることがあり、IVI を乗っ取れると車内の ECU にメッセージを送れる場合がある（「CAN（車の中の ECU 同士をつなぐネットワーク）」のノート）。
