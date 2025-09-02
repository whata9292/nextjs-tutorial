# 第1章: インストールと環境構築

この章では、Next.js開発に必要な環境を整えます。

## 📋 この章で学ぶこと

- Node.js LTSのインストール
- プロジェクトの初期化
- VSCodeの推奨設定

## 🛠️ 今回の章で使うコマンド

```bash
# Node.jsバージョン確認
node --version
npm --version

# 依存関係インストール
npm install

# 開発サーバー起動
npm run dev
```

## 1. Node.js LTSのインストール

### 1.1 Node.jsの確認

まず、現在のNode.jsバージョンを確認しましょう：

```bash
node --version
```

v20.x以上が必要です。インストールされていない場合は、[Node.js公式サイト](https://nodejs.org/)からLTS版をダウンロードしてください。

### 1.2 npmの確認

Node.jsと一緒にnpmもインストールされています：

```bash
npm --version
```

## 2. プロジェクトの依存関係インストール

```bash
# プロジェクトディレクトリで実行
npm install
```

このコマンドで以下がインストールされます：
- Next.js (React フレームワーク)
- React & React DOM
- TypeScript (型安全性)
- Tailwind CSS (スタイリング)
- ESLint (コード品質)
- Prettier (コードフォーマット)

## 3. 開発サーバーの起動

```bash
npm run dev
```

ブラウザで [http://localhost:3000](http://localhost:3000) にアクセスして、Next.jsの初期画面が表示されることを確認してください。

## 4. VSCode設定の確認

このプロジェクトには既に以下の設定が含まれています：

### 4.1 推奨拡張機能（`.vscode/extensions.json`）
- Prettier - Code formatter
- ESLint
- Tailwind CSS IntelliSense
- TypeScript Importer

### 4.2 エディタ設定（`.vscode/settings.json`）
- 保存時の自動フォーマット
- ESLintの自動修正
- TypeScriptの自動インポート

VSCodeを使用している場合は、推奨拡張機能をインストールしてください。

## 5. プロジェクト構造の理解

```
nextjs-tutorial/
├── app/                    # App Router（Next.js 13+の新しいルーティング）
│   ├── layout.tsx         # 全ページ共通レイアウト
│   ├── page.tsx           # ホームページコンポーネント
│   └── globals.css        # グローバルCSS + Tailwind
├── public/                # 静的ファイル（画像など）
├── node_modules/          # 依存関係（npm installで生成）
├── package.json           # プロジェクト設定・依存関係
├── tsconfig.json          # TypeScript設定
├── tailwind.config.ts     # Tailwind CSS設定
├── next.config.ts         # Next.js設定
└── eslint.config.mjs      # ESLint設定
```

## 6. 重要な設定ファイルの理解

### 6.1 `package.json`
- プロジェクトのメタデータ
- 依存関係の管理
- npmスクリプトの定義

### 6.2 `tsconfig.json`
- TypeScriptコンパイラの設定
- パスエイリアス（`@/` = プロジェクトルート）

### 6.3 `tailwind.config.ts`
- Tailwind CSSの設定
- カスタムテーマやプラグイン

## ✅ チェックリスト

この章の内容を理解できたかチェックしてみましょう：

- [ ] Node.js LTS版（v20.x以上）がインストールされている
- [ ] `npm install` が正常に実行され、依存関係がインストールされた
- [ ] `npm run dev` でローカル開発サーバーが起動する
- [ ] ブラウザで http://localhost:3000 にアクセスしてNext.jsの画面が表示される
- [ ] プロジェクト構造（app/, public/, package.jsonなど）を理解している

## 🎯 完成イメージ

![Next.js初期画面](../public/images/tutorial/01_initial_screen.png)
*（画像は後で追加予定）*

---

**次へ**: [第2章: App Routerの基礎](./02_app_router_basics.md) →