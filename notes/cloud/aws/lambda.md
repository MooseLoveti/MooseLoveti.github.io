---
title: AWS Lambda（サーバーレスの関数実行）と実行ロールの認証情報
date: 2026-12-05
category: Cloud
topic: AWS
tags: [cloud, aws, lambda, serverless]
summary: Lambda はサーバーを管理せず、必要なときだけコードを実行するサービス。実行ロールの一時認証情報が環境変数に入っているので、関数内でコードを実行できれば盗める
---

## 概要

AWS Lambda は、サーバーを自分で管理せずに、必要なタイミング（API へのリクエスト、S3 へのファイル追加など）でプログラムを実行できるサービス。コードを「関数」として登録しておくと、呼ばれたときだけ実行環境が用意されて動く。

関数には「実行ロール」という IAM ロールが付き、関数はその権限で AWS の他のサービスを操作する。

## 攻撃での見どころ

- 関数の中では、実行ロールの一時認証情報が環境変数 `AWS_ACCESS_KEY_ID`、`AWS_SECRET_ACCESS_KEY`、`AWS_SESSION_TOKEN` に入っている。関数にコマンドインジェクションなどがあれば、`env` や `/proc/self/environ` を読むだけで取れる（EC2 と違い IMDS は使わない）。
- 関数の設定の環境変数に、API キーやデータベースのパスワードが直接書かれていることがある。
- 関数の一覧・取得の権限があれば、関数のコードをダウンロードして読める。

## コマンド

```
# 関数の一覧（環境変数の設定も含めて表示される）
$ aws lambda list-functions

# 関数の詳細。Code.Location の URL からコードの zip を取得できる
$ aws lambda get-function --function-name <function_name>

# 関数を実行する
$ aws lambda invoke --function-name <function_name> out.json
```
