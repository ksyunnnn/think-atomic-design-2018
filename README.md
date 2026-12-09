# 第１回AtomicDesignについて考える会：参加者のアンケート結果

[第１回AtomicDesignについて考える会](https://thinkatomicdesign.connpass.com/event/110159/)（2018-12-10）の参加者のアンケート結果を、登壇者向けに公開したページのアーカイブ。2018-11-21 に Firebase Hosting（プロジェクト `static-ksyunnnn`）へ公開した。

- URL：https://static-ksyunnnn.web.app/ThinkAtomicDesign/
- 公開時の URL：https://static.syunsukekobashi.co/ThinkAtomicDesign/ （ドメインの割り当ては外れている）

## 中身

- `public/`：2018-11-21 に公開したビルド済みのファイル。2026-12-09 に公開中のサイトから取得した。
- `public/ThinkAtomicDesign/data.json`：アンケートの回答。スプレッドシート「AtomicDesignについて考える会」の public タブのうち、`times` が 1 の行を、ページが読む形（1 回答 1 件、キーは質問名と「職種」）にしたもの。
- `src/`：ソースマップから取り出したもとのコード。Header は変換後の形（`index.compiled.js`）しか残っていない。`package.json` と `src/assets/variable.scss` は残っていないため、ビルドはできない。

## 公開時からの変更

`public/ThinkAtomicDesign/static/js/app.5cf9ffd433eee66be6d5.js` の 2 か所だけを書き換えた。ソースマップは書き換えていない。

- 回答の取得先：Google Apps Script（`https://script.google.com/macros/s/AKfycbx2rkfiMpCWmrJxxwO4Rjw2ouh4NDNGaYZjiUVKQTZ2Q2hMeGc/exec`、停止済み）→ `./data.json`
- ロゴ：`https://static.syunsukekobashi.co/ThinkAtomicDesign/static/logo.png` → `./static/logo.png`

公開時との違い：public タブでは 3 件の回答に職種が入っていない。並び順は connpass の申し込み順で、公開時に GAS が返していた順と同じかはわからない。

## デプロイ

```
npx firebase-tools deploy --only hosting
```
