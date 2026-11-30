---
title: タブを閉じたら Safari の Cookie を自動で削除する方法
description: Safari には「閉じたときに Cookie を削除」する設定がありません。iPhone・iPad・Mac で使える3つの方法と、ログインを保てる方法を紹介します。
lang: ja
ref: auto-delete
permalink: /ja/guides/safari-cookie-jidou-sakujo/
date: 2026-11-30
summary: Safari にはタブを閉じたときに Cookie を自動で削除する機能がありません。選択肢は、プライベートブラウズ（すべて消えて、すべてのサイトからログアウト）、Webサイトデータを手動で削除、または Cookie DNT のような Safari 機能拡張で、選んだサイトの Cookie だけを削除する方法です。
---

Firefox には終了時に Cookie を削除する設定があり、Chrome には Cookie AutoDelete という拡張機能があります。Safari にはどちらもありません。Apple のサポートコミュニティでも長年要望が出ています。

## 方法1：プライベートブラウズ

プライベートタブの Cookie は、そのタブを開いている間だけ保存されます。

- **iPhone・iPad：** Safari を開き、タブボタンをタップして**プライベート**までスワイプし、タブを開きます。
- **Mac：** **ファイル > 新規プライベートウインドウ**（Shift-Command-N）。

**欠点：** メール、銀行など、ログインしたままにしたいサイトも含め、すべてのサイトがあなたを忘れます。

## 方法2：Webサイトデータを手動で削除

- **iPhone・iPad：** **設定 > アプリ > Safari > 詳細 > Webサイトデータ > 全Webサイトデータを削除** をタップし、**今すぐ削除**。（iOS 17 以前は **設定 > Safari**。）
- **Mac：** **Safari > 設定 > プライバシー > Webサイトデータを管理… > すべてを削除**。

**欠点：** 毎回手作業で、すべてのサイトがまとめて消えます。詳しくは [iPhone で Cookie を削除する方法](/ja/guides/iphone-cookie-sakujo/) を参照してください。

## 方法3：サイトごとに削除する Safari 機能拡張

Chrome・Firefox の Cookie AutoDelete と同じ仕組みを、[Cookie DNT](/) が Safari で実現します。

1. Cookie DNT をインストールし、Safari で機能拡張をオンにします（**設定 > アプリ > Safari > 機能拡張**）。
2. 記憶されたくないサイトを開き、機能拡張のメニューからそのサイトの削除をオンにします。
3. そのサイトを開いているタブがなくなると、Cookie DNT が Cookie、localStorage、sessionStorage、IndexedDB を削除します。

オンにしていないサイトの Cookie は残るので、ログインしたままです。逆に「例外リスト以外はすべて削除」にもできます（`*.example.com` のようなワイルドカードも使えます）。タブを閉じるのを待つ代わりに、数秒から数時間のタイマーも設定できます。

## どれを選ぶ？

| したいこと | 方法 |
|---|---|
| 何も残したくない | プライベートブラウズ |
| 一度すべてリセットしたい | 全Webサイトデータを削除 |
| 一部のサイトはログインを保ち、他は忘れてほしい | Cookie DNT のような機能拡張 |

## Safari のトラッキング防止で十分では？

一部だけです。サイト越えトラッキングの防止はサードパーティ Cookie を制限しますが、次回の訪問であなたを識別するためにサイト自身が保存する Cookie は、サイトを離れても削除されません。
