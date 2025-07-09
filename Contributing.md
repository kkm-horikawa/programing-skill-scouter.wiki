# 🤝 貢献方法ガイド

GitHub Power Scouterはオープンソースプロジェクトです。初心者からベテランまで、すべてのレベルの開発者からの貢献を歓迎します！

## 🌟 貢献の種類

```mermaid
mindmap
  root((Contributions))
    Code
      Bug fixes
      New features
      Performance improvements
      Refactoring
    Documentation
      Wiki updates
      Code comments
      README improvements
      Tutorials
    Testing
      Unit tests
      Integration tests
      Manual testing
      Bug reports
    Design
      UI improvements
      UX enhancements
      Accessibility
      Icons & assets
    Community
      Issue discussions
      Feature requests
      Code reviews
      Mentoring
```

## 📋 貢献レベル別ガイド

### 🌱 初心者向け（Good First Issues）

| タスク | 難易度 | 時間目安 | スキル |
|--------|--------|----------|--------|
| **タイポ修正** | ⭐ | 5-10分 | 基本的な読み書き |
| **ドキュメント更新** | ⭐⭐ | 30分-1時間 | Markdown |
| **CSSスタイル調整** | ⭐⭐ | 1-2時間 | CSS基礎 |
| **新しいアニメーション** | ⭐⭐⭐ | 2-4時間 | CSS Animation |
| **バグ修正** | ⭐⭐⭐ | 1-8時間 | JavaScript/TypeScript |

### 🚀 中級者向け

| タスク | 難易度 | 時間目安 | スキル |
|--------|--------|----------|--------|
| **新機能追加** | ⭐⭐⭐ | 4-16時間 | React, TypeScript |
| **パフォーマンス改善** | ⭐⭐⭐⭐ | 8-24時間 | 最適化知識 |
| **テスト追加** | ⭐⭐⭐ | 4-12時間 | Testing frameworks |
| **リファクタリング** | ⭐⭐⭐⭐ | 8-32時間 | 設計パターン |

### 💪 上級者向け

| タスク | 難易度 | 時間目安 | スキル |
|--------|--------|----------|--------|
| **アーキテクチャ変更** | ⭐⭐⭐⭐⭐ | 週単位 | システム設計 |
| **新しいプラットフォーム対応** | ⭐⭐⭐⭐⭐ | 週単位 | インフラ知識 |
| **セキュリティ改善** | ⭐⭐⭐⭐⭐ | 週単位 | セキュリティ専門知識 |

## 🚀 開始方法

### ステップ1: 環境準備

```bash
# 1. リポジトリをフォーク
# GitHubでForkボタンをクリック

# 2. ローカルにクローン
git clone https://github.com/YOUR_USERNAME/programming-skill-scouter.git
cd programming-skill-scouter

# 3. 上流リポジトリを追加
git remote add upstream https://github.com/ORIGINAL_OWNER/programming-skill-scouter.git

# 4. 依存関係をインストール
cd react-scouter
npm install

# 5. 開発サーバー起動
npm run dev
```

### ステップ2: 作業ブランチ作成

```bash
# メインブランチを最新に更新
git checkout main
git pull upstream main

# 機能ブランチを作成
git checkout -b feature/your-feature-name

# または修正ブランチを作成
git checkout -b fix/issue-number-description
```

#### ブランチ命名規則

| 種類 | プレフィックス | 例 |
|------|----------------|-----|
| **新機能** | `feature/` | `feature/add-dark-mode` |
| **バグ修正** | `fix/` | `fix/issue-123-api-timeout` |
| **ドキュメント** | `docs/` | `docs/update-readme` |
| **リファクタリング** | `refactor/` | `refactor/component-structure` |
| **テスト** | `test/` | `test/add-unit-tests` |
| **スタイル** | `style/` | `style/improve-mobile-ui` |

### ステップ3: 開発・テスト

```bash
# コード品質チェック
npm run quality

# ビルドテスト
npm run build

# 型チェック
npm run type-check
```

### ステップ4: コミット

```bash
# 変更をステージング
git add .

# コミット（後述のコミット規則に従う）
git commit -m "feat: add dark mode toggle functionality"

# プッシュ
git push origin feature/your-feature-name
```

## 📝 コミット規則

### Conventional Commits仕様

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

#### コミットタイプ

| タイプ | 説明 | 例 |
|--------|------|-----|
| **feat** | 新機能 | `feat: add user avatar display` |
| **fix** | バグ修正 | `fix: resolve API rate limit issue` |
| **docs** | ドキュメント | `docs: update installation guide` |
| **style** | コードスタイル | `style: fix indentation in UserInput` |
| **refactor** | リファクタリング | `refactor: extract API client class` |
| **test** | テスト | `test: add unit tests for power calculation` |
| **chore** | その他の変更 | `chore: update dependencies` |

#### 良いコミットメッセージの例

```bash
# ✅ 良い例
git commit -m "feat: add real-time power level animation

- Implement smooth counter animation with easing
- Add visual effects during power level calculation
- Improve user experience with loading states

Fixes #42"

# ✅ スコープ付きコミット
git commit -m "fix(api): handle GitHub API rate limit exceeded

- Add retry mechanism with exponential backoff
- Show user-friendly error message
- Cache API responses to reduce requests"

# ❌ 悪い例
git commit -m "update stuff"
git commit -m "fix bug"
git commit -m "changes"
```

## 🔍 プルリクエスト作成

### PRテンプレート

```markdown
## 概要
このプルリクエストの変更内容を簡潔に説明してください。

## 変更の種類
- [ ] バグ修正
- [ ] 新機能
- [ ] ドキュメント更新
- [ ] リファクタリング
- [ ] パフォーマンス改善
- [ ] テスト追加

## 関連Issue
Fixes #(issue number)

## 変更内容
- 変更点1
- 変更点2
- 変更点3

## スクリーンショット（該当する場合）
変更前と変更後の画像を添付してください。

## テスト
- [ ] 既存のテストが通る
- [ ] 新しいテストを追加した
- [ ] 手動テストを実行した

## チェックリスト
- [ ] コードが品質基準を満たしている
- [ ] 自分でコードレビューを行った
- [ ] ドキュメントを更新した（必要に応じて）
- [ ] 変更がbreaking changeではない（該当する場合は明記）
```

### PR作成フロー

```mermaid
flowchart TD
    A[Feature Branch作成] --> B[コード実装]
    B --> C[自己テスト]
    C --> D{品質チェック OK?}
    D -->|No| B
    D -->|Yes| E[コミット]
    E --> F[プッシュ]
    F --> G[PR作成]
    G --> H[レビュー待ち]
    H --> I{レビュー OK?}
    I -->|修正必要| J[修正実装]
    J --> C
    I -->|承認| K[マージ]
    K --> L[ブランチ削除]
```

## 👥 コードレビュー

### レビューガイドライン

#### レビュアー向け

| 観点 | チェック項目 |
|------|-------------|
| **機能性** | 実装が要件を満たしているか |
| **品質** | コードが読みやすく保守しやすいか |
| **パフォーマンス** | 不要な処理や重い処理がないか |
| **セキュリティ** | セキュリティ上の問題がないか |
| **テスト** | 適切なテストが含まれているか |

#### レビューコメント例

```markdown
# ✅ 建設的なコメント
## 提案
この部分はuseMemoを使って最適化できそうです:
```typescript
const expensiveValue = useMemo(() => 
  calculatePowerLevel(userData), [userData]
)
```

## 質問
なぜここでsetTimeoutを使用しているのでしょうか？

## 称賛
このエラーハンドリングの実装、とても良いですね！

# ❌ 避けるべきコメント
## 否定的
このコードはダメです

## 曖昧
ここを直してください

## 指示的
○○を使ってください
```

### PR承認基準

```mermaid
flowchart TD
    A[PR作成] --> B{自動チェック}
    B -->|Failed| C[修正必要]
    B -->|Passed| D{機能レビュー}
    D -->|Issue有| C
    D -->|OK| E{コード品質}
    E -->|Issue有| C
    E -->|OK| F{テスト確認}
    F -->|不足| C
    F -->|OK| G[承認]
    C --> A
    G --> H[マージ]
```

## 🚨 Issue報告

### バグレポートテンプレート

```markdown
**バグの概要**
バグの簡潔な説明

**再現手順**
1. '...'に移動
2. '....'をクリック
3. '....'まで下にスクロール
4. エラーを確認

**期待される動作**
何が起こるべきかの明確で簡潔な説明

**実際の動作**
実際に何が起こったかの明確で簡潔な説明

**スクリーンショット**
該当する場合、問題を説明するのに役立つスクリーンショットを追加

**環境情報:**
 - OS: [例: iOS, Windows 10]
 - ブラウザ [例: Chrome, Safari]
 - バージョン [例: 22]

**追加のコンテキスト**
バグに関するその他のコンテキストをここに追加
```

### 機能リクエストテンプレート

```markdown
**機能リクエストの概要**
提案する機能の簡潔な説明

**解決したい問題**
この機能によって解決される問題の説明

**提案する解決策**
実装したい内容の明確で簡潔な説明

**代替案の検討**
検討した代替解決策の説明

**追加のコンテキスト**
機能リクエストに関するその他のコンテキスト、スクリーンショットなど
```

## 🏷️ ラベル管理

### Issue/PRラベル

| カテゴリ | ラベル | 説明 | 色 |
|----------|--------|------|-----|
| **種類** | `bug` | バグ報告 | 🔴 Red |
| | `enhancement` | 新機能 | 🟢 Green |
| | `documentation` | ドキュメント | 🔵 Blue |
| **優先度** | `priority: high` | 高優先度 | 🟠 Orange |
| | `priority: medium` | 中優先度 | 🟡 Yellow |
| | `priority: low` | 低優先度 | ⚪ Gray |
| **難易度** | `good first issue` | 初心者向け | 💚 Dark Green |
| | `help wanted` | 協力求む | 💙 Dark Blue |
| **状態** | `needs review` | レビュー待ち | 🟣 Purple |
| | `work in progress` | 作業中 | 🟤 Brown |

## 🎯 貢献の質を上げるTips

### コード品質向上

```typescript
// ✅ 良いコード例
interface UserData {
  login: string;
  followers: number;
  // 明確な型定義
}

const calculatePowerLevel = (userData: UserData): number => {
  // 明確な関数名と型注釈
  const basePower = userData.followers * 10;
  return Math.min(basePower, 9999); // 上限設定
};

// ❌ 改善の余地があるコード例
const calc = (data: any) => {
  return data.f * 10; // 不明確な変数名
};
```

### ドキュメント改善

```markdown
<!-- ✅ 良いドキュメント例 -->
## PowerLevelCalculator

GitHubユーザーの統計情報から「戦闘力」を算出するクラス。

### 使用例
```typescript
const calculator = new PowerLevelCalculator();
const power = calculator.calculate(userData, repoData);
```

### パラメータ
- `userData`: GitHub User API のレスポンス
- `repoData`: GitHub Repository API のレスポンス配列

### 戻り値
戦闘力（0-999999の整数値）

<!-- ❌ 改善の余地があるドキュメント例 -->
## Calculator
データを計算する
```

## 🌍 コミュニティガイドライン

### 行動規範

1. **敬意を持つ**: すべての参加者を尊重する
2. **建設的であること**: 批判ではなく提案を行う
3. **包括的であること**: 多様な背景を持つ人々を歓迎する
4. **学習姿勢**: 間違いから学び、他者の学習を支援する

### コミュニケーション

```mermaid
flowchart LR
    A[Question] --> B{Check FAQ}
    B -->|Found| C[Self-solve]
    B -->|Not Found| D[Search Issues]
    D -->|Found| E[Comment on Issue]
    D -->|Not Found| F[Create New Issue]
    F --> G[Use Template]
    G --> H[Clear Description]
    H --> I[Wait for Response]
```

## 📊 貢献の追跡

### GitHub統計

```mermaid
pie title Contribution Types
    "Code" : 45
    "Documentation" : 25
    "Testing" : 15
    "Design" : 10
    "Community" : 5
```

### 認識プログラム

| 貢献レベル | 認識方法 | 条件 |
|------------|----------|------|
| **Contributor** | README掲載 | 1つ以上のPRマージ |
| **Regular Contributor** | Special mention | 5つ以上のPRマージ |
| **Core Contributor** | Collaborator招待 | 継続的な高品質貢献 |

## 🚀 次のステップ

### 最初の貢献

1. **[Good First Issues](https://github.com/your-repo/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22)** を確認
2. **環境構築ガイド** に従ってセットアップ
3. **小さな変更** から始める（タイポ修正など）
4. **コミュニティ** とやり取りする

### 継続的な貢献

1. **技術スキル** を向上させる
2. **他の貢献者** とコラボレーション
3. **メンタリング** を提供する
4. **新しい機能** を提案・実装する

---

**🎉 あなたの貢献を心からお待ちしています！** 質問があれば遠慮なく[Discussions](https://github.com/your-repo/discussions)で聞いてください。