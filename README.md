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

## GitHub Pages DNS 設定

GitHub Pages 側の custom domain は `joyonelabs.com` にする。

Xserver DNS では apex domain の `joyonelabs.com` に次の `A` レコードを設定する。

| 種別 | ホスト名 | 値 |
| --- | --- | --- |
| A | 空欄または `@` | `185.199.108.153` |
| A | 空欄または `@` | `185.199.109.153` |
| A | 空欄または `@` | `185.199.110.153` |
| A | 空欄または `@` | `185.199.111.153` |

`www.joyonelabs.com` も使う場合は、追加で次を設定する。

| 種別 | ホスト名 | 値 |
| --- | --- | --- |
| CNAME | `www` | `joyonelabs.github.io` |

DNS 反映後、GitHub Pages の `Enforce HTTPS` を有効化する。DNS 反映には最大24時間かかる場合がある。
