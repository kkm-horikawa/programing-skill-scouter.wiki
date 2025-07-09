# 🚀 デプロイガイド

GitHub Power Scouterを様々なプラットフォームにデプロイする包括的なガイドです。初心者にも分かりやすく、プロダクション環境での運用まで考慮しています。

## 📋 デプロイオプション概要

```mermaid
flowchart TD
    A[Build Assets] --> B{Hosting Platform}
    
    B --> C[GitHub Pages]
    B --> D[Cloudflare Pages]
    B --> E[Netlify]
    B --> F[Vercel]
    B --> G[AWS S3]
    
    C --> C1[github.io domain]
    C --> C2[Custom domain]
    
    D --> D1[Edge computing]
    D --> D2[Global CDN]
    
    E --> E1[Branch deploys]
    E --> E2[Preview URLs]
    
    F --> F1[Serverless functions]
    F --> F2[Edge runtime]
    
    G --> G1[CloudFront CDN]
    G --> G2[Route 53 DNS]
```

## 🏗️ プラットフォーム比較

| プラットフォーム | 無料枠 | カスタムドメイン | CDN | ビルド時間 | おすすめ度 |
|------------------|--------|------------------|-----|------------|------------|
| **GitHub Pages** | ✅ 無制限 | ✅ 対応 | ⚠️ 基本的 | 1-3分 | ⭐⭐⭐⭐ |
| **Cloudflare Pages** | ✅ 月500ビルド | ✅ 対応 | ✅ 最高級 | 30秒-2分 | ⭐⭐⭐⭐⭐ |
| **Netlify** | ✅ 月300分 | ✅ 対応 | ✅ 高性能 | 1-2分 | ⭐⭐⭐⭐ |
| **Vercel** | ✅ 個人利用 | ✅ 対応 | ✅ 高性能 | 30秒-1分 | ⭐⭐⭐⭐ |
| **AWS S3** | ⚠️ 従量課金 | ✅ 対応 | ✅ CloudFront | 設定次第 | ⭐⭐⭐ |

## 🎯 GitHub Pages（推奨）

### なぜGitHub Pagesが推奨なのか？

- **完全無料**: 帯域制限なし
- **簡単設定**: リポジトリ設定だけで完了
- **自動デプロイ**: プッシュで自動更新
- **GitHubとの統合**: Issues、PRとの連携が容易

### セットアップ手順

#### 1. gh-pagesパッケージのインストール

```bash
# 開発用依存関係として追加
npm install --save-dev gh-pages

# または globally インストール
npm install -g gh-pages
```

#### 2. package.jsonスクリプト設定

```json
{
  "scripts": {
    "dev": "vite",
    "build": "tsc -b && vite build",
    "lint": "eslint .",
    "preview": "vite preview",
    "predeploy": "npm run build",
    "deploy": "gh-pages -d dist"
  }
}
```

#### 3. Vite設定の調整

```typescript
// vite.config.ts
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  base: process.env.NODE_ENV === 'production' 
    ? '/programming-skill-scouter/' // リポジトリ名
    : './',
  build: {
    outDir: 'dist',
    assetsDir: 'assets',
    sourcemap: false,
  },
})
```

#### 4. デプロイの実行

```bash
# ビルドとデプロイを一括実行
npm run deploy

# 詳細ログ付きで実行
npm run deploy -- --verbose

# 特定のブランチにデプロイ
npm run deploy -- --branch gh-pages
```

#### 5. GitHub設定

1. GitHubリポジトリの **Settings** タブに移動
2. **Pages** セクションを選択
3. **Source** を "Deploy from a branch" に設定
4. **Branch** を "gh-pages" に選択
5. **Save** をクリック

### 自動デプロイ設定（GitHub Actions）

```yaml
# .github/workflows/deploy.yml
name: Deploy to GitHub Pages

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  deploy:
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
      
    - name: Build
      run: npm run build
      
    - name: Deploy
      uses: peaceiris/actions-gh-pages@v3
      if: github.ref == 'refs/heads/main'
      with:
        github_token: ${{ secrets.GITHUB_TOKEN }}
        publish_dir: ./dist
```

## ⚡ Cloudflare Pages

### 特徴とメリット

- **世界最高峰のCDN**: 200以上のエッジロケーション
- **超高速**: エッジコンピューティング
- **無料SSL**: 自動HTTPS対応
- **Analytics**: 詳細なアクセス解析

### セットアップ手順

#### 1. Cloudflare Pagesダッシュボード

1. [Cloudflare Pages](https://pages.cloudflare.com/)にアクセス
2. GitHubアカウントでサインイン
3. "Create a project" をクリック
4. リポジトリを選択

#### 2. ビルド設定

| 設定項目 | 値 |
|----------|-----|
| **Framework preset** | None |
| **Build command** | `npm run build` |
| **Build output directory** | `dist` |
| **Root directory** | `react-scouter` |

#### 3. 環境変数設定

```bash
# プロダクション用設定
NODE_ENV=production
VITE_API_BASE_URL=https://api.github.com
```

#### 4. カスタムドメイン設定

```mermaid
sequenceDiagram
    participant U as User
    participant CF as Cloudflare
    participant DNS as DNS Provider
    participant Site as Your Site

    U->>CF: Add custom domain
    CF->>DNS: Update CNAME record
    DNS-->>CF: DNS propagated
    CF->>Site: Issue SSL certificate
    Site-->>U: HTTPS enabled
```

## 🌐 Netlify

### セットアップ手順

#### 1. Netlify設定ファイル

```toml
# netlify.toml
[build]
  base = "react-scouter"
  publish = "dist"
  command = "npm run build"

[build.environment]
  NODE_VERSION = "20"

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200

[dev]
  command = "npm run dev"
  port = 5173
```

#### 2. デプロイ

```bash
# Netlify CLIインストール
npm install -g netlify-cli

# ログイン
netlify login

# サイト初期化
netlify init

# ビルドとデプロイ
netlify deploy --prod
```

## ⚡ Vercel

### セットアップ手順

#### 1. Vercel設定ファイル

```json
{
  "version": 2,
  "name": "github-power-scouter",
  "builds": [
    {
      "src": "react-scouter/package.json",
      "use": "@vercel/static-build",
      "config": {
        "distDir": "dist"
      }
    }
  ],
  "routes": [
    {
      "handle": "filesystem"
    },
    {
      "src": "/(.*)",
      "dest": "/index.html"
    }
  ]
}
```

#### 2. デプロイ

```bash
# Vercel CLIインストール
npm install -g vercel

# ログイン
vercel login

# デプロイ
vercel --prod
```

## ☁️ AWS S3 + CloudFront

### セットアップ手順

#### 1. S3バケット作成

```bash
# AWS CLI設定
aws configure

# バケット作成
aws s3 mb s3://github-power-scouter-bucket

# 静的ウェブサイト設定
aws s3 website s3://github-power-scouter-bucket \
  --index-document index.html \
  --error-document index.html
```

#### 2. CloudFront設定

```yaml
# cloudformation-template.yml
AWSTemplateFormatVersion: '2010-09-09'
Resources:
  S3Bucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: github-power-scouter-bucket
      WebsiteConfiguration:
        IndexDocument: index.html
        ErrorDocument: index.html
  
  CloudFrontDistribution:
    Type: AWS::CloudFront::Distribution
    Properties:
      DistributionConfig:
        Origins:
          - DomainName: !GetAtt S3Bucket.RegionalDomainName
            Id: S3Origin
            S3OriginConfig:
              OriginAccessIdentity: ''
        Enabled: true
        DefaultRootObject: index.html
        DefaultCacheBehavior:
          TargetOriginId: S3Origin
          ViewerProtocolPolicy: redirect-to-https
          Compress: true
```

#### 3. デプロイスクリプト

```bash
#!/bin/bash
# deploy-aws.sh

# ビルド
npm run build

# S3にアップロード
aws s3 sync dist/ s3://github-power-scouter-bucket --delete

# CloudFrontキャッシュ無効化
aws cloudfront create-invalidation \
  --distribution-id YOUR_DISTRIBUTION_ID \
  --paths "/*"
```

## 🔧 デプロイ最適化

### パフォーマンス最適化

#### 1. アセット最適化

```typescript
// vite.config.ts
export default defineConfig({
  build: {
    rollupOptions: {
      output: {
        manualChunks: {
          vendor: ['react', 'react-dom'],
          utils: ['./src/utils'],
        },
        assetFileNames: (assetInfo) => {
          const info = assetInfo.name.split('.')
          const ext = info[info.length - 1]
          if (/\.(png|jpe?g|svg|gif|tiff|bmp|ico)$/i.test(assetInfo.name)) {
            return `images/[name]-[hash][extname]`
          }
          if (/\.(woff2?|eot|ttf|otf)$/i.test(assetInfo.name)) {
            return `fonts/[name]-[hash][extname]`
          }
          return `${ext}/[name]-[hash][extname]`
        },
        chunkFileNames: 'js/[name]-[hash].js',
        entryFileNames: 'js/[name]-[hash].js',
      },
    },
  },
})
```

#### 2. 圧縮設定

```javascript
// vite.config.ts
import { defineConfig } from 'vite'
import { visualizer } from 'rollup-plugin-visualizer'

export default defineConfig({
  plugins: [
    react(),
    visualizer({
      filename: 'dist/stats.html',
      open: true,
    }),
  ],
  build: {
    minify: 'terser',
    terserOptions: {
      compress: {
        drop_console: true,
        drop_debugger: true,
      },
    },
  },
})
```

### SEO最適化

#### 1. HTML meta tags

```html
<!-- public/index.html -->
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="description" content="GitHub Power Scouter - Analyze GitHub users with anime-style scouter interface" />
  <meta name="keywords" content="GitHub, analysis, anime style, scouter, programming" />
  <meta property="og:title" content="GitHub Power Scouter" />
  <meta property="og:description" content="Analyze GitHub users with anime-style scouter interface" />
  <meta property="og:image" content="/og-image.png" />
  <meta property="og:url" content="https://yourdomain.com" />
  <meta name="twitter:card" content="summary_large_image" />
  <title>GitHub Power Scouter</title>
</head>
```

#### 2. robots.txt

```txt
# public/robots.txt
User-agent: *
Allow: /

Sitemap: https://yourdomain.com/sitemap.xml
```

## 📊 デプロイ監視

### パフォーマンス監視

```mermaid
graph TD
    A[Deploy] --> B[Lighthouse CI]
    B --> C{Score < 90?}
    C -->|Yes| D[Alert Team]
    C -->|No| E[Deploy Success]
    
    A --> F[Bundle Analyzer]
    F --> G{Size > 1MB?}
    G -->|Yes| H[Optimize Bundle]
    G -->|No| E
```

### 監視設定例

```yaml
# .github/workflows/audit.yml
name: Performance Audit

on:
  deployment_status:

jobs:
  audit:
    runs-on: ubuntu-latest
    if: github.event.deployment_status.state == 'success'
    
    steps:
      - name: Lighthouse CI
        uses: treosh/lighthouse-ci-action@v9
        with:
          urls: |
            ${{ github.event.deployment_status.target_url }}
          configPath: './lighthouserc.json'
```

## 🚨 トラブルシューティング

### よくある問題と解決方法

#### 1. 相対パスエラー

```bash
# 問題: アセットが404で読み込めない
# 解決: vite.config.tsのbase設定を確認

# GitHub Pagesの場合
base: '/repository-name/'

# その他の場合
base: './'
```

#### 2. CORS エラー

```typescript
// GitHub APIのCORS制限に対する対処
const headers: HeadersInit = {
  'Accept': 'application/vnd.github.v3+json',
  'X-Requested-With': 'XMLHttpRequest',
  ...(token && { 'Authorization': `token ${token}` }),
}
```

#### 3. ビルドサイズ警告

```bash
# バンドルサイズの分析
npm run build
npx vite-bundle-analyzer dist

# 大きなライブラリの動的インポート化
const LazyComponent = lazy(() => import('./HeavyComponent'))
```

### デプロイチェックリスト

- [ ] `npm run build` が成功する
- [ ] 本番環境でアプリケーションが動作する
- [ ] すべてのアセットが正しく読み込まれる
- [ ] GitHub API が正常に動作する
- [ ] レスポンシブデザインが機能する
- [ ] ライトハウススコアが90以上
- [ ] 各ブラウザで動作確認済み
- [ ] カスタムドメインが設定されている（必要に応じて）
- [ ] SSL証明書が有効
- [ ] analytics が設定されている（必要に応じて）

## 🔮 次のステップ

デプロイが完了したら：

1. **[ビルドシステム](Build-System.md)** - Viteの詳細設定
2. **[Tips & Best Practices](Tips-and-Best-Practices.md)** - 運用のコツ
3. **[Contributing](Contributing.md)** - オープンソース貢献

---

**🎉 おめでとうございます！** あなたのGitHub Power Scouterが世界中にデプロイされました。