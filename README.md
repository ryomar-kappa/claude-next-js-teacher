# Claude Next.js Teacher 🚀

Next.js 15の学習とプロダクション開発のための包括的な日本語リソース集

## 📚 概要

このリポジトリは、Next.js 15とモダンWeb開発のベストプラクティスを学ぶための日本語ドキュメントとClaude Code設定集です。

## 🎯 このリポジトリの内容

### Claude Code設定コレクション

`claude-code-configs/`ディレクトリには、以下の技術スタック向けのプロダクション対応Claude Code設定が含まれています：

#### フレームワーク
- **Next.js 15** - App Router、React 19、Server Componentsに対応

#### UI・スタイリング
- **shadcn/ui** - Radix UIベースのコンポーネントライブラリ
- **Tailwind CSS** - ユーティリティファーストCSSフレームワーク

#### データベース
- **Drizzle ORM** - 型安全なORMとスキーマ管理

#### 開発ツール
- **Vercel AI SDK** - ストリーミングAIアプリケーション開発

#### MCPサーバー（完全なソリューション）
- **memory-mcp-server** - ベクトル検索と永続化機能を持つMCPサーバー
- **token-gated-mcp-server** - トークン認証機能を持つMCPサーバー
- **simple-mcp-server** - シンプルなMCPサーバーの基本実装

## 🚀 クイックスタート

### 方法1: NPXで設定を生成（推奨）

```bash
# 設定を直接生成
npx claude-config-composer nextjs-15 shadcn

# またはインタラクティブモード
npx claude-config-composer
```

### 方法2: 手動で個別の設定をコピー

```bash
# 特定の設定をプロジェクトにコピー
cp -r claude-code-configs/configurations/frameworks/nextjs-15/.claude your-project/
cp claude-code-configs/configurations/frameworks/nextjs-15/CLAUDE.md your-project/
```

## 📖 利用可能な設定

### フレームワーク
- `nextjs-15` - Next.js 15（App Router、React 19対応）

### UI・スタイリング
- `shadcn` - shadcn/uiコンポーネントライブラリ
- `tailwindcss` - Tailwind CSSフレームワーク

### データベース
- `drizzle` - Drizzle ORMの型安全な開発環境

### 開発ツール
- `vercel-ai-sdk` - Vercel AI SDKによるAI開発

### MCPサーバー
- `memory-mcp-server` - メモリ機能付きMCPサーバー
- `token-gated-mcp-server` - 認証機能付きMCPサーバー
- `simple-mcp-server` - 基本的なMCPサーバー

## 🎓 学習リソース

### Next.js 15の重要な変更点

1. **非同期リクエストAPI**: `params`、`searchParams`、`cookies()`、`headers()`が非同期になりました
2. **React 19必須**: 最小バージョンはReact 19.0.0です
3. **Fetchキャッシング**: Fetchリクエストはデフォルトでキャッシュされなくなりました

詳細は各設定のCLAUDE.mdファイルを参照してください。

## 🛠️ 主な機能

- ✅ **124件のテストに合格** - 包括的なテストカバレッジ
- ✅ **8種類以上のプロダクション設定** - フレームワーク、UIライブラリ、データベース、MCPサーバー、ツール
- ✅ **インテリジェントなマージ** - 複数の設定を競合なく結合
- ✅ **ランタイム依存なし** - 軽量で高速
- ✅ **TypeScript対応** - 完全な型安全性
- ✅ **Git統合** - 自動的な.gitignore更新とバックアップ

## 📁 リポジトリ構造

```
claude-next-js-teacher/
├── README.md                          # このファイル
├── SUMMARY.md                         # プロジェクト全体の概要（日本語）
└── claude-code-configs/               # Claude Code設定集
    ├── README.md                      # 設定集の詳細ドキュメント
    ├── configurations/                # 各技術スタックの設定
    │   ├── frameworks/
    │   │   └── nextjs-15/            # Next.js 15設定
    │   ├── ui/
    │   │   ├── shadcn/               # shadcn/ui設定
    │   │   └── tailwindcss/          # Tailwind CSS設定
    │   ├── databases/
    │   │   └── drizzle/              # Drizzle ORM設定
    │   ├── tooling/
    │   │   └── vercel-ai-sdk/        # Vercel AI SDK設定
    │   └── mcp-servers/
    │       ├── memory-mcp-server/    # メモリMCPサーバー
    │       ├── token-gated-mcp-server/ # 認証MCPサーバー
    │       └── simple-mcp-server/    # シンプルMCPサーバー
    └── claude-config-composer/        # 設定生成CLIツール
```

## 🌟 使用例

### Next.js 15アプリケーション開発

```bash
# Next.js + shadcn + Tailwind CSSの設定を生成
npx claude-config-composer nextjs-15 shadcn tailwindcss
```

### フルスタック開発

```bash
# フルスタック構成の設定を生成
npx claude-config-composer nextjs-15 shadcn tailwindcss drizzle vercel-ai-sdk
```

### MCPサーバー開発

```bash
# メモリ機能付きMCPサーバーの設定を使用
cp -r claude-code-configs/configurations/mcp-servers/memory-mcp-server/.claude ./
```

## 🤝 コントリビューション

コントリビューションを歓迎します！以下の方法で貢献できます：

1. 新しいフレームワーク設定の追加
2. 既存設定の改善
3. ドキュメントの翻訳と改善
4. バグ報告と機能提案

詳細は[CONTRIBUTING.md](claude-code-configs/CONTRIBUTING.md)を参照してください。

## 📝 ライセンス

MITライセンス - プロジェクトで自由に使用できます

## 🙏 謝辞

- Next.js 15公式ドキュメント
- React 19ベストプラクティス
- コミュニティのフィードバックとパターン
- プロダクション環境での経験

---

**Next.jsコミュニティのために❤️を込めて作成**

*Claude Codeのインテリジェントなサポートで、より良いNext.jsアプリケーションを構築しましょう*

🌟 このリポジトリが役に立ったらスターをお願いします！
🐛 バグや提案は[GitHub Issues](https://github.com/Matt-Dionis/claude-code-configs/issues)へ
🚀 あなたのフレームワーク設定を追加するPRを送ってください
