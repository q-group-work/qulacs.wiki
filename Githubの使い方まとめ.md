# 概要
チーム開発をする上で必要なGit/GitHubの使い方、運用ルールなどをまとめた。

## Git/GitHubの使い方
2021/11/26のグループワークで行ったことを述べる。詳しい説明はWeb上にテキストが溢れているのでそちらを参考にしてもらいたい。
参考サイトも挙げる。

### グループワークでしたこと

#### レポジトリのクローン
```bash
$ mkdir git
$ cd git
$ git clone git@github.com:q-group-work/qulacs.git
# or
$ git clone https://github.com/qulacs/qulacs.git
```

#### 　個人用ブランチの作成
```bash
$ git checkout -b masumoto/sample origin/masumoto/sample # ブランチのチェックアウト = リモートのブランチと同じ状態の新しいブランチを手元に作りそこで作業する
$ git status # 状況確認
$ git branch YOUR_NAME/sample # ブランチ作成
$ git switch YOUR_NAME/sample # ブランチ切り替え
$ git status
```

#### 個人用ブランチに修正を加えてリモートに反映させる
```bash
$ git add YOUR_NEW_FILE # 新ファイル、もしくは修正したファイルをステージにのせる
$ git commit -m "YOUR_COMMENT" # ブランチにコメント付きでコミットする
$ git push origin YOUR_BRANCH # 現在の自分のブランチ情報をリモートに送ってリモートのブランチを更新する
```

### 参考サイト
- https://backlog.com/ja/git-tutorial/
  - 楽に読める。これだけでも十分だと思う
- http://git-scm.com/book/ja/v2
  - 正確な用語定義や仕様を知りたければこっち。三章ぐらいまでの理解で十分。

### Git/Githubの運用ルール
本グループワークでGit/GitHubを使う上でのルール。随時更新。
- `master`ブランチからチェックアウトした`機能追加ブランチ`(`feature/NEW_FUNCTION`みたいな形式)から、さらに個々人がチェックアウトした`YOUR_NAME/YOUR_JOB`ブランチで作業する
  - 基本的には`YOUR_NAME/YOUR_JOB`ブランチのみで作業する。
  - 作業が捗るようであれば個々人がいくらブランチを作っても構わないが、最終的には`YOUR_NAME/YOUR_JOB`ブランチに成果物が残るようにする。
- `YOUR_NAME/YOUR_JOB`での個々人の開発が終わったら`YOUR_NAME/YOUR_JOB`ブランチから`feature/NEW_FUNCTION`ブランチに向けて開発者がPRを出す。
  - 全員がレビューして`LGTM`したら、開発者自身がPRをmergeする。
    - コードに対しての質問や指摘はできるだけカジュアルに行う。心理的障壁はもうけない。
    - 修正は`YOUR_NAME/YOUR_JOB`ブランチに新たにcommitしてpushする。
  - mergeしたブランチはGitHubからdeleteする。
- 進んでしまった`feature/NEW_FUNCTION`ブランチに追随したほうが開発が捗るときは他ブランチから自ブランチへの`merge`や`rebase`を行ってもいい。
  - `merge`や`rebase`の機能を理解していることが前提。
  - 他ブランチに迷惑をかけなければ他のGit操作もOK.