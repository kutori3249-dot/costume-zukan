# 大人のコスチューム図鑑（楽天用カタログサイト）

GitHub Pages で公開する静的サイト。`index.html` 1ファイル（CSS/JS内蔵）＋ `images/` の商品画像のみ。
楽天アフィリエイトのリンクを掲載する「楽天用」サイト。アダルト寄りの商品・リンクは置かない（楽天の媒体規約対策）。

## 構成

- `index.html` … サイト本体。商品データはファイル内の `PRODUCTS` 配列
- `images/` … 商品画像（公式画像。楽天直リンクが取れた商品は index.html 内で直リンク）
- `README.md` … このファイル

## GitHub Pages 公開手順

1. GitHubアカウントを作成する（https://github.com/signup）
2. 新しいリポジトリを作成する
   - Repository name 例: `costume-zukan`（公開URLは `https://<ユーザー名>.github.io/costume-zukan/` になる）
   - Public を選択（無料プランでPagesを使うため）
3. このフォルダの中身（`index.html`、`images/`、`README.md`）をリポジトリにアップロードする
   - ブラウザの場合: リポジトリ画面の「Add file」→「Upload files」でドラッグ＆ドロップ
   - `images` フォルダごとアップロードすること
4. リポジトリの「Settings」→ 左メニュー「Pages」を開く
   - Source: 「Deploy from a branch」
   - Branch: `main` / フォルダ: `/ (root)` を選んで Save
5. 数分待つと `https://<ユーザー名>.github.io/costume-zukan/` で公開される
   - Settings → Pages の上部に公開URLが表示される

## 公開後にやること

1. **楽天アフィリエイトに媒体登録**（必須。未登録媒体のリンクは成果が無効になる場合あり）
   - 楽天アフィリエイト → サイト情報の登録・変更 → サイトを追加
   - サイト名: 大人のコスチューム図鑑
   - URL: 公開URL（`https://<ユーザー名>.github.io/costume-zukan/`）
2. **Instagram / Threads のプロフィールリンク**に公開URLを設定
   - Instagram: プロフィール編集 → リンク
   - Threads: プロフィール編集 → リンク
3. 投稿文では「衣装はプロフィールのリンクから」と誘導する

## 商品の追加・更新

`index.html` 内の `PRODUCTS` 配列に1件追加するだけ:

```js
{
  name: "商品名",
  shop: "ショップ名",
  genres: ["サンタ"],          // サンタ / メイド風 / バニー風 / ドレス / ペア・お揃い
  img: "images/xxx.jpg",       // または楽天画像の直リンクURL。空文字 "" でプレースホルダ表示
  desc: "紹介文（軽い色気まで、性的表現は書かない）",
  link: "https://a.r10.to/xxxx" // 楽天アフィリエイトリンク
}
```

- 価格は書かない（変動するため）
- #PR 表記はヘッダー・ボタン・フッターに組み込み済み
- 画像を同梱する場合は `images/` に入れて相対パスで指定する

## 運用ルール（重要）

- サンタドレス級まで。ランジェリー専門店・過激系の商品やリンクは載せない
  （楽天はアダルトコンテンツのある媒体を禁止しており、アカウント全体の停止・報酬没収リスクがあるため）
- モデルは成人女性の衣装のみ。未成年を連想させる表現は使わない
