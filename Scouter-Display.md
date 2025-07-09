# スカウター表示システム

## 概要
某世界的漫画風のスカウターUIでGitHubユーザーのパワーレベルをリアルタイム表示します。

## 表示項目

### 基本情報
- **TARGET**: スキャン対象ユーザー名
- **POWER LEVEL**: 計算されたパワーレベル値
- **RANK**: パワーレベルに基づくランク
- **STATUS**: スキャン状態（STANDBY/SCANNING/COMPLETE）

### 詳細統計
| セクション | 表示内容 |
|----------|---------|
| BASIC STATS | リポジトリ数、スター数、フォロワー数、アカウント年数 |
| ACTIVITY | コミット数、プルリクエスト数、Issue数、30日間の活動 |
| LANGUAGE PROFICIENCY | 主要言語とその使用率 |
| SPECIAL ABILITIES | 特殊能力（特化スキル） |

## SVG構造

### レスポンシブ対応
```typescript
<svg viewBox="0 0 500 300" style={{width: '100%', height: 'auto'}}>
```

### 要素配置（パーセンテージベース）
```typescript
// 座標をパーセンテージで指定
<text x="6%" y="13.3%">TARGET</text>
<text x="6%" y="35%">POWER LEVEL</text>
```

## アニメーション

### パワーレベルカウンター
```typescript
const animateCounter = (target: number) => {
  // 3秒間でイージングアニメーション
  // ランダムな変動効果付き
};
```

### スキャンライン
```css
.scan-line {
  animation: scan-sweep 2s linear infinite;
}
```

### 状態インジケーター
```css
.status-dot {
  animation: pulse 1.5s ease-in-out infinite;
}
```

## カスタマイズ

### 色調整
CSS変数で統一的に変更可能：
```css
:root {
  --scouter-green: #00ff00;
  --scouter-bg: #000000;
}
```

### 新規統計項目追加
1. `PowerLevelResult`型にデータ追加
2. `ScouterDisplay.tsx`に表示要素追加
3. 座標をパーセンテージで指定

### アニメーション調整
`animateCounter`関数のパラメータ変更：
- `duration`: アニメーション時間
- イージング関数
- ランダム変動幅

## パフォーマンス

### 最適化ポイント
- SVG要素の最小化
- アニメーション時のrequestAnimationFrame使用
- 不要な再レンダリング防止

### メモリ管理
```typescript
useEffect(() => {
  return () => {
    if (animationRef.current) {
      cancelAnimationFrame(animationRef.current);
    }
  };
}, []);
```