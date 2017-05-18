# git 基本コマンド一覧

gitコマンドの確認用にページを作成しました。

---

## コミット
```
git add .
git commit -m "コミットメッセージ"
```
`git add [ファイル名]` 指定のファイルをインデックスに登録。  
`git add .` 削除されたものを除く全てのファイルの登録。  
`git commit -m` コミットメッセージが付けられるが、オプションがないと余計に面倒なので付けるべき。

## プッシュ
`git push origin master`

## 変更点の確認
`git status`

## プル
`git pull origin master` ローカルリポジトリの更新  

---

## 現在のブランチの確認
`git branch`  
`git branch -r` リモートブランチの確認

## ブランチの作成
`git branch [ブランチ名]`  
`git branch -d [ブランチ名]` ブランチの削除  
`git branch -m [現在のブランチ名] [新しいブランチ名]` ブランチ名の変更

## マージ
`git merge [ブランチ名]` 現在のブランチとマージ
