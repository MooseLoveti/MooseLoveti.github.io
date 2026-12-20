---
title: ソフトウェアインベントリログ（SIL）
date: 2026-12-17
category: Windows
topic: Windows Server
tags: [windows, windows-server, sil, powershell]
summary: SIL は Windows Server の機能で、サーバーにインストールされているソフトウェアとその使われ方を定期的に集めて記録する
---

## 概要

ソフトウェアインベントリログ（Software Inventory Logging、SIL）は Windows Server の機能。そのサーバーにどんなソフトウェアがインストールされていて、どう使われているかを定期的に集めて記録する。本来は、組織内のサーバーのソフトウェア資産やライセンスを管理するためのもの。

## コマンド

PowerShell のコマンドレットで操作する。

```
# SIL が動いているかと、送信先の設定を確認する
PS> Get-SilLogging

# 定期的な記録を開始・停止する
PS> Start-SilLogging
PS> Stop-SilLogging

# SIL が集める情報を、その場で表示する
PS> Get-SilComputer
PS> Get-SilSoftware
PS> Get-SilWindowsUpdate
```

## 注意点

- 既定では動いていない。`Start-SilLogging` で開始するまで、定期的な記録は行われない。
- 集めたデータは、`Set-SilLogging -TargetUri <URI>` で指定した集約用のサーバー（SIL Aggregator）へ送る仕組みになっている。
