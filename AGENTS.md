# cityfall-legal

iOS アプリ「CITYFALL」の法務ページ（プライバシーポリシー・利用規約・サポート・特定商取引法に基づく表記）。素の HTML を GitHub Pages で `https://jsakuta.github.io/cityfall-legal/` に公開している。

- 作業の前に、4アプリ共通の決まり `~/.agents/shared/personal-apps.md` を読む（置くページと URL・章の並び・問い合わせ・個人情報）
- 日本語は `privacy.html`・`terms.html`・`support.html`・`tokushoho.html`、英語は `en/` の下に同じ名前で置く（特定商取引法の表記は日本語だけ）。上部の切り替えと下部のリンクは、各ページに直接書いてある。ページを足したら全ページの両方を直す
- 2026-12-21 に、ゲームのサイト（`cityfall` リポジトリの `web/public`、`cityfall-game.pages.dev`）から分けた。古い URL（`cityfall-game.pages.dev/privacy.html` など）は、cityfall の `web/public` に残した転送だけのページ（`privacy.html`・`support.html`・`tokushoho.html`）がここへ送っている。App Store の版がすべて新しい URL になるまで消さない
- プライバシーポリシーは、Web 版（`/play/`）を止めている前提の中身にしてある。Web 版をまた出すときは、cityfall の `git log` で 2026-12-21 より前の `web/public/privacy.html` の `web-play:on` の中身を見て、ここへ書き足す
- 問い合わせのリンクは、1ページに1か所だけ置く。宛先は「CITYFALL お問い合わせ」の Google フォーム（日英兼用）で、メールアドレスは書かない
- このリポジトリは公開なので、氏名・メールアドレス・住所を、ページにもコミットにも入れない
- 日本語のページは語の途中で折れないよう、`doc.css` で `word-break: keep-all` にし、本文の文節の切れ目に `<wbr>` を入れてある（BudouX で判定。開き括弧の直後と、閉じ括弧・句読点の直前には入れない）。文を書き足したら、足した文にも `<wbr>` を入れる。入れないと、その文は句読点の後か、行に収まらなくなった位置でしか折れない
- 英語の箇条書きは、項目の終わりにピリオドを付ける（同じ箇条書きに文が1つでもあれば全項目に付ける。語句を並べただけの箇条書きは付けない）
