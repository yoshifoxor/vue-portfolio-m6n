# Nuxt Portfolio

JavaScriptデベロッパー向けのモダンなポートフォリオサイト。Nuxt 3とContent Module を使用して、ブログ機能付きの個人ポートフォリオを実現しています。

## 🌟 特徴

- **Nuxt 3** - Vue 3ベースの最新フレームワーク
- **ブログ機能** - Markdownベースの記事管理
- **レスポンシブデザイン** - モバイル対応の美しいUI
- **ページネーション** - ブログ記事の効率的な表示
- **画像最適化** - Nuxt Imageによる自動最適化
- **高速ビルド** - 静的サイト生成（SSG）対応

## 📁 プロジェクト構成

```
├── components/           # Vue コンポーネント
│   ├── footer.vue       # フッターコンポーネント
│   ├── header.vue       # ヘッダーコンポーネント
│   ├── pagenation.vue   # ページネーション
│   └── prevNext.vue     # 前後ナビゲーション
├── content/
│   └── blog/            # ブログ記事（Markdown）
├── layouts/
│   └── default.vue      # デフォルトレイアウト
├── pages/
│   ├── index.vue        # ホームページ
│   ├── contact.vue      # お問い合わせページ
│   └── blog/
│       ├── index.vue    # ブログ一覧
│       ├── [id].vue     # ブログ詳細
│       └── page/
│           └── [pagenation].vue  # ブログページネーション
├── public/              # 静的アセット
│   └── images/          # 画像ファイル
├── server/
│   └── api/             # サーバーAPI（未実装）
├── assets/
│   └── styles/          # CSSスタイル
├── app.vue              # ルートコンポーネント
├── nuxt.config.ts       # Nuxt設定
└── package.json         # 依存パッケージ
```

## 🚀 クイックスタート

### 必要な環境

- **Node.js** 18.0.0以上
- **pnpm** 8.0.0以上（推奨）

### インストール

```bash
# 依存関係をインストール
pnpm install
```

### 開発サーバーの起動

```bash
pnpm dev
```

ブラウザで `http://localhost:3000` を開きます。

### ビルド

```bash
# 本番用ビルド
pnpm build

# プレビュー
pnpm preview

# 静的サイト生成
pnpm generate
```

## 📦 主な依存パッケージ

| パッケージ | バージョン | 説明 |
|-----------|-----------|------|
| nuxt | ^3.20.2 | Nuxt フレームワーク |
| vue | ^3.5.26 | Vue.js フレームワーク |
| vue-router | ^4.6.4 | ルーティング管理 |
| @nuxt/content | ^2.0.0 | Markdownコンテンツ管理 |
| @nuxt/image | ^2.0.0 | 画像最適化 |

## 🎨 スタイルファイル

プロジェクトには複数のCSS ファイルが組織されています：

- `common.css` - グローバルスタイル
- `layout.css` - レイアウト関連
- `index.css` - ホームページスタイル
- `blog.css` - ブログページスタイル
- `contact.css` - お問い合わせページスタイル
- `singleblog.css` - ブログ詳細ページスタイル

## 📝 ブログ記事の追加

`content/blog/` ディレクトリにMarkdown ファイルを追加するだけで、自動的にブログ記事として表示されます。

```markdown
# 記事のタイトル

記事の本文...
```

## 🔧 設定

`nuxt.config.ts` でプロジェクト全体の設定を管理します：

- Nuxtモジュール（Content、Image）の有効化
- CSS ファイルのグローバルインポート
- 開発ツール（devtools）の設定
