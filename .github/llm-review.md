# Notes for the LLM reviewer

The reviewer ([biwbass/llm-reviewer](https://github.com/biwbass/llm-reviewer))
reads this file from the base branch, along with `CLAUDE.md` and `AGENTS.md`
if they exist. Fill it in with what a reviewer can't see in a diff, and
delete anything that doesn't apply.

## How this repo works

- What the repo is for, and how a change reaches where it runs.
- Conventions that look odd in isolation but are deliberate.

## The reviewer's own workflow

- `.github/workflows/llm-review.yml` calls a reusable workflow in
  `biwbass/llm-reviewer`, which isn't in this repo.
- It needs no `secrets:` block: the router key is in the
  runner's environment, and the review App's key comes from OpenBao at run
  time, for which the caller grants `id-token: write`.
- It already skips drafts and PRs from forks.

## What's worth a comment

- A secret, key or token committed in any form.
- Bugs, broken error handling, and changes that contradict the PR's own
  description.
