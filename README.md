<p align="center"><img src="assets/emo-logo.png" alt="Emo" width="84"></p>
<h1 align="center">Emo</h1>
<p align="center"><strong>表情で読む、5ch専用ブラウザ。</strong></p>
<p align="center">レスをキャラクターの表情と吹き出しで表示する、Windows向けの無料専用ブラウザです。</p>
<p align="center"><a href="#ダウンロードと使い方">ダウンロード</a> · <a href="#主な機能">主な機能</a> · <a href="#ご意見不具合報告">ご意見・不具合報告</a></p>

![そらいろテーマでの返信ツリー表示](assets/01-thread-sky.png)

*スレッド画面（そらいろテーマ・架空の会話）*

## 主な機能

### キャラクターと表情

レスの内容や投稿者に応じてキャラクターを表示。標準で10人・190枚の表情画像（1人につき19種類）を収録しています。

<p align="center">
  <img src="assets/character-01.png" alt="標準キャラクター1" width="100">
  <img src="assets/character-02.png" alt="標準キャラクター2" width="100">
  <img src="assets/character-03.png" alt="標準キャラクター3" width="100">
  <img src="assets/character-04.png" alt="標準キャラクター4" width="100">
  <img src="assets/character-05.png" alt="標準キャラクター5" width="100">
</p>
<p align="center">
  <img src="assets/character-06.png" alt="標準キャラクター6" width="100">
  <img src="assets/character-07.png" alt="標準キャラクター7" width="100">
  <img src="assets/character-08.png" alt="標準キャラクター8" width="100">
  <img src="assets/character-09.png" alt="標準キャラクター9" width="100">
  <img src="assets/character-10.png" alt="標準キャラクター10" width="100">
</p>
<p align="center"><sub>標準キャラクター10人</sub></p>

<p align="center">
  <img src="assets/expression-01.png" alt="通常" title="通常" width="100">
  <img src="assets/expression-02.png" alt="喜び" title="喜び" width="100">
  <img src="assets/expression-03.png" alt="疑問" title="疑問" width="100">
  <img src="assets/expression-04.png" alt="悲しみ" title="悲しみ" width="100">
  <img src="assets/expression-05.png" alt="激怒" title="激怒" width="100">
</p>
<p align="center"><sub>通常・喜び・疑問・悲しみ・激怒</sub></p>

左メニューの「キャラクター」→「キャラクターを追加」で、1人分のZIPを展開せずに選びます。割り当てルールの設定、表情画像の差し替えができます。マイキャラクターには「自分」、自分専用にした場合は鍵マークも表示されます。キャラクター画像を非表示にすることもできます。

**[キャラクター追加・自作ガイド](CHARACTER-GUIDE.md)** — キャラクターの追加方法、19種類の表情画像の制作例、AIによる表情画像の作成・絵柄の統一・ZIP化に使えるプロンプトを掲載しています。

![左メニューのキャラクター追加ボタン](assets/10-add.png)

![キャラクターと表情の設定画面](assets/04-characters.png)

### 感情分析AI

投稿の文章から感情を推定し、キャラクターの表情に反映します。

- AIの追加は任意。追加しなくても簡易判定で利用できます。
- モデル導入後の解析はPC内で行います。
- AI導入時のオンライン取得は約445 MB、推奨空き容量は2 GBです。
- AIの感度調整、独自語録、簡易判定への切り替えに対応。

<p align="center"><img src="assets/05-ai-guide.png" alt="感情分析AIの導入案内" width="48%"> <img src="assets/06-ai-installed.png" alt="AI導入後の設定画面" width="48%"></p>

※ 表情は推定結果であり、投稿者の実際の感情を保証するものではありません。

### 会話を追いやすい表示

返信ツリーと時系列表示を切り替えられます。ライト・ダーク・そらいろのテーマと、システム設定に連動するモードを用意しています。

| ライト | ダーク |
| :---: | :---: |
| ![ライトテーマ](assets/02-thread-light.png) | ![ダークテーマ](assets/03-thread-dark.png) |

スレッドの自動更新中は、本文がゆっくりスクロールします。手動でスクロールすると一時停止し、画面下部の「再開」で続きから読めます。「設定」→「レス表示」→「自動更新中にゆっくりスクロール」で速度を調整したり、機能をオフにしたりできます。

### 専用ブラウザとしての機能

- スレッドの閲覧・更新・投稿、お気に入り、履歴、保存ログ
- NG・ミュート、レスの絞り込み、画像・動画のサムネイル設定
- キャラクター割り当て、画像差し替え、設定の保存

### 選んだレスを画像にする

スレッド右上のカメラか **Ctrl + Shift + S** で選択を始めます。離れたレスを選んだり、Shift＋クリックで範囲を指定したりできます。プレビューで内容を確認して、コピーまたはPNG保存ができます。

「投稿者情報を隠す」を選んでも、レス番号、本文、引用、画像内の情報は残ります。共有前にご確認ください。

![選んだレスのスクリーンショットのプレビュー](assets/09-capture.png)

### 画像の共有

書き込み欄への貼り付けやドロップ、スクリーンショットから画像を選び、確認画面で「アップロード」を押すと、GZO.AI に画像と保存期間が送られます。送信上限は10 MB、保存期間は1・6・24時間です。発行されたURLは下書きに入ります。5chへの投稿には別の操作が必要です。

### アプリ内更新

アプリ内で更新情報を確認できます。GitHub Releasesから更新版を取得し、利用者が「再起動して適用」を選ぶと更新する仕組みです。自動確認はオフにでき、手動確認にも対応しています。

![アプリ内更新の設定画面](assets/08-updates.png)

## ダウンロードと使い方

[GitHub Releases](https://github.com/EmoBrowser/Emo/releases) の **Assets** から Windows 版を選んでください。0.17.43 のファイル名は `Emo-0.17.43-Windows.zip` です。Source code にはアプリ本体が含まれません。

1. ZIPをダウンロードし、同じリリースに記載されたSHA-256との一致を確認して「すべて展開」します。
2. 同梱のREADME.txtと使用上の注意.txtを読み、展開したEmoフォルダー内の `Emo.exe` を起動します。付属のresourcesフォルダーも必要です。
3. 実行環境が不足している場合は起動案内に従ってください。
4. 検索欄にスレッドのURLを入力して閲覧を開始します。

| 項目 | 内容 |
| --- | --- |
| 推奨OS | サポート期間内の Windows 11（64ビット） |
| 必要な実行環境 | .NET 10 Desktop Runtime（x64）、Microsoft Edge WebView2 Runtime |
| 感情分析AI利用時 | Visual C++ 再頒布可能パッケージ（x64）、推奨空き容量2 GB |
| 配布形式 | ZIP・無料・ソースコード非公開 |

実行ファイルはWindows用のコード署名を付けていないため、警告が表示される場合があります。入手元が不明な場合やハッシュが一致しない場合は実行しないでください。

## ご意見・不具合報告

[匿名受付フォーム](https://docs.google.com/forms/d/e/1FAIpQLSeYB9yuylVQMY3r37d1h7tonIPs5yVkXkJZF9tudZVbzaUSkA/viewform) からご意見や不具合をお寄せください。閲覧履歴・投稿本文・Cookie・個人情報・認証情報は入力しないでください。

## 配布方針・プライバシー

Emoは個人が開発する非公式の5ちゃんねる専用ブラウザです。5ちゃんねる運営とは関係ありません。本リポジトリは配布・更新専用で、開発用ソースコードは掲載しません。

掲示板の閲覧・更新・投稿、感情分析AIのオンライン導入、アプリの更新確認では外部サービスと通信します。感情分析は端末内で行います。

**画像・動画の自動取得は初期設定でオンです。** レスや画像一覧の項目が表示範囲に入ると、対応する画像・動画を配信元から取得します。書き込みのプレビューや投稿確認でも、投稿前に配信元へ接続することがあります。動画も再生前に通信が発生し、配信元にはIPアドレスなどが伝わります。「設定 → 画像・動画 → 表示範囲の画像・動画を自動取得」でオフにできます。

**Emoの閲覧・書き込み画面では、WebView2のMicrosoft Defender SmartScreenを無効にしています。** この機能によるMicrosoftへのURL照会は行われず、危険なサイトに対するSmartScreenの警告も表示されません。Windowsや外部ブラウザの保護設定は変更しません。WebView2による必須の診断データの収集は続きます。

利用規約・プライバシーポリシーは配布物と「設定 → Emoについて」から確認できます。

標準キャラクター画像はChatGPTの画像生成機能を用いて制作・選定・調整しています。第三者のライブラリ・モデル等にはそれぞれの利用条件が適用されます。画面中の会話は架空のサンプルです。画面例は Emo 0.17.42 のものです。
