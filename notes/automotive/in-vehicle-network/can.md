---
title: CAN（車の中の ECU 同士をつなぐネットワーク）
date: 2026-11-20
category: Automotive
topic: 車載ネットワーク
tags: [automotive, can, ecu, can-utils]
summary: CAN は車の中の ECU 同士がメッセージをやり取りするバス型のネットワーク規格。送信元の認証がないので、バスにつなげれば任意のメッセージを流せる
---

## 概要

ECU（Electronic Control Unit）は、エンジンやブレーキ、ドアロックなど、車の中の各システムを電子的に制御する小型のコンピュータ。1 台の車に数十個以上載っている。CAN（Controller Area Network）は、この ECU 同士が通信するためのネットワーク規格。

- 全 ECU が同じバス（配線）につながり、送られたメッセージは全員に届く。宛先・送信元のアドレスはない。
- 各メッセージには CAN ID（標準 11 ビット、拡張 29 ビット）が付いていて、ECU は自分に関係する ID のメッセージだけを処理する。ID が小さいほど優先度が高い。
- 1 フレームのデータは最大 8 バイト（拡張規格の CAN FD では最大 64 バイト）。

## 攻撃の観点

- CAN には認証も暗号化もないので、受け取った側は誰が送ったかを確かめられない。バスにつなげれば、他の ECU になりすましたメッセージを流せる。
- 物理的な入口は OBD-II ポート（運転席の足元にある診断用の端子。6 番ピンが CAN-H、14 番ピンが CAN-L）。カーナビなど外部と通信する ECU を乗っ取り、そこから CAN に送ると遠隔からの攻撃になる。
- 診断プロトコルの UDS も CAN の上で運ばれる（「UDS（自動車の診断プロトコル）」のノート）。

## コマンド（Linux の can-utils）

実機がなくても、仮想の CAN インターフェース（vcan）で練習できる。

```
$ sudo modprobe vcan
$ sudo ip link add dev vcan0 type vcan
$ sudo ip link set up vcan0
```

```
$ candump vcan0                    # 流れているフレームを表示する
$ cansniffer -c vcan0              # ID ごとに、値が変わったバイトを色付きで表示する
$ cansend vcan0 123#DEADBEEF       # ID 0x123 でデータ DE AD BE EF を送る
$ cangen vcan0                     # ランダムなフレームを流し続ける（テスト用）
```

USB-CAN アダプタで実際のバスにつなぐときは、ビットレートを合わせて起動する（500 kbps がよく使われる）。

```
$ sudo ip link set can0 up type can bitrate 500000
```

## 注意点

- どの ID がどの操作に当たるかは車種ごとに違い、公開されていない。`cansniffer` を見ながら操作（ドアロック、ウインカーなど）をして、値が変わる ID を探す。
- 正規の ECU も同じ ID を周期的に送っているので、偽のメッセージを 1 回送っただけでは、すぐに正規の値で上書きされることがある。
