- コマンドライン -

ファイル作成
$mkdir 任意のファイル名

ファイル移動
$cd 任意のファイル名
（cd XXX/XXX/･･･）


- Gitの初期設定 -

ユーザ名
$git config --global user.name 任意のユーザ名

メールアドレス
$git config --global user.email 任意のメールアドレス

上記二つ（ユーザ名、アドレス）
$git config --list


- ローカルリポジトリ関係 -

Gitリポジトリを新たに作成するコマンド(ローカルリポジトリ)
$git init

インデックスへ「任意のファイル」を追加します。
(インデックスとは、コミット前に変更内容を一時的に保存する領域を指し、)
(インデックスに追加されたファイルのみがコミットの対象となります。)
$git add 任意のファイル名（ex  git add index.html）

インデックスへ追加したファイルをコミット
$git commit 
ただ、下記のやり方をするとメッセージを残せる。
-mはコミットメッセージを入力するためのオプションです。
$git commit -m "メッセージ内容"

コミットメッセージを含めた変更履歴（ログ）
$ git log


- ローカルリポジトリの変更をGitHub上のリモートリポジトリに反映するプッシュ（push） -

ローカルリポジトリとリモートリポジトリを紐づけ
$git remote add origin https://github.com/ユーザ名/リポジトリ名.git

ローカルリポジトリの変更内容をリモートリポジトリに反映
$git push origin ブランチ名


-リポジトリをクローンする-
$git clone https://github.com/ユーザ名/リポジトリ名.git


- ブランチ作成 -

ブランチを作成
$git branch ブランチ名（ex master, develop, feature, etc... ）

ブランチ移動
$git checkout ブランチ名

現在ローカルリポジトリ上に存在するブランチ確認(*が付いているのが現在地)
$ git branch





- etc（未分類、考え中） -

リモート→ローカルリポジトリ
git pull (行いたいブランチを前もって指定)


- 使用していない、試していない -

直前のコミットをなかった事にする
$git reset


