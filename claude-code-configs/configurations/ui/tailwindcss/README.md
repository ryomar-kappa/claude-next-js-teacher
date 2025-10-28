# Tailwind CSS Claude Code 設定

Tailwind CSSを使用した美しく、レスポンシブでパフォーマンスの高いユーザーインターフェースを構築するための、包括的なClaude Code設定です。ユーティリティファースト スタイリングと最新のデザインシステムに対応しています。

## 特徴

この設定は以下を提供します:

- **ユーティリティファースト CSS の習得** - Tailwindの完全なツールキット
- **レスポンシブデザインパターン** - モバイルファースト手法
- **デザインシステムアーキテクチャ** - カスタムカラー、スペーシング、タイポグラフィ
- **コンポーネント構成パターン** - ユーティリティクラスを使用した構成
- **ダークモード実装** - シームレスなテーマ切り替え
- **パフォーマンス最適化** - CSSパージと最小限のバンドル
- **アニメーションとモーション** - 魅力的なインターフェースのためのユーティリティ
- **アクセシビリティのベストプラクティス** - フォーカス管理とセマンティックHTML

## インストール

1. `.claude`ディレクトリをプロジェクトのルートにコピーします:

```bash
cp -r tailwindcss/.claude your-project/
cp tailwindcss/CLAUDE.md your-project/
```

2. プロジェクトにTailwind CSSをインストールします:

```bash
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p

# オプション: 追加のプラグインをインストール
npm install -D @tailwindcss/typography @tailwindcss/forms @tailwindcss/aspect-ratio @tailwindcss/container-queries
```

3. プロジェクトでClaude Codeを起動すると、設定が自動的に読み込まれます。

## 提供内容

### Tailwind CSS の専門知識

- **ユーティリティファースト手法** - シンプルなユーティリティで複雑なコンポーネントを構築
- **レスポンシブデザインの習得** - 一貫したブレークポイントを持つモバイルファーストアプローチ
- **デザインシステムの作成** - カスタムカラー、スペーシング、タイポグラフィ、コンポーネントトークン
- **パフォーマンス最適化** - CSSパージ、最小限のバンドル、効率的なスタイリング
- **ダークモード実装** - クラスベースまたはCSS変数アプローチによるシームレスなテーマ設定
- **コンポーネントパターン** - 一般的なUI要素のための再利用可能なユーティリティ構成

### 主な開発領域

| 領域 | カバー範囲 |
|------|----------|
| **レイアウト** | Flexbox、Grid、コンテナクエリ、レスポンシブデザイン |
| **タイポグラフィ** | フォントファミリー、サイズ、ウェイト、行の高さ、テキストスタイル |
| **カラー** | カスタムパレット、セマンティックトークン、ダークモード、透明度 |
| **スペーシング** | マージン、パディング、ギャップ、カスタムスケール、レスポンシブスペーシング |
| **ボーダー** | 角丸、幅、色、シャドウ、アウトライン |
| **アニメーション** | トランジション、トランスフォーム、キーフレーム、マイクロインタラクション |
| **コンポーネント** | ボタン、フォーム、カード、ナビゲーション、複雑なUIパターン |
| **パフォーマンス** | パージ、最適化、バンドルサイズ、ロード戦略 |

## クイックスタート例

### 基本設定

```javascript
// tailwind.config.js
/** @type {import('tailwindcss').Config} */
module.exports = {
  content: [
    './pages/**/*.{js,ts,jsx,tsx,mdx}',
    './components/**/*.{js,ts,jsx,tsx,mdx}',
    './app/**/*.{js,ts,jsx,tsx,mdx}',
  ],
  theme: {
    extend: {
      colors: {
        brand: {
          50: '#f0f9ff',
          500: '#0ea5e9',
          900: '#0c4a6e',
        }
      }
    },
  },
  plugins: [],
}
```

### コンポーネント例

```jsx
// バリアント付きボタンコンポーネント
function Button({ children, variant = 'primary', size = 'md' }) {
  const baseClasses = 'inline-flex items-center justify-center rounded-md font-medium transition-colors focus-visible:outline-none focus-visible:ring-2 disabled:pointer-events-none disabled:opacity-50';

  const variants = {
    primary: 'bg-brand-600 text-white hover:bg-brand-700',
    secondary: 'bg-gray-100 text-gray-900 hover:bg-gray-200',
    outline: 'border border-gray-300 bg-transparent hover:bg-gray-50',
  };

  const sizes = {
    sm: 'h-8 px-3 text-sm',
    md: 'h-10 px-4',
    lg: 'h-11 px-6 text-lg',
  };

  return (
    <button className={`${baseClasses} ${variants[variant]} ${sizes[size]}`}>
      {children}
    </button>
  );
}

// レスポンシブカードコンポーネント
function Card({ children, hover = false }) {
  return (
    <div className={`
      rounded-lg border border-gray-200 bg-white p-6 shadow-sm
      dark:border-gray-800 dark:bg-gray-900
      ${hover ? 'transition-shadow hover:shadow-md' : ''}
    `}>
      {children}
    </div>
  );
}
```

### レスポンシブデザイン

```jsx
// モバイルファースト レスポンシブレイアウト
function ResponsiveLayout() {
  return (
    <div className="
      px-4 py-8
      sm:px-6 sm:py-12
      md:px-8 md:py-16
      lg:px-12 lg:py-20
      xl:px-16 xl:py-24
    ">
      <div className="
        mx-auto max-w-sm
        sm:max-w-md
        md:max-w-lg
        lg:max-w-4xl
        xl:max-w-6xl
      ">
        <h1 className="
          text-2xl font-bold
          sm:text-3xl
          md:text-4xl
          lg:text-5xl
          xl:text-6xl
        ">
          レスポンシブタイポグラフィ
        </h1>
      </div>
    </div>
  );
}
```

## 設定パターン

### デザインシステムのセットアップ

```javascript
// 高度なTailwind設定
module.exports = {
  darkMode: 'class',
  theme: {
    extend: {
      colors: {
        // カスタムブランドカラー
        brand: {
          50: '#f0f9ff',
          100: '#e0f2fe',
          200: '#bae6fd',
          500: '#0ea5e9',
          600: '#0284c7',
          900: '#0c4a6e',
        },
        // CSS変数を使用したセマンティックカラー
        background: 'hsl(var(--background))',
        foreground: 'hsl(var(--foreground))',
        primary: {
          DEFAULT: 'hsl(var(--primary))',
          foreground: 'hsl(var(--primary-foreground))',
        },
      },
      fontFamily: {
        sans: ['Inter', 'system-ui', 'sans-serif'],
        mono: ['JetBrains Mono', 'Consolas', 'monospace'],
      },
      animation: {
        'fade-in': 'fadeIn 0.5s ease-in-out',
        'slide-up': 'slideUp 0.3s ease-out',
        'bounce-gentle': 'bounceGentle 2s infinite',
      },
      keyframes: {
        fadeIn: {
          '0%': { opacity: '0' },
          '100%': { opacity: '1' },
        },
        slideUp: {
          '0%': { transform: 'translateY(10px)', opacity: '0' },
          '100%': { transform: 'translateY(0)', opacity: '1' },
        },
      },
    },
  },
  plugins: [
    require('@tailwindcss/typography'),
    require('@tailwindcss/forms'),
    require('@tailwindcss/aspect-ratio'),
  ],
}
```

### テーマ設定のためのCSS変数

```css
/* globals.css */
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer base {
  :root {
    --background: 0 0% 100%;
    --foreground: 222.2 84% 4.9%;
    --primary: 221.2 83.2% 53.3%;
    --primary-foreground: 210 40% 98%;
  }

  .dark {
    --background: 222.2 84% 4.9%;
    --foreground: 210 40% 98%;
    --primary: 217.2 91.2% 59.8%;
    --primary-foreground: 222.2 84% 4.9%;
  }
}

@layer components {
  .btn {
    @apply inline-flex items-center justify-center rounded-md px-4 py-2 text-sm font-medium transition-colors focus-visible:outline-none focus-visible:ring-2 disabled:pointer-events-none disabled:opacity-50;
  }

  .card {
    @apply rounded-lg border border-gray-200 bg-white p-6 shadow-sm dark:border-gray-800 dark:bg-gray-900;
  }
}
```

## ダークモード実装

### クラスベースのダークモード

```jsx
// テーマ切り替えコンポーネント
function ThemeToggle() {
  const [theme, setTheme] = useState('light');

  const toggleTheme = () => {
    const newTheme = theme === 'light' ? 'dark' : 'light';
    setTheme(newTheme);
    document.documentElement.classList.toggle('dark');
  };

  return (
    <button
      onClick={toggleTheme}
      className="
        rounded-lg p-2 transition-colors
        hover:bg-gray-100 dark:hover:bg-gray-800
        focus:outline-none focus:ring-2 focus:ring-brand-500
      "
    >
      {theme === 'light' ? '🌙' : '☀️'}
    </button>
  );
}

// ダークモード対応コンポーネント
function DarkModeCard({ children }) {
  return (
    <div className="
      rounded-lg border bg-white p-6 shadow-sm
      border-gray-200 dark:border-gray-700
      dark:bg-gray-800 dark:text-white
    ">
      {children}
    </div>
  );
}
```

## レスポンシブパターン

### レスポンシブグリッドシステム

```jsx
// 自動レスポンシブグリッド
function ResponsiveGrid({ children }) {
  return (
    <div className="
      grid gap-6
      grid-cols-1
      sm:grid-cols-2
      lg:grid-cols-3
      xl:grid-cols-4
    ">
      {children}
    </div>
  );
}

// コンポーネントレベルのレスポンシブ対応のためのコンテナクエリ
function ContainerAwareCard() {
  return (
    <div className="@container">
      <div className="
        p-4
        @md:p-6
        @lg:p-8
      ">
        <h3 className="
          text-lg
          @md:text-xl
          @lg:text-2xl
        ">
          コンテナクエリタイトル
        </h3>
      </div>
    </div>
  );
}
```

### レスポンシブナビゲーション

```jsx
// モバイルファースト ナビゲーション
function Navigation() {
  const [isOpen, setIsOpen] = useState(false);

  return (
    <nav className="bg-white shadow-sm">
      <div className="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div className="flex h-16 justify-between">
          {/* ロゴ */}
          <div className="flex items-center">
            <img className="h-8 w-8" src="/logo.svg" alt="Logo" />
          </div>

          {/* デスクトップナビゲーション */}
          <div className="hidden md:flex md:items-center md:space-x-8">
            <a href="/" className="text-gray-700 hover:text-brand-600">ホーム</a>
            <a href="/about" className="text-gray-700 hover:text-brand-600">会社概要</a>
            <a href="/contact" className="text-gray-700 hover:text-brand-600">お問い合わせ</a>
          </div>

          {/* モバイルメニューボタン */}
          <div className="md:hidden">
            <button
              onClick={() => setIsOpen(!isOpen)}
              className="text-gray-700 hover:text-brand-600"
            >
              ☰
            </button>
          </div>
        </div>

        {/* モバイルナビゲーション */}
        {isOpen && (
          <div className="md:hidden">
            <div className="space-y-1 px-2 pb-3 pt-2">
              <a href="/" className="block px-3 py-2 text-gray-700">ホーム</a>
              <a href="/about" className="block px-3 py-2 text-gray-700">会社概要</a>
              <a href="/contact" className="block px-3 py-2 text-gray-700">お問い合わせ</a>
            </div>
          </div>
        )}
      </div>
    </nav>
  );
}
```

## アニメーションとモーション

### カスタムアニメーション

```jsx
// スタガーアニメーションリスト
function StaggeredList({ items }) {
  return (
    <div className="space-y-4">
      {items.map((item, index) => (
        <div
          key={item.id}
          className={`
            animate-fade-in opacity-0
            [animation-delay:${index * 100}ms]
            [animation-fill-mode:forwards]
          `}
        >
          {item.content}
        </div>
      ))}
    </div>
  );
}

// インタラクティブなホバー効果
function InteractiveCard({ children }) {
  return (
    <div className="
      group cursor-pointer overflow-hidden rounded-lg bg-white shadow-sm
      transition-all duration-300 hover:shadow-lg hover:-translate-y-1
    ">
      <div className="
        h-48 bg-gradient-to-r from-blue-500 to-purple-600
        transition-transform duration-300 group-hover:scale-105
      " />
      <div className="p-6">
        {children}
      </div>
    </div>
  );
}
```

### ローディング状態

```jsx
// スケルトンローディングコンポーネント
function SkeletonCard() {
  return (
    <div className="animate-pulse rounded-lg border border-gray-200 p-6">
      <div className="h-4 bg-gray-200 rounded w-3/4 mb-4"></div>
      <div className="h-4 bg-gray-200 rounded w-1/2 mb-2"></div>
      <div className="h-4 bg-gray-200 rounded w-5/6"></div>
    </div>
  );
}

// スピナーコンポーネント
function Spinner({ size = 'md' }) {
  const sizes = {
    sm: 'h-4 w-4',
    md: 'h-8 w-8',
    lg: 'h-12 w-12',
  };

  return (
    <div className={`${sizes[size]} animate-spin rounded-full border-2 border-gray-300 border-t-brand-600`} />
  );
}
```

## パフォーマンス最適化

### コンテンツの最適化

```javascript
// 最適化されたコンテンツ設定
module.exports = {
  content: [
    './pages/**/*.{js,ts,jsx,tsx,mdx}',
    './components/**/*.{js,ts,jsx,tsx,mdx}',
    './app/**/*.{js,ts,jsx,tsx,mdx}',
  ],
  safelist: [
    // 誤ってパージされる可能性がある動的クラス
    {
      pattern: /bg-(red|green|blue)-(100|500|900)/,
      variants: ['hover', 'focus'],
    },
  ],
  blocklist: [
    // 決して含めないクラス
    'container',
    'collapsible',
  ],
}
```

### バンドルサイズの最適化

```javascript
// より小さなバンドルのためのプラグイン設定
module.exports = {
  plugins: [
    require('@tailwindcss/typography')({
      className: 'prose',
      target: 'modern', // より小さなバンドルサイズ
    }),
    require('@tailwindcss/forms')({
      strategy: 'class', // form-*クラスを使用する場合のみ含める
    }),
  ],
  corePlugins: {
    // 未使用のコアプラグインを無効化
    container: false,
    accessibility: false,
  },
}
```

## テスト統合

### Tailwindクラスを使用したコンポーネントテスト

```jsx
// ユーティリティクラスのテスト
import { render, screen } from '@testing-library/react';

describe('Button Component', () => {
  it('正しいスタイリングクラスを適用', () => {
    render(<Button variant="primary">クリック</Button>);
    const button = screen.getByRole('button');

    expect(button).toHaveClass('bg-brand-600', 'text-white', 'hover:bg-brand-700');
  });

  it('異なる画面サイズに対応', () => {
    render(<ResponsiveCard />);
    const card = screen.getByTestId('card');

    expect(card).toHaveClass('p-4', 'md:p-6', 'lg:p-8');
  });
});
```

### ビジュアルリグレッションテスト

```javascript
// ビジュアルテスト用のStorybook設定
export default {
  title: 'Components/Button',
  component: Button,
  parameters: {
    viewport: {
      viewports: {
        mobile: { name: 'Mobile', styles: { width: '375px', height: '667px' } },
        tablet: { name: 'Tablet', styles: { width: '768px', height: '1024px' } },
        desktop: { name: 'Desktop', styles: { width: '1024px', height: '768px' } },
      },
    },
  },
};

export const AllVariants = () => (
  <div className="space-y-4">
    <Button variant="primary">プライマリボタン</Button>
    <Button variant="secondary">セカンダリボタン</Button>
    <Button variant="outline">アウトラインボタン</Button>
  </div>
);
```

## 統合

この設定は以下とシームレスに動作します:

- **Next.js 15** - App RouterとServer Componentsのスタイリング
- **React/Vue/Svelte** - コンポーネントベースアーキテクチャ
- **shadcn/ui** - 事前構築されたアクセシブルなコンポーネント
- **Headless UI** - スタイルなしのアクセシブルなUIプリミティブ
- **Framer Motion** - アニメーションライブラリ統合
- **Storybook** - コンポーネントドキュメントとテスト

## リソース

- [Tailwind CSS ドキュメント](https://tailwindcss.com/docs)
- [Tailwind UI コンポーネント](https://tailwindui.com)
- [Headless UI](https://headlessui.com)
- [Heroicons](https://heroicons.com)
- [Tailwind Play](https://play.tailwindcss.com) - オンラインプレイグラウンド
- [Tailwind コミュニティ](https://github.com/tailwindlabs/tailwindcss/discussions)
- [Awesome Tailwind CSS](https://github.com/aniftyco/awesome-tailwindcss)

## デザインリソース

- [カラーパレットジェネレーター](https://tailwindcss.com/docs/customizing-colors)
- [タイポグラフィスケール計算機](https://type-scale.com)
- [スペーシングスケールリファレンス](https://tailwindcss.com/docs/customizing-spacing)
- [コンポーネント例](https://tailwindcomponents.com)
- [テンプレートとテーマ](https://tailwindtemplates.co)

---

**Claude CodeとTailwind CSSで素晴らしいレスポンシブインターフェースを構築する準備が整いました！**
