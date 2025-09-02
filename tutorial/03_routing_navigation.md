# 第3章: ルーティングとナビゲーション

App Routerでのルーティングシステムとナビゲーション機能を学びます。

## 📋 この章で学ぶこと

- 動的ルーティング（Dynamic Routes）
- ナビゲーション（Link, useRouter）
- ルートグループとパラレルルート
- インターセプティングルート

## 🛠️ 今回の章で使うコマンド

```bash
# ディレクトリとファイル作成
mkdir -p app/blog/\[slug\]
mkdir -p app/products/\[...slug\]
touch app/blog/page.tsx
touch app/blog/\[slug\]/page.tsx

# 開発サーバー起動
npm run dev
```

## 1. 静的ルーティングと動的ルーティング

### 1.1 静的ルーティング

```
app/
├── page.tsx           # /
├── about/
│   └── page.tsx       # /about
└── contact/
    └── page.tsx       # /contact
```

### 1.2 動的ルーティング

```
app/
├── blog/
│   ├── page.tsx           # /blog
│   └── [slug]/
│       └── page.tsx       # /blog/任意の文字列
├── products/
│   └── [category]/
│       └── [id]/
│           └── page.tsx   # /products/カテゴリ/ID
└── docs/
    └── [...slug]/
        └── page.tsx       # /docs/任意の階層
```

## 2. 実践: ブログページの作成

### 2.1 ブログ一覧ページ

`app/blog/page.tsx` を作成：

```tsx
import Link from 'next/link';

const blogPosts = [
  {
    slug: 'nextjs-tutorial',
    title: 'Next.js チュートリアル始めました',
    excerpt: 'Next.js App Routerの基本を学んでいきます',
    date: '2024-01-15',
  },
  {
    slug: 'typescript-tips',
    title: 'TypeScript Tips集',
    excerpt: '実用的なTypeScriptのテクニック',
    date: '2024-01-10',
  },
  {
    slug: 'tailwind-components',
    title: 'Tailwind CSSで作るコンポーネント',
    excerpt: '再利用可能なUIコンポーネントの作り方',
    date: '2024-01-05',
  },
];

export default function BlogPage() {
  return (
    <div className="min-h-screen p-8">
      <div className="max-w-4xl mx-auto">
        <h1 className="text-4xl font-bold text-gray-900 mb-8">
          ブログ
        </h1>
        
        <div className="grid gap-6">
          {blogPosts.map((post) => (
            <article 
              key={post.slug}
              className="border border-gray-200 rounded-lg p-6 hover:shadow-md transition-shadow"
            >
              <h2 className="text-2xl font-semibold text-gray-900 mb-2">
                <Link 
                  href={`/blog/${post.slug}`}
                  className="hover:text-blue-600 transition-colors"
                >
                  {post.title}
                </Link>
              </h2>
              <p className="text-gray-600 mb-3">
                {post.excerpt}
              </p>
              <time className="text-sm text-gray-500">
                {post.date}
              </time>
            </article>
          ))}
        </div>
      </div>
    </div>
  );
}
```

### 2.2 動的ルーティングでブログ記事ページ

`app/blog/[slug]/page.tsx` を作成：

```tsx
import { notFound } from 'next/navigation';
import Link from 'next/link';

// 仮のブログデータ
const blogPosts = {
  'nextjs-tutorial': {
    title: 'Next.js チュートリアル始めました',
    content: `
      Next.js App Routerは従来のPages Routerから大幅に進化しました。
      
      主な新機能：
      - Server Components
      - Streaming
      - Nested Layouts
      - Co-location
      
      このチュートリアルでは、これらの機能を実際に使いながら学んでいきます。
    `,
    date: '2024-01-15',
    author: 'Tutorial Author',
  },
  'typescript-tips': {
    title: 'TypeScript Tips集',
    content: `
      実用的なTypeScriptのテクニックを紹介します。
      
      1. Union Types の活用
      2. Generic Types の基本
      3. Utility Types の使い方
      4. Type Guards の実装
      
      これらのテクニックを覚えることで、より安全なコードが書けるようになります。
    `,
    date: '2024-01-10',
    author: 'Tutorial Author',
  },
  'tailwind-components': {
    title: 'Tailwind CSSで作るコンポーネント',
    content: `
      Tailwind CSSを使って再利用可能なUIコンポーネントを作る方法を学びます。
      
      - ボタンコンポーネント
      - カードコンポーネント
      - モーダルコンポーネント
      - フォームコンポーネント
      
      デザインシステムの基礎となるコンポーネントを一緒に作っていきましょう。
    `,
    date: '2024-01-05',
    author: 'Tutorial Author',
  },
};

type BlogPostPageProps = {
  params: {
    slug: string;
  };
};

export default function BlogPostPage({ params }: BlogPostPageProps) {
  const post = blogPosts[params.slug as keyof typeof blogPosts];

  if (!post) {
    notFound();
  }

  return (
    <div className="min-h-screen p-8">
      <div className="max-w-4xl mx-auto">
        <nav className="mb-8">
          <Link 
            href="/blog"
            className="text-blue-600 hover:text-blue-800 transition-colors"
          >
            ← ブログ一覧に戻る
          </Link>
        </nav>

        <article>
          <header className="mb-8">
            <h1 className="text-4xl font-bold text-gray-900 mb-4">
              {post.title}
            </h1>
            <div className="flex items-center text-gray-600 text-sm">
              <span>by {post.author}</span>
              <span className="mx-2">•</span>
              <time>{post.date}</time>
            </div>
          </header>

          <div className="prose prose-lg max-w-none">
            {post.content.split('\\n').map((paragraph, index) => (
              <p key={index} className="mb-4 text-gray-700 leading-relaxed">
                {paragraph.trim()}
              </p>
            ))}
          </div>
        </article>
      </div>
    </div>
  );
}

// 静的パラメータの生成（オプション）
export function generateStaticParams() {
  return Object.keys(blogPosts).map((slug) => ({
    slug,
  }));
}
```

## 3. ナビゲーション

### 3.1 Link コンポーネント

```tsx
import Link from 'next/link';

export default function Navigation() {
  return (
    <nav>
      <Link href="/">ホーム</Link>
      <Link href="/about">About</Link>
      <Link href="/blog">ブログ</Link>
    </nav>
  );
}
```

**Link の特徴**:
- クライアントサイドナビゲーション
- プリフェッチ機能（デフォルト有効）
- SEOフレンドリー

### 3.2 useRouter フック

```tsx
'use client';

import { useRouter } from 'next/navigation';

export default function BackButton() {
  const router = useRouter();

  return (
    <button 
      onClick={() => router.back()}
      className="px-4 py-2 bg-blue-500 text-white rounded"
    >
      戻る
    </button>
  );
}
```

**useRouter の主要メソッド**:
- `push(href)`: ページ遷移
- `back()`: 前のページに戻る
- `forward()`: 次のページに進む
- `refresh()`: 現在のページをリフレッシュ

## 4. Catch-all Routes（キャッチオールルート）

### 4.1 基本的なCatch-all Routes

```
app/
└── docs/
    └── [...slug]/
        └── page.tsx
```

```tsx
// app/docs/[...slug]/page.tsx
type DocsPageProps = {
  params: {
    slug: string[];
  };
};

export default function DocsPage({ params }: DocsPageProps) {
  const { slug } = params;
  
  return (
    <div>
      <h1>Docs</h1>
      <p>現在のパス: /docs/{slug.join('/')}</p>
    </div>
  );
}
```

**マッチするURL例**:
- `/docs/getting-started` → `slug: ['getting-started']`
- `/docs/api/authentication` → `slug: ['api', 'authentication']`
- `/docs/guides/deployment/vercel` → `slug: ['guides', 'deployment', 'vercel']`

### 4.2 Optional Catch-all Routes

```
app/
└── shop/
    └── [[...slug]]/
        └── page.tsx
```

二重角括弧 `[[...slug]]` を使うと、親ルート（`/shop`）もマッチします。

## 5. ルートグループ

### 5.1 ルートグループの基本

```
app/
├── (marketing)/        # ルートグループ（URLに影響しない）
│   ├── about/
│   │   └── page.tsx   # /about
│   └── contact/
│       └── page.tsx   # /contact
└── (shop)/            # 別のルートグループ
    ├── products/
    │   └── page.tsx   # /products
    └── cart/
        └── page.tsx   # /cart
```

### 5.2 異なるレイアウトの適用

```tsx
// app/(marketing)/layout.tsx
export default function MarketingLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <div className="bg-white">
      <nav className="bg-blue-600 text-white p-4">
        Marketing Navigation
      </nav>
      {children}
    </div>
  );
}
```

```tsx
// app/(shop)/layout.tsx
export default function ShopLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <div className="bg-gray-50">
      <nav className="bg-green-600 text-white p-4">
        Shop Navigation
      </nav>
      {children}
    </div>
  );
}
```

## 6. ナビゲーションバーの改善

### 6.1 共通ナビゲーションコンポーネント

`app/components/Navigation.tsx` を作成：

```tsx
'use client';

import Link from 'next/link';
import { usePathname } from 'next/navigation';

const navigation = [
  { name: 'ホーム', href: '/' },
  { name: 'About', href: '/about' },
  { name: 'ブログ', href: '/blog' },
];

export default function Navigation() {
  const pathname = usePathname();

  return (
    <nav className="bg-white shadow-md">
      <div className="max-w-4xl mx-auto px-8">
        <div className="flex justify-between h-16">
          <div className="flex items-center">
            <Link href="/" className="text-2xl font-bold text-gray-900">
              Next.js Tutorial
            </Link>
          </div>
          
          <div className="flex items-center space-x-8">
            {navigation.map((item) => (
              <Link
                key={item.href}
                href={item.href}
                className={`text-sm font-medium transition-colors ${
                  pathname === item.href
                    ? 'text-blue-600 border-b-2 border-blue-600'
                    : 'text-gray-700 hover:text-gray-900'
                }`}
              >
                {item.name}
              </Link>
            ))}
          </div>
        </div>
      </div>
    </nav>
  );
}
```

### 6.2 レイアウトに追加

`app/layout.tsx` を更新：

```tsx
import type { Metadata } from 'next';
import Navigation from './components/Navigation';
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
      <body>
        <Navigation />
        {children}
      </body>
    </html>
  );
}
```

## ✅ チェックリスト

この章の内容を理解できたかチェックしてみましょう：

- [ ] 静的ルーティングと動的ルーティングの違いを理解している
- [ ] `[slug]` を使った動的ルートが作成できる
- [ ] Link コンポーネントでナビゲーションができる
- [ ] useRouter フックでプログラマティックナビゲーションができる
- [ ] ブログ一覧とブログ記事詳細ページが正常に動作する

## 🎯 完成イメージ

![ブログ一覧ページ](../public/images/tutorial/03_blog_list.png)
![ブログ記事詳細ページ](../public/images/tutorial/03_blog_post.png)
*（画像は後で追加予定）*

---

← [第2章: App Routerの基礎](./02_app_router_basics.md) | **次へ**: [第4章: データ取得](./04_data_fetching.md) →