---
title: 通信の向きをログで見分ける（Sysmon の Initiated とセキュリティログの Direction）
date: 2026-12-17
category: Forensics
topic: Sysmon
tags: [forensics, sysmon, log-analysis, network]
summary: Sysmon のイベント ID 3 は Initiated、セキュリティログのイベント ID 5156 は Direction で、ログを記録した PC が通信を始めた側（外向き）か受けた側（内向き）かが分かる
---

## 概要

ネットワーク接続のログを見るときは、ログを記録した PC が自分から通信を始めた（外向き）のか、外から来た通信を受けた（内向き）のかを最初に確認する。Sysmon とセキュリティログでは、この情報の項目名と値の書き方が違う。

| ログ | イベント | 項目 | 外向き（自分から接続） | 内向き（接続を受けた） |
|---|---|---|---|---|
| Sysmon | イベント ID 3（Network connection） | `Initiated` | `true` | `false` |
| セキュリティログ | イベント ID 5156（WFP が接続を許可） | `Direction` | `%%14593`（Outbound） | `%%14592`（Inbound） |

`Initiated` は Sysmon 特有の項目。`Direction` は Sysmon ではなく、Windows のセキュリティログ（Windows フィルタリング プラットフォーム、WFP）のイベントの項目で、意味は同じ。

## 注意点

- `%%14592` のような値は、表示用の文字列を指す番号。イベントビューアーの「全般」タブでは文字列に変換されて表示されるが、XML 表示や EVTX を解析するツールの出力では番号のまま出る。
- 5156 は、監査ポリシーの「フィルタリング プラットフォームの接続の監査」を有効にしないと記録されない。WFP にブロックされた接続は、イベント ID 5157 として記録される。
