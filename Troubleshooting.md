# 🔧 トラブルシューティング

GitHub Power Scouterでよく発生する問題とその解決方法を網羅的にまとめました。初心者からベテランまで、すべてのレベルの開発者が遭遇する可能性のある問題を解決します。

## 🚨 環境構築の問題

### Node.js関連

#### 問題: Node.jsバージョンが古い
```bash
# 症状
node --version
# v16.14.0 (18.0.0未満)

# 解決方法
# 1. Node.jsの最新LTSをインストール
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt-get install -y nodejs

# 2. nvmを使用してバージョン管理
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
nvm install 20
nvm use 20
nvm alias default 20
```

#### 問題: npm権限エラー
```bash
# 症状
npm install
# EACCES: permission denied

# 解決方法
# 1. npmディレクトリを変更
mkdir ~/.npm-global
npm config set prefix '~/.npm-global'
echo 'export PATH=~/.npm-global/bin:$PATH' >> ~/.bashrc
source ~/.bashrc

# 2. またはnvmを使用
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
```

### Git関連

#### 問題: Git設定が未完了
```bash
# 症状
git commit
# Please tell me who you are.

# 解決方法
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

# SSH設定（推奨）
ssh-keygen -t ed25519 -C "your.email@example.com"
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
# 公開鍵をGitHubに追加
cat ~/.ssh/id_ed25519.pub
```

## 🔄 ビルドエラー

### TypeScript関連

#### 問題: 型エラー
```typescript
// 症状
// Error: Property 'login' does not exist on type 'unknown'
const userData = await response.json();
console.log(userData.login); // エラー

// 解決方法
// 1. 型アサーション
const userData = await response.json() as GitHubUser;

// 2. 型ガード（推奨）
const userData = await response.json();
if (isGitHubUser(userData)) {
  console.log(userData.login); // OK
}

// 3. 型定義を確認
interface GitHubUser {
  login: string;
  id: number;
  // ... その他のプロパティ
}

function isGitHubUser(data: any): data is GitHubUser {
  return data && typeof data.login === 'string';
}
```

#### 問題: Import/Export エラー
```typescript
// 症状
// Module '"./types/github"' has no exported member 'GitHubUser'

// 解決方法
// 1. エクスポート文を確認
// types/github.ts
export interface GitHubUser {
  // ...
}

// 2. インポート文を修正
// 正しい例
import { GitHubUser } from './types/github';
import type { GitHubUser } from './types/github';

// 間違った例
import { GitHubUser } from './types/github.ts'; // .ts不要
```

#### 問題: 厳密な型チェック
```typescript
// 症状
// Object is possibly 'null'
const user = getUser();
console.log(user.name); // エラー

// 解決方法
// 1. Optional chaining
console.log(user?.name);

// 2. Non-null assertion（確実な場合のみ）
console.log(user!.name);

// 3. 型ガード
if (user) {
  console.log(user.name); // OK
}

// 4. デフォルト値
const userName = user?.name ?? 'Unknown';
```

### ESLint関連

#### 問題: ESLintエラーが大量発生
```bash
# 症状
npm run lint
# ✖ 127 problems (127 errors, 0 warnings)

# 解決方法
# 1. 自動修正を実行
npm run lint:fix

# 2. 個別に修正
npx eslint src/components/UserInput.tsx --fix

# 3. 設定を確認
# eslint.config.js
export default [
  {
    ignores: ['dist', 'node_modules'],
  },
  // ... その他の設定
];
```

#### 問題: React Hooksのルール違反
```typescript
// 症状
// React Hook "useState" is called conditionally

// 問題のコード
const MyComponent = ({ condition }) => {
  if (condition) {
    const [state, setState] = useState(false); // エラー
  }
  
  return <div>...</div>;
};

// 解決方法
const MyComponent = ({ condition }) => {
  const [state, setState] = useState(false); // OK
  
  if (condition) {
    // 条件付きで状態を使用
    return <div>{state ? 'True' : 'False'}</div>;
  }
  
  return <div>...</div>;
};
```

## 🌐 API関連のエラー

### GitHub API

#### 問題: レート制限超過
```typescript
// 症状
// API rate limit exceeded for xxx.xxx.xxx.xxx

// 解決方法
// 1. GitHubトークンを設定
const token = 'ghp_xxxxxxxxxxxxxxxxxxxx';
localStorage.setItem('github_token', token);

// 2. レート制限を確認
const checkRateLimit = async () => {
  const response = await fetch('https://api.github.com/rate_limit', {
    headers: { Authorization: `token ${token}` },
  });
  const data = await response.json();
  console.log('Remaining:', data.rate.remaining);
};

// 3. 指数バックオフで再試行
const retryWithBackoff = async (fn: () => Promise<any>, maxRetries = 3) => {
  for (let i = 0; i < maxRetries; i++) {
    try {
      return await fn();
    } catch (error) {
      if (i === maxRetries - 1) throw error;
      await new Promise(resolve => setTimeout(resolve, 1000 * Math.pow(2, i)));
    }
  }
};
```

#### 問題: CORS エラー
```typescript
// 症状
// Access to fetch at 'https://api.github.com/...' has been blocked by CORS policy

// 解決方法
// 1. 開発環境でプロキシを設定
// vite.config.ts
export default defineConfig({
  server: {
    proxy: {
      '/api': {
        target: 'https://api.github.com',
        changeOrigin: true,
        rewrite: (path) => path.replace(/^\/api/, ''),
      },
    },
  },
});

// 2. 正しいヘッダーを設定
const headers = {
  'Accept': 'application/vnd.github.v3+json',
  'User-Agent': 'GitHub-Power-Scouter/2.0',
};
```

#### 問題: 認証エラー
```typescript
// 症状
// 401 Unauthorized

// 解決方法
// 1. トークンの形式を確認
const isValidToken = (token: string) => {
  return token.startsWith('ghp_') || token.startsWith('github_pat_');
};

// 2. スコープを確認
// 必要スコープ: public_repo, read:user
// https://github.com/settings/tokens

// 3. トークンの有効性をテスト
const validateToken = async (token: string) => {
  try {
    const response = await fetch('https://api.github.com/user', {
      headers: { Authorization: `token ${token}` },
    });
    return response.ok;
  } catch {
    return false;
  }
};
```

## 🎨 UI/UX関連の問題

### CSS/スタイリング

#### 問題: スタイルが適用されない
```css
/* 症状 */
.scouter-text {
  color: #00ff00; /* 適用されない */
}

/* 解決方法 */
/* 1. 詳細度を上げる */
.scouter-container .scouter-text {
  color: #00ff00 !important;
}

/* 2. CSS Modulesを使用 */
/* styles.module.css */
.scouterText {
  color: #00ff00;
}

/* 3. CSS-in-JSを使用 */
const StyledText = styled.text`
  color: #00ff00;
`;
```

#### 問題: レスポンシブデザインが効かない
```css
/* 症状 */
@media (max-width: 768px) {
  .scouter-container {
    width: 100%; /* 効かない */
  }
}

/* 解決方法 */
/* 1. meta タグを確認 */
/* index.html */
<meta name="viewport" content="width=device-width, initial-scale=1.0">

/* 2. CSS Grid/Flexboxを使用 */
.scouter-container {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
}

/* 3. Mobile First アプローチ */
.scouter-container {
  width: 100%; /* モバイル */
}

@media (min-width: 768px) {
  .scouter-container {
    width: 500px; /* デスクトップ */
  }
}
```

### アニメーション

#### 問題: アニメーションが滑らかでない
```typescript
// 症状
// カクカクしたアニメーション

// 解決方法
// 1. requestAnimationFrame を使用
const animateValue = (start: number, end: number, duration: number) => {
  const startTime = performance.now();
  
  const animate = (currentTime: number) => {
    const elapsed = currentTime - startTime;
    const progress = Math.min(elapsed / duration, 1);
    
    // イージング関数を適用
    const easeProgress = easeInOutCubic(progress);
    const currentValue = start + (end - start) * easeProgress;
    
    updateDisplay(currentValue);
    
    if (progress < 1) {
      requestAnimationFrame(animate);
    }
  };
  
  requestAnimationFrame(animate);
};

// 2. CSS Transitionを活用
.power-level {
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}

// 3. will-change を使用
.animating-element {
  will-change: transform, opacity;
}
```

## 📱 モバイル対応

### タッチ操作

#### 問題: タッチイベントが反応しない
```typescript
// 症状
// モバイルでクリックが効かない

// 解決方法
// 1. タッチイベントを追加
const handleTouch = (e: React.TouchEvent) => {
  e.preventDefault();
  // タッチ処理
};

<button 
  onClick={handleClick}
  onTouchStart={handleTouch}
  onTouchEnd={handleTouch}
>
  SCAN
</button>

// 2. CSS でタッチ範囲を拡大
.touch-button {
  min-height: 44px; /* iOS推奨 */
  min-width: 44px;
  padding: 12px;
}

// 3. touch-action を設定
.scrollable-area {
  touch-action: pan-y;
}
```

### パフォーマンス

#### 問題: モバイルで動作が重い
```typescript
// 症状
// スクロールやアニメーションが遅い

// 解決方法
// 1. 重い計算をWebWorkerに移動
// worker.ts
self.onmessage = (e) => {
  const result = heavyCalculation(e.data);
  self.postMessage(result);
};

// main.ts
const worker = new Worker('/worker.js');
worker.postMessage(data);
worker.onmessage = (e) => {
  setResult(e.data);
};

// 2. 仮想化を実装
const VirtualizedList = ({ items }) => {
  const [visibleItems, setVisibleItems] = useState([]);
  
  useEffect(() => {
    // 表示範囲内のアイテムのみを計算
    const visible = items.slice(startIndex, endIndex);
    setVisibleItems(visible);
  }, [items, startIndex, endIndex]);
  
  return (
    <div>
      {visibleItems.map(item => (
        <div key={item.id}>{item.content}</div>
      ))}
    </div>
  );
};

// 3. 画像の遅延読み込み
const LazyImage = ({ src, alt }) => {
  const [isLoaded, setIsLoaded] = useState(false);
  const imgRef = useRef(null);
  
  useEffect(() => {
    const observer = new IntersectionObserver(
      ([entry]) => {
        if (entry.isIntersecting) {
          setIsLoaded(true);
          observer.disconnect();
        }
      },
      { threshold: 0.1 }
    );
    
    if (imgRef.current) {
      observer.observe(imgRef.current);
    }
    
    return () => observer.disconnect();
  }, []);
  
  return (
    <div ref={imgRef}>
      {isLoaded ? <img src={src} alt={alt} /> : <div>Loading...</div>}
    </div>
  );
};
```

## 🚀 デプロイ関連

### GitHub Pages

#### 問題: デプロイ後にページが表示されない
```bash
# 症状
# 404 Not Found

# 解決方法
# 1. base パスを設定
# vite.config.ts
export default defineConfig({
  base: '/repository-name/',
});

# 2. GitHub Pages設定を確認
# Settings > Pages > Source = "Deploy from a branch"
# Branch = "gh-pages"

# 3. CNAME ファイルを追加（カスタムドメイン使用時）
echo "your-domain.com" > public/CNAME
```

#### 問題: アセットが読み込めない
```typescript
// 症状
// Failed to load resource: net::ERR_ABORTED 404

// 解決方法
// 1. 相対パスを使用
// vite.config.ts
export default defineConfig({
  base: './',
});

// 2. アセットのパスを確認
// 正しい例
import logo from '/logo.svg';
import styles from './styles.module.css';

// 間違った例
import logo from 'logo.svg'; // public/ が抜けている
```

### 静的ホスティング

#### 問題: SPA ルーティングが機能しない
```bash
# 症状
# 直接URLアクセスで404

# 解決方法
# 1. _redirects ファイルを作成（Netlify）
echo "/*    /index.html   200" > public/_redirects

# 2. vercel.json を作成（Vercel）
cat > vercel.json << 'EOF'
{
  "rewrites": [
    {
      "source": "/(.*)",
      "destination": "/index.html"
    }
  ]
}
EOF

# 3. 404.html を作成（GitHub Pages）
cp public/index.html public/404.html
```

## 🔒 セキュリティ関連

### トークン管理

#### 問題: トークンが漏洩した
```typescript
// 症状
// GitHubから「Token exposed」の警告

// 解決方法
// 1. 即座にトークンを無効化
// https://github.com/settings/tokens

// 2. 新しいトークンを生成
// https://github.com/settings/tokens/new

// 3. 環境変数で管理（本番環境）
// .env
VITE_GITHUB_TOKEN=your_token_here

// 4. トークンを暗号化して保存
const encryptToken = (token: string) => {
  // 実際の暗号化ライブラリを使用
  return btoa(token); // 簡易例
};

const decryptToken = (encrypted: string) => {
  return atob(encrypted); // 簡易例
};
```

### XSS対策

#### 問題: ユーザー入力が危険
```typescript
// 症状
// <script>alert('XSS')</script> が実行される

// 解決方法
// 1. サニタイズ関数を実装
const sanitizeInput = (input: string) => {
  return input
    .replace(/[<>]/g, '')
    .replace(/javascript:/gi, '')
    .replace(/on\w+=/gi, '')
    .trim();
};

// 2. DOMPurify を使用
import DOMPurify from 'dompurify';

const SafeHTML = ({ html }: { html: string }) => {
  const sanitized = DOMPurify.sanitize(html);
  return <div dangerouslySetInnerHTML={{ __html: sanitized }} />;
};

// 3. CSP ヘッダーを設定
// index.html
<meta http-equiv="Content-Security-Policy" 
      content="default-src 'self'; script-src 'self' 'unsafe-inline';">
```

## 🛠️ トラブルシューティングツール

### デバッグ用ユーティリティ

```typescript
// 開発時のみ有効なデバッグツール
export const debugUtils = {
  // パフォーマンス測定
  measure: (name: string, fn: () => any) => {
    if (process.env.NODE_ENV !== 'development') return fn();
    
    console.time(name);
    const result = fn();
    console.timeEnd(name);
    return result;
  },
  
  // メモリ使用量チェック
  checkMemory: () => {
    if (process.env.NODE_ENV !== 'development') return;
    
    const memory = (performance as any).memory;
    if (memory) {
      console.log('Memory usage:', {
        used: Math.round(memory.usedJSHeapSize / 1048576) + 'MB',
        total: Math.round(memory.totalJSHeapSize / 1048576) + 'MB',
        limit: Math.round(memory.jsHeapSizeLimit / 1048576) + 'MB',
      });
    }
  },
  
  // API レスポンス時間測定
  measureApiCall: async (name: string, apiCall: () => Promise<any>) => {
    if (process.env.NODE_ENV !== 'development') return apiCall();
    
    const start = performance.now();
    try {
      const result = await apiCall();
      const end = performance.now();
      console.log(`${name}: ${Math.round(end - start)}ms`);
      return result;
    } catch (error) {
      const end = performance.now();
      console.error(`${name} failed after ${Math.round(end - start)}ms:`, error);
      throw error;
    }
  },
  
  // 状態変更の追跡
  trackStateChange: (componentName: string, oldState: any, newState: any) => {
    if (process.env.NODE_ENV !== 'development') return;
    
    console.group(`State change in ${componentName}`);
    console.log('Old state:', oldState);
    console.log('New state:', newState);
    console.log('Changes:', getObjectDiff(oldState, newState));
    console.groupEnd();
  },
};

// オブジェクトの差分を取得
const getObjectDiff = (obj1: any, obj2: any) => {
  const diff: any = {};
  
  Object.keys(obj2).forEach(key => {
    if (obj1[key] !== obj2[key]) {
      diff[key] = { from: obj1[key], to: obj2[key] };
    }
  });
  
  return diff;
};
```

### エラーレポート

```typescript
// エラーレポートシステム
export class ErrorReporter {
  private static errors: Array<{
    message: string;
    stack?: string;
    timestamp: number;
    url: string;
    userAgent: string;
    userId?: string;
  }> = [];
  
  static report(error: Error, context?: any) {
    const errorReport = {
      message: error.message,
      stack: error.stack,
      timestamp: Date.now(),
      url: window.location.href,
      userAgent: navigator.userAgent,
      context,
    };
    
    this.errors.push(errorReport);
    
    // 本番環境では外部サービスに送信
    if (process.env.NODE_ENV === 'production') {
      this.sendToLoggingService(errorReport);
    } else {
      console.error('Error Report:', errorReport);
    }
  }
  
  private static async sendToLoggingService(errorReport: any) {
    try {
      // 実際のログサービスに送信
      await fetch('/api/errors', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(errorReport),
      });
    } catch {
      // ログ送信に失敗してもアプリケーションは継続
    }
  }
  
  static getErrorHistory() {
    return this.errors;
  }
  
  static clearErrors() {
    this.errors = [];
  }
}

// グローバルエラーハンドラー
window.addEventListener('error', (event) => {
  ErrorReporter.report(new Error(event.message), {
    filename: event.filename,
    lineno: event.lineno,
    colno: event.colno,
  });
});

window.addEventListener('unhandledrejection', (event) => {
  ErrorReporter.report(new Error(event.reason), {
    type: 'unhandledrejection',
  });
});
```

## 📞 ヘルプとサポート

### コミュニティサポート

1. **GitHub Issues**: バグ報告・機能要求
2. **GitHub Discussions**: 質問・アイデア交換
3. **Wiki**: 包括的なドキュメント
4. **Stack Overflow**: `github-power-scouter` タグ

### よくある質問

**Q: デプロイ後にAPIが動作しない**
A: GitHub Pagesでは環境変数が使えません。トークンはブラウザで直接入力してください。

**Q: パフォーマンスが悪い**
A: React DevToolsのProfilerを使用してボトルネックを特定してください。

**Q: CSSが効かない**
A: ブラウザのDevToolsで詳細度を確認し、必要に応じて `!important` を使用してください。

---

**🎯 問題が解決しない場合は、[GitHub Issues](https://github.com/your-repo/issues)で質問してください！**

コミュニティが全力でサポートします。