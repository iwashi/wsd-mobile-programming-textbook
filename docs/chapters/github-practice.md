## GitHubのリポジトリを手元に複製する

GitHubの右上の `+` から `New repository` を選ぶと、新しいリポジトリを作れます。
`Repository name` に名前を入れ、公開範囲を `Public` か `Private` から選びます。
`Add README` を有効にして `Create repository` を押すと、ファイルが1つ入ったリポジトリができます。

リポジトリの画面で `Code` ボタンを押し、`SSH` タブに表示されたURLをコピーします。
`git clone` に続けてそのURLを指定すると、リポジトリが手元に複製されます。

```bash
git clone git@github.com:ユーザー名/リポジトリ名.git
cd リポジトリ名
```

`リポジトリ名` は、作成したリポジトリの名前に置き換えてください。
`git clone` だけでは作業中のディレクトリは変わらないので、`cd` で複製したディレクトリに移動します。

![GitHubを上、ローカルを下に配置したcloneの図。GitHubのコミットA・Bを手元に複製し、ローカルリポジトリと作業用のファイルを作る。](/images/github-clone.svg)

複製したディレクトリの中でファイルを編集し、第2章と同じ手順でコミットします。
`git push` を実行すると、コミットがGitHubへ送られて反映されます。

```bash
git add .
git commit -m "READMEを更新"
git push
```

`git push` は、手元のコミットをGitHubへ送ります。

![GitHubを上、ローカルを下に配置したpushの図。手元で作成したコミットCを上向きに送り、GitHubの履歴にもCが追加される。](/images/github-push.svg)

逆に、GitHub側の変更を手元に取り込むには `git pull` を使います。

```bash
git pull
```

![GitHubを上、ローカルを下に配置したpullの図。GitHubに追加されたコミットCを下向きに取り込み、手元の履歴と作業用のファイルを更新する。手元の履歴が枝分かれしていない場合の例。](/images/github-pull.svg)

別のパソコンやGitHubの画面で変更を加えたとき、手元に取り込まずに `git push` すると、拒否されます。
手元に新しいコミットがなければ、`git pull` を実行してから、もう一度 `git push` します。

手元にも新しいコミットがあると、履歴が枝分かれしているので、`git pull` は `Need to specify how to reconcile divergent branches` というエラーで止まります。
その場合は `--no-rebase` を付けて実行すると、両方の変更がマージされます。
`--no-edit` を付けると、マージのコミットメッセージの編集を省略できます。
マージについては、次の章で説明します。

```bash
git pull --no-rebase --no-edit
git push
```

同じ箇所を変更していて競合したときも、次の章で説明する手順で解決します。

## 手元のプロジェクトをGitHubへ送る

Flutterのプロジェクトのように、すでに手元にあるものをGitHubへ送ることもできます。
プロジェクトのディレクトリに移動し、リポジトリにして最初のコミットを作ります。
Flutterのプロジェクトには `.gitignore` が入っているので、そのまま `git add .` を実行できます。

```bash
cd プロジェクトのディレクトリ
git init
git add .
git commit -m "最初のコミット"
```

続いて、送り先のリポジトリをGitHubの画面で作ります。
前の節と同じように、右上の `+` から `New repository` を選び、`Repository name` に名前を入れて、公開範囲を選びます。
課題として提出するときは、公開範囲の指示に従ってください。

ただし、今回は `Add README` を有効にせず、空のまま `Create repository` を押します。
READMEを入れて作るとGitHub側に手元の履歴とつながらないコミットができ、最初の `git push` が拒否されるからです。

作成後の画面で `SSH` を選ぶと、リポジトリのURLが表示されます。
このURLを接続先として登録してから、コミットを送ります。
`origin` は接続先に付ける名前で、この名前を使うのが慣例です。
`-u` を付けて一度送ると、次からは `git push` だけで送れます。
ブランチ名が `master` のときは、`main` を `master` に置き換えてください。

```bash
git remote add origin git@github.com:ユーザー名/リポジトリ名.git
git push -u origin main
```

共同作業で使うブランチとPull Requestは、次の章で説明します。

::: tip 第1部のまとめ
- Gitは変更の履歴を記録し、`git add` と `git commit` の2段階でコミットを作ります。
- `git status` で状態を、`git diff` で差分を、`git log` で履歴を確認します。
- 取り消しには、状況に応じて `git restore`、`git reset --hard`、`git revert` を使い分けます。
- 秘密の情報や生成物は `.gitignore` で管理対象から外します。
- GitHubとは `git clone`、`git push`、`git pull` でやり取りします。
:::
