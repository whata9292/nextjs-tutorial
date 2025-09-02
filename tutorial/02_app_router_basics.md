# 第2章: App Routerの基礎

Next.js 13で導入されたApp Routerの基本概念を学びます。

## 📋 この章で学ぶこと

- App RouterとPages Routerの違い
- ファイルベースルーティング
- レイアウトとページの仕組み
- Server ComponentsとClient Components

## 🛠️ 今回の章で使うコマンド

```bash
# ファイル・ディレクトリ作成
mkdir app/about
touch app/about/page.tsx

# 開発サーバー起動（変更確認のため）
npm run dev
```

## 1. App Routerとは

### 1.1 従来のPages Routerとの違い

**Pages Router（〜Next.js 12）**
- `pages/` ディレクトリベース
- ファイル名がルートになる
- `_app.js`, `_document.js` で全体設定

**App Router（Next.js 13+）**
- `app/` ディレクトリベース  
- フォルダ名がルートになる
- `layout.tsx`, `page.tsx` でページ構成
- Server Componentsがデフォルト

### 1.2 App Routerの利点

- **Server Components**: サーバーサイドでレンダリング、パフォーマンス向上
- **Streaming**: ページの部分的な読み込み
- **Nested Layouts**: 階層的なレイアウト
- **Co-location**: コンポーネントとページを同じ場所に配置

## 2. ファイルベースルーティング

### 2.1 基本的なルート構造

```
app/
├── layout.tsx          # ルートレイアウト
├── page.tsx           # / (ホームページ)
├── about/
│   └── page.tsx       # /about
├── blog/
│   ├── page.tsx       # /blog
│   └── [slug]/
│       └── page.tsx   # /blog/[任意の文字列]
└── dashboard/
    ├── layout.tsx     # /dashboard/* 共通レイアウト
    ├── page.tsx       # /dashboard
    └── settings/
        └── page.tsx   # /dashboard/settings
```

### 2.2 特殊なファイル名

- `page.tsx`: そのルートのページコンポーネント
- `layout.tsx`: そのルートとサブルートの共通レイアウト
- `loading.tsx`: ローディング画面
- `error.tsx`: エラー画面
- `not-found.tsx`: 404ページ

## 3. 実践: Aboutページの作成

### 3.1 ディレクトリ作成

```bash
mkdir app/about
```

### 3.2 About ページの作成

`app/about/page.tsx` を作成：

```tsx
export default function About() {
  return (
    <div className="min-h-screen p-8">
      <div className="max-w-4xl mx-auto">
        <h1 className="text-4xl font-bold text-gray-900 mb-6">
          このサイトについて
        </h1>
        <div className="prose prose-lg">
          <p className="text-gray-700 leading-relaxed">
            Next.js App Router + TypeScript + Tailwind CSS を使った
            学習教材プロジェクトです。
          </p>
          <p className="text-gray-700 leading-relaxed">
            モダンなWeb開発の基礎から実践的なアプリケーション開発まで、
            段階的に学べる構成になっています。
          </p>
        </div>
      </div>
    </div>
  );
}
```

### 3.3 確認

開発サーバーが起動していることを確認し、[http://localhost:3000/about](http://localhost:3000/about) にアクセスしてAboutページが表示されることを確認してください。

## 4. レイアウトの理解

### 4.1 ルートレイアウト（`app/layout.tsx`）

```tsx
import type { Metadata } from 'next';
import './globals.css';

export const metadata: Metadata = {
  title: 'Next.js Tutorial',
  description: 'Next.js App Router学習教材',
};

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="ja">
      <body>{children}</body>
    </html>
  );
}
```

**重要ポイント**:
- すべてのページで共有されるレイアウト
- `<html>` と `<body>` を含む必要がある
- `metadata` でSEO設定が可能

### 4.2 Nested Layout（入れ子レイアウト）

`app/dashboard/layout.tsx` の例：

```tsx
export default function DashboardLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <div className="flex">
      <nav className="w-64 bg-gray-800 text-white p-4">
        {/* サイドバーナビゲーション */}
      </nav>
      <main className="flex-1 p-8">
        {children}
      </main>
    </div>
  );
}
```

## 5. Server ComponentsとClient Components

### 5.1 Server Components（デフォルト）

```tsx
// app/page.tsx
export default async function Home() {
  // サーバーサイドで実行される
  const data = await fetch('https://api.example.com/data');
  const posts = await data.json();

  return (
    <div>
      <h1>サーバーコンポーネント</h1>
      {posts.map(post => (
        <article key={post.id}>
          <h2>{post.title}</h2>
        </article>
      ))}
    </div>
  );
}
```

### 5.2 Client Components

```tsx
'use client'; // この行が必要

import { useState } from 'react';

export default function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>
    </div>
  );
}
```

**Server Componentsの利点**:
- サーバーサイドレンダリング
- バンドルサイズの削減
- SEOフレンドリー

**Client Componentsが必要な場合**:
- インタラクティブな機能（onClick, useState等）
- ブラウザ専用API（localStorage等）
- React Hooks

## 6. メタデータの設定

### 6.1 静的メタデータ

```tsx
import type { Metadata } from 'next';

export const metadata: Metadata = {
  title: 'About | Next.js Tutorial',
  description: 'Next.js学習教材について',
};

export default function About() {
  // ...
}
```

### 6.2 動的メタデータ

```tsx
export async function generateMetadata({
  params,
}: {
  params: { slug: string };
}): Promise<Metadata> {
  const post = await fetchPost(params.slug);
  
  return {
    title: post.title,
    description: post.excerpt,
  };
}
```

## ✅ チェックリスト

この章の内容を理解できたかチェックしてみましょう：

- [ ] App RouterとPages Routerの違いを理解している
- [ ] ファイルベースルーティングの仕組みを理解している
- [ ] `/about` ページが正常に表示される
- [ ] `layout.tsx` と `page.tsx` の役割を理解している
- [ ] Server ComponentsとClient Componentsの違いを理解している

## 🎯 完成イメージ

![Aboutページ](../public/images/tutorial/02_about_page.png)
*（画像は後で追加予定）*

---

← [第1章: インストールと環境構築](./01_installation.md) | **次へ**: [第3章: ルーティングとナビゲーション](./03_routing_navigation.md) →