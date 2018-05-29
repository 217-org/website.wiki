## はじめに
![「ようこそ」のリボンのイラスト](https://4.bp.blogspot.com/-YuZ4EMdfNDg/U1T4PQ08UzI/AAAAAAAAfgQ/ThG5udslmx4/s450/text_youkoso.png) 

運用に参加希望の方へのチュートリアルです。

### 説明すること
![話し合う子供たちのイラスト](https://4.bp.blogspot.com/-c3xL5fORRxc/VhHgJGkAgnI/AAAAAAAAy24/ixtp5eh8fN4/s450/hanashiai_kids.png) 

サイト管理に必要な情報だけに絞ります。  
本来Githubはソースコード管理に使用するツールですが、ここではおまけ機能のHPホスティングのみ使用しています。

- 会員登録
- 開発への参加方法
- 217-website のhtml
- github.com からのコード編集方法


### 説明しないこと
![コミュニケーションが苦手な人のイラスト（学校）](https://3.bp.blogspot.com/-U1pwDRhmBb0/Vf-eOclgQ6I/AAAAAAAAyNA/b0aYq34z-Vs/s400/communication_nigate_student.png) 

詳しく分かっていなくてもサイト管理が行える用語、githubで提供されているがここで使用していない機能、については説明しません。
- Gitとは
- orgの概念
- リポジトリの概念
- github issueの使い方
- now-ui-kit について

### 余裕がある場合に説明すること
![ベッドでくつろぐ女性のイラスト](https://1.bp.blogspot.com/-p8cmFvI7vyE/UnIEEFa91HI/AAAAAAAAZ9A/NbuIdluIglY/s400/bed_kutsurogu.png) 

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
![ワンクリック詐欺のイラスト](https://4.bp.blogspot.com/-B6B_IrWq540/V8jqYjU6aFI/AAAAAAAA9eI/BAyBrDrY_8g71qZMkeqlDEAEqSzAlWziwCLcB/s400/computer_oneclick_sagi.png) 

https://git-scm.com/book/ja/v2/GitHub-%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E3%81%AE%E6%BA%96%E5%82%99%E3%81%A8%E8%A8%AD%E5%AE%9A#_%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E3%81%AE%E6%BA%96%E5%82%99%E3%81%A8%E8%A8%AD%E5%AE%9A

### 開発への参加方法

![「参加者募集中」のイラスト](https://1.bp.blogspot.com/-0LJSR56tXL8/VVGVS2PQRsI/AAAAAAAAtkA/9EI2ZHrT5w8/s550/text_sankasya_bosyu.png) 

招待制なので下記のいずれかでご連絡下さい。
-  [@Chomochomo](https://twitter.com/ChomochomoAlt)にgithubのアカウント名を伝える
- [issue](https://github.com/217-org/website/issues/new) に招待して欲しい旨とgithubのアカウント名を書く


### 217-website のhtml
![ウェブサイトのイラスト](https://3.bp.blogspot.com/-Ry6vO39I-V8/V0QnsGpAd1I/AAAAAAAA6_Q/saDTyYYTJUo6xc7GfSdTki58xzFkkGGvQCLcB/s400/website_normal.png) 

[ソースコード一覧](https://github.com/217-org/website)

- index.html がトップページ
    - 全ての要素をトップページに置いています
    - 規模が大きくなったらページを分割するつもり
- subtrees/now-ui-kit
    - ライブラリのように使っています
    - ここの更新は少し知識が必要なので、基本的には触らなくて大丈夫です。

### github.com からのコード編集方法
![コンピューターを使いこなす子供のイラスト](https://2.bp.blogspot.com/-JPa0Nzk_E8M/Vf-aIH2jsyI/AAAAAAAAyDc/2FG8dSNSk-k/s400/computer_girl.png) 

0. まずは [README](https://github.com/217-org/website/blob/master/README.md) に名前を追加してみましょう。

1. リンク先の画面右に鉛筆マークがあるので、それを押下すると編集モードになります。
2. 今回は、contributors　に自分の名前を追加しましょう。
3. 編集が終わったら、画面下部のフォーム「Commit changes」に編集概要を記載し、緑色のCommit changesボタンを押下して下さい。編集が確定します。
4. 今回は内部資料の編集なので画面に変化はありませんが、htmlを編集すると [website](https://217-org.github.io/website/) が更新されます。（反映に5分ほどかかります）


----
![「祝」のイラストマーク](https://4.bp.blogspot.com/-6cO2lIXAjWM/UmuA1-OAZkI/AAAAAAAAZgw/dUlBL4052Qc/s400/mark_syuku.png) 

お疲れ様です！これで入門は終了です。  
ここからは自由にサイトを編集して下さい。

何から手を付けていいか迷う場合は、リンクの追加、ツイートの追加などが難易度が低いのでお勧めです！