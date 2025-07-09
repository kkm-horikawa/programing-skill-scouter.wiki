# 🔍 リント・フォーマットガイド

GitHub Power Scouterのコード品質管理システムの詳細解説です。ESLint、Prettier、TypeScriptによる包括的なコード品質管理について学びます。

## 🎯 コード品質管理の重要性

```mermaid
flowchart TD
    A[Code Quality] --> B[Readable Code]
    A --> C[Maintainable Code]
    A --> D[Bug Prevention]
    A --> E[Team Consistency]
    
    B --> F[自己文書化コード]
    C --> G[技術的負債削減]
    D --> H[実行時エラー削減]
    E --> I[統一されたコーディングスタイル]
    
    F --> J[開発効率向上]
    G --> J
    H --> J
    I --> J
```

## 🏗️ ツール構成概要

| ツール | 役割 | 対象 | 実行タイミング |
|--------|------|------|----------------|
| **TypeScript** | 型チェック | .ts, .tsx | コンパイル時 |
| **ESLint** | 静的解析・品質チェック | JavaScript, TypeScript | 保存時/コミット前 |
| **Prettier** | コードフォーマッター | 全ファイル | 保存時/コミット前 |
| **Husky** | Gitフック管理 | Git操作 | コミット/プッシュ時 |

## 🔧 ESLint設定詳細

### eslint.config.js 完全解説

```javascript
import js from '@eslint/js'
import globals from 'globals'
import reactHooks from 'eslint-plugin-react-hooks'
import reactRefresh from 'eslint-plugin-react-refresh'
import tseslint from 'typescript-eslint'

export default tseslint.config(
  // グローバルな除外設定
  { ignores: ['dist'] },
  
  {
    // 基本設定の継承
    extends: [
      js.configs.recommended,           // JavaScript推奨ルール
      ...tseslint.configs.recommended,  // TypeScript推奨ルール
    ],
    
    // 対象ファイル
    files: ['**/*.{ts,tsx}'],
    
    // 言語設定
    languageOptions: {
      ecmaVersion: 2020,
      globals: globals.browser,
      parserOptions: {
        ecmaFeatures: {
          jsx: true, // JSX構文を有効化
        },
      },
    },
    
    // プラグイン設定
    plugins: {
      'react-hooks': reactHooks,
      'react-refresh': reactRefresh,
    },
    
    // ルール設定
    rules: {
      // React Hooks ルール
      ...reactHooks.configs.recommended.rules,
      
      // React Refresh ルール
      'react-refresh/only-export-components': [
        'warn',
        { allowConstantExport: true },
      ],
      
      // TypeScript専用ルール
      '@typescript-eslint/no-unused-vars': [
        'error',
        { 
          argsIgnorePattern: '^_',      // _で始まる引数は無視
          varsIgnorePattern: '^_',      // _で始まる変数は無視
        },
      ],
      
      '@typescript-eslint/explicit-function-return-type': [
        'warn',
        {
          allowExpressions: true,        // 式の戻り値型は省略可
          allowTypedFunctionExpressions: true,
        },
      ],
      
      // 一般的なルール
      'prefer-const': 'error',          // const使用推奨
      'no-var': 'error',                // var禁止
      'no-console': 'warn',             // console.log警告
      'no-debugger': 'error',           // debugger禁止
      
      // インポート関連
      'sort-imports': [
        'error',
        {
          ignoreCase: false,
          ignoreDeclarationSort: true,
          ignoreMemberSort: false,
        },
      ],
    },
  },
)
```

### カスタムルール設定

```javascript
// 追加のカスタムルール
export default tseslint.config(
  // 既存設定...
  {
    rules: {
      // コメント必須（パブリック関数）
      'require-jsdoc': [
        'warn',
        {
          require: {
            FunctionDeclaration: true,
            ClassDeclaration: true,
          },
        },
      ],
      
      // 循環的複雑度制限
      'complexity': ['warn', { max: 10 }],
      
      // ファイル行数制限
      'max-lines': ['warn', { max: 500 }],
      
      // 関数パラメータ数制限
      'max-params': ['warn', { max: 4 }],
      
      // ネストレベル制限
      'max-depth': ['warn', { max: 4 }],
    },
  },
)
```

## 🎨 Prettier設定詳細

### .prettierrc.json

```json
{
  "semi": true,
  "trailingComma": "es5",
  "singleQuote": true,
  "printWidth": 80,
  "tabWidth": 2,
  "useTabs": false,
  "bracketSpacing": true,
  "bracketSameLine": false,
  "arrowParens": "avoid",
  "endOfLine": "lf",
  "quoteProps": "as-needed",
  "jsxSingleQuote": false,
  "proseWrap": "preserve"
}
```

### .prettierignore

```gitignore
# ビルド出力
dist/
build/

# 依存関係
node_modules/

# 設定ファイル
package-lock.json
yarn.lock

# 自動生成ファイル
*.min.js
*.min.css

# マークダウンファイル（フォーマット維持）
*.md
```

### Prettierルール解説

| 設定 | 値 | 理由 | 例 |
|------|-----|------|-----|
| **semi** | true | セミコロン必須 | `const x = 1;` |
| **singleQuote** | true | シングルクォート使用 | `'Hello World'` |
| **printWidth** | 80 | 行幅80文字 | 可読性向上 |
| **trailingComma** | es5 | ES5準拠の末尾カンマ | `[1, 2, 3,]` |
| **arrowParens** | avoid | 不要な括弧は省略 | `x => x * 2` |

## 🚀 エディター統合

### Visual Studio Code設定

#### settings.json

```json
{
  // Prettier設定
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.formatOnSave": true,
  "editor.formatOnPaste": true,
  
  // ESLint設定
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true,
    "source.organizeImports": true
  },
  
  // TypeScript設定
  "typescript.updateImportsOnFileMove.enabled": "always",
  "typescript.suggest.autoImports": true,
  "typescript.preferences.renameShorthandProperties": false,
  
  // ファイル保存時の動作
  "files.trimTrailingWhitespace": true,
  "files.insertFinalNewline": true,
  "files.trimFinalNewlines": true,
  
  // 特定ファイル形式の設定
  "[typescript]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "[typescriptreact]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "[json]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  }
}
```

#### 必須VS Code拡張機能

| 拡張機能 | ID | 用途 |
|----------|----|----- |
| **ESLint** | dbaeumer.vscode-eslint | リアルタイムリント |
| **Prettier** | esbenp.prettier-vscode | コードフォーマット |
| **TypeScript Importer** | pmneo.tsimporter | 自動インポート |
| **Error Lens** | usernamehw.errorlens | インラインエラー表示 |
| **Auto Rename Tag** | formulahendry.auto-rename-tag | タグ自動リネーム |

## 🔄 自動化とワークフロー

### pre-commit フック設定

#### Huskyのセットアップ

```bash
# Huskyインストール
npm install --save-dev husky lint-staged

# Huskyを有効化
npx husky init

# pre-commitフック作成
echo "npx lint-staged" > .husky/pre-commit
```

#### lint-staged設定

```json
{
  "lint-staged": {
    "*.{ts,tsx}": [
      "eslint --fix",
      "prettier --write"
    ],
    "*.{json,md,html,css}": [
      "prettier --write"
    ]
  }
}
```

### コミット時の動作フロー

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Git as Git
    participant Husky as Husky
    participant LS as lint-staged
    participant ESLint as ESLint
    participant Prettier as Prettier

    Dev->>Git: git commit
    Git->>Husky: pre-commit hook
    Husky->>LS: run lint-staged
    LS->>ESLint: lint changed files
    ESLint-->>LS: results
    LS->>Prettier: format changed files
    Prettier-->>LS: formatted
    LS-->>Git: success/failure
    Git-->>Dev: commit result
```

## 📊 コード品質メトリクス

### ESLintレポート設定

```bash
# HTMLレポート生成
npx eslint . --ext .ts,.tsx --format html --output-file eslint-report.html

# JSON形式でレポート生成
npx eslint . --ext .ts,.tsx --format json --output-file eslint-report.json

# 統計情報付きレポート
npx eslint . --ext .ts,.tsx --format table
```

### 品質メトリクスの監視

```mermaid
graph TB
    A[Code Quality Metrics] --> B[Error Count]
    A --> C[Warning Count]
    A --> D[Code Coverage]
    A --> E[Technical Debt]
    
    B --> F[0 errors target]
    C --> G[< 10 warnings]
    D --> H[> 80% coverage]
    E --> I[< 1 hour debt]
```

### package.jsonスクリプト

```json
{
  "scripts": {
    // 基本的なリント・フォーマット
    "lint": "eslint . --ext ts,tsx",
    "lint:fix": "eslint . --ext ts,tsx --fix",
    "format": "prettier --write \"src/**/*.{ts,tsx,json,md}\"",
    "format:check": "prettier --check \"src/**/*.{ts,tsx,json,md}\"",
    
    // 型チェック
    "type-check": "tsc --noEmit",
    "type-check:watch": "tsc --noEmit --watch",
    
    // 包括的な品質チェック
    "quality": "npm run type-check && npm run lint && npm run format:check",
    "quality:fix": "npm run type-check && npm run lint:fix && npm run format",
    
    // レポート生成
    "lint:report": "eslint . --ext ts,tsx --format html --output-file reports/eslint.html",
    "lint:stats": "eslint . --ext ts,tsx --format table"
  }
}
```

## 🛠️ カスタムESLintルール

### プロジェクト固有ルールの作成

```javascript
// eslint-rules/no-console-in-production.js
module.exports = {
  meta: {
    type: 'problem',
    docs: {
      description: 'Disallow console statements in production',
    },
    schema: [],
  },
  
  create(context) {
    const isProduction = process.env.NODE_ENV === 'production'
    
    return {
      CallExpression(node) {
        if (
          isProduction &&
          node.callee.type === 'MemberExpression' &&
          node.callee.object.name === 'console'
        ) {
          context.report({
            node,
            message: 'Console statements are not allowed in production',
          })
        }
      },
    }
  },
}
```

### GitHub API使用のチェック

```javascript
// eslint-rules/github-api-rate-limit.js
module.exports = {
  meta: {
    type: 'suggestion',
    docs: {
      description: 'Ensure GitHub API calls have proper rate limiting',
    },
  },
  
  create(context) {
    return {
      CallExpression(node) {
        if (
          node.callee.name === 'fetch' &&
          node.arguments[0] &&
          node.arguments[0].value &&
          node.arguments[0].value.includes('api.github.com')
        ) {
          // Rate limitingの実装をチェック
          const parent = node.parent
          if (!hasRateLimitHandling(parent)) {
            context.report({
              node,
              message: 'GitHub API calls should include rate limit handling',
            })
          }
        }
      },
    }
  },
}
```

## 🔧 トラブルシューティング

### よくある問題と解決方法

#### 1. ESLintとPrettierの競合

```bash
# 競合ルールの確認
npx eslint-config-prettier

# 自動修正
npm install --save-dev eslint-config-prettier
```

```javascript
// eslint.config.js
import prettier from 'eslint-config-prettier'

export default [
  // 他の設定...
  prettier, // 最後に追加してPrettierルールを優先
]
```

#### 2. TypeScript import エラー

```json
// tsconfig.json
{
  "compilerOptions": {
    "moduleResolution": "bundler",
    "allowImportingTsExtensions": true,
    "resolveJsonModule": true
  }
}
```

#### 3. Husky フックが動作しない

```bash
# Huskyフックの再インストール
rm -rf .husky
npx husky init
echo "npx lint-staged" > .husky/pre-commit

# 実行権限の付与
chmod +x .husky/pre-commit
```

## 📈 CI/CD統合

### GitHub Actions設定

```yaml
# .github/workflows/code-quality.yml
name: Code Quality

on: [push, pull_request]

jobs:
  quality:
    runs-on: ubuntu-latest
    
    steps:
    - name: Checkout
      uses: actions/checkout@v4
      
    - name: Setup Node.js
      uses: actions/setup-node@v4
      with:
        node-version: '20'
        cache: 'npm'
        
    - name: Install dependencies
      run: npm ci
      
    - name: Type check
      run: npm run type-check
      
    - name: Lint
      run: npm run lint
      
    - name: Format check
      run: npm run format:check
      
    - name: Generate lint report
      run: npm run lint:report
      
    - name: Upload lint report
      uses: actions/upload-artifact@v4
      with:
        name: eslint-report
        path: reports/eslint.html
```

### コード品質ゲート

```yaml
# .github/workflows/quality-gate.yml
name: Quality Gate

on:
  pull_request:
    branches: [main]

jobs:
  quality-gate:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v4
    
    - name: Setup Node.js
      uses: actions/setup-node@v4
      with:
        node-version: '20'
        cache: 'npm'
    
    - name: Install dependencies
      run: npm ci
    
    - name: Run quality checks
      run: |
        # エラーがあれば失敗
        npm run lint -- --max-warnings 0
        
        # 型エラーがあれば失敗
        npm run type-check
        
        # フォーマットエラーがあれば失敗
        npm run format:check
    
    - name: Comment PR
      if: failure()
      uses: actions/github-script@v7
      with:
        script: |
          github.rest.issues.createComment({
            issue_number: context.issue.number,
            owner: context.repo.owner,
            repo: context.repo.repo,
            body: '❌ Code quality checks failed. Please run `npm run quality:fix` to fix issues.'
          })
```

## 🎯 ベストプラクティス

### コード品質向上のための習慣

```mermaid
flowchart LR
    A[Write Code] --> B[Save File]
    B --> C[Auto Format]
    C --> D[Auto Lint]
    D --> E[Type Check]
    E --> F{Issues?}
    F -->|Yes| G[Fix Issues]
    F -->|No| H[Commit]
    G --> A
    H --> I[Pre-commit Hook]
    I --> J[Final Check]
```

### チーム開発での運用

| 段階 | 責任者 | アクション | ツール |
|------|--------|------------|--------|
| **個人開発** | 開発者 | リアルタイム修正 | VS Code + Extensions |
| **コミット前** | 開発者 | 自動チェック・修正 | Husky + lint-staged |
| **PR作成時** | 開発者 | 手動品質確認 | GitHub Web UI |
| **レビュー時** | レビュアー | コード品質評価 | GitHub + 自動チェック |

### 段階的な導入戦略

```mermaid
timeline
    title Code Quality Implementation
    
    Week 1 : Basic Setup
           : ESLint + Prettier
           : VS Code integration
    
    Week 2 : Git Hooks
           : Husky setup
           : Pre-commit checks
    
    Week 3 : CI Integration
           : GitHub Actions
           : Quality gates
    
    Week 4 : Advanced Rules
           : Custom rules
           : Team standards
```

## 📚 学習リソース

### 推奨学習パス

1. **ESLint基礎** - [ESLint公式ドキュメント](https://eslint.org/docs/)
2. **Prettier設定** - [Prettier公式ガイド](https://prettier.io/docs/)
3. **TypeScript品質** - [TypeScript ESLint](https://typescript-eslint.io/)
4. **チーム運用** - [Airbnb Style Guide](https://github.com/airbnb/javascript)

---

**次のステップ**: [貢献方法ガイド](Contributing.md)でオープンソースプロジェクトへの貢献方法を学びましょう。