# Kessai Guard 紹介ページ

WooCommerce 用プラグイン Kessai Guard（決済ガード）の紹介ページです。GitHub Pages で公開しています。

- 公開先（日本語）：https://tystudio-jp.github.io/kessai-guard/
- 公開先（英語）：https://tystudio-jp.github.io/kessai-guard/en/
- 対象の版：1.4.0（説明は 2026-12-28 に readme と画面の文で照合）
- 無料版：https://wordpress.org/plugins/tystudio-kessai-guard/

## ページ

| ファイル | 内容 |
|---|---|
| `index.html` | 日本語のトップページ |
| `en/index.html` | 英語のトップページ |
| `en/card-testing-first-hour.html` | 記事（英語）：カードテスト攻撃を受けたときの最初の1時間 |
| `ja/credit-master-woocommerce.html` | 記事：WooCommerce でクレジットマスター攻撃を防ぐ |
| `ja/checklist-5.html` | 記事：セキュリティ・チェックリスト⑤の書き方 |
| `sitemap.xml` | 上の5ページのサイトマップ（日本語・英語の対応つき） |
| `img/` | 画面写真（`img/en/` は英語の管理画面） |

## 直すときの決まり

- 日本語と英語は同じ日に直し、機能・上限・価格・期限の説明を食い違わせません。
- 説明の出どころは、公開する版の readme とプラグインの画面です。確かめられない数字や評判は書きません。
- JavaScript、外部のフォント・スクリプト、解析は使いません（構造化データは除く）。
- 価格を変えたら、価格表と `index.html`・`en/index.html` の構造化データの両方を直します。

## サイトマップの送信

このサイトはプロジェクトサイト（`/kessai-guard/` の下）なので、`robots.txt` を置いても検索エンジンには読まれません。サイトマップは Google Search Console で `https://tystudio-jp.github.io/kessai-guard/sitemap.xml` を送信してください（オーナーの作業）。ページを増やしたら `sitemap.xml` に足し、`lastmod` を更新します。

## 画面写真について

画面写真のお店・住所・電話番号・メールアドレス・データはすべて架空のものです（郵便番号 000-0000、0 を並べた電話番号、`example` のドメインなど）。実在する住所や番号を写さないでください。
