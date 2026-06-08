# DateTime Rule

context ファイルの frontmatter (`created` / `last_updated`) には、**必ず実時刻**を使う。プレースホルダや推測した日付を書いてはいけない。

## 現在時刻の取得

ISO 8601 (UTC) で取得する:

```bash
date -u +"%Y-%m-%dT%H:%M:%SZ"
```

例: `2026-06-03T04:30:00Z`

## ルール

- **常にコマンドで取得した実時刻を使う** — LLM の記憶や推測で日付を書かない。
- `created` はファイル初回生成時の時刻。以降の更新で**変更しない**。
- `last_updated` は内容を実際に変更したときだけ更新する。変更がなければ据え置く（タイムスタンプの正確性を保つ）。
- 相対表現（"昨日"、"先週"）は使わず、絶対日時に変換して記録する。
- タイムゾーンは UTC (`Z` suffix) に統一する。

## frontmatter テンプレート

```yaml
---
created: 2026-06-03T04:30:00Z
last_updated: 2026-06-03T04:30:00Z
version: 1.0
author: Claude Code PM System
---
```
