---
name: init-tailwind
description: 最適な設定で新しいプロジェクトにTailwindCSSを初期化
tools: Write, Edit, Bash
---

# TailwindCSSプロジェクトの初期化

このコマンドは、ベストプラクティスと最適な設定を使用して新しいTailwindCSSプロジェクトをセットアップします。

## このコマンドの機能

1. **TailwindCSSと依存関係のインストール**
   - TailwindCSS、PostCSS、Autoprefixerをインストール
   - 一般的なTailwindCSSプラグインを追加
   - 開発依存関係をセットアップ

2. **設定ファイルの作成**
   - 最適化された`tailwind.config.js`を生成
   - `postcss.config.js`を作成
   - Tailwindディレクティブを含むCSSエントリーポイントをセットアップ

3. **コンテンツパスの設定**
   - フレームワークのコンテンツスキャンをセットアップ
   - パージ設定を最適化
   - 動的クラスのセーフリストを追加

## 使用例

### Next.jsプロジェクト

```bash
# Next.js用のTailwindCSSをインストール
npm install -D tailwindcss postcss autoprefixer @tailwindcss/typography @tailwindcss/forms @tailwindcss/aspect-ratio

# 設定ファイルを生成
npx tailwindcss init -p

# Next.jsのパス用に設定
```

### React/Viteプロジェクト

```bash
# Vite用のTailwindCSSをインストール
npm install -D tailwindcss postcss autoprefixer @tailwindcss/typography @tailwindcss/forms

# 設定を生成
npx tailwindcss init -p

# React/Viteのパス用に設定
```

### バニラHTMLプロジェクト

```bash
# TailwindCSS CLIをインストール
npm install -D tailwindcss

# 設定を生成
npx tailwindcss init

# CSSファイルをビルド
npx tailwindcss -i ./src/input.css -o ./dist/output.css --watch
```

## 設定テンプレート

### 最適化されたTailwind設定

```javascript
/** @type {import('tailwindcss').Config} */
module.exports = {
  content: [
    './pages/**/*.{js,ts,jsx,tsx,mdx}',
    './components/**/*.{js,ts,jsx,tsx,mdx}',
    './app/**/*.{js,ts,jsx,tsx,mdx}',
    './src/**/*.{js,ts,jsx,tsx,mdx}',
  ],
  darkMode: 'class',
  theme: {
    extend: {
      colors: {
        primary: {
          50: '#eff6ff',
          100: '#dbeafe',
          200: '#bfdbfe',
          300: '#93c5fd',
          400: '#60a5fa',
          500: '#3b82f6',
          600: '#2563eb',
          700: '#1d4ed8',
          800: '#1e40af',
          900: '#1e3a8a',
          950: '#172554',
        },
      },
      fontFamily: {
        sans: ['Inter', 'system-ui', 'sans-serif'],
      },
      animation: {
        'fade-in': 'fadeIn 0.5s ease-in-out',
        'slide-up': 'slideUp 0.3s ease-out',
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

### PostCSS設定

```javascript
module.exports = {
  plugins: {
    tailwindcss: {},
    autoprefixer: {},
  },
}
```

### CSSエントリーポイント

```css
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer base {
  html {
    font-feature-settings: 'cv02', 'cv03', 'cv04', 'cv11';
  }

  body {
    @apply bg-white text-gray-900 dark:bg-gray-900 dark:text-gray-100;
  }
}

@layer components {
  .btn {
    @apply inline-flex items-center justify-center rounded-md px-4 py-2 text-sm font-medium transition-colors focus-visible:outline-none focus-visible:ring-2 disabled:pointer-events-none disabled:opacity-50;
  }

  .btn-primary {
    @apply bg-primary-600 text-white hover:bg-primary-700 focus-visible:ring-primary-500;
  }
}
```

## プロジェクト固有の最適化

### Next.js最適化

```javascript
// next.config.js
/** @type {import('next').NextConfig} */
const nextConfig = {
  experimental: {
    optimizeCss: true,
  },
}
module.exports = nextConfig
```

### Vite最適化

```javascript
// vite.config.js
import { defineConfig } from 'vite'

export default defineConfig({
  css: {
    postcss: './postcss.config.js',
  },
  build: {
    cssCodeSplit: true,
  },
})
```

## package.jsonスクリプト

```json
{
  "scripts": {
    "build-css": "tailwindcss -i ./src/input.css -o ./dist/output.css",
    "watch-css": "tailwindcss -i ./src/input.css -o ./dist/output.css --watch",
    "build-css-prod": "tailwindcss -i ./src/input.css -o ./dist/output.css --minify"
  }
}
```

## ベストプラクティスのセットアップ

1. **コンテンツ設定**
   - すべてのテンプレートファイルパスを含める
   - パフォーマンス向上のために特定の拡張子を使用
   - ビルドディレクトリとnode_modulesを除外

2. **プラグイン選択**
   - 必須プラグイン（typography、forms）から開始
   - レスポンシブ画像用にaspect-ratioを追加
   - 高度なレイアウトにはcontainer-queriesを検討

3. **テーマ設定**
   - デフォルトテーマを置き換えるのではなく拡張
   - セマンティックなカラー名を使用
   - 一貫したスペーシングとタイポグラフィスケールを定義

4. **パフォーマンス**
   - 本番環境ではCSSパージを有効化
   - 特定のコンテンツパスを使用
   - 必要に応じてCSS-in-JS統合を検討

覚えておいてください: **シンプルに始め、徐々に拡張し、特定のユースケースに最適化しましょう！**
