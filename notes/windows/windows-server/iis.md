---
title: IIS と、その上で動くもの（ASP.NET・w3wp.exe・Exchange・SharePoint）
date: 2026-12-17
category: Windows
topic: Windows Server
tags: [windows, windows-server, iis, web-server]
summary: IIS は Windows Server のロールとして追加する Microsoft の Web サーバー。Web アプリは w3wp.exe の中で動き、Exchange や SharePoint も IIS の上で動く Web アプリ
---

## 概要

IIS（Internet Information Services）は Microsoft 製の Web サーバーソフト。Windows Server では役割（ロール）として追加する。ブラウザから届いた HTTP / HTTPS のリクエストを受け取り、Web ページや Web アプリの処理結果を返す。

| 名前 | 何か |
|---|---|
| ASP.NET | IIS の上で動く、Microsoft の Web アプリの仕組み（フレームワーク）。`.aspx` などのページを処理する |
| w3wp.exe | IIS の中で実際に Web アプリを動かすワーカープロセス |
| Exchange / SharePoint | メールや社内ポータルの製品。Web の画面（Exchange の Outlook on the web など）は IIS の上で動く Web アプリ |

## 仕組み

- リクエストはカーネルの `http.sys` が受け取り、そのサイトを担当するアプリケーションプールの `w3wp.exe` に渡す。
- アプリケーションプールごとに別の `w3wp.exe` が起動する。プロセスは既定で `IIS APPPOOL\<プール名>` という仮想アカウントで動く。
- ログで `w3wp.exe` がプロセスの親やファイル操作の主体として出てきたら、そのサーバーで動く Web アプリ（Exchange や SharePoint を含む）の処理によるものと読める。

## 既定の場所

| 内容 | パス |
|---|---|
| 公開ディレクトリ | `C:\inetpub\wwwroot` |
| アクセスログ | `C:\inetpub\logs\LogFiles\W3SVC<サイト ID>\` |
