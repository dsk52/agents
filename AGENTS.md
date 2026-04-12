# AGENTS.md

このリポジトリでは、フロントエンド開発において subagent を役割分担で利用します。

## 基本方針

- Figmaからのデザインの読み取り・整理は subagent に任せる
- 実装はメインエージェントが主導する
- 大きな変更は分離する（特にテストリファクタ）
- 判断が必要な場合はエスカレーションする

## 利用する Subagents

- Design Analyst
- Component Scout
- Frontend Test Planner
- Frontend Test Maintainer
- Frontend Test Refactorer
- Visual QA Analyst

## 推奨フロー

### 1. 事前整理（並列）
- Design Analyst
- Component Scout
- Frontend Test Planner

### 2. 実装
- Main Agent

### 3. 品質確認（必要に応じて）
- Frontend Test Maintainer
- Visual QA Analyst

### 4. 構造改善（別PR）
- Frontend Test Refactorer

## Alerts

Frontend Test Planner は必ず Alerts を返す。

- `none`
- `review-needed`
- `maintainer-needed`
- `refactorer-needed`

### Alerts の扱い

- `none` → そのまま進める
- `review-needed` → 軽く確認して進める
- `maintainer-needed` → Maintainer を呼ぶ
- `refactorer-needed` → 別PRで対応

## 既存実装の調査・調査方針

- 既存実装から仕様を読み解くタスクでは、まず `spec-investigator` サブエージェントに調査を委譲する
- `spec-investigator` は調査対象に応じて主となるスキルを選択して利用する
- スキルは調査観点・チェックリスト・出力形式を統一するために使う
- 推測ではなく根拠ベースで記述する
- 確定情報と未確認事項を明確に分ける

### 出力方針

- Markdown形式で整理する
- 根拠となるファイル・関数・コンポーネント・定義を必ず記載する
- 画面/API/状態/権限/データ構造の観点を必要に応じて横断確認する
