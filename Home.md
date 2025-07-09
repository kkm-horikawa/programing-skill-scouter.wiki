# GitHub Power Scouter Wiki

![GitHub Power Scouter](https://img.shields.io/badge/React-19.1.0-61DAFB?style=for-the-badge&logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-5.8.3-3178C6?style=for-the-badge&logo=typescript)
![Vite](https://img.shields.io/badge/Vite-7.0.3-646CFF?style=for-the-badge&logo=vite)

某世界的漫画風のスカウターでGitHubユーザーのプログラミングスキルを分析するWebアプリケーションの完全ガイドです。

## 🎯 このWikiについて

このWikiは、GitHub Power Scouterプロジェクトの開発・運用・貢献に関する包括的なドキュメントです。初心者からベテランエンジニアまで、すべてのレベルの開発者が理解できるよう詳細に記載されています。

## 📖 目次

### 🚀 スタートアップガイド
- **[環境構築](Environment-Setup.md)** - 開発環境のセットアップ手順
- **[技術スタック](Technology-Stack.md)** - 使用技術と基本概念
- **[基本文法](Basic-Syntax.md)** - React + TypeScript基本文法

### 🔧 開発ガイド
- **[ビルドシステム](Build-System.md)** - Viteビルドシステムの詳細
- **[リントとフォーマット](Linting-and-Formatting.md)** - コード品質管理
- **[Tips & Best Practices](Tips-and-Best-Practices.md)** - 開発のコツとベストプラクティス

### 🎨 UI/UXガイド
- **[ランディングページ](Landing-Page.md)** - メインページの構成と機能
- **[スカウター表示](Scouter-Display.md)** - SVGスカウターの実装詳細
- **[レスポンシブデザイン](Responsive-Design.md)** - モバイル・デスクトップ対応
- **[履歴書システム](Resume-System.md)** - 自動履歴書生成機能

### 🧮 アルゴリズム
- **[パワーレベル算出](Power-Level-Algorithm.md)** - スキル評価アルゴリズム詳細

### 🚀 デプロイ・運用
- **[デプロイガイド](Deployment-Guide.md)** - 各種プラットフォームへのデプロイ手順
- **[貢献方法](Contributing.md)** - オープンソースプロジェクトへの貢献方法

### 📚 リファレンス
- **[API リファレンス](API-Reference.md)** - GitHub API利用方法
- **[コンポーネントリファレンス](Component-Reference.md)** - Reactコンポーネント詳細
- **[トラブルシューティング](Troubleshooting.md)** - よくある問題と解決方法

## 🏗️ プロジェクト構造

```mermaid
graph TD
    A[GitHub Power Scouter] --> B[Frontend: React + TypeScript]
    A --> C[Build Tool: Vite]
    A --> D[API: GitHub REST API v3]
    
    B --> E[Components]
    B --> F[Types]
    B --> G[Styles]
    
    E --> H[UserInput]
    E --> I[ScouterDisplay] 
    E --> J[ResumeModal]
    
    F --> K[GitHub Types]
    F --> L[Application Types]
    
    G --> M[CSS Animations]
    G --> N[Responsive Design]
```

## 🎨 主要機能

| 機能 | 説明 | 技術 |
|------|------|------|
| 🔍 **ユーザー分析** | GitHubユーザーの詳細分析 | GitHub API v3 |
| 📊 **パワーレベル計算** | 独自アルゴリズムによるスキル評価 | TypeScript |
| 🎬 **アニメーション** | 某世界的漫画風UI/UX | CSS3 + SVG |
| 📱 **レスポンシブ** | モバイル・デスクトップ対応 | CSS Grid + Flexbox |
| 📄 **技術履歴書** | 自動生成される技術スキル履歴書 | React Modal |
| 🔐 **認証サポート** | GitHubトークンによるAPI制限解除 | localStorage |

## 🌟 特徴

- **モダンな技術スタック**: React 19, TypeScript, Vite
- **タイプセーフ**: 完全なTypeScript対応
- **高速開発**: Viteによる超高速HMR
- **静的ホスティング対応**: GitHub Pages, Cloudflare Pages等
- **コード品質**: ESLint + Prettierによる自動チェック
- **レスポンシブデザイン**: あらゆるデバイスに対応

## 📈 学習パス

```mermaid
flowchart LR
    A[初心者] --> B[環境構築]
    B --> C[基本文法学習]
    C --> D[コンポーネント理解]
    D --> E[API連携]
    E --> F[デプロイ]
    F --> G[上級者]
    
    G --> H[カスタマイズ]
    G --> I[新機能追加]
    G --> J[コントリビューション]
```

## 🤝 コミュニティ

このプロジェクトはオープンソースです。バグ報告、機能提案、プルリクエストを歓迎します！

- **Issues**: バグ報告・機能提案
- **Discussions**: 質問・アイデア交換
- **Pull Requests**: コード貢献

## 📄 ライセンス

このプロジェクトは[MIT License](../LICENSE)の下で公開されています。

---

**🚀 早速始めましょう！** → [環境構築ガイド](Environment-Setup.md)をご覧ください。