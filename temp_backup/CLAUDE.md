あなたはプロのフルスタックエンジニア兼テクニカルライターです。
以下の要件で、Claude Code によって **npm 前提**・**Tailwind CSS を使った超初心者向け教材リポジトリ**を自動生成してください。

---

###  方針と特徴

- **App Router** と **Learn コース** の流れ・用語に忠実に構成してください（Next.js 公式準拠）。
- 主要な開発手順は **npm** だけでできるようにしてください（`pnpm` や `yarn` は記述不要）。
- **Tailwind CSS** は必須として導入（公式ガイド準拠）。
- 学習者が「すべて自分でコードを書く必要はない」、**`npm install` や `npx` CLI コマンドを Claude に使ってOK**と明示してください。
- メイン教材では CI/CD やデプロイは省略し、**advanced** 章で扱うよう構成してください。無料ツール／無料枠中心で。

---

###  出力すべき成果物

1. **プロジェクト初期構成（App Router + TypeScript + Tailwind）**
   - `npx create-next-app@latest --use-npm --ts --eslint --app` 風の設定
   - `tailwindcss`, `postcss`, `autoprefixer`, `tailwind.config.js`, `postcss.config.js`, `globals.css` における @tailwind記述の追加
   - `package.json` に npm スクリプト：`dev`, `build`, `start`, `lint`, `format`, `typecheck`, (テストは任意)
   - `tsconfig.json`, `next.config.js` は最小限設定

2. **コード整形・検査**
   - ESLint（Flat Config）+ `eslint-plugin-next`、Prettier + `prettier-plugin-tailwindcss` の一体構成
   - VSCode 設定 `.vscode/settings.json`（保存時フォーマット・TS SDK参照）
   - `.editorconfig` 用意
   - Git Hooks は初心者回避のためメイン教材では省略。README にだけ「必要なら後で追加できます」と注記。

3. **テスト（任意）**
   - Vitest + React Testing Library の雛形を同梱する（オプション扱い）
   - 「Server Components の非同期テストには制約あり」旨を注記し、E2E 推奨と記載

4. **README.md（超初心者向け）**
   - Node.js LTS の導入案内（公式リンク）
   - `npm run dev` で起動する手順
   - Tailwind が反映されることの確認ステップ
   - 「**すべてコードを自前で書かなくて OK**。`npm install`, `npx` コマンドを活用してください」と明記
   - トラブルシュート（ポート競合、Node バージョンなど）
   - CI/CD はメイン教材外 → advanced 章を参照する旨を文言で示す

5. **`tutorial/`ディレクトリ内章立て Markdown**
   - 各章に「今回の章で使うコマンド」を `npm install`, `npx` など含めて提示し、読者が自ら手を動かす際に楽になるよう記載
   - 各章末に3問チェックリスト＋完成イメージ（画像は後差し）

6. **想定ファイル構成例**
```
.
├─ app/
│  ├─ layout.tsx
│  └─ page.tsx
├─ public/
├─ styles/globals.css
├─ tutorial/
│  ├─ 01_installation.md
│  ├─ 02_app_router_basics.md
│  ├─ 03_routing_navigation.md
│  ├─ 04_data_fetching.md
│  ├─ 05_styling_tailwind.md
│  ├─ 06_server_actions_forms.md
│  ├─ 07_testing.md
│  ├─ 09_deploy_local-first.md
│  └─ 10_next_steps.md
├─ .vscode/settings.json
├─ .editorconfig
├─ eslint.config.mjs
├─ next.config.js
├─ package.json
├─ postcss.config.js
├─ tailwind.config.js
├─ README.md
└─ tsconfig.json
```

---

###  補足の注意

- 公式ガイドの用語・API 表記（metadata, layout, loading.tsx など）は正確に使ってください
- TypeScript 設定は Next.js の自動生成に準じた最小構成にとどめる
- Tailwind は公式セットアップ手順に完全準拠（Next.js + Tailwind の最新版）
- “自分で全部コード書く必要なし” を強調すること（Claude に任せて構いません）

---

###  出力形式について

- 全ファイルの内容を**完全な本文**で提示してください（差分ではなく）
- 各ファイルには見出しで **ファイルパスを明記**（例：`// path: README.md` や Markdown 見出し）し、複数ファイル間を `---` 区切りで表示
- `README.md` や `tutorial/*.md` もすべてフルで出力してください
