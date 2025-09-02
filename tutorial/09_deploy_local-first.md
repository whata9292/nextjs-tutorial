# 第9章: ローカル環境でのデプロイ

本番環境での動作確認とデプロイオプションを学びます。

## 📋 この章で学ぶこと

- 本番ビルドの作成と確認
- 環境変数の設定方法
- 無料デプロイオプション（Vercel、Netlify）
- 基本的なパフォーマンス最適化

## 🛠️ 今回の章で使うコマンド

```bash
# 本番用ビルド作成
npm run build

# 本番サーバー起動（ローカル）
npm start

# 型チェック
npm run typecheck

# コードフォーマット
npm run format

# ESLint実行
npm run lint
```

## 1. 本番ビルドの作成

### 1.1 ビルドプロセスの理解

Next.jsの本番ビルドでは以下の最適化が行われます：

- **コード分割**: 必要な部分だけ読み込み
- **圧縮**: JavaScriptとCSSの最小化
- **画像最適化**: 自動的なフォーマット変換とサイズ調整
- **静的生成**: 可能なページの事前生成

### 1.2 ビルド実行

```bash
# 本番用ビルドを作成
npm run build
```

ビルド結果の例：
```
Route (app)                              Size     First Load JS
┌ ○ /                                    137 B          87.2 kB
├ ○ /about                               137 B          87.2 kB
├ ○ /blog                                352 B          87.4 kB
├ ○ /blog/[slug]                         142 B          87.3 kB
└ ○ /contact                             298 B          87.3 kB

○  (Static)  automatically rendered as static HTML (uses no initial props)
```

### 1.3 ローカルで本番環境確認

```bash
# 本番サーバーを起動（ローカル）
npm start
```

## 2. 環境変数の設定

### 2.1 .env.local ファイルの作成

```bash
# .env.local（開発・本番で共通）
NEXT_PUBLIC_APP_NAME="Next.js Tutorial"
NEXT_PUBLIC_API_BASE_URL="https://api.example.com"

# サーバーサイドのみで使用（NEXT_PUBLIC_なし）
DATABASE_URL="your-database-url"
API_SECRET="your-secret-key"
```

### 2.2 環境変数の使用方法

```tsx
// app/lib/config.ts
export const config = {
  appName: process.env.NEXT_PUBLIC_APP_NAME || 'Next.js Tutorial',
  apiBaseUrl: process.env.NEXT_PUBLIC_API_BASE_URL || 'http://localhost:3000/api',
  isDevelopment: process.env.NODE_ENV === 'development',
  isProduction: process.env.NODE_ENV === 'production',
};

// Client Componentで使用
export function useConfig() {
  return {
    appName: config.appName,
    apiBaseUrl: config.apiBaseUrl,
  };
}
```

```tsx
// app/components/Header.tsx
import { config } from '../lib/config';

export default function Header() {
  return (
    <header>
      <h1>{config.appName}</h1>
      {config.isDevelopment && (
        <div className="bg-yellow-100 p-2 text-sm">
          開発環境で実行中
        </div>
      )}
    </header>
  );
}
```

### 2.3 環境変数のバリデーション

```tsx
// app/lib/env.ts
import { z } from 'zod';

const envSchema = z.object({
  NEXT_PUBLIC_APP_NAME: z.string().min(1),
  NEXT_PUBLIC_API_BASE_URL: z.string().url(),
  DATABASE_URL: z.string().url().optional(),
  NODE_ENV: z.enum(['development', 'production', 'test']),
});

export const env = envSchema.parse(process.env);
```

## 3. パフォーマンス最適化

### 3.1 画像の最適化

```tsx
// 最適化された画像コンポーネント
import Image from 'next/image';

export default function OptimizedImage() {
  return (
    <div>
      {/* Next.js Image コンポーネント使用 */}
      <Image
        src="/images/hero-image.jpg"
        alt="メイン画像"
        width={800}
        height={400}
        priority // 上部の重要な画像
        placeholder="blur"
        blurDataURL="data:image/jpeg;base64,..." // 低画質プレースホルダー
      />

      {/* 通常のimgタグは避ける */}
      {/* <img src="/images/hero-image.jpg" alt="メイン画像" /> */}
    </div>
  );
}
```

### 3.2 動的インポート（コード分割）

```tsx
// 重いコンポーネントを動的にインポート
'use client';

import { useState, Suspense } from 'react';
import dynamic from 'next/dynamic';

// 重いチャートライブラリを動的インポート
const ChartComponent = dynamic(() => import('./ChartComponent'), {
  loading: () => <p>チャートを読み込み中...</p>,
  ssr: false, // サーバーサイドレンダリングを無効化
});

export default function Dashboard() {
  const [showChart, setShowChart] = useState(false);

  return (
    <div>
      <h1>ダッシュボード</h1>
      
      <button onClick={() => setShowChart(!showChart)}>
        {showChart ? 'チャートを非表示' : 'チャートを表示'}
      </button>

      {showChart && (
        <Suspense fallback={<div>読み込み中...</div>}>
          <ChartComponent />
        </Suspense>
      )}
    </div>
  );
}
```

### 3.3 メタデータとSEO最適化

```tsx
// app/blog/[slug]/page.tsx
import type { Metadata } from 'next';

interface Props {
  params: { slug: string };
}

export async function generateMetadata({ params }: Props): Promise<Metadata> {
  const post = await getPost(params.slug);

  if (!post) {
    return {
      title: '記事が見つかりません',
    };
  }

  return {
    title: post.title,
    description: post.excerpt,
    keywords: post.tags?.join(', '),
    authors: [{ name: post.author }],
    openGraph: {
      title: post.title,
      description: post.excerpt,
      url: `https://yoursite.com/blog/${params.slug}`,
      siteName: 'Next.js Tutorial',
      images: [
        {
          url: post.coverImage,
          width: 1200,
          height: 630,
          alt: post.title,
        },
      ],
      locale: 'ja_JP',
      type: 'article',
    },
    twitter: {
      card: 'summary_large_image',
      title: post.title,
      description: post.excerpt,
      images: [post.coverImage],
    },
  };
}
```

## 4. 無料デプロイオプション

### 4.1 Vercel（推奨）

**特徴**：
- Next.js開発元が提供
- 自動的な最適化
- 簡単なセットアップ

**デプロイ手順**：

1. [Vercel](https://vercel.com)でアカウント作成
2. GitHubリポジトリを連携

```bash
# Vercel CLIを使用（オプション）
npm i -g vercel
vercel --prod
```

3. 環境変数設定（Vercelダッシュボード）

**設定例**：
```bash
# Vercelの環境変数設定
NEXT_PUBLIC_APP_NAME=Next.js Tutorial
NEXT_PUBLIC_API_BASE_URL=https://yourapi.com
```

### 4.2 Netlify

**特徴**：
- 静的サイト特化
- フォーム処理機能
- CDN配信

**設定ファイル**：
```toml
# netlify.toml
[build]
  command = "npm run build"
  publish = "out"

[build.environment]
  NEXT_PUBLIC_APP_NAME = "Next.js Tutorial"

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200
```

### 4.3 GitHub Pages（静的エクスポート）

```tsx
// next.config.ts
/** @type {import('next').NextConfig} */
const nextConfig = {
  output: 'export',
  trailingSlash: true,
  images: {
    unoptimized: true, // GitHub Pagesで必要
  },
};

export default nextConfig;
```

```bash
# 静的ファイル生成
npm run build

# outフォルダをGitHub Pagesにデプロイ
```

## 5. デプロイ前チェックリスト

### 5.1 品質チェック

```bash
# 全てのチェックを実行
npm run lint        # ESLintチェック
npm run typecheck   # TypeScript型チェック
npm run format      # Prettierフォーマット
npm run build       # ビルド確認
npm start           # 本番サーバー確認
```

### 5.2 自動化スクリプト

```json
// package.json
{
  "scripts": {
    "pre-deploy": "npm run lint && npm run typecheck && npm run build",
    "deploy": "npm run pre-deploy && vercel --prod"
  }
}
```

## 6. 本番環境でのモニタリング

### 6.1 Core Web Vitalsの確認

Next.jsには組み込みのパフォーマンス測定機能があります：

```tsx
// app/layout.tsx
export function reportWebVitals(metric: any) {
  if (process.env.NODE_ENV === 'production') {
    console.log(metric);
    // アナリティクスサービスに送信
    // gtag('event', metric.name, {
    //   value: Math.round(metric.value),
    //   event_label: metric.id,
    // });
  }
}
```

### 6.2 エラー監視

```tsx
// app/global-error.tsx
'use client';

export default function GlobalError({
  error,
  reset,
}: {
  error: Error & { digest?: string };
  reset: () => void;
}) {
  // 本番環境でエラーログを送信
  if (process.env.NODE_ENV === 'production') {
    console.error('Global error:', error);
    // エラー監視サービスに送信
  }

  return (
    <html>
      <body>
        <h2>エラーが発生しました</h2>
        <button onClick={() => reset()}>再試行</button>
      </body>
    </html>
  );
}
```

## 7. 継続的なメンテナンス

### 7.1 依存関係の更新

```bash
# 依存関係の確認
npm outdated

# セキュリティ脆弱性チェック
npm audit

# 安全な更新
npm update

# メジャーバージョン更新（注意が必要）
npx npm-check-updates -u
npm install
```

### 7.2 パフォーマンス監視

**推奨ツール**：
- **Vercel Analytics**: Vercelでホスティング時
- **Google PageSpeed Insights**: 無料のパフォーマンス測定
- **Lighthouse**: Chrome DevToolsに内蔵

## 8. トラブルシュート

### 8.1 よくあるビルドエラー

**TypeScriptエラー**：
```bash
npm run typecheck
# エラー箇所を修正してから再ビルド
```

**ESLintエラー**：
```bash
npm run lint
# または自動修正
npm run lint -- --fix
```

**環境変数エラー**：
```bash
# .env.localファイルを確認
# NEXT_PUBLIC_プレフィックスを確認
```

### 8.2 パフォーマンス問題

**大きなバンドルサイズ**：
```bash
# Bundle Analyzer使用
npm install --save-dev @next/bundle-analyzer
```

```tsx
// next.config.ts
const withBundleAnalyzer = require('@next/bundle-analyzer')({
  enabled: process.env.ANALYZE === 'true',
});

module.exports = withBundleAnalyzer(nextConfig);
```

## 9. CI/CD（上級編で詳しく扱う）

基本的なGitHub Actions例：

```yaml
# .github/workflows/deploy.yml
name: Deploy to Production

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run tests
        run: npm test
      
      - name: Build
        run: npm run build
      
      - name: Deploy to Vercel
        run: vercel --prod
        env:
          VERCEL_TOKEN: ${{ secrets.VERCEL_TOKEN }}
```

## ✅ チェックリスト

この章の内容を理解できたかチェックしてみましょう：

- [ ] `npm run build`で本番ビルドが作成できる
- [ ] `npm start`で本番環境をローカル確認できる
- [ ] 環境変数（.env.local）の設定ができる
- [ ] Vercelなどの無料デプロイオプションを理解している
- [ ] 基本的なパフォーマンス最適化を理解している

## 🎯 完成イメージ

![デプロイされたアプリケーション](../public/images/tutorial/09_deployed_app.png)
*（画像は後で追加予定）*

---

← [第7章: テスト（オプション）](./07_testing.md) | **次へ**: [第10章: 次のステップ](./10_next_steps.md) →