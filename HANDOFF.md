# Handoff — 2026-12-03

- **Submitted:** Posts 00563–00566, head commit `95fe5f2`, fork branch `add-first-home-age`. [Upstream PR #1](https://github.com/almartin82/weird-charts/pull/1)
- **Verified:** Both source PNGs decoded. Hugo 0.111.3 produced both posts and their tag and contributor feeds. The model-number post explains the satire. For 00565, the Reddit JPEG decoded and Hugo generated the post and its feeds. The citation points to the Reddit reply. For 00566, the Reddit PNG decoded and Hugo generated the post and its feeds.
- **Skill:** Codex discovers `add-post` through a repository symlink to the Claude Code skill. The validator passed and `skills/list` returned one enabled skill.
- **Next check:** Run `gh pr view 1 -R almartin82/weird-charts --json state,mergedAt,mergeCommit`. If it merged, check the Pages run for the merge commit. Open the four published posts and check their chart and credit.

- **December 3 batch:** Added Berkshire returns, measured heights and the Einstein timeline as posts 00567–00569 at `0511bab`. All three original PNGs decoded. Hugo 0.111.3 generated the post pages, author credits and tag and contributor feeds. [Upstream PR #1](https://github.com/almartin82/weird-charts/pull/1) is open with all seven files. Reuse the clean `.worktrees/submissions` worktree for future additions to that branch.
