# agents

開発支援向けの subagent テンプレート集です。

複数の subagent を役割分担で使うことで、

- 実装前の曖昧さの削減
- 既存資産の再利用
- テスト設計の明確化
- UI品質・テスト品質の安定

を目的としています。

---

## 使い方

1. `AGENTS.md` をプロジェクトにコピー  
2. 必要な subagent を `.codex/agents/` 配下に配置  
3. AGENTS.md のフローに従って subagent を利用  

---

## 構成

現在はフロントエンド実装向けとレビュー向けの構成を提供しています。

.codex/agents/frontend/
├── design-analyst.md
├── component-scout.md
├── visual-qa-analyst.md
├── test-planner.md
├── test-maintainer.md
└── test-refactorer.md

.codex/agents/review/
├── frontend-reviewer.md
├── backend-reviewer.md
├── reliability-reviewer.md
├── qa-reviewer.md
└── review-aggregator.md

詳細は以下を参照:

- `.codex/agents/frontend/README.md`
- `.codex/agents/review/README.md`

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
