# context plugin

プロジェクトの永続コンテキストを `.claude/context/` に確立・更新・読込するプラグイン。長いセッションをまたいでプロジェクト理解を持続させる CCPM スタイルの context management を提供する。

## コマンド

| コマンド | 役割 |
|---------|------|
| `/context:create` | プロジェクトを分析し、9 種のベースライン context ファイル（progress / project-structure / tech-context / system-patterns / product-context / project-brief / project-overview / project-vision / project-style-guide）を `.claude/context/` に生成する。既存ファイルがある場合は上書き確認。 |
| `/context:update` | git 差分・依存変更・Issue 状況を検出し、変化のあったファイルだけを surgical に更新する。セッション終了時に実行。 |
| `/context:prime` | context ファイルを優先度順（Essential → Current State → Deep Context）に読み込み、新規セッションにプロジェクト理解をロードする。 |

## 推奨フロー

1. プロジェクト初回: `/context:create` でベースライン確立
2. 新規セッション開始時: `/context:prime` でロード
3. セッション終了時: `/context:update` で最新化

## 同梱リソース

- `rules/datetime.md` — context ファイルの frontmatter に**実時刻**を刻むためのルール。`create` / `update` が `${CLAUDE_PLUGIN_ROOT}/rules/datetime.md` として参照する。

## インストール

```
/plugin marketplace add shin1624/my-plugins
/plugin install context@shin1624-personal
```

## 出力先

すべて CWD 配下の `.claude/context/*.md`。各ファイルは以下の frontmatter を持つ:

```yaml
---
created: 2026-06-03T04:30:00Z
last_updated: 2026-06-03T04:30:00Z
version: 1.0
author: Claude Code PM System
---
```
