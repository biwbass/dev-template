# dev-template

The starting point for new `biwbass` development repositories: code that
gets built, tested and reviewed, not infrastructure config. Pick it under
*Repository template* when creating a repo (or *Use this template* here).

It comes with:

- **`.github/workflows/llm-review.yml`**: the local LLM reviewer
  ([biwbass/llm-reviewer](https://github.com/biwbass/llm-reviewer)) on every
  PR. Comment-only until you set `verdicts: true` in it.
- **`.github/llm-review.md`**: notes for the reviewer. Fill it in, or delete
  it.

After creating a repo from this, replace this README with the repo's own.

The same workflow is offered to existing repos as an org workflow template:
Actions → New workflow → *By biwbass* → LLM review (from
[biwbass/.github](https://github.com/biwbass/.github)).
