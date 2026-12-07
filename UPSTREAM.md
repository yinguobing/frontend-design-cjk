# Upstream

This skill tracks Anthropic's `frontend-design` skill, with CJK typography and
Chinese-interface writing added locally.

- Source: https://github.com/anthropics/skills
- Path: `skills/frontend-design/SKILL.md` (Apache 2.0, see LICENSE.txt)
- Baseline: `41bbe19` — 2026-09-03, "Update frontend-design skill to avoid generic design defaults"
- Synced: 2026-12-07

## Checking for a newer upstream

```sh
git clone --filter=blob:none --no-checkout https://github.com/anthropics/skills /tmp/anthropics-skills
cd /tmp/anthropics-skills
git log --format='%h %ad %s' --date=short -- skills/frontend-design/SKILL.md | head
git show <sha>:skills/frontend-design/SKILL.md > /tmp/upstream-SKILL.md
diff -u /tmp/upstream-SKILL.md ~/.dsh/skills/frontend-design-cjk/SKILL.md
```

## Local-only deltas (keep these when re-syncing)

- `### CJK typography (Chinese, Japanese, Korean)` — the whole section, including
  character-counted line length and the font-loading rules.
- `### Writing for Chinese interfaces` — the whole section.
- The CJK generics sentence in the calibration paragraph ("These are Western
  typographic defaults — for CJK designs, AI tends to default to ...").
- The CJK type-role clause in the plan's `Type:` bullet (Song / Hei / Kai / Fangsong).
- `name: frontend-design-cjk` in the front matter.
