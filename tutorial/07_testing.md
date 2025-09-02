# 第7章: テスト（オプション）

Next.jsアプリケーションのテスト手法を学びます。**初心者は後回しでもOKです。**

## 📋 この章で学ぶこと

- Vitestセットアップの確認（既に設定済み）
- React Testing Libraryの基本
- Server Componentsのテストの制約
- 簡単なテストケースの書き方
- E2Eテストの推奨（Playwright）

## ⚠️ 重要な注意点

**この章はオプションです！** 初心者の方は以下の理由で後回しにしても構いません：

- アプリケーション開発の基本を先に身につける方が重要
- テストは実際のコードを書けるようになってから学ぶ方が理解しやすい
- Server Componentsのテストには制約があり、複雑な場合もある

基本的な開発に慣れてから、必要に応じて戻ってきてください。

## 🛠️ 今回の章で使うコマンド

```bash
# テスト実行
npm test

# テストをウォッチモードで実行
npm test -- --watch

# テストUI起動
npm run test:ui

# Playwrightインストール（E2Eテスト用）
npx playwright install
```

## 1. テスト環境の確認

### 1.1 既存のセットアップ確認

このプロジェクトには既に以下が設定されています：

- **Vitest**: テストランナー
- **React Testing Library**: Reactコンポーネントテスト
- **@testing-library/jest-dom**: 追加のマッチャー

```json
// package.json (既に設定済み)
{
  "scripts": {
    "test": "vitest",
    "test:ui": "vitest --ui",
    "test:run": "vitest run"
  }
}
```

### 1.2 テスト設定ファイル確認

```typescript
// vitest.config.ts (既に設定済み)
import { defineConfig } from 'vitest/config';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  test: {
    environment: 'jsdom',
    setupFiles: ['./src/test/setup.ts'],
    globals: true,
  },
});
```

## 2. 基本的なコンポーネントテスト

### 2.1 簡単なテスト例

```tsx
// __tests__/button.test.tsx
import { render, screen, fireEvent } from '@testing-library/react';
import { describe, it, expect, vi } from 'vitest';

// テスト対象のコンポーネント
function Button({ onClick, children }: { onClick: () => void; children: React.ReactNode }) {
  return (
    <button onClick={onClick} className="px-4 py-2 bg-blue-500 text-white rounded">
      {children}
    </button>
  );
}

describe('Button Component', () => {
  it('正しくレンダリングされる', () => {
    const mockClick = vi.fn();
    render(<Button onClick={mockClick}>クリック</Button>);
    
    const button = screen.getByRole('button', { name: 'クリック' });
    expect(button).toBeInTheDocument();
  });

  it('クリック時にonClickが呼ばれる', () => {
    const mockClick = vi.fn();
    render(<Button onClick={mockClick}>クリック</Button>);
    
    const button = screen.getByRole('button', { name: 'クリック' });
    fireEvent.click(button);
    
    expect(mockClick).toHaveBeenCalledTimes(1);
  });
});
```

### 2.2 フォームコンポーネントのテスト

```tsx
// __tests__/contact-form.test.tsx
import { render, screen, fireEvent, waitFor } from '@testing-library/react';
import { describe, it, expect } from 'vitest';

// 簡単なフォームコンポーネント（Client Component）
function SimpleContactForm() {
  const [submitted, setSubmitted] = useState(false);
  
  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    setSubmitted(true);
  };

  if (submitted) {
    return <div>送信完了</div>;
  }

  return (
    <form onSubmit={handleSubmit}>
      <label htmlFor="name">お名前</label>
      <input
        type="text"
        id="name"
        name="name"
        required
      />
      
      <label htmlFor="email">メールアドレス</label>
      <input
        type="email"
        id="email"
        name="email"
        required
      />
      
      <button type="submit">送信</button>
    </form>
  );
}

describe('SimpleContactForm', () => {
  it('フォームが正しく表示される', () => {
    render(<SimpleContactForm />);
    
    expect(screen.getByLabelText('お名前')).toBeInTheDocument();
    expect(screen.getByLabelText('メールアドレス')).toBeInTheDocument();
    expect(screen.getByRole('button', { name: '送信' })).toBeInTheDocument();
  });

  it('フォーム送信後に完了メッセージが表示される', async () => {
    render(<SimpleContactForm />);
    
    // フォーム入力
    fireEvent.change(screen.getByLabelText('お名前'), {
      target: { value: '田中太郎' }
    });
    fireEvent.change(screen.getByLabelText('メールアドレス'), {
      target: { value: 'tanaka@example.com' }
    });
    
    // 送信ボタンクリック
    fireEvent.click(screen.getByRole('button', { name: '送信' }));
    
    // 完了メッセージの確認
    await waitFor(() => {
      expect(screen.getByText('送信完了')).toBeInTheDocument();
    });
  });
});
```

## 3. Server Componentsのテストの制約

### 3.1 Server Componentsの制約

Server Componentsは以下の理由でテストが困難です：

- **非同期処理**: Server Componentsは`async`関数
- **サーバー環境**: ブラウザAPIにアクセスできない
- **データ取得**: 実際のAPIやデータベースが必要

### 3.2 Server Componentsの推奨テスト戦略

```tsx
// ❌ 困難：Server Componentの直接テスト
async function PostList() {
  const posts = await fetchPosts(); // 実際のAPI呼び出し
  return (
    <div>
      {posts.map(post => (
        <article key={post.id}>{post.title}</article>
      ))}
    </div>
  );
}

// ✅ 推奨：ロジックを分離してテスト
export async function fetchPosts() {
  const res = await fetch('https://api.example.com/posts');
  return res.json();
}

// fetchPosts関数を単体でテスト
describe('fetchPosts', () => {
  it('正しくデータを取得する', async () => {
    // モック化してテスト
    global.fetch = vi.fn().mockResolvedValue({
      json: () => Promise.resolve([
        { id: 1, title: 'テスト投稿' }
      ])
    });

    const posts = await fetchPosts();
    expect(posts).toHaveLength(1);
    expect(posts[0].title).toBe('テスト投稿');
  });
});
```

## 4. 実用的なテスト例

### 4.1 ユーティリティ関数のテスト

```tsx
// app/lib/utils.ts
export function formatDate(date: Date): string {
  return new Intl.DateTimeFormat('ja-JP', {
    year: 'numeric',
    month: 'long',
    day: 'numeric',
  }).format(date);
}

export function truncateText(text: string, maxLength: number): string {
  if (text.length <= maxLength) return text;
  return text.slice(0, maxLength) + '...';
}
```

```tsx
// __tests__/utils.test.ts
import { describe, it, expect } from 'vitest';
import { formatDate, truncateText } from '../app/lib/utils';

describe('Utils', () => {
  describe('formatDate', () => {
    it('日本語形式で日付をフォーマットする', () => {
      const date = new Date('2024-01-15');
      const formatted = formatDate(date);
      expect(formatted).toBe('2024年1月15日');
    });
  });

  describe('truncateText', () => {
    it('指定された長さでテキストを切り取る', () => {
      const text = 'これは長いテキストです';
      const truncated = truncateText(text, 5);
      expect(truncated).toBe('これは長い...');
    });

    it('短いテキストはそのまま返す', () => {
      const text = '短い';
      const truncated = truncateText(text, 10);
      expect(truncated).toBe('短い');
    });
  });
});
```

### 4.2 バリデーション関数のテスト

```tsx
// __tests__/validation.test.ts
import { describe, it, expect } from 'vitest';
import { contactSchema } from '../app/lib/schemas';

describe('contactSchema', () => {
  it('有効なデータでバリデーション成功', () => {
    const validData = {
      name: '田中太郎',
      email: 'tanaka@example.com',
      message: 'こんにちは、お問い合わせです。',
    };

    const result = contactSchema.safeParse(validData);
    expect(result.success).toBe(true);
  });

  it('無効なメールアドレスでバリデーション失敗', () => {
    const invalidData = {
      name: '田中太郎',
      email: 'invalid-email',
      message: 'メッセージ',
    };

    const result = contactSchema.safeParse(invalidData);
    expect(result.success).toBe(false);
  });

  it('空の名前でバリデーション失敗', () => {
    const invalidData = {
      name: '',
      email: 'tanaka@example.com',
      message: 'メッセージ',
    };

    const result = contactSchema.safeParse(invalidData);
    expect(result.success).toBe(false);
  });
});
```

## 5. E2Eテスト（推奨）

### 5.1 Playwrightのセットアップ

```bash
# Playwrightインストール
npm install -D @playwright/test
npx playwright install
```

### 5.2 基本的なE2Eテスト

```typescript
// tests/e2e/basic.spec.ts
import { test, expect } from '@playwright/test';

test('ホームページが正しく表示される', async ({ page }) => {
  await page.goto('http://localhost:3000');
  
  // ページタイトルの確認
  await expect(page).toHaveTitle(/Next.js Tutorial/);
  
  // メイン見出しの確認
  await expect(page.getByRole('heading', { name: /Next.js/ })).toBeVisible();
});

test('ナビゲーションが動作する', async ({ page }) => {
  await page.goto('http://localhost:3000');
  
  // Aboutページへのリンクをクリック
  await page.getByRole('link', { name: 'About' }).click();
  
  // URLの確認
  await expect(page).toHaveURL('http://localhost:3000/about');
  
  // Aboutページのコンテンツ確認
  await expect(page.getByText('このサイトについて')).toBeVisible();
});
```

### 5.3 フォームのE2Eテスト

```typescript
// tests/e2e/contact-form.spec.ts
import { test, expect } from '@playwright/test';

test('お問い合わせフォームが正常に動作する', async ({ page }) => {
  await page.goto('http://localhost:3000/contact');
  
  // フォーム入力
  await page.fill('[name="name"]', '田中太郎');
  await page.fill('[name="email"]', 'tanaka@example.com');
  await page.fill('[name="message"]', 'テストメッセージです。');
  
  // 送信ボタンクリック
  await page.click('button[type="submit"]');
  
  // 成功メッセージまたは遷移先の確認
  await expect(page.getByText('送信完了')).toBeVisible();
});
```

## 6. テスト実行

### 6.1 基本的なテスト実行

```bash
# 全てのテストを実行
npm test

# 特定のテストファイルを実行
npm test button.test.tsx

# ウォッチモードで実行（ファイル変更時に自動再実行）
npm test -- --watch

# カバレッジレポート付きで実行
npm test -- --coverage
```

### 6.2 テストUI

```bash
# ブラウザでテスト結果を確認
npm run test:ui
```

## 7. テストのベストプラクティス

### 7.1 良いテストの書き方

```tsx
// ✅ 良いテスト
describe('CalculateTotal', () => {
  it('商品価格の合計を正しく計算する', () => {
    const items = [
      { name: '商品A', price: 100 },
      { name: '商品B', price: 200 },
    ];
    
    const total = calculateTotal(items);
    
    expect(total).toBe(300);
  });
});

// ❌ 悪いテスト
describe('Test', () => {
  it('works', () => {
    const result = someFunction();
    expect(result).toBeTruthy();
  });
});
```

### 7.2 テスト対象の選択

**優先度高：**
- ユーティリティ関数
- バリデーション関数
- ビジネスロジック

**優先度中：**
- Client Componentsのインタラクション
- フォーム処理

**優先度低：**
- Server Components（E2Eテストを推奨）
- スタイリング

## 8. まとめ

### 8.1 初心者へのアドバイス

テストは重要ですが、**最初から完璧である必要はありません**：

1. **まず動くものを作る**: 基本的な機能実装を優先
2. **重要な部分から**: バリデーションやユーティリティ関数から開始
3. **E2Eテストを活用**: Server Componentsが多い場合はE2Eテストが効果的
4. **段階的に導入**: プロジェクトが成長するにつれてテストも追加

### 8.2 参考リソース

- [Vitest公式ドキュメント](https://vitest.dev/)
- [React Testing Library公式ドキュメント](https://testing-library.com/docs/react-testing-library/intro/)
- [Playwright公式ドキュメント](https://playwright.dev/)

## ✅ チェックリスト

この章の内容を理解できたかチェックしてみましょう（**できなくても大丈夫！**）：

- [ ] テスト環境（Vitest）のセットアップを理解している
- [ ] 簡単なコンポーネントテストが書ける
- [ ] Server Componentsのテストの制約を理解している
- [ ] E2Eテストの重要性を理解している
- [ ] テストは段階的に導入すれば良いことを理解している

## 🎯 完成イメージ

![テスト実行結果](../public/images/tutorial/07_testing.png)
*（画像は後で追加予定）*

---

← [第6章: Server Actionsとフォーム](./06_server_actions_forms.md) | **次へ**: [第9章: ローカル環境でのデプロイ](./09_deploy_local-first.md) →