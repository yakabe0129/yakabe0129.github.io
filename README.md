# yakabe0129.github.io

個人用アプリ（主に Google Apps Script）の OAuth 同意画面用ホームページ／プライバシーポリシーを置くためのリポジトリです。

- 公開URL: https://yakabe0129.github.io/
- プライバシーポリシー: https://yakabe0129.github.io/privacy.html

リポジトリ名は GitHub Pages の仕様（「ユーザー名.github.io」のリポジトリがルートで公開される）によるものです。名前を変更すると公開URLが変わり、Google Cloud 側の同意画面に登録したURLの更新が必要になります。

## 用途

Google Cloud の OAuth 同意画面を「本番」に公開するには、ホームページとプライバシーポリシーのURL登録が必須です。このサイトはその登録先として使っています。現在は Sleep Calendar Sync（Google Health API の睡眠データを本人の Google カレンダーに記録する個人用GASアプリ）が参照しています。

同じ趣旨の個人用GASアプリを追加する場合は、新しい GCP プロジェクトの同意画面にもこのサイトのURLを登録して流用できます。その際は `index.html` のアプリ一覧と `privacy.html` のアプリ別セクションに追記してください。
