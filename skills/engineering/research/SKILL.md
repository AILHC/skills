---
name: research
description: 仅在用户明确调用时，派后台子代理调查一手资料，并在仓库中留下带引用的研究文档。
disable-model-invocation: true
---

仅在用户明确调用 `$research` 时使用本技能。

Spin up a **background agent** to do the research, so you keep working while it reads. Start it with a fresh context window.

Its job:

1. Investigate the question against **primary sources** (official docs, source code, specs, first-party APIs), not a secondary write-up of them. Follow every claim back to the source that owns it.
2. Write the findings to a single Markdown file, citing each claim's source.
3. Save it where the repo already keeps such notes; match the existing convention, and if there is none, put it somewhere sensible and say where.
