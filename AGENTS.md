# AGENTS.md

このリポジトリでは、フロントエンド開発において subagent を役割分担で利用します。

## 基本方針

- 読み取り・整理は subagent に任せる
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
- Git Operator（Git/GitHub操作を依頼された場合）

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

## Alerts の扱い

- `none` → そのまま進める
- `review-needed` → 軽く確認して進める
- `maintainer-needed` → Maintainer を呼ぶ
- `refactorer-needed` → 別PRで対応

## Git/GitHub操作の委譲

- コミット・push・PR作成/更新、ラベル・レビュアー設定、CI状態確認は `git_operator` にまとめて委譲する。
- 作業ディレクトリ、対象ブランチ、対象ファイル、操作範囲、変更概要、テスト結果を渡す。PR操作ではbase・head・draftも指定する。
- 単発の読み取り専用Git確認はメインエージェントで行ってよい。
- 設計、実装、レビュー、CI失敗原因の調査・修正はメインエージェントが担当する。
- 委譲中は同じ作業ツリーへのGit書き込み操作を行わない。
- サブエージェントを利用できない場合は理由を報告し、通常の承認・権限手順に従う。
