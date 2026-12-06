# INVESTMENT VIEW - GitHub Pages

## 公開手順
1. GitHubで新しいPublicまたはPrivateリポジトリを作成
2. `index.html` と `data/latest_analysis.json` をリポジトリ直下の同じ構成でアップロード
3. Repository Settings -> Pages -> Build and deployment で `Deploy from a branch` を選択
4. Branch `main` / folder `/ (root)` を選択して Save
5. 数分後に表示されるGitHub Pages URLをブラウザで開く

## データ更新
- `data/latest_analysis.json` を更新してコミットすると、公開ページの「公開JSONを読み込む」から取得できます。
- または「ChatGPT更新」タブでJSONを貼り付けるか、JSONファイルを選択して読み込めます。
- ブラウザ内保存は端末・ブラウザごとです。全ユーザーに共通の表示を更新する場合は、リポジトリ内のJSONを更新してください。

## 注意
- 初期JSONは空データです。市場データを取得したものではありません。
- APIキーや秘密情報をHTML/公開JSONに含めないでください。
- 投資信託の基準価額、ETF価格、ベンチマークは取得元・通貨・基準日を分けて管理してください。
