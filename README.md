# Pokémon App

PokeAPI を使用したポケモン図鑑アプリケーションです。React 19 を使用して構築されており、ポケモンの一覧表示、詳細情報の取得、ページネーション機能を備えています。

## 機能

- 🔍 **ポケモン一覧表示**: PokeAPI から全ポケモンデータを取得して表示
- 📄 **ページネーション**: 次へ・前へボタンで複数ページを閲覧可能
- 🎨 **ポケモンカード**: 各ポケモンの画像、名前、タイプ、ステータスを表示
- ⚡ **レスポンシブデザイン**: 様々なデバイスに対応

## プロジェクト構成

```
src/
├── App.js                 # メインアプリケーションコンポーネント
├── App.css               # アプリケーションスタイル
├── index.js              # アプリケーションエントリーポイント
├── index.css             # グローバルスタイル
├── components/
│   ├── Card/
│   │   ├── Card.js      # ポケモンカードコンポーネント
│   │   └── Card.css     # カードスタイル
│   └── Navbar/
│       ├── Navbar.js    # ナビゲーションバーコンポーネント
│       └── Navbar.css   # ナビゲーションバースタイル
└── utils/
    └── pokemon.js       # PokeAPI通信ユーティリティ
```

## 使用技術

- **React** 19.2.3 - UI フレームワーク
- **PokeAPI** - ポケモンデータソース
- **React Scripts** 5.0.1 - ビルドツール
- **Testing Library** - テストツール

## インストール

```bash
# 依存パッケージのインストール
npm install
```

## 実行方法

### 開発サーバーの起動

```bash
npm start
```

ブラウザが自動的に開き、[http://localhost:3000](http://localhost:3000) でアプリケーションが起動します。

### ビルド

```bash
npm run build
```

本番用にアプリケーションをビルドします。

### テストの実行

```bash
npm test
```

## 主な機能の詳細

### PokeAPI 連携

`utils/pokemon.js` では以下の機能を実装：

- `getAllPokemon()` - ポケモン一覧を取得
- `getPokemon()` - 個別ポケモンの詳細情報を取得

### ポケモンカード表示

`Card` コンポーネントでポケモンの：

- 画像
- 名前（大文字表記）
- タイプ
- HP、攻撃、防御などのステータス

### ページネーション

`Navbar` コンポーネントで前後のページ移動が可能

## ブラウザ対応

- Chrome（最新版）
- Firefox（最新版）
- Safari（最新版）

## 推奨VS Code拡張機能

開発体験を向上させるため、以下の拡張機能をインストールしることをお勧めします：

### 必須

- **[ES7+ React/Redux/React-Native snippets](https://marketplace.visualstudio.com/items?itemName=dsznajder.es7-react-js-snippets)** - Reactコードスニペット
- **[Prettier - Code formatter](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)** - コードフォーマッター
- **[ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)** - JavaScriptのリント

### 推奨

- **[Thunder Client](https://marketplace.visualstudio.com/items?itemName=rangav.vscode-thunder-client)** / **[REST Client](https://marketplace.visualstudio.com/items?itemName=humao.rest-client)** - API テスト用
- **[Debugger for Chrome](https://marketplace.visualstudio.com/items?itemName=msjsdiag.debugger-for-chrome)** - デバッグツール
- **[GitLens](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens)** - Git統合
- **[Peacock](https://marketplace.visualstudio.com/items?itemName=johnpapa.peacock)** - ワークスペースのカラーコーディング

### 便利機能

- **[Auto Rename Tag](https://marketplace.visualstudio.com/items?itemName=formulahendry.auto-rename-tag)** - JSXタグの自動リネーム
- **[CSS Peek](https://marketplace.visualstudio.com/items?itemName=pranaygp.vscode-css-peek)** - CSS定義の確認
- **[Import Cost](https://marketplace.visualstudio.com/items?itemName=wix.vscode-import-cost)** - インポートサイズ表示

## ライセンス

このプロジェクトは MIT ライセンスの下で公開されています。

## 参照

- [PokeAPI Documentation](https://pokeapi.co/)
- [React Documentation](https://react.dev/)
