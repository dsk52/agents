# agents

フロントエンド開発向けの subagent テンプレート集です。

複数の subagent を役割分担で使うことで、

- 実装前の曖昧さの削減
- 既存資産の再利用
- テスト設計の明確化
- UI品質・テスト品質の安定

を目的としています。

---

## 使い方

1. `AGENTS.md` をプロジェクトにコピー  
2. 必要な agent を `.codex/agents/` 配下に配置  
3. AGENTS.md のフローに従って agent を利用  

---

## 構成

現在はフロントエンド向けの構成と、既存実装の仕様調査用構成を提供しています。

### フロントエンド用 subagent

配置先: `.codex/agents/frontend/`

- `design-analyst.md`
- `component-scout.md`
- `visual-qa-analyst.md`

詳細: [`.codex/agents/frontend/README.md`](/home/dsk52/Develop/agents/.codex/agents/frontend/README.md)

### テスト系 subagent

配置先: `.codex/agents/frontend/`

- `test-planner.md`
- `test-maintainer.md`
- `test-refactorer.md`

### 調査用 subagent

既存実装から仕様を抽出する調査は `spec-investigator` を起点にします。

- 調査対象に応じて主スキルを 1 つ選ぶ
- 必要に応じて他観点も横断確認する
- 最終出力は主スキルのフォーマットに従う

利用する調査スキル:

- `screen-spec-investigation`
- `api-spec-investigation`
- `batch-spec-investigation`
- `db-schema-spec-investigation`

調査スキルは「やり方の型」を固定するためのものです。必要なときだけ読み込み、調査観点と出力形式を揃えます。

---

## AGENTS.md について

各プロジェクトには `AGENTS.md` を配置し、

- 使用する subagent
- 実行フロー
- エスカレーション（Alerts）

を定義します。

subagent の詳細な振る舞いは `.codex/agents/` 配下を参照してください。

---

## 設計方針

- AGENTS.md は軽量に保つ（交通整理に徹する）
- 実務ロジックは subagent 側に寄せる
- 小さな改善と大きな再設計を分離する
- 並列にできるものは並列で処理する

---

このリポジトリはテンプレートとして利用し、  
各プロジェクトに合わせて調整してください。
