# Handoff — 2026-12-03

- **Submitted:** Posts 00563 and 00564, commit `86228db`, fork branch `add-first-home-age`. [Upstream PR #1](https://github.com/almartin82/weird-charts/pull/1)
- **Verified:** Both source PNGs decoded. Hugo 0.111.3 produced both posts and their tag and contributor feeds. The model-number post explains the satire.
- **Skill:** Codex discovers `add-post` through a repository symlink to the Claude Code skill. The validator passed and `skills/list` returned one enabled skill.
- **Next check:** Run `gh pr view 1 -R almartin82/weird-charts --json state,mergedAt,mergeCommit`. If it merged, check the Pages run for the merge commit. Open the two published posts and check their chart and credit.
