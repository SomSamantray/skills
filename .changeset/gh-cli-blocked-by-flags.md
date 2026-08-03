---
"mattpocock-skills": patch
---

Wire wayfinder blocked-by edges and sub-issue links with `gh` CLI flags instead of raw API calls.

The GitHub issue-tracker template's wayfinding operations now use `gh issue edit --add-blocked-by` / `gh issue create --blocked-by` (gh ≥ 2.94.0) for blocked-by edges, and `gh issue create --parent` / `gh issue edit --add-sub-issue` for sub-issue wiring. The raw blocked-by API call remains as a documented fallback on gh versions older than 2.94.0; on those versions, sub-issue wiring falls back to the task-list approach. Both paths were live-verified against the GitHub API with gh 2.97.0 and the fallback re-checked on gh 2.87.3: the flags accept plain issue numbers, dependency edges propagate asynchronously (a few seconds), and the fallback recipe is unchanged. Repos already seeded with the old template keep the previous recipe until setup is re-run.
