---
title: Amazon EBS（EC2 の仮想ディスク）とスナップショットからの読み取り
date: 2026-12-05
category: Cloud
topic: AWS
tags: [cloud, aws, ebs, ec2, snapshot]
summary: EBS は EC2 インスタンスにつなぐ仮想的な SSD・HDD。スナップショットが公開されていると、別のアカウントでボリュームに復元して中身を読める
---

## 概要

Amazon EBS（Elastic Block Store）は、EC2 インスタンス（仮想マシン）に接続して使う、仮想的な SSD・HDD（ブロックストレージ）。OS やデータが入るディスクそのもので、ある時点の中身を「スナップショット」として保存できる。S3 がファイル単位で HTTP 経由で読み書きするのに対し、EBS はインスタンスにディスクとしてつないでマウントして使う。

ディスクには設定ファイルや認証情報、データベースのファイルなどがそのまま入っているので、スナップショットを読めれば大量の情報が手に入る。

## 手順（公開されたスナップショットを読む）

1. 誰でも復元できる（公開されている）スナップショットを探す。
2. 自分のアカウントでボリュームに復元し、自分のインスタンスにつなぐ。
3. インスタンス内でマウントして中身を読む。

## コマンド

```
# 公開されているスナップショットを探す（所有者のアカウント ID で絞る）
$ aws ec2 describe-snapshots --restorable-by-user-ids all --owner-ids <account_id>

# 自分のアカウントでボリュームに復元し、インスタンスにつなぐ
$ aws ec2 create-volume --snapshot-id <snapshot_id> --availability-zone <az>
$ aws ec2 attach-volume --volume-id <volume_id> --instance-id <instance_id> --device /dev/sdf

# インスタンス内でマウントして読む
$ lsblk
$ sudo mount /dev/<device> /mnt
```

## 注意点

- ボリュームは同じアベイラビリティーゾーンのインスタンスにしかつなげない。`create-volume` ではつなぎたいインスタンスと同じ AZ を指定する。
- `--device` で指定した名前と、インスタンス内で見えるデバイス名（`nvme1n1` など）は一致しないことがある。`lsblk` で増えたディスクを確認してからマウントする。
