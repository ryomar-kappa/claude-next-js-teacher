# 🚀 Claude Code設定集

[![NPM Version](https://img.shields.io/npm/v/claude-config-composer)](https://www.npmjs.com/package/claude-config-composer)
[![NPM Downloads](https://img.shields.io/npm/dm/claude-config-composer)](https://www.npmjs.com/package/claude-config-composer)
[![GitHub Stars](https://img.shields.io/github/stars/Matt-Dionis/claude-code-configs)](https://github.com/Matt-Dionis/claude-code-configs)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Tests](https://github.com/Matt-Dionis/claude-code-configs/actions/workflows/ci.yml/badge.svg)](https://github.com/Matt-Dionis/claude-code-configs/actions/workflows/ci.yml)
[![Node Version](https://img.shields.io/node/v/claude-config-composer)](https://nodejs.org)

> **人気のフレームワークとツール向けのプロダクション対応Claude Code設定集**

🎉 **バージョン1.0.0** - 包括的なテストと124件のテスト合格でプロダクション対応
📦 **NPMパッケージ** - `npm install -g claude-config-composer`でインストール、または`npx`で使用

## 🚨 **既存ユーザー向けの重大な変更**

**このリリースは設定の整理方法と使用方法を根本的に変更します。**

- ✅ **移行ガイドあり:** [MIGRATION.md](MIGRATION.md)
- 🔄 個別の設定は`configurations/`ディレクトリに移動
- 🎯 インテリジェントな設定マージ用の新しいCLIツール
- ⚠️ ディレクトリの直接コピーは非推奨

## 🎯 主な機能

- ✅ **124件のテスト合格** - 包括的なテストカバレッジ
- ✅ **8種類以上のプロダクション設定** - フレームワーク、UIライブラリ、データベース、MCPサーバー、ツール
- ✅ **インテリジェントなマージ** - 複数の設定を競合なく結合
- ✅ **ゼロ依存**（ランタイム） - 軽量で高速
- ✅ **TypeScript** - 完全な型安全性とモダンな開発
- ✅ **Git統合** - 自動的な.gitignore更新とバックアップ

## 🎯 このリポジトリの2つの使用方法

### 1. 🚀 結合設定の生成（推奨）

**NPXでクイックスタート（インストール不要）:**

```bash
# プロジェクトで直接設定を生成
npx claude-config-composer nextjs-15 shadcn

# またはインタラクティブモード
npx claude-config-composer
```

**グローバルインストール:**

```bash
# 頻繁に使用する場合はグローバルインストール
npm install -g claude-config-composer

# 任意のプロジェクトから使用
claude-compose nextjs-15 shadcn tailwindcss
```

**ローカル開発（コントリビューター向け）:**

```bash
# コンポーザーをクローンしてセットアップ
git clone https://github.com/Matt-Dionis/claude-code-configs.git
cd claude-code-configs/claude-config-composer
npm install && npm run build

# プロジェクトディレクトリから設定を生成
cd /path/to/your/project
node /path/to/claude-code-configs/claude-config-composer/dist/cli.js nextjs-15 shadcn
```

**✨ 機能:**

- 複数の設定をインテリジェントにマージ
- 既存設定の自動バックアップ
- Git対応（.gitignoreに自動追加）
- プロダクション対応の出力
- ゼロインストール（npmに公開後）

### 2. 📁 個別設定の手動コピー

**単一フレームワークのセットアップの場合:**

```bash
# 特定の設定をプロジェクトにコピー
cp -r configurations/frameworks/nextjs-15/.claude your-project/
cp configurations/frameworks/nextjs-15/CLAUDE.md your-project/
```

**利用可能な設定:**

**フレームワーク:**

- `nextjs-15` - Next.js 15（App Router、React 19対応）

**UI・スタイリング:**

- `shadcn` - shadcn/uiコンポーネントライブラリ（Radix UI）
- `tailwindcss` - ユーティリティファーストCSSフレームワーク（レスポンシブデザイン）

**データベース:**

- `drizzle` - 型安全なORM（スキーマ管理とマイグレーション）

**開発ツール:**

- `vercel-ai-sdk` - ストリーミングAIアプリケーション（関数呼び出し）

**MCPサーバー（完全なソリューション）:**

- `memory-mcp-server` - ベクトル検索と永続化機能を持つMCPサーバー
- `token-gated-mcp-server` - [Radius MCP SDK](https://github.com/radiustechsystems/mcp-sdk)を使用したトークンゲート付きMCPサーバー

## 📸 生成されるもの - Before & After 例

### Before: 空のプロジェクトディレクトリ

```
your-nextjs-project/
├── app/
├── components/
├── package.json
└── next.config.js
```

### After: `npx claude-config-composer nextjs-15 shadcn tailwindcss`実行後

```
your-nextjs-project/
├── app/
├── components/
├── package.json
├── next.config.js
├── CLAUDE.md                   # ✨ すべての設定のベストプラクティスを結合
└── .claude/                    # ✨ 生成された設定
    ├── agents/
    │   ├── nextjs-app-router.md         # Next.jsルーティングの専門知識
    │   ├── component-builder.md         # shadcnコンポーネントパターン
    │   ├── responsive-designer.md       # Tailwindレスポンシブデザイン
    │   └── ... (20種類以上の専門エージェント)
    ├── commands/
    │   ├── create-page.md               # Next.jsページの生成
    │   ├── add-component.md             # shadcnコンポーネントの追加
    │   ├── optimize-styles.md           # Tailwindの最適化
    │   └── ... (15種類以上のワークフローコマンド)
    ├── hooks/
    │   ├── format-code.sh               # 保存時の自動フォーマット
    │   ├── validate-components.sh       # コンポーネント検証
    │   └── optimize-imports.sh          # インポートの最適化
    └── settings.json                    # マージされた権限と環境変数
```

### 🎯 生成された設定の主な利点

- **40種類以上の専門エージェント** - Next.js、shadcn、Tailwindの専門知識をカバー
- **インテリジェントな権限制御** - スタックに合わせて調整
- **自動化されたワークフロー** - フック経由でフォーマット、検証、最適化
- **競合なし** - すべての設定がインテリジェントにマージされる
- **プロダクション対応** - Claude Codeですぐに動作

## 📁 リポジトリ構造

```text
claude-config-composer/         # 🔧 動的設定生成CLIツール
├── src/
│   ├── cli.ts                 # インタラクティブCLIインターフェース
│   ├── parser/                # 設定解析ロジック
│   ├── merger/                # インテリジェントなマージ
│   └── generator/             # .claudeディレクトリ生成
└── README.md                  # ツールドキュメント

configurations/                 # 📦 すべてのClaude Code設定
├── frameworks/                 # フレームワーク固有の設定
│   └── nextjs-15/             # Next.js 15（App Router、React 19）
│       ├── .claude/           # エージェント、コマンド、フックを含む完全な設定
│       ├── CLAUDE.md          # Next.js 15開発パターン
│       └── README.md          # セットアップと使用ガイド
├── ui/                        # UIライブラリとスタイリング設定
│   ├── shadcn/                # shadcn/uiコンポーネントライブラリ
│   │   ├── .claude/           # UI開発エージェントとコマンド
│   │   ├── CLAUDE.md          # コンポーネントパターンとベストプラクティス
│   │   └── README.md          # インストールとセットアップガイド
│   └── tailwindcss/           # ユーティリティファーストCSSフレームワーク
│       ├── .claude/           # スタイリングとデザインシステムエージェント
│       ├── CLAUDE.md          # Tailwindパターンと最適化
│       └── README.md          # 設定と使用ガイド
├── databases/                  # データベースとORM設定
│   └── drizzle/               # 型安全なORM（マイグレーション）
│       ├── .claude/           # データベース開発エージェント
│       ├── CLAUDE.md          # スキーマ管理とクエリパターン
│       └── README.md          # セットアップとマイグレーションガイド
├── tooling/                   # 開発ツールとSDK
│   └── vercel-ai-sdk/         # AIアプリケーション開発
│       ├── .claude/           # AI開発エージェントとワークフロー
│       ├── CLAUDE.md          # ストリーミングと関数呼び出しパターン
│       └── README.md          # SDKセットアップと使用ガイド
└── mcp-servers/               # 完全なMCPサーバーソリューション
    ├── memory-mcp-server/     # メモリ対応MCPサーバー
    │   ├── .claude/           # フルスタック開発エージェント
    │   ├── CLAUDE.md          # ベクトル検索と永続化パターン
    │   └── README.md          # 完全なセットアップガイド
    └── token-gated-mcp-server/ # 認証対応MCPサーバー
        ├── .claude/           # セキュリティと認証エージェント
        ├── CLAUDE.md          # トークン管理とセキュリティパターン
        └── README.md          # 認証セットアップガイド

docs/                          # 📚 ドキュメントとガイド
├── claude-code-github-actions.md
├── claude-code-sdk.md
├── get-started-with-claude-code-hooks.md
└── [その他のドキュメントファイル]

# 🚧 近日公開:
# configurations/
# ├── frameworks/
# │   ├── react-19/           # スタンドアロンReact 19パターン
# │   └── svelte-5/           # SvelteKit 2.0設定
# ├── databases/
# │   ├── prisma/             # 代替ORM設定
# │   └── supabase/           # Backend-as-Serviceセットアップ
# ├── testing/
# │   ├── vitest/             # 高速テストフレームワーク
# │   └── playwright/         # E2Eテスト設定
# └── tooling/
#     ├── zod/                # スキーマ検証パターン
#     └── trpc/               # エンドツーエンドの型安全性
```

## 🚀 Claude Config Composerのクイックスタート

### インストールと使用

```bash
# npxでクイックスタート（インストール不要）
npx claude-config-composer nextjs-15 shadcn tailwindcss

# またはグローバルインストール
npm install -g claude-config-composer

# 短いエイリアスを使用
claude-compose nextjs-15 shadcn
```

### 一般的なコマンド

```bash
# インタラクティブモード - 視覚的に設定を選択
npx claude-config-composer

# 利用可能なすべての設定をリスト表示
npx claude-config-composer list

# フルスタック設定を生成
npx claude-config-composer nextjs-15 shadcn tailwindcss drizzle vercel-ai-sdk

# AI開発スタック
npx claude-config-composer vercel-ai-sdk drizzle

# ファイルを作成せずにプレビュー
npx claude-config-composer dry-run nextjs-15 shadcn

# 既存の設定を検証
npx claude-config-composer validate
```

### 生成されるもの

選択したすべての設定からの以下を含む、プロジェクト内の完全な`.claude/`ディレクトリ:

- 結合されたエージェント
- マージされたコマンドとフック
- 統合されたsettings.json
- 包括的なCLAUDE.mdドキュメント

## 🎯 利用可能な設定

### Memory MCPサーバー設定

メモリ永続化とベクトル検索を備えたMCPサーバー構築のためのプロダクショングレード設定:

- **15種類の専門エージェント** - MCP、データベース、メモリシステム用
- **7種類のカスタムコマンド** - 開発ワークフロー用
- **2種類の自動化フック** - TypeScriptとロギング用
- **最適化対象:** PostgreSQL 17、pgvector、Drizzle ORM、MCP SDK

[Memory MCPサーバーの詳細を見る →](./configurations/mcp-servers/memory-mcp-server/README.md)

## 🎯 フレームワーク固有の設定

### Next.js 15設定

Next.js 15開発に特化した完全なClaude Code設定:

#### 専門Next.jsエージェント（全11種類）

**コア開発:**

- **`nextjs-app-router`** - App Routerルーティングパターンとベストプラクティス
- **`nextjs-server-components`** - Server/Clientコンポーネントの最適化
- **`nextjs-server-actions`** - フォーム、ミューテーション、プログレッシブエンハンスメント
- **`nextjs-data-fetching`** - キャッシング戦略とストリーミング
- **`nextjs-performance`** - バンドル分析とCore Web Vitals

**インフラとクオリティ:**

- **`nextjs-testing`** - Jest、Vitest、Playwrightセットアップ
- **`nextjs-deployment`** - Docker、Vercel、AWSデプロイメント
- **`nextjs-migration`** - Pages RouterからApp Routerへの移行
- **`nextjs-security`** - 認証、CSP、OWASP準拠
- **`nextjs-debugging`** - React DevToolsとトラブルシューティング
- **`nextjs-typescript`** - 型安全性とエラー解決

#### Next.jsコマンド（全6種類）

```bash
/create-page [route]          # ローディング/エラーバウンダリ付きページ生成
/create-server-action [name]  # 型安全なServer Actionsの作成
/optimize-components          # コンポーネント境界の分析
/setup-testing [framework]    # テストフレームワークの設定
/analyze-performance          # パフォーマンスレポートの生成
/migrate-to-app-router        # Pages Routerからの移行
```

#### 主な機能

- **React 19と非同期リクエストAPI** - Next.js 15の重大な変更に完全対応
- **Server Componentsファースト** - クライアントJavaScriptを最小化するように最適化
- **インテリジェントな検証** - Next.jsパターンのプリコミットフック
- **ベストプラクティスの強制** - 一般的なミスの自動チェック
- **完全なドキュメント** - Next.js 15パターンを含むCLAUDE.md

## 🛠️ 注目のコマンド

### Memory MCPサーバーコマンド

```bash
/setup quick       # クイックMCPプロジェクトセットアップ
/setup full        # 依存関係を含む完全な環境
/setup database    # PostgreSQLとpgvectorの初期化
/mcp-debug        # MCPプロトコルの問題をデバッグ
/memory-ops       # メモリCRUD操作のテスト
```

### Next.js 15コマンド

```bash
/create-page              # バウンダリ付きページの生成
/create-server-action     # 型安全なServer Actionsの作成
/optimize-components      # コンポーネント境界の分析
/analyze-performance      # パフォーマンスレポートの生成
/migrate-to-app-router    # Pages Routerからの移行
```

## ⚡ 共通機能

### 自動化フック

両方の設定にインテリジェントなフックが含まれています:

- **TypeScript開発** - 自動型チェック、フォーマット、リント
- **コマンドロギング** - タイムスタンプ付き監査証跡
- **スマートフィルタリング** - node_modules、ビルドディレクトリをスキップ
- **テスト自動化** - ファイル変更時にテストを実行

### セキュリティベストプラクティス

すべての設定で強制:

- 🔒 **ホワイトリストアプローチ** - コマンド用
- 🚫 **機密ファイルの保護** - (.env、secrets)
- ✅ **ファイルタイプ別のスコープ付き書き込み権限**
- 🛡️ **安全なgit操作** - (force pushなし)
- 🔐 **入力検証** - Zodスキーマ使用

## 💡 ユースケースと例

### 1. Memory MCPサーバー開発

memory-mcp-server設定の使用用途:

- 永続的メモリストレージを持つMCPサーバーの構築
- pgvectorとOpenAI埋め込みを使用したベクトル検索の実装
- マルチテナントAIコンパニオンシステムの作成
- Neonを使用したプロダクションPostgreSQLのセットアップ
- DockerとKubernetesでのデプロイ

### 2. Next.js 15アプリケーション開発

nextjs-15設定の使用用途:

- ベストプラクティスを含む新しいNext.js 15プロジェクトのセットアップ
- Pages RouterからApp Routerへの移行
- Server ComponentsとServer Actionsの実装
- パフォーマンスとCore Web Vitalsの最適化
- 包括的なテストのセットアップ
- Vercel、Docker、またはAWSへのデプロイ

### プロダクションデプロイメントパイプライン

デプロイメントエージェントの活用:

- セキュリティ強化を含むDockerコンテナ化
- オートスケーリングを含むKubernetesオーケストレーション
- Prometheus/Grafanaモニタリングのセットアップ
- 構造化ロギングと分散トレーシング

### AIコンパニオン開発

マルチテナントコンパニオンシステムの構築:

- ユーザーごとの分離されたメモリスペース
- トークンベース認証
- レート制限とクォータ管理
- ベクトル検索を使用した会話履歴

## 📊 得られるもの

### 完全な.claudeディレクトリ構造

```text
.claude/
├── CLAUDE.md           # 結合されたベストプラクティス
├── .claude/
│   ├── settings.json   # マージされた設定
│   ├── agents/         # フレームワーク固有のエージェント
│   ├── commands/       # カスタムコマンド
│   └── hooks/          # 自動化スクリプト
├── README.md           # セットアップ手順
└── package.json        # 依存関係
```

### 例: フルスタックNext.js

`nextjs-15 shadcn tailwindcss drizzle vercel-ai-sdk`設定を生成すると:

- **40種類以上の専門エージェント** - すべてのフレームワークにわたる
- **25種類以上のカスタムコマンド** - 完全なワークフロー用
- **インテリジェントなマージ** - 重複なし
- **プロダクション対応パターン** - モダンWebアプリ用
- **型安全な開発** - データベースからAIまで

### 主要な設定パターン

#### 環境変数（プレースホルダー例）

```json
"env": {
  "DATABASE_URL": "postgresql://user:pass@host/dbname?sslmode=require",
  "OPENAI_API_KEY": "sk-your-openai-api-key-here",
  "MCP_SERVER_PORT": "3000"
}
```

#### フック設定

```json
"hooks": {
  "PostToolUse": [{
    "matcher": "Edit|MultiEdit|Write",
    "hooks": [{
      "type": "command",
      "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/typescript-dev.sh"
    }]
  }]
}
```

## 📊 設定統計

### Memory MCPサーバー設定

- **15種類の専門エージェント** - 約15,000行のドメイン専門知識
- **7種類のカスタムコマンド** - 完全な開発ライフサイクルカバレッジ
- **2種類の自動化フック** - TypeScriptとロギングの自動化
- **焦点領域:** MCPプロトコル、ベクトル検索、メモリシステム、プロダクションデプロイメント

### Next.js 15設定

- **11種類のNext.jsエージェント** - フレームワーク固有の専門知識
- **6種類のワークフローコマンド** - Next.js開発の自動化
- **インテリジェントなフック** - 検証とフォーマット
- **焦点領域:** App Router、Server Components、パフォーマンス、テスト

## 🔗 テクノロジースタック

この設定は以下に最適化されています:

### 一般的な開発

- **TypeScript**とNode.js開発
- **PostgreSQL 17**と**Neon**サーバーレス
- **Drizzle ORM v0.44.4** - 型安全なデータベースアクセス
- **pgvector v0.8.0** - ベクトル類似性検索
- **MCP SDK** - プロトコル実装
- **Docker**と**Kubernetes** - デプロイメント

### フレームワークサポート

- **Next.js 15** - App Router付き
- **React 19** - Server Components付き
- **Tailwind CSS** - スタイリング用
- **Server Actions** - ミューテーション用
- **Turbopack** - 高速ビルド用

## 📈 この設定の利点

1. **🚀 10倍速い開発** - 専門エージェントが複雑なタスクを処理
2. **🛡️ 強化されたセキュリティ** - 多層の権限制御
3. **🤖 自動化されたワークフロー** - フックがルーチンタスクを処理
4. **📚 組み込まれた専門知識** - エージェント内の深いドメイン知識
5. **🔧 プロダクション対応** - デプロイメントとモニタリングが含まれる
6. **🧪 品質保証** - 自動テストとレビュー

## 🤝 コントリビューション

**オープンソースコントリビューションを歓迎します！** このリポジトリは、より多くのフレームワークとユースケースをサポートするためのコミュニティの貢献で成長しています。

### コントリビューション方法

1. **新しいフレームワーク設定の追加:**
   - 新しいディレクトリを作成（例: `vercel-ai-sdk/`、`drizzle/`、`zod/`）
   - エージェント、コマンド、フック、設定を含む`.claude/`ディレクトリを含める
   - フレームワーク固有のベストプラクティスを含む包括的な`CLAUDE.md`を追加
   - 設定を文書化する`README.md`を作成

2. **既存設定の改善:**
   - 新しいユースケース用の専門エージェントを追加
   - 一般的なタスク用のワークフローコマンドを作成
   - 自動化フックを強化
   - セキュリティパターンを改善

3. **CLIツールの構築を支援:**
   - 設定生成ロジックに貢献
   - フレームワーク検出機能を追加
   - 設定テンプレートを作成
   - インタラクティブセットアップ体験を改善

### CLIツールのローカルテスト

コンポーザーを開発する際、変更をテスト:

```bash
# claude-config-composerディレクトリから
npm run dev nextjs-15 shadcn              # tsxでテスト（TypeScript）
npm run build && npm run test             # ビルドしてテストを実行
node dist/cli.js nextjs-15 shadcn         # ビルドされたバージョンをテスト
```

### 利用可能な設定 ✅

- **Next.js 15** ✅ - App Router、React 19、Server Components
- **shadcn/ui** ✅ - Radix UIコンポーネント（Tailwind CSS）
- **Tailwind CSS** ✅ - ユーティリティクラス、レスポンシブデザイン、ダークモード
- **Vercel AI SDK** ✅ - ストリーミング、関数呼び出し、プロバイダー管理
- **Drizzle ORM** ✅ - スキーマ管理、マイグレーション、型安全性
- **Memory MCP Server** ✅ - ベクトル検索とメモリ永続化
- **Token-Gated MCP** ✅ - 認証付き安全なMCPサーバー

### 近日公開 🚧

- **Prisma** - 異なるパターンを持つ代替ORM
- **Zod** - 検証スキーマと型生成
- **Vitest** - 高速テストフレームワーク設定
- **Supabase** - Backend-as-Serviceセットアップ
- **tRPC** - エンドツーエンドの型安全性、APIパターン
- **React 19** - スタンドアロンReactパターンとフック

### コントリビューションガイドライン

- 既存の構造とパターンに従う
- 包括的なドキュメントを含める
- 設定を徹底的にテスト
- 実際の使用例を追加
- セキュリティのベストプラクティスを確保

## 📝 ライセンス

この設定リファレンスは教育目的でそのまま提供されます。特定のニーズに合わせて適応および変更してください。

## ⚠️ 重要な注意事項

1. **リファレンスのみ** - このリポジトリは学習用であり、直接クローンするためのものではありません
2. **プレースホルダー値** - すべての認証情報は例示のみです
3. **ニーズに合わせてカスタマイズ** - パターンを特定のワークフローに適応させてください
4. **セキュリティ第一** - 常に環境に合わせて権限を確認および調整してください

## 🎓 学習パス

1. **シンプルから始める** - `settings.json`の権限から始める
2. **コマンドを追加** - 1つのカスタムコマンドを実装
3. **エージェントを統合** - 関連する専門エージェントを追加
4. **自動化** - ワークフロー用のフックをセットアップ
5. **反復** - 経験に基づいて改善

---

**Claude Codeコミュニティのために❤️を込めて構築**

*プロダクショングレードの設定でAI支援開発を変革*

🌟 **このリポジトリがお役に立ったらスターをつけてください！**
🐛 **バグや提案については問題をオープンしてください**
🚀 **フレームワーク設定を追加するPRを送信してください**
