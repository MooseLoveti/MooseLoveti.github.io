---
title: CISA のアドバイザリで脅威アクターの TTP と IOC を調べる
date: 2026-12-17
category: Threat Intelligence
topic: 情報源
tags: [threat-intelligence, cisa, ioc, ttp]
summary: CISA（旧 US-CERT）のアドバイザリには、脅威アクターごとの手口と IOC がまとまっている。観測した IOC や手口と突き合わせて、既知のアクターとの関連を調べる
---

## 概要

CISA（米国サイバーセキュリティ・インフラストラクチャセキュリティ庁）は、脅威アクターやマルウェアについての注意喚起（Cybersecurity Advisory）を公開している。以前の US-CERT は CISA に統合されていて、`us-cert.cisa.gov` の情報も現在は `https://www.cisa.gov/` にある。

アドバイザリには主に次の内容が載っている。

| 内容 | 説明 |
|---|---|
| アクター名 | 国家が支援するグループやランサムウェアグループの名前と、ベンダーごとの別名 |
| TTP | 攻撃の手口。MITRE ATT&CK の技術 ID（`T1059` など）に対応付けて書かれる |
| IOC | 使われた IP アドレス、ドメイン、ファイルのハッシュなど |

FBI や NSA、海外の機関との共同発表（Joint Advisory）も多い。ランサムウェアについては `#StopRansomware` のシリーズで、グループごとにまとまっている。

## 使い方

- アドバイザリの一覧は `https://www.cisa.gov/news-events/cybersecurity-advisories`。アクター名やマルウェア名で検索する。
- 同じグループにベンダーごとに別の名前が付いていることが多いので、別名でも探す。
- 調べている IOC（IP アドレス、ドメイン、ハッシュ）や手口を、アドバイザリに載っているものと突き合わせる。一致すれば、既知のアクターとの関連を示す材料になる。
- CVE からたどるときは、KEV（Known Exploited Vulnerabilities）カタログ（`https://www.cisa.gov/known-exploited-vulnerabilities-catalog`）で、その脆弱性が実際に悪用されているか、ランサムウェアで使われたことが知られているかを確認できる。

```
site:cisa.gov "<actor_name>"
site:cisa.gov "<CVE-ID>"
```

## 注意点

- IOC が一致しても、同じアクターとは限らない。IP アドレスやドメインは、時間が経つと別の利用者に割り当てられたり、複数のグループで共有されたりする。アドバイザリの発表日と、自分が観測した日の差も確認する。
- アドバイザリに書かれたアクターとの関連付けは、発表した機関の評価。根拠として引くときは、どのアドバイザリのどの記述かまで残す。
