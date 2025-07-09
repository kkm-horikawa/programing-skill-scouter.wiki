# ランディングページ

## 概要
モダンでUXに優れたランディングページで、ユーザーの利用促進を図るメインエントリーポイントです。

## セクション構成

### 1. ヒーローセクション
```typescript
<section className="hero-section">
  <div className="hero-content">
    <div className="hero-text">     // 左側：テキスト
    <div className="hero-visual">   // 右側：ビジュアル
```

#### 主要要素
- **タイトル**: グラデーション効果付きメインタイトル
- **説明文**: アプリの価値提案
- **機能紹介**: アイコン付き主要機能
- **CTAボタン**: スキャンセクションへの誘導

### 2. 機能紹介セクション
```typescript
<section className="features-section">
  <div className="features-grid">  // 3カラムグリッド
```

| 機能 | アイコン | 説明 |
|------|---------|------|
| 高精度分析 | 🎯 | 多角的指標による総合分析 |
| パワーレベル算出 | 📈 | 独自アルゴリズムによる数値化 |
| 履歴書自動生成 | 📋 | 日本の正式フォーマット対応 |

### 3. 使い方セクション
```typescript
<section className="how-to-use-section">
  <div className="steps-grid">    // ステップ表示
```

#### ステップフロー
1. **GitHubユーザー名入力** → 2. **スキャン実行** → 3. **結果表示・履歴書生成**

### 4. スキャナーセクション
```typescript
<section className="scanner-section">
  <UserInput />      // 入力フォーム
  <ScouterDisplay /> // スカウター表示
```

## デザインシステム

### カラーパレット
```css
:root {
  --primary-bg: linear-gradient(135deg, #0f0f0f 0%, #1a1a2e 50%, #16213e 100%);
  --accent-green: #00ff00;
  --accent-cyan: #00ffff;
  --text-primary: #ffffff;
  --text-secondary: #cccccc;
}
```

### タイポグラフィ
```css
.hero-title {
  font-size: 3.5rem;
  font-weight: 700;
  background: linear-gradient(45deg, #00ff00, #00ffff, #00ff00);
  -webkit-background-clip: text;
}
```

### アニメーション
```css
@keyframes fadeInUp {
  from { opacity: 0; transform: translateY(30px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes glow {
  0%, 100% { text-shadow: 0 0 5px currentColor; }
  50% { text-shadow: 0 0 20px currentColor; }
}
```

## インタラクション

### CTAボタン
```typescript
const handleGetStarted = () => {
  setShowScanner(true);
  const scannerSection = document.getElementById('scanner-section');
  if (scannerSection) {
    scannerSection.scrollIntoView({ behavior: 'smooth' });
  }
};
```

### 状態管理
```typescript
const [showScanner, setShowScanner] = useState(false);
```

## レスポンシブ対応

### ブレークポイント
```css
/* PC: グリッド2カラム */
.hero-content {
  grid-template-columns: 1fr 1fr;
}

/* モバイル: 縦スタック */
@media (max-width: 768px) {
  .hero-content {
    grid-template-columns: 1fr;
  }
}
```

### フルスクリーン対応
```css
.hero-section {
  min-height: 100vh;
  width: 100vw;
}
```

## パフォーマンス最適化

### 画像最適化
- SVGアイコンの使用
- 背景グラデーションのCSS実装

### レンダリング最適化
- 条件付きレンダリング
- 必要時のみコンポーネント表示