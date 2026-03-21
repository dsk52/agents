# Frontend Subagents Overview

フロントエンド開発における subagent の役割と関係性を整理したドキュメントです。

## 全体像

本構成は大きく2つの系統に分かれます。

### 1. デザイン・実装前整理系
- Design Analyst
- Component Scout
- Visual QA Analyst

### 2. テスト系
- Frontend Test Planner
- Frontend Test Maintainer
- Frontend Test Refactorer

---

## デザイン・実装前整理系

### Design Analyst
役割:
- Figmaなどのデザインから実装要件を抽出する
- UI構造・余白・状態・レスポンシブを整理する

位置付け:
- 実装の前段
- 要件の曖昧さを減らす役

---

### Component Scout
役割:
- 既存コンポーネントの再利用候補を探す
- 新規作成を減らす

位置付け:
- 実装方針決定の補助

---

### Visual QA Analyst
役割:
- 実装後のUIをPlaywrightで検証
- デザインとの差分を報告

位置付け:
- 実装後の品質確認

---

## テスト系

### Frontend Test Planner
役割:
- 今回の変更に対するテスト戦略を設計する
- どのレイヤーで何を担保するか決める
- Alertsでエスカレーション判断を出す

位置付け:
- 実装前〜実装中

---

### Frontend Test Maintainer
役割:
- テスト追加をしやすくするための最小改善
- 小さな重複や構造の詰まりを解消

位置付け:
- 実装中
- 「流れを止めずに整える」

---

### Frontend Test Refactorer
役割:
- テスト構造の再設計
- 責務分離やディレクトリ整理
- 長期的な保守性改善

位置付け:
- 別PR前提
- 「流れを止めて作り直す」

---

## 連携フロー（推奨）

1. Design Analyst
2. Component Scout
3. Frontend Test Planner
4. 実装（Main Agent）
5. 必要に応じて Test Maintainer
6. Visual QA Analyst
7. 必要に応じて Test Refactorer（別PR）

---

## Alertsの扱い

Test Plannerは以下を返します。

- none
- review-needed
- maintainer-needed
- refactorer-needed

これをもとに
- そのまま進める
- Maintainerを呼ぶ
- Refactorerを別PRで起こす
を判断します。

---

## 設計思想

- 読み取り・整理は並列化する
- 書き込みは最小限に制御する
- 小さな改善と大きな再設計を分離する
- エスカレーションで人間判断を残す

---

この構成により、
- 手戻りの削減
- テストの品質向上
- テスト資産の健全性維持

を同時に実現することを狙っています。
