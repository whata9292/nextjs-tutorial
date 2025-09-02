# Next.js 超初心者向けチュートリアル

Next.js App Router + TypeScript + Tailwind CSS を使った、モダンなWebアプリケーション開発の学習教材です。

## 📋 必要なもの

- **Node.js LTS版** (推奨: v20.x以上)
  - [Node.js公式サイト](https://nodejs.org/)からダウンロード・インストールしてください
- **テキストエディタ** (推奨: [Visual Studio Code](https://code.visualstudio.com/))

## 🚀 クイックスタート

### 1. プロジェクトのセットアップ

```bash
# 依存関係をインストール
npm install

# 開発サーバーを起動
npm run dev
```

### 2. ブラウザで確認

[http://localhost:3000](http://localhost:3000) をブラウザで開いてください。

### 3. Tailwind CSSの動作確認

`app/page.tsx` を編集して、Tailwind CSSクラスが適用されることを確認してみましょう：

```tsx
<div className="bg-blue-500 text-white p-4 rounded-lg">
  Tailwind CSSが動作しています！
</div>
```

## 📚 学習の進め方

**重要**: すべてのコードを自分で書く必要はありません！`npm install`や`npx`などのCLIコマンドは、Claudeにお任せしてOKです。

### 段階的な学習

1. **基本概念の理解** - [tutorial/01_installation.md](./tutorial/01_installation.md)
2. **App Routerの基礎** - [tutorial/02_app_router_basics.md](./tutorial/02_app_router_basics.md)
3. **ルーティングとナビゲーション** - [tutorial/03_routing_navigation.md](./tutorial/03_routing_navigation.md)
4. **データ取得** - [tutorial/04_data_fetching.md](./tutorial/04_data_fetching.md)
5. **Tailwind CSSによるスタイリング** - [tutorial/05_styling_tailwind.md](./tutorial/05_styling_tailwind.md)
6. **Server Actionsとフォーム** - [tutorial/06_server_actions_forms.md](./tutorial/06_server_actions_forms.md)
7. **テスト（オプション）** - [tutorial/07_testing.md](./tutorial/07_testing.md)
8. **ローカル環境でのデプロイ** - [tutorial/09_deploy_local-first.md](./tutorial/09_deploy_local-first.md)
9. **次のステップ** - [tutorial/10_next_steps.md](./tutorial/10_next_steps.md)

## 🛠️ 利用可能なコマンド

```bash
# 開発サーバー起動
npm run dev

# 本番用ビルド
npm run build

# 本番サーバー起動
npm start

# ESLintでコード検査
npm run lint

# Prettierでコード整形
npm run format

# TypeScriptの型チェック
npm run typecheck

# テスト実行（オプション）
npm test

# テストUI起動（オプション）
npm run test:ui
```

## 🔧 プロジェクト構成

```
.
├── app/                    # App Routerのメインディレクトリ
│   ├── layout.tsx         # ルートレイアウト
│   ├── page.tsx           # ホームページ
│   └── globals.css        # グローバルスタイル
├── public/                # 静的ファイル
├── tutorial/              # 学習教材
├── __tests__/             # テストファイル（オプション）
├── .vscode/               # VSCode設定
│   ├── settings.json      # エディタ設定
│   └── extensions.json    # 推奨拡張機能
├── .editorconfig          # エディタ共通設定
├── .prettierrc            # Prettier設定
├── eslint.config.mjs      # ESLint設定
├── tailwind.config.ts     # Tailwind CSS設定
├── next.config.ts         # Next.js設定
├── tsconfig.json          # TypeScript設定
├── vitest.config.ts       # Vitest設定（オプション）
└── package.json           # 依存関係とスクリプト
```

## 🔍 トラブルシュート

### ポートが使用中のエラー
```bash
# 別のポートで起動
npm run dev -- --port 3001
```

### Node.jsのバージョンエラー
```bash
# Node.jsバージョン確認
node --version

# v20.x以上であることを確認してください
```

### モジュールが見つからないエラー
```bash
# node_modulesを削除して再インストール
rm -rf node_modules package-lock.json
npm install
```

### Tailwind CSSが反映されない
1. `tailwind.config.ts`の設定を確認
2. `app/globals.css`に@tailwindディレクティブが含まれているか確認
3. 開発サーバーを再起動

## 📖 参考リソース

- [Next.js公式ドキュメント](https://nextjs.org/docs)
- [Next.js Learn コース](https://nextjs.org/learn)
- [Tailwind CSS公式ドキュメント](https://tailwindcss.com/docs)
- [TypeScript公式ドキュメント](https://www.typescriptlang.org/docs)

## 🚀 上級者向け機能

- **CI/CD**: GitHub ActionsやVercelでの自動デプロイ
- **デプロイ**: Vercel、Netlify、AWSでの本番環境構築
- **パフォーマンス最適化**: 画像最適化、コード分割、キャッシュ戦略

これらの上級機能については、基本チュートリアル完了後にadvancedセクションでカバーします。

## 💡 Tips

- 各章の最後にあるチェックリストで理解度を確認しましょう
- 分からないことがあれば、公式ドキュメントを参照してください
- 実際に手を動かして、コードを書きながら学習することが重要です
- 必要に応じてGit Hooksも後で追加できます

---

Happy coding! 🎉