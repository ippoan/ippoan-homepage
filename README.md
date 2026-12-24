# 合同会社一歩庵のサイト

https://home.ippoan.org/ 。組み立ての要らない静的なページで、`public/` をそのまま配る。

- `public/index.html`: 会社のページ。2026-03 に出した版を、元のソースが見つからないため、公開されていたページから作り直した
- `public/privacy/employee-app.html`: 一歩庵社員アプリのプライバシーポリシー。Google Play に出している住所なので、動かさない。文を変えたら制定日の下に改定日を足す
- `public/privacy/employee-app-delete.html`: 一歩庵社員アプリの登録とデータの消し方。Google Play に出している住所なので、動かさない
- 見る: `npx wrangler dev` / 公開する: `npx wrangler deploy`
