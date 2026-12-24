My Codespaces - GitHub Pages Edition

公開方法:
1. GitHubで新しいリポジトリを作成（例: my-codespaces）
2. このZIPの中身をリポジトリのルートへアップロード
3. Settings > Pages > Deploy from a branch > main / (root) を選択
4. 表示された https://USERNAME.github.io/REPOSITORY/ を開く

機能:
- Monaco Editor
- IndexedDBへのブラウザ内自動保存
- ZIP書き出し
- GitHubリポジトリからのファイル読み込み
- GitHubへの一括コミット・保存
- HTMLプレビュー
- 簡易Web Terminal（ls/dir/cat/touch等）

GitHub連携:
- GitHub設定でowner/repo/branch/PATを入力
- Fine-grained Personal Access Tokenを推奨
- 対象リポジトリにContents: Read and writeを付与
- PATはこのブラウザのlocalStorageに保存される。共有PCでは保存しないこと。
- Pagesの公開ファイル内にはPATを含めない。

制限:
GitHub Pagesは静的ホスティングのため、OSのターミナル、npm/node/pythonのネイティブ実行はできない。
Web Terminalはブラウザ内の簡易コマンドのみ。実行環境は将来WebAssembly等で追加可能。
初回はMonaco EditorとJSZipをCDNから取得するためネット接続が必要。
このHTMLをfile:///で開く場合もIndexedDBやCDN等のブラウザ制限により環境差がある。完全オフライン化は次段階。
