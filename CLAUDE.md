# CLAUDE.md

Project conventions, the build and CI gate, model-facing guidance, and
review expectations live in [AGENTS.md](AGENTS.md). Everything below is
specific to the Claude Code operator experience on this repo.

## Commit Signing

The SessionStart hook configures repo-local signing automatically each
session using Claude's dedicated key (see `~/.claude/CLAUDE.md` for
identity details). Verify signing is active before your first commit:

```bash
git config commit.gpgsign   # should return true
```

## Review Threads

After a round of review fixes, request re-review so the reviewer knows
the ball is back in their court. Resolve a thread from the CLI with:

```bash
gh api graphql -f query='mutation { resolveReviewThread(input: {threadId: "THREAD_ID"}) { thread { isResolved } } }'
```
