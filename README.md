# okiyuki.tokyo

大木基至(Motoyuki Oki)の個人サイト <https://okiyuki.tokyo> のソースです。GitHub Pages で `main` ブランチのルートをそのまま配信しています(ビルドなし)。

## 構成

| パス | 内容 |
|---|---|
| `index.html` | ページ本体(1ページ) |
| `books/` | データビジュアライゼーション「茂る本と伸びる根」(1ファイルで完結。サムネイルと SNS 共有用の画像は `img/books.webp` と `img/books-ogp.png`) |
| `style.css` | 余白・配置・カードなど、このサイト固有のスタイル |
| `dads/` | [デジタル庁デザインシステム コードスニペット(HTML版)](https://github.com/digital-go-jp/design-system-example-components-html)の CSS(無改変、MIT ライセンス) |
| `img/` | 画像。`ogp.png` は SNS 共有用(1200×630) |

## 更新方法

`index.html` を編集して `main` に push すると反映されます。

- 登壇を追加: `id="talks"` の表の先頭に `<tr>` を1行足す
- 論文を追加: `id="papers"` の表に `<tr>` を1行足す(新しい順。博士論文は先頭)
- 更新したら、フッターの更新日も変える

手元で確認: `python3 -m http.server` を実行して <http://localhost:8000> を開く。
