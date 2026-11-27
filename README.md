# MY VISUAL NOTES

GitHub Pagesで公開する、端末内保存型の個人用画像分析ノートです。

## 公開方法
1. GitHubで新しいPublicリポジトリを作成（例: `my-visual-notes`）。
2. このフォルダの `index.html` をリポジトリのルートにアップロードしてコミット。
3. リポジトリの Settings → Pages を開く。
4. Build and deployment の Source を Deploy from a branch にする。
5. Branch を `main`、フォルダを `/ (root)` にして Save。
6. 公開された `https://ユーザー名.github.io/my-visual-notes/` をSafariで開く。

## 保存について
- 画像・文章はブラウザのIndexedDBに保存されます。サーバーにはアップロードされません。
- 同じ端末・同じブラウザで使ってください。SafariのWebサイトデータを消すと記録が消える可能性があります。
- 「データを書き出す」で定期的にJSONバックアップを保存してください。
- GitHub PagesはHTTPSで配信するため、Safariのファイルプレビューではなく公開URLから利用してください。

## 注意
この初期版にはログイン機能はありません。URLを知る人はページを開けますが、保存データは各端末のブラウザ内にあり、GitHubには保存されません。公開リポジトリには個人情報や画像を置かないでください。
