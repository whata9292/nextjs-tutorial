# 第4章: データ取得

App Routerでのデータ取得パターンを学びます。

## 📋 この章で学ぶこと

- Server Componentsでのデータ取得
- Client Componentsでのデータ取得
- Streaming と Suspense
- 並列データ取得とウォーターフォール回避

## 🛠️ 今回の章で使うコマンド

```bash
# JSONサーバーのインストール（開発用）
npm install -D json-server

# 開発サーバー起動
npm run dev
```

## 1. Server Componentsでのデータ取得

### 1.1 基本的なfetch

Server Componentsでは、コンポーネント内で直接asyncを使ってデータを取得できます：

```tsx
// app/posts/page.tsx
async function getPosts() {
  const res = await fetch('https://jsonplaceholder.typicode.com/posts');
  
  if (!res.ok) {
    throw new Error('Failed to fetch posts');
  }
  
  return res.json();
}

export default async function PostsPage() {
  const posts = await getPosts();
  
  return (
    <div className="min-h-screen p-8">
      <h1 className="text-3xl font-bold mb-6">ブログ投稿一覧</h1>
      <div className="grid gap-4">
        {posts.map((post: any) => (
          <article key={post.id} className="border p-4 rounded">
            <h2 className="text-xl font-semibold">{post.title}</h2>
            <p className="text-gray-600 mt-2">{post.body}</p>
          </article>
        ))}
      </div>
    </div>
  );
}
```

### 1.2 キャッシュ制御

Next.jsのfetchは自動的にキャッシュされます：

```tsx
// デフォルト: force-cache（キャッシュする）
const res = await fetch('https://api.example.com/data');

// リクエストごとに再取得
const res = await fetch('https://api.example.com/data', {
  cache: 'no-store'
});

// 一定時間後に再検証
const res = await fetch('https://api.example.com/data', {
  next: { revalidate: 3600 } // 1時間
});
```

## 2. Loading とError Handling

### 2.1 loading.tsx

`loading.tsx`を使ってローディング状態を表示：

```tsx
// app/posts/loading.tsx
export default function Loading() {
  return (
    <div className="min-h-screen p-8">
      <h1 className="text-3xl font-bold mb-6">読み込み中...</h1>
      <div className="grid gap-4">
        {[...Array(5)].map((_, i) => (
          <div key={i} className="border p-4 rounded animate-pulse">
            <div className="h-6 bg-gray-300 rounded w-3/4 mb-2"></div>
            <div className="h-4 bg-gray-200 rounded"></div>
            <div className="h-4 bg-gray-200 rounded mt-2"></div>
          </div>
        ))}
      </div>
    </div>
  );
}
```

### 2.2 error.tsx

`error.tsx`でエラー処理：

```tsx
// app/posts/error.tsx
'use client';

export default function Error({
  error,
  reset,
}: {
  error: Error & { digest?: string };
  reset: () => void;
}) {
  return (
    <div className="min-h-screen p-8">
      <h1 className="text-3xl font-bold text-red-600 mb-4">
        エラーが発生しました
      </h1>
      <p className="text-gray-700 mb-4">{error.message}</p>
      <button
        onClick={reset}
        className="px-4 py-2 bg-blue-500 text-white rounded hover:bg-blue-600"
      >
        再試行
      </button>
    </div>
  );
}
```

## 3. Streaming と Suspense

### 3.1 Suspenseを使った部分的ローディング

```tsx
// app/dashboard/page.tsx
import { Suspense } from 'react';

async function UserInfo() {
  const res = await fetch('https://api.example.com/user');
  const user = await res.json();
  
  return (
    <div className="p-4 border rounded">
      <h2 className="text-xl font-bold">{user.name}</h2>
      <p>{user.email}</p>
    </div>
  );
}

async function RecentPosts() {
  const res = await fetch('https://api.example.com/recent-posts');
  const posts = await res.json();
  
  return (
    <div className="p-4 border rounded">
      <h2 className="text-xl font-bold mb-4">最近の投稿</h2>
      {posts.map((post: any) => (
        <div key={post.id} className="mb-2">
          <h3>{post.title}</h3>
        </div>
      ))}
    </div>
  );
}

export default function DashboardPage() {
  return (
    <div className="min-h-screen p-8">
      <h1 className="text-3xl font-bold mb-6">ダッシュボード</h1>
      
      <div className="grid md:grid-cols-2 gap-6">
        <Suspense fallback={<div>ユーザー情報を読み込み中...</div>}>
          <UserInfo />
        </Suspense>
        
        <Suspense fallback={<div>投稿を読み込み中...</div>}>
          <RecentPosts />
        </Suspense>
      </div>
    </div>
  );
}
```

## 4. Client Componentsでのデータ取得

### 4.1 useEffectを使った取得

```tsx
'use client';

import { useState, useEffect } from 'react';

export default function ClientPosts() {
  const [posts, setPosts] = useState([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    fetch('https://jsonplaceholder.typicode.com/posts')
      .then(res => res.json())
      .then(data => {
        setPosts(data.slice(0, 5));
        setLoading(false);
      });
  }, []);

  if (loading) return <div>Loading...</div>;

  return (
    <div>
      {posts.map((post: any) => (
        <div key={post.id}>
          <h3>{post.title}</h3>
        </div>
      ))}
    </div>
  );
}
```

### 4.2 SWRを使った取得

```bash
npm install swr
```

```tsx
'use client';

import useSWR from 'swr';

const fetcher = (url: string) => fetch(url).then(res => res.json());

export default function SWRPosts() {
  const { data, error, isLoading } = useSWR(
    'https://jsonplaceholder.typicode.com/posts',
    fetcher
  );

  if (isLoading) return <div>Loading...</div>;
  if (error) return <div>Error: {error.message}</div>;

  return (
    <div>
      {data.slice(0, 5).map((post: any) => (
        <div key={post.id}>
          <h3>{post.title}</h3>
        </div>
      ))}
    </div>
  );
}
```

## 5. 並列データ取得

### 5.1 Promise.allを使った並列取得

```tsx
async function getPageData() {
  const [posts, users, comments] = await Promise.all([
    fetch('https://api.example.com/posts').then(res => res.json()),
    fetch('https://api.example.com/users').then(res => res.json()),
    fetch('https://api.example.com/comments').then(res => res.json()),
  ]);

  return { posts, users, comments };
}

export default async function ParallelPage() {
  const { posts, users, comments } = await getPageData();
  
  return (
    <div>
      <h1>並列データ取得の例</h1>
      <div>投稿数: {posts.length}</div>
      <div>ユーザー数: {users.length}</div>
      <div>コメント数: {comments.length}</div>
    </div>
  );
}
```

## 6. データ取得のベストプラクティス

### 6.1 エラーハンドリング

```tsx
async function getDataWithErrorHandling() {
  try {
    const res = await fetch('https://api.example.com/data');
    
    if (!res.ok) {
      throw new Error(`HTTP error! status: ${res.status}`);
    }
    
    return await res.json();
  } catch (error) {
    console.error('データ取得エラー:', error);
    // フォールバックデータを返す
    return { fallback: true, data: [] };
  }
}
```

### 6.2 型安全なデータ取得

```tsx
interface Post {
  id: number;
  title: string;
  body: string;
  userId: number;
}

async function getTypedPosts(): Promise<Post[]> {
  const res = await fetch('https://jsonplaceholder.typicode.com/posts');
  
  if (!res.ok) {
    throw new Error('Failed to fetch posts');
  }
  
  return res.json();
}
```

## ✅ チェックリスト

この章の内容を理解できたかチェックしてみましょう：

- [ ] Server Componentsでasync/awaitを使ってデータ取得ができる
- [ ] loading.tsxとerror.tsxを使ったエラーハンドリングができる
- [ ] Suspenseを使った部分的ローディングを実装できる
- [ ] Client Componentsでのデータ取得方法を理解している
- [ ] 並列データ取得でパフォーマンスを最適化できる

## 🎯 完成イメージ

![データ取得ページ](../public/images/tutorial/04_data_fetching.png)
*（画像は後で追加予定）*

---

← [第3章: ルーティングとナビゲーション](./03_routing_navigation.md) | **次へ**: [第5章: Tailwind CSSによるスタイリング](./05_styling_tailwind.md) →