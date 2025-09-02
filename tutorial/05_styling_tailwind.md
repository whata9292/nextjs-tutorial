# 第5章: Tailwind CSSによるスタイリング

Tailwind CSSを使ったモダンなスタイリング手法を学びます。

## 📋 この章で学ぶこと

- Tailwind CSSの基本概念（ユーティリティファースト）
- よく使うユーティリティクラス
- レスポンシブデザインの実装
- カスタムコンポーネントの作成
- @applyディレクティブの使い方

## 🛠️ 今回の章で使うコマンド

```bash
# 開発サーバー起動（スタイル確認のため）
npm run dev

# Tailwindクラスの整理（Prettierプラグイン）
npm run format
```

## 1. Tailwind CSSの基本概念

### 1.1 ユーティリティファーストとは

従来のCSS：
```css
/* 従来の方法 */
.card {
  background-color: white;
  border-radius: 0.5rem;
  padding: 1.5rem;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
}
```

Tailwind CSS：
```tsx
<div className="bg-white rounded-lg p-6 shadow-md">
  {/* カードコンテンツ */}
</div>
```

### 1.2 よく使うユーティリティクラス

**スペーシング（padding/margin）**
```tsx
<div className="p-4 m-2">     {/* padding: 1rem, margin: 0.5rem */}
<div className="px-6 py-3">   {/* padding: 0.75rem 1.5rem */}
<div className="mt-8 mb-4">   {/* margin-top: 2rem, margin-bottom: 1rem */}
```

**色（背景・テキスト）**
```tsx
<div className="bg-blue-500 text-white">     {/* 背景青、テキスト白 */}
<div className="bg-gray-100 text-gray-800">  {/* 背景薄灰、テキスト濃灰 */}
<div className="hover:bg-blue-600">          {/* ホバー時の背景色 */}
```

**タイポグラフィ**
```tsx
<h1 className="text-3xl font-bold text-center">     {/* 大きなタイトル */}
<p className="text-sm text-gray-600 leading-6">     {/* 小さなテキスト */}
```

## 2. 実践例: カードコンポーネント

### 2.1 基本的なカード

```tsx
// app/components/Card.tsx
interface CardProps {
  title: string;
  description: string;
  imageUrl?: string;
}

export default function Card({ title, description, imageUrl }: CardProps) {
  return (
    <div className="bg-white rounded-lg shadow-md overflow-hidden hover:shadow-lg transition-shadow">
      {imageUrl && (
        <img 
          src={imageUrl} 
          alt={title}
          className="w-full h-48 object-cover"
        />
      )}
      <div className="p-6">
        <h3 className="text-xl font-semibold text-gray-900 mb-2">
          {title}
        </h3>
        <p className="text-gray-600 leading-relaxed">
          {description}
        </p>
      </div>
    </div>
  );
}
```

### 2.2 カードを使ったページ例

```tsx
// app/showcase/page.tsx
import Card from '../components/Card';

const showcaseItems = [
  {
    title: 'Next.js App Router',
    description: '最新のNext.js 13+のApp Routerを使った開発方法を学びます。',
    imageUrl: '/images/nextjs-logo.png',
  },
  {
    title: 'TypeScript',
    description: '型安全性を保ちながら、効率的な開発を進める方法を習得します。',
    imageUrl: '/images/typescript-logo.png',
  },
  {
    title: 'Tailwind CSS',
    description: 'ユーティリティファーストのCSSフレームワークで素早くスタイリング。',
    imageUrl: '/images/tailwind-logo.png',
  },
];

export default function ShowcasePage() {
  return (
    <div className="min-h-screen bg-gray-50 py-12">
      <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div className="text-center mb-12">
          <h1 className="text-4xl font-bold text-gray-900 mb-4">
            学習内容
          </h1>
          <p className="text-xl text-gray-600 max-w-2xl mx-auto">
            このチュートリアルで学べる技術スタックを紹介します
          </p>
        </div>

        <div className="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
          {showcaseItems.map((item, index) => (
            <Card
              key={index}
              title={item.title}
              description={item.description}
              imageUrl={item.imageUrl}
            />
          ))}
        </div>
      </div>
    </div>
  );
}
```

## 3. レスポンシブデザイン

### 3.1 ブレイクポイント

```tsx
{/* モバイル優先のアプローチ */}
<div className="w-full sm:w-1/2 md:w-1/3 lg:w-1/4">
  {/* 
    デフォルト: w-full (100%)
    sm (640px+): w-1/2 (50%)
    md (768px+): w-1/3 (33.33%)
    lg (1024px+): w-1/4 (25%)
  */}
</div>
```

### 3.2 レスポンシブグリッド例

```tsx
// app/components/ResponsiveGrid.tsx
const items = ['Item 1', 'Item 2', 'Item 3', 'Item 4', 'Item 5', 'Item 6'];

export default function ResponsiveGrid() {
  return (
    <div className="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-4 p-4">
      {items.map((item, index) => (
        <div 
          key={index}
          className="bg-blue-100 p-4 rounded-lg text-center hover:bg-blue-200 transition-colors"
        >
          {item}
        </div>
      ))}
    </div>
  );
}
```

## 4. よく使うレイアウトパターン

### 4.1 フレックスボックス

```tsx
{/* 中央配置 */}
<div className="flex items-center justify-center h-screen">
  <div>中央に配置される要素</div>
</div>

{/* ヘッダー風レイアウト */}
<header className="flex justify-between items-center p-4 bg-white shadow">
  <div className="text-xl font-bold">ロゴ</div>
  <nav className="flex space-x-4">
    <a href="/" className="hover:text-blue-600">Home</a>
    <a href="/about" className="hover:text-blue-600">About</a>
  </nav>
</header>
```

### 4.2 グリッドレイアウト

```tsx
{/* 2カラムレイアウト */}
<div className="grid md:grid-cols-3 gap-6">
  <aside className="md:col-span-1">
    <div className="bg-gray-100 p-4 rounded">
      サイドバー
    </div>
  </aside>
  <main className="md:col-span-2">
    <div className="bg-white p-6 rounded shadow">
      メインコンテンツ
    </div>
  </main>
</div>
```

## 5. フォームのスタイリング

### 5.1 美しいフォーム

```tsx
// app/components/ContactForm.tsx
export default function ContactForm() {
  return (
    <form className="max-w-md mx-auto bg-white p-6 rounded-lg shadow-md">
      <h2 className="text-2xl font-bold text-gray-900 mb-6 text-center">
        お問い合わせ
      </h2>
      
      <div className="mb-4">
        <label 
          htmlFor="name" 
          className="block text-sm font-medium text-gray-700 mb-2"
        >
          お名前
        </label>
        <input
          type="text"
          id="name"
          className="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-blue-500"
          placeholder="お名前を入力してください"
        />
      </div>

      <div className="mb-4">
        <label 
          htmlFor="email" 
          className="block text-sm font-medium text-gray-700 mb-2"
        >
          メールアドレス
        </label>
        <input
          type="email"
          id="email"
          className="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-blue-500"
          placeholder="example@email.com"
        />
      </div>

      <div className="mb-6">
        <label 
          htmlFor="message" 
          className="block text-sm font-medium text-gray-700 mb-2"
        >
          メッセージ
        </label>
        <textarea
          id="message"
          rows={4}
          className="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-blue-500"
          placeholder="メッセージを入力してください"
        />
      </div>

      <button
        type="submit"
        className="w-full bg-blue-600 text-white py-2 px-4 rounded-md hover:bg-blue-700 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2 transition-colors"
      >
        送信
      </button>
    </form>
  );
}
```

## 6. ダークモード対応

### 6.1 基本的なダークモード

```tsx
// tailwind.config.ts でダークモードを有効化
export default {
  darkMode: 'class', // 'media' または 'class'
  // ... その他の設定
}
```

```tsx
{/* ダークモード対応のコンポーネント */}
<div className="bg-white dark:bg-gray-800 text-gray-900 dark:text-white">
  <h1 className="text-2xl font-bold">
    ダークモード対応見出し
  </h1>
  <p className="text-gray-600 dark:text-gray-300">
    ダークモード対応テキスト
  </p>
</div>
```

## 7. @applyディレクティブでカスタムクラス

### 7.1 globals.cssでのカスタムクラス作成

```css
/* app/globals.css */
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer components {
  .btn-primary {
    @apply bg-blue-600 text-white px-4 py-2 rounded-md hover:bg-blue-700 focus:outline-none focus:ring-2 focus:ring-blue-500 transition-colors;
  }
  
  .card-base {
    @apply bg-white rounded-lg shadow-md p-6 hover:shadow-lg transition-shadow;
  }
}
```

### 7.2 カスタムクラスの使用

```tsx
<button className="btn-primary">
  プライマリボタン
</button>

<div className="card-base">
  <h3 className="text-xl font-semibold mb-2">カードタイトル</h3>
  <p>カードの内容</p>
</div>
```

## 8. アニメーションとトランジション

### 8.1 基本的なアニメーション

```tsx
{/* ホバーエフェクト */}
<button className="bg-blue-500 text-white px-4 py-2 rounded hover:bg-blue-600 hover:scale-105 transform transition-all duration-200">
  ホバーで変化
</button>

{/* ローディングスピナー */}
<div className="animate-spin rounded-full h-8 w-8 border-b-2 border-blue-600">
</div>

{/* フェードイン */}
<div className="opacity-0 animate-fade-in">
  フェードイン要素
</div>
```

### 8.2 カスタムアニメーション

```tsx
// tailwind.config.ts
export default {
  theme: {
    extend: {
      animation: {
        'fade-in': 'fade-in 0.5s ease-out',
        'slide-up': 'slide-up 0.3s ease-out',
      },
      keyframes: {
        'fade-in': {
          '0%': { opacity: '0' },
          '100%': { opacity: '1' },
        },
        'slide-up': {
          '0%': { transform: 'translateY(20px)', opacity: '0' },
          '100%': { transform: 'translateY(0)', opacity: '1' },
        },
      },
    },
  },
}
```

## 9. 実践課題: ランディングページ

### 9.1 ヒーローセクション

```tsx
// app/components/HeroSection.tsx
export default function HeroSection() {
  return (
    <section className="bg-gradient-to-r from-blue-600 to-purple-600 text-white">
      <div className="max-w-7xl mx-auto px-4 py-24 sm:py-32">
        <div className="text-center">
          <h1 className="text-4xl md:text-6xl font-bold mb-6">
            Next.js チュートリアル
          </h1>
          <p className="text-xl md:text-2xl mb-8 text-blue-100">
            モダンなWebアプリケーション開発を学ぼう
          </p>
          <div className="flex flex-col sm:flex-row gap-4 justify-center">
            <button className="bg-white text-blue-600 px-8 py-3 rounded-lg font-semibold hover:bg-gray-100 transition-colors">
              今すぐ始める
            </button>
            <button className="border-2 border-white text-white px-8 py-3 rounded-lg font-semibold hover:bg-white hover:text-blue-600 transition-colors">
              詳細を見る
            </button>
          </div>
        </div>
      </div>
    </section>
  );
}
```

## 10. パフォーマンス最適化

### 10.1 不要なCSSの削除

Tailwind CSSは本番ビルド時に使用されていないCSSを自動削除しますが、`tailwind.config.ts`の`content`設定が重要です：

```tsx
// tailwind.config.ts
export default {
  content: [
    './pages/**/*.{js,ts,jsx,tsx,mdx}',
    './components/**/*.{js,ts,jsx,tsx,mdx}',
    './app/**/*.{js,ts,jsx,tsx,mdx}',
  ],
  // ...
}
```

### 10.2 クラス名の整理

Prettier plugin for Tailwindを使用してクラス名を自動整理：

```bash
npm run format
```

## ✅ チェックリスト

この章の内容を理解できたかチェックしてみましょう：

- [ ] Tailwind CSSのユーティリティファーストの概念を理解している
- [ ] よく使うクラス（spacing、colors、typography）を使える
- [ ] レスポンシブデザインの実装ができる
- [ ] @applyディレクティブでカスタムクラスを作成できる
- [ ] フォームやカードなどのコンポーネントをスタイリングできる

## 🎯 完成イメージ

![Tailwind CSSスタイリング例](../public/images/tutorial/05_tailwind_styling.png)
*（画像は後で追加予定）*

---

← [第4章: データ取得](./04_data_fetching.md) | **次へ**: [第6章: Server Actionsとフォーム](./06_server_actions_forms.md) →