# パワーレベル算出アルゴリズム

## 概要
GitHubユーザーの活動データを総合的に分析し、プログラミングスキルを数値化するアルゴリズムです。

## 算出要素

### 基本スコア
| 項目 | 係数 | 説明 |
|------|------|------|
| public_repos | ×100 | 公開リポジトリ数 |
| originalRepos | ×200 | オリジナルリポジトリ数（フォーク除く） |
| totalStars | ×50 | 獲得スター数の合計 |
| followers | ×30 | フォロワー数 |
| following | ×5 | フォロー数 |

### 活動スコア
| 項目 | 係数 | 説明 |
|------|------|------|
| totalForks | ×40 | フォーク数の合計 |
| totalWatchers | ×20 | ウォッチャー数の合計 |
| commits | ×10 | コミット数（30日間） |
| pullRequests | ×100 | プルリクエスト数（30日間） |
| issues | ×50 | Issue作成数（30日間） |
| recentContributions | ×20 | 最近の貢献度（30日間） |

### 技術スコア
| 項目 | 係数 | 説明 |
|------|------|------|
| languages.length | ×1000 | 使用言語数 |
| accountAge | ×1000 | アカウント年数 |
| public_gists | ×50 | 公開Gist数 |

### ボーナススコア
| 項目 | スコア | 条件 |
|------|--------|------|
| bio | +500 | プロフィール設定済み |
| blog | +500 | ブログURL設定済み |
| company | +1000 | 所属企業設定済み |
| location | +300 | 所在地設定済み |
| hireable | +2000 | 採用可能フラグ有効 |

## 計算式

```typescript
const power = 
  (userData.public_repos * 100) +
  (originalRepos * 200) +
  (totalStars * 50) +
  (userData.followers * 30) +
  (userData.following * 5) +
  (totalForks * 40) +
  (totalWatchers * 20) +
  (languageStats.length * 1000) +
  (accountAge * 1000) +
  (userData.public_gists * 50) +
  (activityData.commits * 10) +
  (activityData.pullRequests * 100) +
  (activityData.issues * 50) +
  (activityData.recentContributions * 20) +
  bonusScore;
```

## ランク判定

### ランク一覧
```typescript
const determineRank = (powerLevel: number): string => {
  if (powerLevel >= 1000000) return 'LEGENDARY DEVELOPER';
  if (powerLevel >= 500000) return 'SUPER ELITE';
  if (powerLevel >= 100000) return 'ELITE DEVELOPER';
  if (powerLevel >= 50000) return 'SENIOR DEVELOPER';
  if (powerLevel >= 10000) return 'DEVELOPER';
  if (powerLevel >= 5000) return 'JUNIOR DEVELOPER';
  return 'BEGINNER';
};
```

### ランク分布
| ランク | パワーレベル範囲 | 想定レベル |
|--------|----------------|-----------|
| LEGENDARY DEVELOPER | 1,000,000+ | 伝説級 |
| SUPER ELITE | 500,000+ | 超エリート |
| ELITE DEVELOPER | 100,000+ | エリート |
| SENIOR DEVELOPER | 50,000+ | シニア |
| DEVELOPER | 10,000+ | 一般 |
| JUNIOR DEVELOPER | 5,000+ | ジュニア |
| BEGINNER | 0-4,999 | 初心者 |

## 特殊能力判定

### 判定ロジック
```typescript
const determineSpecialAbility = (stats): string => {
  if (stats.stars > 10000) return 'STAR COLLECTOR';
  if (stats.followers > 5000) return 'INFLUENCER';
  if (stats.languages[0]?.percentage > 80) return `${stats.languages[0].name} MASTER`;
  if (stats.activity.recentContributions > 50) return 'HYPER ACTIVE';
  if (stats.originalRepos > 50) return 'PROLIFIC CREATOR';
  if (stats.accountAge > 10) return 'VETERAN';
  if (stats.gists > 100) return 'GIST WIZARD';
  return 'RISING TALENT';
};
```

### 特殊能力一覧
| 能力名 | 条件 | 意味 |
|-------|------|------|
| STAR COLLECTOR | スター数 > 10,000 | スター獲得の達人 |
| INFLUENCER | フォロワー数 > 5,000 | 影響力のある開発者 |
| [言語] MASTER | 特定言語使用率 > 80% | 言語専門家 |
| HYPER ACTIVE | 30日間活動 > 50 | 超活発な活動 |
| PROLIFIC CREATOR | オリジナルリポジトリ > 50 | 多作なクリエイター |
| VETERAN | アカウント年数 > 10年 | ベテラン開発者 |
| GIST WIZARD | Gist数 > 100 | コードスニペットの魔術師 |
| RISING TALENT | デフォルト | 期待の新星 |

## カスタマイズ

### 係数調整
各項目の係数を変更してスコア重み付けを調整可能

### 新規項目追加
新しい評価軸を追加してより詳細な分析が可能

### ランク追加
新しいランクレンジを追加してより細かい評価が可能