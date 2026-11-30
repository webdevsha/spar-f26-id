# Git hygiene — keep bots off the Contributors list

**28 Nov 2026**

GitHub's Contributors graph counts **co-authors**, not just authors. A trailer like
`Co-authored-by: Perplexity <noreply@perplexity.ai>` therefore puts a non-account on that list — which then
reads as repo access somebody has to revoke. It cannot be removed afterwards without rewriting history, so it
is cheaper never to record it.

## Install once per clone

```bash
git config core.hooksPath .githooks
```

That enables `.githooks/commit-msg`, which drops `Co-authored-by` trailers naming **perplexity**, **cto-bot**,
or any `*[bot]` identity, while leaving human co-authors alone. It never fails a commit and never empties a
message.

**Verified 28 Nov** on a message carrying four trailer kinds at once:

| Trailer | Result |
|---|---|
`Co-authored-by: Perplexity <noreply@perplexity.ai>` | removed |
`Co-authored-by: cto-bot <cto-bot@users.noreply.github.com>` | removed |
`Co-authored-by: dependabot[bot] <…>` | removed |
`Co-authored-by: Shafira Noh <nurshafiranoh@gmail.com>` | **kept** |

## Why not rewrite history instead

Two commits on `main` already carry these trailers — `7e7425e` (#49, Perplexity ×3, six commits from the tip)
and `d682262` (#10, cto-bot, 208 commits back). Removing them means **renumbering 231 commits** and
re-pointing **24 branches**, for a purely cosmetic change with no security effect (neither name ever had
collaborator access: the repo's only collaborator is `webdevsha`).

A rehearsal in a scratch clone confirmed it is possible — content tree byte-identical, trailers gone, subject
text preserved. The rewrite stays available if the graph ever matters enough to justify it.
