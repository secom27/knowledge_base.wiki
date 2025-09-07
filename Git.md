# Git

## ローカルで初期化する場合

- README等余計な履歴をリモートで作らないよう注意（履歴に齟齬が生じてエラーになるため）

```sh
git init
git remote add origin <REMOTE REPO URL>
git add .
git commit -m "FirstCommit"
git push origin main
```

## 通常コマンド

```sh
git clone <REPO URL>
git switch <Branch>
git switch -c <New Branch>
git rebase
git add
git commit -m <Commit Message>
git push origin <Remote Branch>
git pull
git rebase
```

## 設定確認

```sh
# すべてのGit設定を表示
git config --list
# originの詳細情報を表示
git remote show origin
# 特定のリモート（origin）のURLのみ表示
git remote get-url origin
```

## gitignoreについて

そもそもディレクトリ単体の追跡はしない（空DIRは追跡対象外）

```sh
# .gitignoreが置かれたディレクトリ内のfileを除外
/file
# ディレクトリ配下（のすべてのパスを）除外する
directory/ 
# インデックスからのみファイルを削除する（追跡対象からはずす）
git rm --cached <FILE NAME>
```

## エラーあるある

### リモートにpushした時に認証エラー（パスワード認証は不可）

認証については大人しく公開鍵認証に切り替えるのが良い。

```sh
# 鍵作成
ssh-keygen -t ed25519 -C "your-email@example.com"
# 公開鍵確認：中身をGitHub Settings → SSH and GPG keys → New SSH keyに追加
cat ~/.ssh/id_ed25519.pub 
# 接続先のURL変更
git remote set-url origin git@github.com:username/repository
# URL変更確認
git remote -v
```

### リモートとローカルで無関係にリポジトリを切った場合のpushエラー

#### 何が起こったか

- リモートでREADME.md等作成すると以下のように履歴に齟齬が生じて上手くいかない。

1. ローカル: あなたが git init でリポジトリを作成し、独自にコミット
2. リモート: GitHubでリポジトリを作成時に README.md が自動生成された
3. 結果: 共通の祖先コミットがない「無関係な履歴」が存在

#### 解決策

```sh
# 両方の履歴を統合する
git pull origin main --allow-unrelated-histories
git push origin main
```