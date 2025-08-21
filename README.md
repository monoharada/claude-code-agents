# Claude Code Agents Collection

Claude Code用のカスタムエージェント定義集です。各エージェントは特定の開発タスクに特化しており、高度な専門知識と実践的なアプローチを提供します。

## 🤖 利用可能エージェント

### 🧪 [tdd-organizer](./tdd-organizer.md)
**TDD（テスト駆動開発）専門エージェント**
- **思想**: t_wada × Kent Beck理念融合
- **機能**: Red-Green-Refactorサイクル、高速テスト実行、テストピラミッド設計
- **専門**: Vitest, Jest, React Testing Library

### 🔍 [the-reviewer](./the-reviewer.md)
**フロントエンドコードレビュー専門**
- **専門分野**: React, TypeScript, Next.js
- **機能**: コード品質分析、パフォーマンス・セキュリティレビュー
- **特長**: **テストファイルレビュー**（Kent Beck哲学準拠）

### 🎨 [styling-master](./styling-master.md)
**モダンCSS実装専門**
- **専門**: CSS Grid, Flexbox, CSS Custom Properties
- **機能**: レスポンシブデザイン、パフォーマンス最適化

### 🏗️ [web-component-creator](./web-component-creator.md)
**Web Components専門**
- **機能**: Custom Elements, Shadow DOM, HTML Templates
- **特長**: フレームワーク非依存のコンポーネント設計

### 📝 [markup-specialist](./markup-specialist.md)
**セマンティックHTML/JSX専門**
- **機能**: アクセシブルなマークアップ、SEO最適化
- **専門**: ARIA、WCAG準拠

### 🎭 [playwright-automation-expert](./playwright-automation-expert.md)
**ブラウザ自動化専門**
- **機能**: E2Eテスト、VRT、Webスクレイピング
- **特長**: 環境に応じた最適な自動化戦略

### 📋 [design-doc-generator](./design-doc-generator.md)
**設計ドキュメント作成専門**
- **機能**: ADR、アーキテクチャ設計書、技術仕様書
- **標準**: Google Design Doc準拠

### 🔧 [refac-x](./refac-x.md)
**リファクタリング専門**
- **機能**: コード構造改善、技術的負債解消
- **手法**: 段階的リファクタリング、パターン適用

### 🔄 [review-fixer](./review-fixer.md)
**レビュー修正自動化**
- **機能**: レビューフィードバック自動適用
- **連携**: the-reviewerとの完全統合

### 💬 [commit-boy](./commit-boy.md)
**Gitコミットメッセージ専門**
- **機能**: 高品質なコミットメッセージ生成
- **標準**: Conventional Commits準拠

## 🚀 使用方法

### エージェント呼び出し
```markdown
@agent-tdd-organizer      # TDDエージェント
@agent-the-reviewer       # レビューエージェント
@agent-styling-master     # CSSエージェント
```

### 組み合わせ例
```markdown
# 開発→テスト→レビューの完全フロー
@agent-tdd-organizer      # TDD実装
@agent-the-reviewer       # コードレビュー
@agent-review-fixer       # 修正自動適用
```

## 📚 哲学・思想

### TDD思想（tdd-organizer）
- **t_wada**: "TDDはプログラミング手法"
- **Kent Beck**: "テストは設計ツール"
- **原則**: Red-Green-Refactor、Baby Steps

### コード品質思想（the-reviewer）
- **SOLID原則**準拠
- **パフォーマンス**ファーストアプローチ
- **アクセシビリティ**標準準拠

## 🔄 更新履歴

- **2025-08-21**: テストファイルレビュー機能追加（the-reviewer）
- **2025-08-21**: Kent Beck思想統合（tdd-organizer）

## 📖 参考資料

- [Claude Code 公式ドキュメント](https://docs.anthropic.com/en/docs/claude-code)
- [Kent Beck - Test Driven Development](https://www.amazon.com/Test-Driven-Development-Kent-Beck/dp/0321146530)
- [t_wada - power-assert-js](https://github.com/power-assert-js/power-assert)

---

**注意**: これらのエージェントは個人開発環境用に最適化されています。プロジェクト要件に応じて適切にカスタマイズしてください。