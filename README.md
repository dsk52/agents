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
2. 必要な subagent を `.codex/subagents/` 配下に配置  
3. AGENTS.md のフローに従って subagent を利用  

---

## 構成

現在はフロントエンド向けの構成を提供しています。

.codex/subagents/frontend/
├── design-analyst.md
├── component-scout.md
├── visual-qa-analyst.md
├── test-planner.md
├── test-maintainer.md
└── test-refactorer.md

詳細は以下を参照:

- `.codex/subagents/frontend/README.md`

### Git/GitHub 操作エージェント

Codexネイティブのエージェント設定とSkillを使い、定型的なGit/GitHub操作を `git_operator` に委譲できます。

- `.codex/config.toml`
- `.codex/agents/git-operator/`
- `.agents/skills/git-github-operations/SKILL.md`

コミット時の権限エラーへの対応と許可リストの例は、[エージェントの注意点](.codex/agents/git-operator/README.md) を参照してください。

対象プロジェクトにエージェントと Skill を同じ相対パスで配置し、`.codex/config.toml` に `[agents.git_operator]` の設定を追加してください。プロジェクトを信頼済みにすると Codex がこの設定を読み込みます。`AGENTS.md` の委譲ルールも追加してください。Codex CLI/アプリと `gh` CLI が利用可能で、GitHub認証が済んでいる必要があります。ユーザー共通で使う場合は、Codex公式ドキュメントで現在のユーザー設定ディレクトリとエージェント探索方法を確認して配置してください。

利用例: 「実装完了後、変更概要とテスト結果を添えて、コミットからPR作成までを `git_operator` に委譲して」

モデル名はCodexが利用できるモデルIDを指定します。この設定の `gpt-6-luna` は候補値であり、利用環境での提供可否を確認してください。指定モデルが利用できない場合に別モデルへ黙って切り替えないようエージェント指示に定めています。

---

## AGENTS.md について

各プロジェクトには `AGENTS.md` を配置し、

- 使用する subagent
- 実行フロー
- エスカレーション（Alerts）

を定義します。

subagent の詳細な振る舞いは `.codex/subagents/` 配下を参照してください。

---

## 設計方針

- AGENTS.md は軽量に保つ（交通整理に徹する）
- 実務ロジックは subagent 側に寄せる
- 小さな改善と大きな再設計を分離する
- 並列にできるものは並列で処理する

---

このリポジトリはテンプレートとして利用し、  
各プロジェクトに合わせて調整してください。
