# 第6章: Server Actionsとフォーム

Next.js App RouterのServer Actionsを使ったフォーム処理を学びます。

## 📋 この章で学ぶこと

- Server Actionsの基本概念
- フォーム処理の実装方法
- バリデーションとエラーハンドリング
- useFormStateとuseFormStatusの使い方
- 実践例：TODOアプリの実装

## 🛠️ 今回の章で使うコマンド

```bash
# zodバリデーションライブラリのインストール
npm install zod

# 開発サーバー起動
npm run dev
```

## 1. Server Actionsとは

### 1.1 Server Actionsの基本概念

Server Actionsは、サーバー上で実行される非同期関数です。フォーム送信やデータ変更処理に使用します。

**従来のAPI Route vs Server Actions**

```tsx
// 従来のAPI Route
// pages/api/submit.js
export default function handler(req, res) {
  // 処理
}

// Server Actions (新しい方法)
async function createPost(formData: FormData) {
  'use server'; // この行が重要！
  
  // サーバーサイドで実行される処理
  const title = formData.get('title') as string;
  // データベース保存など
}
```

### 1.2 Server Actionsの利点

- **シンプルなAPI**: API Routeを作成する必要がない
- **型安全性**: TypeScriptの恩恵を受けやすい
- **プログレッシブエンハンスメント**: JavaScriptなしでも動作
- **自動最適化**: Next.jsが自動で最適化

## 2. 基本的なServer Action

### 2.1 シンプルなフォーム

```tsx
// app/contact/page.tsx
async function submitContact(formData: FormData) {
  'use server';
  
  const name = formData.get('name') as string;
  const email = formData.get('email') as string;
  const message = formData.get('message') as string;
  
  // ここでデータを処理（データベース保存など）
  console.log({ name, email, message });
  
  // 処理完了後のリダイレクト
  // redirect('/contact/thanks');
}

export default function ContactPage() {
  return (
    <div className="max-w-md mx-auto mt-8">
      <h1 className="text-2xl font-bold mb-6">お問い合わせ</h1>
      
      <form action={submitContact} className="space-y-4">
        <div>
          <label htmlFor="name" className="block text-sm font-medium text-gray-700 mb-1">
            お名前
          </label>
          <input
            type="text"
            id="name"
            name="name"
            required
            className="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
          />
        </div>
        
        <div>
          <label htmlFor="email" className="block text-sm font-medium text-gray-700 mb-1">
            メールアドレス
          </label>
          <input
            type="email"
            id="email"
            name="email"
            required
            className="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
          />
        </div>
        
        <div>
          <label htmlFor="message" className="block text-sm font-medium text-gray-700 mb-1">
            メッセージ
          </label>
          <textarea
            id="message"
            name="message"
            rows={4}
            required
            className="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
          />
        </div>
        
        <button
          type="submit"
          className="w-full bg-blue-600 text-white py-2 px-4 rounded-md hover:bg-blue-700 focus:outline-none focus:ring-2 focus:ring-blue-500"
        >
          送信
        </button>
      </form>
    </div>
  );
}
```

## 3. バリデーション付きフォーム

### 3.1 Zodを使った型安全なバリデーション

```bash
npm install zod
```

```tsx
// app/lib/schemas.ts
import { z } from 'zod';

export const contactSchema = z.object({
  name: z.string().min(1, '名前を入力してください').max(50, '名前は50文字以内で入力してください'),
  email: z.string().email('正しいメールアドレスを入力してください'),
  message: z.string().min(10, 'メッセージは10文字以上で入力してください'),
});

export type ContactFormData = z.infer<typeof contactSchema>;
```

### 3.2 バリデーション付きServer Action

```tsx
// app/contact/actions.ts
import { z } from 'zod';
import { contactSchema } from '../lib/schemas';
import { redirect } from 'next/navigation';

export async function submitContact(prevState: any, formData: FormData) {
  'use server';
  
  const result = contactSchema.safeParse({
    name: formData.get('name'),
    email: formData.get('email'),
    message: formData.get('message'),
  });
  
  if (!result.success) {
    return {
      errors: result.error.flatten().fieldErrors,
    };
  }
  
  // バリデーション成功時の処理
  const { name, email, message } = result.data;
  
  try {
    // データベース保存やメール送信など
    await saveContact({ name, email, message });
    
    // 成功時はリダイレクト
    redirect('/contact/thanks');
  } catch (error) {
    return {
      errors: {
        _form: ['送信に失敗しました。もう一度お試しください。'],
      },
    };
  }
}

// 仮のデータ保存関数
async function saveContact(data: ContactFormData) {
  // 実際はデータベースに保存
  console.log('Saving contact:', data);
  
  // 処理時間をシミュレート
  await new Promise(resolve => setTimeout(resolve, 1000));
}
```

## 4. useFormStateでの状態管理

### 4.1 フォーム状態付きコンポーネント

```tsx
// app/contact/form.tsx
'use client';

import { useFormState } from 'react-dom';
import { submitContact } from './actions';

const initialState = {
  errors: {},
};

export default function ContactForm() {
  const [state, formAction] = useFormState(submitContact, initialState);
  
  return (
    <form action={formAction} className="max-w-md mx-auto space-y-4">
      <div>
        <label htmlFor="name" className="block text-sm font-medium text-gray-700 mb-1">
          お名前
        </label>
        <input
          type="text"
          id="name"
          name="name"
          className={`w-full px-3 py-2 border rounded-md focus:outline-none focus:ring-2 ${
            state.errors?.name 
              ? 'border-red-500 focus:ring-red-500' 
              : 'border-gray-300 focus:ring-blue-500'
          }`}
        />
        {state.errors?.name && (
          <p className="mt-1 text-sm text-red-600">{state.errors.name[0]}</p>
        )}
      </div>
      
      <div>
        <label htmlFor="email" className="block text-sm font-medium text-gray-700 mb-1">
          メールアドレス
        </label>
        <input
          type="email"
          id="email"
          name="email"
          className={`w-full px-3 py-2 border rounded-md focus:outline-none focus:ring-2 ${
            state.errors?.email 
              ? 'border-red-500 focus:ring-red-500' 
              : 'border-gray-300 focus:ring-blue-500'
          }`}
        />
        {state.errors?.email && (
          <p className="mt-1 text-sm text-red-600">{state.errors.email[0]}</p>
        )}
      </div>
      
      <div>
        <label htmlFor="message" className="block text-sm font-medium text-gray-700 mb-1">
          メッセージ
        </label>
        <textarea
          id="message"
          name="message"
          rows={4}
          className={`w-full px-3 py-2 border rounded-md focus:outline-none focus:ring-2 ${
            state.errors?.message 
              ? 'border-red-500 focus:ring-red-500' 
              : 'border-gray-300 focus:ring-blue-500'
          }`}
        />
        {state.errors?.message && (
          <p className="mt-1 text-sm text-red-600">{state.errors.message[0]}</p>
        )}
      </div>
      
      {state.errors?._form && (
        <div className="p-3 bg-red-50 border border-red-200 rounded-md">
          <p className="text-sm text-red-600">{state.errors._form[0]}</p>
        </div>
      )}
      
      <SubmitButton />
    </form>
  );
}
```

## 5. useFormStatusでローディング状態

### 5.1 送信ボタンコンポーネント

```tsx
// app/contact/submit-button.tsx
'use client';

import { useFormStatus } from 'react-dom';

export default function SubmitButton() {
  const { pending } = useFormStatus();
  
  return (
    <button
      type="submit"
      disabled={pending}
      className={`w-full py-2 px-4 rounded-md font-medium transition-colors ${
        pending
          ? 'bg-gray-400 cursor-not-allowed'
          : 'bg-blue-600 hover:bg-blue-700 focus:outline-none focus:ring-2 focus:ring-blue-500'
      } text-white`}
    >
      {pending ? (
        <div className="flex items-center justify-center">
          <div className="animate-spin rounded-full h-4 w-4 border-b-2 border-white mr-2"></div>
          送信中...
        </div>
      ) : (
        '送信'
      )}
    </button>
  );
}
```

## 6. 実践例: TODOアプリ

### 6.1 TODOの型定義とバリデーション

```tsx
// app/lib/todo-schemas.ts
import { z } from 'zod';

export const todoSchema = z.object({
  title: z.string().min(1, 'タイトルを入力してください').max(100, 'タイトルは100文字以内で入力してください'),
  description: z.string().optional(),
});

export type Todo = {
  id: string;
  title: string;
  description?: string;
  completed: boolean;
  createdAt: Date;
};

export type CreateTodoData = z.infer<typeof todoSchema>;
```

### 6.2 TODOのServer Actions

```tsx
// app/todos/actions.ts
import { revalidatePath } from 'next/cache';
import { todoSchema } from '../lib/todo-schemas';

// 仮のデータストア（実際はデータベースを使用）
let todos: Todo[] = [];

export async function createTodo(prevState: any, formData: FormData) {
  'use server';
  
  const result = todoSchema.safeParse({
    title: formData.get('title'),
    description: formData.get('description'),
  });
  
  if (!result.success) {
    return {
      errors: result.error.flatten().fieldErrors,
    };
  }
  
  const newTodo: Todo = {
    id: crypto.randomUUID(),
    title: result.data.title,
    description: result.data.description,
    completed: false,
    createdAt: new Date(),
  };
  
  todos.push(newTodo);
  
  // キャッシュを無効化してページを再レンダリング
  revalidatePath('/todos');
  
  return {
    success: true,
    errors: {},
  };
}

export async function toggleTodo(id: string) {
  'use server';
  
  const todo = todos.find(t => t.id === id);
  if (todo) {
    todo.completed = !todo.completed;
    revalidatePath('/todos');
  }
}

export async function deleteTodo(id: string) {
  'use server';
  
  todos = todos.filter(t => t.id !== id);
  revalidatePath('/todos');
}

export async function getTodos(): Promise<Todo[]> {
  return todos;
}
```

### 6.3 TODOページコンポーネント

```tsx
// app/todos/page.tsx
import { getTodos } from './actions';
import TodoForm from './todo-form';
import TodoItem from './todo-item';

export default async function TodosPage() {
  const todos = await getTodos();
  
  return (
    <div className="max-w-2xl mx-auto p-6">
      <h1 className="text-3xl font-bold text-gray-900 mb-8">
        TODOリスト
      </h1>
      
      <TodoForm />
      
      <div className="mt-8">
        <h2 className="text-xl font-semibold text-gray-800 mb-4">
          タスク一覧 ({todos.length}件)
        </h2>
        
        {todos.length === 0 ? (
          <p className="text-gray-500 text-center py-8">
            タスクがありません。上のフォームから追加してください。
          </p>
        ) : (
          <div className="space-y-2">
            {todos.map((todo) => (
              <TodoItem key={todo.id} todo={todo} />
            ))}
          </div>
        )}
      </div>
    </div>
  );
}
```

### 6.4 TODOフォームコンポーネント

```tsx
// app/todos/todo-form.tsx
'use client';

import { useFormState } from 'react-dom';
import { createTodo } from './actions';
import SubmitButton from '../contact/submit-button';

const initialState = {
  errors: {},
  success: false,
};

export default function TodoForm() {
  const [state, formAction] = useFormState(createTodo, initialState);
  
  return (
    <div className="bg-white p-6 rounded-lg shadow-md">
      <h2 className="text-lg font-semibold text-gray-800 mb-4">
        新しいタスクを追加
      </h2>
      
      <form action={formAction} className="space-y-4">
        <div>
          <label htmlFor="title" className="block text-sm font-medium text-gray-700 mb-1">
            タイトル *
          </label>
          <input
            type="text"
            id="title"
            name="title"
            className={`w-full px-3 py-2 border rounded-md focus:outline-none focus:ring-2 ${
              state.errors?.title 
                ? 'border-red-500 focus:ring-red-500' 
                : 'border-gray-300 focus:ring-blue-500'
            }`}
            placeholder="やることを入力してください"
          />
          {state.errors?.title && (
            <p className="mt-1 text-sm text-red-600">{state.errors.title[0]}</p>
          )}
        </div>
        
        <div>
          <label htmlFor="description" className="block text-sm font-medium text-gray-700 mb-1">
            説明（任意）
          </label>
          <textarea
            id="description"
            name="description"
            rows={2}
            className="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
            placeholder="詳細な説明があれば入力してください"
          />
        </div>
        
        {state.success && (
          <div className="p-3 bg-green-50 border border-green-200 rounded-md">
            <p className="text-sm text-green-600">タスクを追加しました！</p>
          </div>
        )}
        
        <SubmitButton />
      </form>
    </div>
  );
}
```

### 6.5 TODOアイテムコンポーネント

```tsx
// app/todos/todo-item.tsx
import { toggleTodo, deleteTodo } from './actions';
import { Todo } from '../lib/todo-schemas';

interface TodoItemProps {
  todo: Todo;
}

export default function TodoItem({ todo }: TodoItemProps) {
  return (
    <div className="bg-white p-4 rounded-lg shadow-sm border border-gray-200">
      <div className="flex items-start justify-between">
        <div className="flex items-start space-x-3 flex-1">
          <form action={() => toggleTodo(todo.id)}>
            <button
              type="submit"
              className="mt-1 flex-shrink-0"
            >
              <div className={`w-5 h-5 rounded border-2 flex items-center justify-center ${
                todo.completed 
                  ? 'bg-green-500 border-green-500 text-white' 
                  : 'border-gray-300 hover:border-green-500'
              }`}>
                {todo.completed && (
                  <svg className="w-3 h-3" fill="currentColor" viewBox="0 0 20 20">
                    <path fillRule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clipRule="evenodd" />
                  </svg>
                )}
              </div>
            </button>
          </form>
          
          <div className="flex-1">
            <h3 className={`font-medium ${
              todo.completed ? 'text-gray-500 line-through' : 'text-gray-900'
            }`}>
              {todo.title}
            </h3>
            {todo.description && (
              <p className={`text-sm mt-1 ${
                todo.completed ? 'text-gray-400' : 'text-gray-600'
              }`}>
                {todo.description}
              </p>
            )}
            <p className="text-xs text-gray-400 mt-2">
              {todo.createdAt.toLocaleDateString('ja-JP')}
            </p>
          </div>
        </div>
        
        <form action={() => deleteTodo(todo.id)}>
          <button
            type="submit"
            className="text-red-500 hover:text-red-700 p-1"
            title="削除"
          >
            <svg className="w-4 h-4" fill="currentColor" viewBox="0 0 20 20">
              <path fillRule="evenodd" d="M4.293 4.293a1 1 0 011.414 0L10 8.586l4.293-4.293a1 1 0 111.414 1.414L11.414 10l4.293 4.293a1 1 0 01-1.414 1.414L10 11.414l-4.293 4.293a1 1 0 01-1.414-1.414L8.586 10 4.293 5.707a1 1 0 010-1.414z" clipRule="evenodd" />
            </svg>
          </button>
        </form>
      </div>
    </div>
  );
}
```

## 7. Server Actionsのベストプラクティス

### 7.1 エラーハンドリング

```tsx
export async function createPost(prevState: any, formData: FormData) {
  'use server';
  
  try {
    // バリデーション
    const result = postSchema.safeParse({
      title: formData.get('title'),
      content: formData.get('content'),
    });
    
    if (!result.success) {
      return { errors: result.error.flatten().fieldErrors };
    }
    
    // データ保存
    await savePost(result.data);
    
    // 成功時の処理
    revalidatePath('/posts');
    redirect('/posts');
    
  } catch (error) {
    console.error('Post creation failed:', error);
    return {
      errors: {
        _form: ['投稿の作成に失敗しました。'],
      },
    };
  }
}
```

### 7.2 revalidatePathとrevalidateTag

```tsx
import { revalidatePath, revalidateTag } from 'next/cache';

// 特定のパスのキャッシュを無効化
revalidatePath('/posts');
revalidatePath('/posts/[slug]', 'page');

// タグベースでキャッシュを無効化
revalidateTag('posts');
```

## ✅ チェックリスト

この章の内容を理解できたかチェックしてみましょう：

- [ ] Server Actionsの基本概念を理解している
- [ ] フォームからServer Actionを呼び出せる
- [ ] Zodを使ったバリデーションが実装できる
- [ ] useFormStateとuseFormStatusを使える
- [ ] TODOアプリのような実用的なフォーム処理が実装できる

## 🎯 完成イメージ

![Server ActionsとTODOアプリ](../public/images/tutorial/06_server_actions.png)
*（画像は後で追加予定）*

---

← [第5章: Tailwind CSSによるスタイリング](./05_styling_tailwind.md) | **次へ**: [第7章: テスト（オプション）](./07_testing.md) →