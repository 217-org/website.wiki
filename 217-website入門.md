## はじめに
運用に参加希望の方へのチュートリアルです。

### 説明すること
サイト管理に必要な情報だけに絞ります。  
本来Githubはソースコード管理に使用するツールですが、ここではおまけ機能のHPホスティングのみ使用しています。

- 会員登録
- 開発への参加方法
- 217-website のhtml
- github.com からのコード編集方法


### 説明しないこと
詳しく分かっていなくてもサイト管理が行える用語、githubで提供されているがここで使用していない機能、については説明しません。
- Gitとは
- orgの概念
- リポジトリの概念
- github issueの使い方
- now-ui-kit について

### 余裕がある場合に説明すること
入門で覚えるにはハードルが高いため別枠にしています。

- github wiki の編集方法
- Github desktop の使い方
- 公開式暗号方式とは
- ssh key の設定方法
- リポジトリのClone方法
- リポジトリへのpush方法
- markdownとは
- ブランチとは

#### さらに知る
##### 公式のガイド一覧
英語ですが、一通りの機能についてのガイドが揃っています。

https://guides.github.com/

## 説明

### 会員登録
https://git-scm.com/book/ja/v2/GitHub-%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E3%81%AE%E6%BA%96%E5%82%99%E3%81%A8%E8%A8%AD%E5%AE%9A#_%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E3%81%AE%E6%BA%96%E5%82%99%E3%81%A8%E8%A8%AD%E5%AE%9A

### 開発への参加方法
招待制なので下記のいずれかでご連絡下さい。
-  [@Chomochomo](https://twitter.com/ChomochomoAlt)にgithubのアカウント名を伝える
- [issue](https://github.com/217-org/website/issues/new) に招待して欲しい旨とgithubのアカウント名を書く


### 217-website のhtml
- index.html がトップページ
    - 全ての要素をトップページに置いています
    - 規模が大きくなったらページを分割するつもり
- subtrees/now-ui-kit
    - ライブラリのように使っています
    - ここの更新は少し知識が必要なので、基本的には触らなくて大丈夫です。

### github.com からのコード編集方法
0. まずは [README](https://github.com/217-org/website/blob/master/README.md) に名前を追加してみましょう。

1. リンク先の画面右に鉛筆マークがあるので、それを押下すると編集モードになります。
2. 今回は、contributors　に自分の名前を追加しましょう。
3. 編集が終わったら、画面下部のフォーム「Commit changes」に編集概要を記載し、緑色のCommit changesボタンを押下して下さい。編集が確定します。