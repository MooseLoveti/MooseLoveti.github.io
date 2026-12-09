---
title: Pacu（AWS 環境のセキュリティテスト用フレームワーク）
date: 2026-12-05
category: Cloud
topic: AWS
tags: [cloud, aws, pacu, iam]
summary: Pacu は AWS 環境の攻撃・セキュリティテストを行う OSS のフレームワーク。手に入れた認証情報で、権限の列挙や権限昇格の経路探しをモジュールで実行する
---

## 概要

Pacu は、AWS 環境のセキュリティテスト（ペネトレーションテスト）を行うための OSS のフレームワーク（Rhino Security Labs 製）。手に入れた AWS の認証情報を登録し、権限の列挙、リソースの列挙、権限昇格の経路探しなどをモジュールとして実行できる。

## コマンド

```
$ pip3 install -U pacu
$ pacu
```

起動してセッションを作ったら、Pacu のプロンプトで次を実行する。

```
Pacu > set_keys                      # アクセスキーなどを登録
Pacu > import_keys <profile>         # AWS CLI のプロファイルから取り込む場合
Pacu > whoami                        # 登録した認証情報と、分かっている権限を表示
Pacu > ls                            # モジュールの一覧
Pacu > run iam__enum_permissions     # 自分の権限を列挙
Pacu > run iam__privesc_scan         # 権限昇格できる経路を探す
```

## 注意点

- 認証情報を手に入れたら、まず「その認証情報で何ができるか」を列挙するのが基本。AWS での被害の大きさは、IAM の権限設定で決まる。
- `iam__privesc_scan` が見つけるのは、IAM の設定不備（自分のポリシーを書き換えられる、強いロールを別のサービスに渡せる、など）を突く経路。
