# claude-work-marketplace

Claude Code 用の作業マーケットプレイス。汎用プラグインのみを収録。

## 収録プラグイン

| plugin | コマンド | 概要 |
|--------|---------|------|
| `context` | `/context:create` `/context:prime` `/context:update` | プロジェクトの永続コンテキストを `.claude/context/` に確立・更新・読込。外部依存なし |

## 追加方法

```
/plugin marketplace add shin1624/claude-work-marketplace
/plugin install context@shin1624-work
```

再起動でロードされる。更新は `/plugin marketplace update shin1624-work`。
