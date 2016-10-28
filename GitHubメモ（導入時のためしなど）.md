#### ■GitHubアカウント作成とリポジトリの作成手順 - Qiita
http://qiita.com/kooohei/items/361da3c9dbb6e0c7946b

#### ■テスト用リポジトリ
https://github.com/DaikiInohara/Atelier.git

#### ■GitHub のフォーク （fork） とプルリクエスト （pull request） の使い方
http://cuaoar.jp/2013/03/github-fork-pull-request.html

#### ■GitHub初心者はForkしない方のPull Requestから入門しよう | qnyp blog
http://blog.qnyp.com/2013/05/28/pull-request-for-github-beginners/

#### ■GitHubDesktopのダウンロード
https://desktop.github.com/

#### ■GitHub Desktopの使い方
http://qiita.com/yukiyan/items/2ea3dc5813fdba5d9cd2

#### ■クローン作成その１
1. ツール上の左上の「＋」ボタンのクローンから、クローンしたいリポジトリを選択。<br>
2. リポジトリのクローン先のディレクトリを決める。
3. クローン完了

#### ■クローン作成その２
1. https://github.com/DaikiInohara/pullreqにアクセス
2. Clone or downloadボタンを押下
3. Open in Desktopを押下
4. Desktopツールが立ち上がるので、cloneをポチッとな　で完了

#### ■GitHub Desktopからのコマンド操作＆pushまで
1. GUI上の右上の歯車マークをクリック。
2. 「Open in Git Shell」を選択。コマンド画面立ち上がる。
3. ルート直下で追加したファイルを全部追加
　git add .
4. 新しいファイルをコミット
　git commit -m“add new file”
5. コミットしたファイル類をリポジトリにpush
　git push origin master

#### ■最新ソースを取得（pull）
git pull origin master

#### ■リポジトリの共同編集者を招待する方法
http://8note.phpapps.jp/github-リポジトリの共同編集者を招待する方法/

#### ■リポジトリの共同編集者を招待する方法－実際に試した内容
1. githubのページのリポジトリで、右上の「＋」から New Collaborator を選択。
2. Search by username, full name or email addressのところのテキストボックスに、招待したい人のユーザー名を入れる。
3. 「Add collaborator」を押す。
4. 招待した人にメールが届く。
5. メール本文のView invitationをクリック
6. accept invitationを押下すると権限が付与される。
