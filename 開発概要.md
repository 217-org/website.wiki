## 概要
- masterブランチが pages で使用される
- master への push 禁止設定をしている
- master 更新は他のブランチのマージでのみ行う

## 詳細
このリポジトリは master ブランチが pages で使用されため、「master へ push」 が　サイト更新 となります。  
しかし、作業中の変更が master に入ることを防ぎたいので、レポジトリ側で master への push を禁止しています。  
その為、master に更新を入れたい場合は、masterからトピックブランチを作成し、作業後にmasterへマージします。  
複数人での開発になった場合は自分でマージせず、プルリクエストを出して他のメンバーにマージしてもらって下さい。  

具体的なブランチ戦略は [github flow](https://gist.github.com/Gab-km/3705015) を使用します。

