**_2016/5/8を持ってAlphaテスト公開は終了しました。_**

# NekoRPG : オンラインTRPGサポートシステム

## これは何？
どどんとふに代表されるような、TRPGをオンラインで遊ぶためのWebアプリケーションです。
シンプルなツールの集まりで、チャット、ホワイトボード、キャラクターシートの機能があります。

2013年末からサークル内でのオンラインセッションのために開発、運用されてきました。
主にソード・ワールド2.0に使われています。

## Alpha テスト公開
近い将来の一般公開に向けて、テスト用サーバーを作りました。

マニュアルもなければ、きっとバグもたくさんあります。
人柱になりたい方向けです。

まずはじめに「利用上の注意」を読んでください。

## 利用上の注意
すべて自己責任で使ってください。
NekoRPGにかかわるあらゆる損害やトラブルなどの責任は負いかねます。
また、他者の迷惑になったり、公序良俗に反する行為は禁止します。

データは消えてしまうことがあるかもしれません。
大事なデータはダウンロードするようにしてください。
NekoRPGではバックアップはとっていません。

NekoRPGではサーバーに次の情報を保存します。
保存した情報は、サービスの提供と今後の改善のためにのみ使用します。

* TwitterID
* チャットルーム
* チャットメッセージ

また、TwitterのパスワードなどはNekoRPGのサーバーに送信されることはなく、タイムラインを読み込んだりツイートをることもありません。

意見、質問、要望などはGitHubかTwitterを通して受け付けます。
ただし、すべての意見に応えられるとは限りません。

## テストサーバー
Twitterアカウントでログインできます。

* [チャット (https://chat.nekometer.info)](https://chat.nekometer.info)
* [ホワイトボード (https://board.nekometer.info)](https://board.nekometer.info)
* ~~キャラクターシート~~ (準備中)

## どどんとふサーバー
NekoRPGがメンテナンス中であったり、バグで使えない時のためにどどんとふも設置しました。
利用規約はNekoRPG本体と同様です。

[https://dodontof.nekometer.info/DodontoF](https://dodontof.nekometer.info/DodontoF)

## GitHubリポジトリ
NekoRPGはオープンソースで開発されています。主要なリポジトリは以下のとおりです。

* [チャット (https://github.com/ukatama/nekochat)](https://github.com/ukatama/nekochat)
* [ホワイトボード (https://github.com/ukatama/nekochat)](https://github.com/ukatama/nekochat)
* [ログイン (https://github.com/ukatama/nekoproxy)](https://github.com/ukatama/nekoproxy)
* [NekoRPG全体・その他 (https://github.com/ukatama/nekorpg)](https://github.com/ukatama/nekorpg)

## バグ・要望・Pull Request
GitHubの各リポジトリでIssue/Pull Requestを作ってください。

* [チャット (https://github.com/ukatama/nekochat/issues/new)](https://github.com/ukatama/nekochat/issues/new)
* [ホワイトボード (https://github.com/ukatama/nekochat/issues/new)](https://github.com/ukatama/nekochat/issues/new)
* [ログイン (https://github.com/ukatama/nekoproxy/issues/new)](https://github.com/ukatama/nekoproxy/issues/new)
* [NekoRPG全体・その他 (https://github.com/ukatama/nekorpg/issues/new)](https://github.com/ukatama/nekorpg/issues/new)

## 広報・お問い合わせTwitterアカウント
[@ukatama_dev](https://twitter.com/ukatama_dev)

## チャットについて
できること
* チャットルーム作成
  * ルーム一覧の右上の＋ボタン
* チャットルーム削除
  * 自分が作成したルームのみ
  * ルーム一覧のルームの右端のボタンから
* メッセージ投稿
* 名前変更（複数併用可）
  * メッセージ入力欄の左のアイコンをクリック
* アイコン
* ダイスロール
  * メッセージに`<式>=`と入力
  * `<式>`は`<n>d<m>`か整数の加減算
  * `<n>`と`<m>`は1以上の整数、省略可能
* ~~キャラクターシート連携~~ (準備中)

## ホワイトボードについて
30分更新がないと削除されます。

できること
* 図形の作成・移動
* コマの作成・移動（図形より上に表示）

## ログアウトについて
ブラウザのURLバーから直接`http://(ツール名).nekometer.info/logout`を開いてください。

## 更新履歴
### 2016-03-01
* 簡単に使い方を追記

### 2016-02-28
* どどんとふ設置
* チャットルームにパスワード機能を追加