# 💡 Tips & ベストプラクティス

GitHub Power Scouterの開発・運用・カスタマイズに関する実践的なコツとベストプラクティス集です。初心者からベテランまで、実際の開発で役立つ知識をまとめています。

## 🎯 開発効率向上のTips

### ⚡ Vite開発サーバー最適化

```typescript
// vite.config.ts - 開発体験の向上
export default defineConfig({
  server: {
    port: 5173,
    host: true, // ネットワークアクセス可能
    open: true, // ブラウザ自動起動
    
    // HMR最適化
    hmr: {
      overlay: true, // エラーオーバーレイ表示
    },
    
    // プロキシ設定（CORS回避）
    proxy: {
      '/api': {
        target: 'https://api.github.com',
        changeOrigin: true,
        rewrite: (path) => path.replace(/^\/api/, ''),
      },
    },
  },
  
  // 依存関係の事前ビルド最適化
  optimizeDeps: {
    include: ['react', 'react-dom'],
    exclude: ['@vite/client'], // 大きなライブラリは除外
  },
})
```

### 🔧 VS Code ワークスペース設定

```json
// .vscode/settings.json - プロジェクト固有設定
{
  "typescript.preferences.importModuleSpecifier": "relative",
  "typescript.suggest.autoImports": true,
  "typescript.updateImportsOnFileMove.enabled": "always",
  
  // 保存時の自動アクション
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true,
    "source.organizeImports": true,
    "source.removeUnusedImports": true
  },
  
  // ファイル除外設定
  "files.exclude": {
    "**/node_modules": true,
    "**/dist": true,
    "**/.vite": true
  },
  
  // 検索除外設定
  "search.exclude": {
    "**/node_modules": true,
    "**/dist": true,
    "**/package-lock.json": true
  }
}
```

### 🚀 デバッグ効率化

```typescript
// 開発時専用のデバッグユーティリティ
const isDev = import.meta.env.DEV;

// パフォーマンス計測
export const measurePerformance = (name: string, fn: () => void) => {
  if (!isDev) return fn();
  
  console.time(name);
  const result = fn();
  console.timeEnd(name);
  return result;
};

// デバッグ用ログ
export const debugLog = (message: string, data?: any) => {
  if (!isDev) return;
  
  console.group(`🐛 DEBUG: ${message}`);
  if (data) console.log(data);
  console.trace();
  console.groupEnd();
};

// React DevTools用のラベル
export const useDevToolsLabel = (componentName: string) => {
  if (isDev && typeof window !== 'undefined') {
    // React DevToolsでコンポーネントを識別しやすくする
    React.useDebugValue(componentName);
  }
};
```

## 🎨 UI/UX改善のベストプラクティス

### 🌈 某世界的漫画風デザイン強化

```css
/* より本格的なスカウターエフェクト */
.scouter-display {
  position: relative;
  background: radial-gradient(
    circle at center,
    rgba(0, 255, 0, 0.1) 0%,
    rgba(0, 255, 0, 0.05) 50%,
    transparent 100%
  );
  
  /* スキャンライン効果 */
  &::before {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    height: 2px;
    background: linear-gradient(
      90deg,
      transparent,
      #00ff00,
      transparent
    );
    animation: scanLine 2s linear infinite;
  }
}

@keyframes scanLine {
  0% { transform: translateY(-100%); opacity: 0; }
  50% { opacity: 1; }
  100% { transform: translateY(300px); opacity: 0; }
}

/* 戦闘力数値のグリッチエフェクト */
.power-level-glitch {
  position: relative;
  
  &::before,
  &::after {
    content: attr(data-text);
    position: absolute;
    top: 0;
    left: 0;
    opacity: 0;
  }
  
  &.glitching::before {
    animation: glitch-1 0.1s linear infinite;
    color: #ff0000;
    transform: translateX(-2px);
  }
  
  &.glitching::after {
    animation: glitch-2 0.1s linear infinite;
    color: #0000ff;
    transform: translateX(2px);
  }
}

@keyframes glitch-1 {
  0%, 100% { opacity: 0; }
  50% { opacity: 0.8; }
}

@keyframes glitch-2 {
  0%, 100% { opacity: 0; }
  25% { opacity: 0.6; }
}
```

### 📱 モバイル最適化

```typescript
// タッチデバイス検出とモバイル最適化
const useDeviceType = () => {
  const [isMobile, setIsMobile] = useState(false);
  const [isTouch, setIsTouch] = useState(false);
  
  useEffect(() => {
    const checkDevice = () => {
      setIsMobile(window.innerWidth < 768);
      setIsTouch('ontouchstart' in window);
    };
    
    checkDevice();
    window.addEventListener('resize', checkDevice);
    
    return () => window.removeEventListener('resize', checkDevice);
  }, []);
  
  return { isMobile, isTouch };
};

// モバイル用スワイプジェスチャー
const useSwipeGesture = (onSwipe: (direction: 'left' | 'right') => void) => {
  const [startX, setStartX] = useState(0);
  
  const handleTouchStart = (e: TouchEvent) => {
    setStartX(e.touches[0].clientX);
  };
  
  const handleTouchEnd = (e: TouchEvent) => {
    const endX = e.changedTouches[0].clientX;
    const diff = startX - endX;
    
    if (Math.abs(diff) > 50) { // 50px以上のスワイプ
      onSwipe(diff > 0 ? 'left' : 'right');
    }
  };
  
  return { handleTouchStart, handleTouchEnd };
};
```

### ♿ アクセシビリティ向上

```typescript
// キーボードナビゲーション対応
const useKeyboardNavigation = () => {
  useEffect(() => {
    const handleKeyDown = (e: KeyboardEvent) => {
      switch (e.key) {
        case 'Enter':
          // スキャン実行
          if (e.target instanceof HTMLInputElement) {
            triggerScan();
          }
          break;
        case 'Escape':
          // モーダル閉じる
          closeModal();
          break;
        case 'Tab':
          // フォーカス管理
          manageFocus(e);
          break;
      }
    };
    
    document.addEventListener('keydown', handleKeyDown);
    return () => document.removeEventListener('keydown', handleKeyDown);
  }, []);
};

// ARIAラベルとロール
const ScouterDisplay = () => {
  return (
    <div 
      role="application"
      aria-label="GitHub Power Scouter"
      aria-live="polite" // 動的更新を読み上げ
    >
      <input
        aria-label="GitHubユーザー名を入力"
        aria-describedby="username-help"
      />
      <div 
        id="username-help"
        className="sr-only" // スクリーンリーダー専用
      >
        GitHubユーザー名を入力してSCANボタンを押してください
      </div>
    </div>
  );
};
```

## ⚡ パフォーマンス最適化

### 🔄 効率的な状態管理

```typescript
// カスタムフックによる状態ロジック分離
const useGitHubUser = (username: string) => {
  const [user, setUser] = useState<GitHubUser | null>(null);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);
  
  // メモ化されたfetch関数
  const fetchUser = useCallback(async () => {
    if (!username) return;
    
    setLoading(true);
    setError(null);
    
    try {
      const response = await fetch(`/api/users/${username}`);
      if (!response.ok) throw new Error('User not found');
      
      const userData = await response.json();
      setUser(userData);
    } catch (err) {
      setError(err instanceof Error ? err.message : 'Unknown error');
    } finally {
      setLoading(false);
    }
  }, [username]);
  
  // 自動実行とクリーンアップ
  useEffect(() => {
    let cancelled = false;
    
    const timeoutId = setTimeout(() => {
      if (!cancelled) fetchUser();
    }, 500); // デバウンス
    
    return () => {
      cancelled = true;
      clearTimeout(timeoutId);
    };
  }, [fetchUser]);
  
  return { user, loading, error, refetch: fetchUser };
};

// コンテキストによるグローバル状態管理
const AppContext = createContext<{
  theme: 'light' | 'dark';
  setTheme: (theme: 'light' | 'dark') => void;
  apiToken: string | null;
  setApiToken: (token: string | null) => void;
} | null>(null);

export const useAppContext = () => {
  const context = useContext(AppContext);
  if (!context) {
    throw new Error('useAppContext must be used within AppProvider');
  }
  return context;
};
```

### 💾 効率的なキャッシング

```typescript
// LRUキャッシュ実装
class LRUCache<T> {
  private cache = new Map<string, T>();
  private maxSize: number;
  
  constructor(maxSize = 50) {
    this.maxSize = maxSize;
  }
  
  get(key: string): T | undefined {
    const item = this.cache.get(key);
    if (item) {
      // アクセス順序を更新
      this.cache.delete(key);
      this.cache.set(key, item);
    }
    return item;
  }
  
  set(key: string, value: T): void {
    if (this.cache.has(key)) {
      this.cache.delete(key);
    } else if (this.cache.size >= this.maxSize) {
      // 最も古いアイテムを削除
      const firstKey = this.cache.keys().next().value;
      this.cache.delete(firstKey);
    }
    this.cache.set(key, value);
  }
}

// GitHub APIレスポンスキャッシュ
const apiCache = new LRUCache<any>(100);

const cachedFetch = async (url: string): Promise<any> => {
  const cached = apiCache.get(url);
  if (cached) {
    console.log('Cache hit:', url);
    return cached;
  }
  
  const response = await fetch(url);
  const data = await response.json();
  
  apiCache.set(url, data);
  return data;
};
```

### 🎛️ バンドル最適化

```typescript
// 動的インポートによるコード分割
const LazyResumeModal = lazy(() => 
  import('./ResumeModal').then(module => ({
    default: module.ResumeModal,
  }))
);

// プリロード戦略
const preloadResumeModal = () => {
  const moduleImport = () => import('./ResumeModal');
  
  // ユーザーの行動予測に基づくプリロード
  const preloadTriggers = [
    'mouseenter', // ボタンにマウスオーバー
    'focusin',    // ボタンにフォーカス
    'touchstart', // タッチ開始
  ];
  
  preloadTriggers.forEach(event => {
    document.addEventListener(event, moduleImport, { once: true });
  });
};

// ワーカーでの重い処理
const powerLevelWorker = new Worker(
  new URL('./workers/powerLevel.worker.ts', import.meta.url)
);

const calculatePowerLevelAsync = (data: any): Promise<number> => {
  return new Promise((resolve) => {
    powerLevelWorker.postMessage(data);
    powerLevelWorker.onmessage = (e) => {
      resolve(e.data);
    };
  });
};
```

## 🛡️ エラーハンドリング

### 🚨 包括的なエラー管理

```typescript
// エラー境界コンポーネント
class ErrorBoundary extends Component<
  { children: ReactNode; fallback?: ReactNode },
  { hasError: boolean; error?: Error }
> {
  constructor(props: any) {
    super(props);
    this.state = { hasError: false };
  }
  
  static getDerivedStateFromError(error: Error) {
    return { hasError: true, error };
  }
  
  componentDidCatch(error: Error, errorInfo: ErrorInfo) {
    // エラーログの送信
    console.error('Application Error:', error, errorInfo);
    
    // 本番環境では外部サービスに送信
    if (import.meta.env.PROD) {
      // sendErrorToLoggingService(error, errorInfo);
    }
  }
  
  render() {
    if (this.state.hasError) {
      return this.props.fallback || (
        <div className="error-fallback">
          <h2>Something went wrong</h2>
          <button onClick={() => window.location.reload()}>
            Reload Page
          </button>
        </div>
      );
    }
    
    return this.props.children;
  }
}

// 非同期エラーハンドラー
const useAsyncError = () => {
  const [, setError] = useState();
  
  return useCallback((error: Error) => {
    setError(() => {
      throw error;
    });
  }, []);
};

// GitHub API専用エラーハンドリング
const handleGitHubApiError = (error: Response) => {
  switch (error.status) {
    case 404:
      return 'ユーザーが見つかりません';
    case 403:
      return 'API制限に達しました。しばらく待ってから再試行してください';
    case 401:
      return '認証エラー。GitHubトークンを確認してください';
    case 500:
      return 'GitHub APIサーバーエラー';
    default:
      return `予期しないエラー (${error.status})`;
  }
};
```

## 🔒 セキュリティベストプラクティス

### 🛡️ トークン管理

```typescript
// 安全なトークン管理
class SecureTokenManager {
  private static readonly TOKEN_KEY = 'gh_token';
  private static readonly SALT = 'app_specific_salt';
  
  // 簡易暗号化（本番では専用ライブラリ使用推奨）
  private static encrypt(text: string): string {
    // 実際にはより堅牢な暗号化を実装
    return btoa(text + this.SALT);
  }
  
  private static decrypt(encrypted: string): string {
    try {
      const decoded = atob(encrypted);
      return decoded.replace(this.SALT, '');
    } catch {
      return '';
    }
  }
  
  static saveToken(token: string): void {
    const encrypted = this.encrypt(token);
    localStorage.setItem(this.TOKEN_KEY, encrypted);
  }
  
  static getToken(): string | null {
    const encrypted = localStorage.getItem(this.TOKEN_KEY);
    return encrypted ? this.decrypt(encrypted) : null;
  }
  
  static clearToken(): void {
    localStorage.removeItem(this.TOKEN_KEY);
  }
  
  // トークンの有効性をチェック
  static async validateToken(token: string): Promise<boolean> {
    try {
      const response = await fetch('https://api.github.com/rate_limit', {
        headers: { Authorization: `token ${token}` },
      });
      return response.ok;
    } catch {
      return false;
    }
  }
}
```

### 🚧 XSS対策

```typescript
// サニタイズ関数
const sanitizeInput = (input: string): string => {
  return input
    .replace(/[<>]/g, '') // HTML タグ除去
    .replace(/javascript:/gi, '') // JavaScript URL 除去
    .trim();
};

// 安全なHTML表示
const SafeHTML: React.FC<{ content: string }> = ({ content }) => {
  const sanitized = useMemo(() => sanitizeInput(content), [content]);
  
  return <div>{sanitized}</div>;
};

// CSP設定（index.htmlに追加）
const cspMeta = `
  <meta http-equiv="Content-Security-Policy" 
        content="default-src 'self'; 
                 script-src 'self' 'unsafe-inline'; 
                 style-src 'self' 'unsafe-inline' fonts.googleapis.com; 
                 font-src fonts.gstatic.com; 
                 connect-src 'self' api.github.com;">
`;
```

## 🧪 テスト戦略

### 🔍 効果的なテスト実装

```typescript
// ユーティリティ関数のテスト
import { describe, it, expect } from 'vitest';
import { calculatePowerLevel } from '../utils/powerLevel';

describe('calculatePowerLevel', () => {
  it('should calculate basic power level', () => {
    const userData = {
      public_repos: 10,
      followers: 100,
      following: 50,
    };
    
    const result = calculatePowerLevel(userData, [], [], {});
    expect(result.power).toBeGreaterThan(0);
  });
  
  it('should handle edge cases', () => {
    const emptyUser = {
      public_repos: 0,
      followers: 0,
      following: 0,
    };
    
    const result = calculatePowerLevel(emptyUser, [], [], {});
    expect(result.power).toBe(0);
  });
});

// コンポーネントのテスト
import { render, screen, fireEvent } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { UserInput } from '../components/UserInput';

describe('UserInput', () => {
  it('should call onScan when scan button is clicked', async () => {
    const mockOnScan = jest.fn();
    render(<UserInput onScan={mockOnScan} isScanning={false} />);
    
    const input = screen.getByPlaceholderText('GitHub Username');
    const button = screen.getByText('SCAN');
    
    await userEvent.type(input, 'testuser');
    await userEvent.click(button);
    
    expect(mockOnScan).toHaveBeenCalledWith('testuser');
  });
});
```

## 🚀 デプロイ最適化

### 📦 効率的なビルド設定

```typescript
// 環境別設定
const envConfig = {
  development: {
    api: 'http://localhost:3000/api',
    debug: true,
    analytics: false,
  },
  staging: {
    api: 'https://staging-api.example.com',
    debug: true,
    analytics: false,
  },
  production: {
    api: 'https://api.github.com',
    debug: false,
    analytics: true,
  },
};

// ビルド時の環境変数注入
export default defineConfig({
  define: {
    __APP_ENV__: JSON.stringify(process.env.NODE_ENV),
    __APP_CONFIG__: JSON.stringify(envConfig[process.env.NODE_ENV]),
    __BUILD_TIME__: JSON.stringify(new Date().toISOString()),
  },
});

// プリロード戦略
const addPreloadLinks = () => {
  const preloadResources = [
    { href: '/fonts/orbitron.woff2', as: 'font', type: 'font/woff2' },
    { href: 'https://api.github.com', as: 'fetch', crossorigin: 'anonymous' },
  ];
  
  preloadResources.forEach(resource => {
    const link = document.createElement('link');
    link.rel = 'preload';
    Object.assign(link, resource);
    document.head.appendChild(link);
  });
};
```

## 🔧 カスタマイズガイド

### 🎨 テーマシステム実装

```typescript
// CSS変数によるテーマシステム
const themes = {
  default: {
    '--primary-color': '#00ff00',
    '--secondary-color': '#00cc00',
    '--background-color': '#1a1a1a',
    '--text-color': '#ffffff',
  },
  blue: {
    '--primary-color': '#00ffff',
    '--secondary-color': '#0099cc',
    '--background-color': '#1a1a2e',
    '--text-color': '#ffffff',
  },
  red: {
    '--primary-color': '#ff0000',
    '--secondary-color': '#cc0000',
    '--background-color': '#2e1a1a',
    '--text-color': '#ffffff',
  },
};

const useTheme = () => {
  const [currentTheme, setCurrentTheme] = useState('default');
  
  useEffect(() => {
    const root = document.documentElement;
    const theme = themes[currentTheme];
    
    Object.entries(theme).forEach(([property, value]) => {
      root.style.setProperty(property, value);
    });
  }, [currentTheme]);
  
  return { currentTheme, setCurrentTheme };
};
```

### 🔌 プラグインシステム

```typescript
// 拡張可能なプラグインアーキテクチャ
interface Plugin {
  name: string;
  version: string;
  init: (app: AppInstance) => void;
  destroy?: () => void;
}

class PluginManager {
  private plugins: Map<string, Plugin> = new Map();
  
  register(plugin: Plugin): void {
    this.plugins.set(plugin.name, plugin);
    plugin.init(this.app);
  }
  
  unregister(name: string): void {
    const plugin = this.plugins.get(name);
    if (plugin?.destroy) {
      plugin.destroy();
    }
    this.plugins.delete(name);
  }
  
  getPlugin(name: string): Plugin | undefined {
    return this.plugins.get(name);
  }
}

// プラグイン例: ダークモード
const darkModePlugin: Plugin = {
  name: 'dark-mode',
  version: '1.0.0',
  init: (app) => {
    app.addTheme('dark', darkTheme);
    app.addSettingsPage('Dark Mode', DarkModeSettings);
  },
};
```

---

**🎯 これらのTipsを活用して、より良いGitHub Power Scouterを構築しましょう！** 

次は[API リファレンス](API-Reference.md)で詳細な技術仕様を確認できます。