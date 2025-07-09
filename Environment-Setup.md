# 🚀 環境構築ガイド

このガイドでは、GitHub Power Scouterの開発環境を初心者からベテランまで、すべてのレベルの開発者向けに詳しく解説します。

## 📋 前提条件

### 必須要件

| 要件 | 最低バージョン | 推奨バージョン | 確認コマンド |
|------|----------------|----------------|--------------|
| **Node.js** | 18.0.0 | 20.x.x (LTS) | `node --version` |
| **npm** | 9.0.0 | 10.x.x | `npm --version` |
| **Git** | 2.30.0 | 最新版 | `git --version` |

### 推奨ツール

| ツール | 用途 | インストール方法 |
|--------|------|------------------|
| **Visual Studio Code** | コードエディタ | [公式サイト](https://code.visualstudio.com/) |
| **Chrome DevTools** | デバッグ | Chrome ブラウザに内蔵 |
| **GitHub CLI** | Git操作簡略化 | `npm install -g @github/cli` |

## 🛠️ セットアップ手順

### ステップ1: Node.js環境の準備

```mermaid
flowchart TD
    A[Node.js公式サイト] --> B{OSを選択}
    B --> C[Windows]
    B --> D[macOS]
    B --> E[Linux]
    
    C --> F[.msiインストーラー]
    D --> G[.pkgインストーラー]
    E --> H[パッケージマネージャー]
    
    F --> I[インストール完了]
    G --> I
    H --> I
    
    I --> J[node --version確認]
    J --> K[npm --version確認]
```

#### Windows
```bash
# Chocolateyを使用する場合
choco install nodejs

# または手動でダウンロード
# https://nodejs.org/ja/download/
```

#### macOS
```bash
# Homebrewを使用する場合
brew install node

# または手動でダウンロード
# https://nodejs.org/ja/download/
```

#### Linux (Ubuntu/Debian)
```bash
# NodeSourceリポジトリを使用
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt-get install -y nodejs

# または snap
sudo snap install node --classic
```

### ステップ2: プロジェクトのクローン

```bash
# HTTPSでクローン
git clone https://github.com/YOUR_USERNAME/programming-skill-scouter.git

# SSHでクローン（推奨）
git clone git@github.com:YOUR_USERNAME/programming-skill-scouter.git

# プロジェクトディレクトリに移動
cd programming-skill-scouter/react-scouter
```

### ステップ3: 依存関係のインストール

```bash
# package.jsonに基づいて依存関係をインストール
npm install

# または高速化のためnpm ciを使用
npm ci
```

#### インストールされるパッケージ

| カテゴリ | パッケージ | バージョン | 用途 |
|----------|------------|------------|------|
| **フレームワーク** | react | ^19.1.0 | UIライブラリ |
| | react-dom | ^19.1.0 | DOM操作 |
| **開発ツール** | vite | ^7.0.3 | ビルドツール |
| | typescript | ~5.8.3 | 型システム |
| **リンター** | eslint | ^9.30.1 | コード品質チェック |
| | @typescript-eslint | ^8.35.1 | TypeScript用ESLint |

### ステップ4: 開発サーバーの起動

```bash
# 開発サーバーを起動
npm run dev

# または詳細ログ付きで起動
npm run dev --verbose
```

**期待される出力:**
```
  VITE v7.0.3  ready in 152 ms

  ➜  Local:   http://localhost:5173/
  ➜  Network: use --host to expose
```

### ステップ5: ブラウザでの確認

1. ブラウザで `http://localhost:5173/` を開く
2. GitHub Power Scouterの画面が表示されることを確認
3. ユーザー名入力欄に `torvalds` を入力
4. "SCAN" ボタンをクリックして動作確認

## 🔧 開発環境の設定

### Visual Studio Code拡張機能

以下の拡張機能をインストールすることを強く推奨します：

| 拡張機能 | ID | 用途 |
|----------|----|----- |
| **ES7+ React/Redux/React-Native snippets** | `dsznajder.es7-react-js-snippets` | Reactスニペット |
| **TypeScript Importer** | `pmneo.tsimporter` | 自動import |
| **Prettier** | `esbenp.prettier-vscode` | コードフォーマッター |
| **ESLint** | `dbaeumer.vscode-eslint` | リンター |
| **Auto Rename Tag** | `formulahendry.auto-rename-tag` | HTMLタグ自動リネーム |
| **Bracket Pair Colorizer** | `coenraads.bracket-pair-colorizer` | 括弧の色分け |

#### settings.jsonの推奨設定

```json
{
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.formatOnSave": true,
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  },
  "typescript.updateImportsOnFileMove.enabled": "always",
  "emmet.includeLanguages": {
    "typescript": "html",
    "typescriptreact": "html"
  }
}
```

### GitHub Token設定（オプション）

API制限を緩和するため、GitHub Personal Access Tokenの設定を推奨します。

#### Token作成手順

1. [GitHub Settings > Personal Access Tokens](https://github.com/settings/tokens)にアクセス
2. "Generate new token" → "Generate new token (classic)"をクリック
3. 以下のスコープを選択:
   - `public_repo` (公開リポジトリへの読み取りアクセス)
   - `read:user` (ユーザープロフィール情報の読み取り)
4. "Generate token"をクリック
5. 生成されたトークンをコピー（二度と表示されません）

#### アプリケーションでの設定

1. アプリケーション画面下部の "GITHUB TOKEN SETTINGS" セクションを確認
2. 生成したトークンを入力欄にペースト
3. "SAVE" ボタンをクリック

**注意**: トークンはlocalStorageに保存されますが、セキュリティ上、本番環境では適切な認証システムを実装してください。

## 🔍 トラブルシューティング

### よくある問題と解決方法

#### Node.jsバージョン関連

```bash
# 現在のバージョン確認
node --version

# 古いバージョンの場合
npm install -g n
n stable
```

#### npm install エラー

```bash
# キャッシュクリア
npm cache clean --force

# node_modulesとpackage-lock.jsonを削除して再インストール
rm -rf node_modules package-lock.json
npm install
```

#### ポート使用中エラー

```bash
# ポート5173が使用中の場合、別のポートを指定
npm run dev -- --port 3000

# または使用中のプロセスを確認・終了
lsof -ti:5173
kill -9 $(lsof -ti:5173)
```

#### TypeScriptエラー

```bash
# TypeScriptの型チェック
npx tsc --noEmit

# 型定義の再インストール
npm install --save-dev @types/react @types/react-dom
```

## 📊 環境確認チェックリスト

開発環境が正しく設定されているか、以下のチェックリストで確認してください：

- [ ] Node.js 18.0.0以上がインストールされている
- [ ] npm 9.0.0以上がインストールされている
- [ ] Gitがインストールされている
- [ ] プロジェクトが正常にクローンされている
- [ ] `npm install`が成功している
- [ ] `npm run dev`で開発サーバーが起動する
- [ ] ブラウザでアプリケーションが表示される
- [ ] ESLintとPrettierが動作している
- [ ] TypeScriptの型チェックが正常に動作している

## 🚀 次のステップ

環境構築が完了したら、以下のガイドに進んでください：

1. **[技術スタック](Technology-Stack.md)** - 使用技術の詳細理解
2. **[基本文法](Basic-Syntax.md)** - React + TypeScriptの基本
3. **[コンポーネントリファレンス](Component-Reference.md)** - アプリケーション構造の理解

## 💡 開発効率化のTips

### HMR (Hot Module Replacement) の活用

Viteの高速HMRを最大限活用するため：

```typescript
// 開発時のデバッグ用フック
if (import.meta.hot) {
  import.meta.hot.accept()
}
```

### デバッグ設定

```json
// .vscode/launch.json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "chrome",
      "request": "launch",
      "name": "Launch Chrome against localhost",
      "url": "http://localhost:5173",
      "webRoot": "${workspaceFolder}/src"
    }
  ]
}
```

これで開発環境の構築は完了です！快適な開発をお楽しみください 🎉