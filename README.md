# JOYONE Labs Company Site

`joyonelabs.com` で公開する最低限の法人サイト。

Flutter アプリ本体の `web/` ディレクトリとは用途が違うため、法人サイトはこの `company-site/` を独立した静的サイトとして管理する。

## 推奨運用

- 本番公開時は別リポジトリに切り出す
  - 例: `joyonelabs-site`
- GitHub Pages などの静的ホスティングへ配置する
- カスタムドメインは `joyonelabs.com` を設定する
- サーバー契約は不要

## 公開ファイル

- `index.html`: 法人トップページ
- `privacy.html`: Tomaru プライバシーポリシー
- `contact.html`: 問い合わせ先
- `app-ads.txt`: AdMob 用
- `CNAME`: GitHub Pages 用カスタムドメイン設定

## 公開前チェック

- `tomaru.support@gmail.com` を公開問い合わせ先として使い続けるか確認する
- 独自ドメインメールを作る場合は、公開前にメールアドレスを差し替える
- `https://joyonelabs.com/privacy.html` が表示できることを確認してからアプリ内URLを差し替える
- `https://joyonelabs.com/app-ads.txt` が表示できることを確認する

