# Git/GitHub 操作エージェントの注意点

`git_operator` は [git-operator.toml](git-operator.toml) で定義し、[プロジェクト設定](../../config.toml) で登録します。[Git/GitHub 操作用 Skill](../../../.agents/skills/git-github-operations/SKILL.md) に従い、コミットや push には `git`、PR の作成・更新や CI の確認には `gh` を使います。

## コミット時の権限

`workspace-write` でも、実行環境によっては `.git` が読み取り専用になり、`git commit -m` が `.git/index.lock` を作れずに失敗します。この場合、エージェントはコマンド実行時に `sandbox_permissions = "require_escalated"` と理由を指定し、同じコマンドを一度だけ再実行します。承認が拒否された場合や再実行に失敗した場合は、親エージェントに報告します。

## 許可リストの例

ローカルの Codex で `git commit -m` の再実行を確認なしで許可したい場合は、`~/.codex/rules/git.rules` に次のルールを追加し、Codex を再起動します。

```python
prefix_rule(
    pattern = ["git", "commit", "-m"],
    decision = "allow",
)
```

この設定は、環境のポリシーが許す範囲で、引数が `git commit -m` から始まるコマンドをサンドボックス外で実行できるようにします。ユーザー共通の設定として有効になるため、このリポジトリ以外でも同じ接頭辞に一致します。ルールに一致しない場合は、実行環境の承認ポリシーに従います。

詳細は [Codex の Rules 仕様](https://learn.chatgpt.com/docs/agent-configuration/rules) を参照してください。
