---
title: SKI インジェクション（証明書要求に他人の SKI を入れて発行させる）
date: 2026-12-05
category: Crypto
topic: PKI
tags: [crypto, pki, x509, certificate, ski]
summary: CA が要求に含まれる SKI をそのまま証明書に写すと、自分の公開鍵に他人の SKI が付いた正規の署名付き証明書ができ、SKI で利用者を識別する仕組みで他人になりすませる
---

## 概要

SKI（Subject Key Identifier、サブジェクト鍵識別子）は、X.509 証明書の拡張の 1 つで、証明書に入っている公開鍵を識別するための値。同じ鍵の証明書を探したり、証明書チェーンを組み立てたりするときに使う。公開鍵（subjectPublicKey の BIT STRING）の SHA-1 ハッシュを使うのが一般的だが、RFC 5280 は作り方を 1 つに決めていない。

SKI インジェクションは、証明書の発行要求（CSR）に他人の SKI を入れて送り、CA にそのまま証明書へ写させる攻撃。CA が「その SKI が要求の公開鍵から作られたものか」を確かめないと、攻撃者の公開鍵に被害者の SKI が付いた、CA の正当な署名付きの証明書が発行される。

## 成立する仕組み

- SKI は被害者の証明書に書かれている値で、秘密ではない。被害者の証明書が手に入れば誰でも読み取れる。
- 証明書を受け取る側は、ふつう SKI と公開鍵の対応を確かめない（作り方が決まっていないので確かめようがない）。
- そのため、利用者を SKI で識別・対応付けているシステムでは、攻撃者の証明書が被害者の証明書として扱われる。攻撃者は証明書の公開鍵に対応する秘密鍵を持っているので、その証明書で問題なく認証できる。Active Directory の証明書とアカウントの明示的な対応付け（`altSecurityIdentities`）にも、SKI で対応付ける方式がある。

証明書そのものが「被害者である」ことを証明するわけではない点に注意。Subject や公開鍵は攻撃者のままで、なりすましが成り立つのは、検証する側が SKI を見て「被害者の証明書」と判断する場合。

## 手順

1. 被害者の証明書から SKI を読み取る。
2. 自分で鍵ペアを作り、SKI 拡張に被害者の SKI を入れた CSR を作って CA に送る。
3. 発行された証明書の SKI が指定した値のままなら成功。その証明書と自分の秘密鍵で、SKI で利用者を識別するシステムに認証する。

## コマンド

```
# 被害者の証明書の SKI を確認
$ openssl x509 -in victim.crt -noout -ext subjectKeyIdentifier
X509v3 Subject Key Identifier:
    <victim_ski>

# 自分の鍵で、SKI に被害者の値を入れた CSR を作る
$ openssl req -new -newkey rsa:2048 -nodes -keyout attacker.key \
    -subj "/CN=user01" -addext "subjectKeyIdentifier=<victim_ski>" -out req.csr

# CSR に SKI が入っているか確認
$ openssl req -in req.csr -noout -text

# 発行された証明書の SKI が指定した値か確認
$ openssl x509 -in issued.crt -noout -ext subjectKeyIdentifier
```

`<victim_ski>` は、表示された `AB:CD:...` のコロン区切りの 16 進のまま指定できる。

## 注意点

- 要求に含まれる SKI を無視して、公開鍵から SKI を自分で計算し直す CA では成立しない。要求の拡張をそのまま証明書に写す CA（実装・設定）が前提になる。
