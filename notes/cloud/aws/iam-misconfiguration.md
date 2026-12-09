---
title: AWS IAM の設定不備（認証情報の被害範囲は付いた権限で決まる）
date: 2026-12-05
category: Cloud
topic: AWS
tags: [cloud, aws, iam, privilege-escalation]
summary: AWS で盗んだ認証情報で何ができるかは IAM の権限しだい。権限が広すぎたり、自分の権限を広げられる権限を持っていたりすると、小さな侵入がアカウント全体の侵害になる
---

## 概要

IAM（Identity and Access Management）は、AWS で「誰が（ユーザー・ロール）、どのリソースに、どの操作をできるか」をポリシーで決める仕組み。

AWS への攻撃では、IMDS、Lambda の環境変数、漏れたアクセスキーなどから認証情報を手に入れても、できることはその認証情報に付いた IAM の権限の範囲に限られる。逆に言えば、IAM の設定が雑だと、どの入口から入っても被害が大きくなる。

## よくある不備

- 権限が広すぎる: EC2 や Lambda のロールに `AdministratorAccess` が付いている、ポリシーが `"Action": "*"`、`"Resource": "*"` になっている。
- 自分の権限を広げられる権限を持っている（権限昇格）。
  - `iam:CreatePolicyVersion`: 自分に付いたポリシーの新しい版を作り、管理者権限に書き換えられる。
  - `iam:AttachUserPolicy` / `iam:PutUserPolicy`: 自分に任意のポリシーを付けられる。
  - `iam:PassRole` と `lambda:CreateFunction`・`lambda:InvokeFunction`: 強いロールを付けた Lambda 関数を作って実行し、そのロールの権限で操作できる。

## コマンド

```
# 今の認証情報が誰か
$ aws sts get-caller-identity

# ユーザー・ロールに付いたポリシーを確認
$ aws iam list-attached-user-policies --user-name <user_name>
$ aws iam list-user-policies --user-name <user_name>
$ aws iam list-attached-role-policies --role-name <role_name>

# 管理ポリシーの中身を見る（DefaultVersionId を確認してから取得）
$ aws iam get-policy --policy-arn <policy_arn>
$ aws iam get-policy-version --policy-arn <policy_arn> --version-id <version_id>
```

権限の列挙と権限昇格の経路探しは Pacu でまとめて実行できる。

## 注意点

- IAM の読み取り権限がないと、自分のポリシーを見られない。その場合は、実際に API を呼んでみて通るかどうかで権限を推測する。
