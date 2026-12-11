# Eri — つくったもの

Eriが作ったアプリや道具をまとめる、GitHub Pages向けの静的サイト。

## 構成

- `index.html` — トップページとアプリ一覧
- `styles.css` — サイト共通の見た目
- `js/main.js` — 困りごとに線を引く演出
- `icons/` — アプリのアイコン画像
- `privacy/` — アプリごとのプライバシーポリシー
- `support/` — アプリごとのサポートページ
- `graphooo/index.html` — Graphoooのサポート（日英併記、`/graphooo/`）
- `graphooo/privacy/index.html` — Graphoooのプライバシーポリシー（日英併記、`/graphooo/privacy/`）
- `denki-no-kobako/index.html` — でんきの小箱のサポート（日英併記、`/denki-no-kobako/`）
- `denki-no-kobako/privacy/index.html` — でんきの小箱のプライバシーポリシー（`/denki-no-kobako/privacy/`）
- `assets/` — favicon、Apple Touch Icon、OGP画像

## アプリを追加する

1. `index.html` の該当セクションで `article.product` を丸ごと複製する。
2. 困りごと、アプリ名、対応OS、説明、リンクを編集する。
3. `icons/<slug>.png` を置き、`img` のパスと頭文字フォールバックを編集する。
4. 個別サイトにポリシーがある場合は、その `/privacy` URLを設定する。このサイトで管理する場合だけ `privacy/<slug>.html` に既存本文を配置する。

未確定URLに `#` や推測したURLは入れず、`todo-link` と `TODO` コメントを残す。

アプリ一覧は jenifactory.net/apps/ を正とし、掲載するアプリ・並び順・困りごとと説明の文言をそれに合わせる（2026年12月11日時点で公開中の8本）。準備中のアプリが無い間は「まもなく」セクションを置かない。

Graphooo、Tametoko、でんきの小箱のサポートとポリシーは、このリポジトリの `graphooo/`、`support/`・`privacy/`、`denki-no-kobako/` 配下で管理する。App Storeに登録したプライバシーポリシーのURLがここを指しているため、これらのパスは動かさない。

現在、「そのほか」にはEri名義のnoteのみ掲載している。ハンドルネームで公開している制作物や、掲載品質を確認中の制作物は含めない。
