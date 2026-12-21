# cityfall-legal

iOS アプリ「CITYFALL」の法務ページ（プライバシーポリシー・利用規約・サポート・特定商取引法に基づく表記）。素の HTML を GitHub Pages で `https://jsakuta.github.io/cityfall-legal/` に公開している。

- 作業の前に、4アプリ共通の決まり `~/.agents/shared/personal-apps.md` を読む（置くページと URL・章の並び・問い合わせ・個人情報）
- 日本語は `privacy.html`・`terms.html`・`support.html`・`tokushoho.html`、英語は `en/` の下に同じ名前で置く（特定商取引法の表記は日本語だけ）。上部の切り替えと下部のリンクは、各ページに直接書いてある。ページを足したら全ページの両方を直す
- 2026-12-21 に、ゲームのサイト（`cityfall` リポジトリの `web/public`、`cityfall-game.pages.dev`）から分けた。古い URL（`cityfall-game.pages.dev/privacy.html` など）は、cityfall の `tools/publish/site_web.py` が書く `_redirects` でここへ転送している。App Store の版がすべて新しい URL になるまで消さない
- プライバシーポリシーは、Web 版（`/play/`）を止めている前提の中身にしてある。Web 版をまた出すときは、cityfall の `git log` で 2026-12-21 より前の `web/public/privacy.html` の `web-play:on` の中身を見て、ここへ書き足す
- 問い合わせのリンクは、1ページに1か所だけ置く。宛先は「CITYFALL お問い合わせ」の Google フォーム（日英兼用）で、メールアドレスは書かない
- このリポジトリは公開なので、氏名・メールアドレス・住所を、ページにもコミットにも入れない
