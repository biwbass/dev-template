# dev-template

The starting point for new `biwbass` development repositories: code that
gets built, tested and reviewed, not infrastructure config. Pick it under
*Repository template* when creating a repo (or *Use this template* here).

It comes with:

- **`.github/workflows/llm-review.yml`**: the local LLM reviewer
  ([biwbass/llm-reviewer](https://github.com/biwbass/llm-reviewer)) on every
  PR, with verdicts on: it may approve or request changes, and it posts an
  `LLM review` check. To make that check gate `main`, add the repo's ruleset
  by hand (the Free plan has no org-wide rulesets).
- **`.github/llm-review.md`**: notes for the reviewer. Fill it in, or delete
  it.

After creating a repo from this, replace this README with the repo's own.

The same workflow is offered to existing repos as an org workflow template:
Actions → New workflow → *By biwbass* → LLM review (from
[biwbass/.github](https://github.com/biwbass/.github)).
