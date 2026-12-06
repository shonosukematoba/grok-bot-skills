---
name: pr-added-path-overlap
description: >-
  Use this first when verifying a batch of open PRs against one base branch:
  find paths that two or more open PRs each newly add (add/add conflicts, where
  the later merge silently replaces the other's file) and pick an owner before
  any build or screenshot proof.
---
# PR added-path overlap

Two PRs that each create the same new file do not show a merge conflict until one lands; the second can quietly replace the first's content. Check this before spending build or device time on proof.

## When

- First step of verifying open PRs against a shared base (release or main).
- Before handing PRs to a build/screenshot proof step.
- When two lanes add helper scripts, tests, fixtures, or shared components around the same time.

## Steps

1. Pick the repo and the one shared base branch every PR targets.
2. For each open PR, compare base...head and collect files with status `added` or `renamed` (the new path). Warn when a compare returns 300+ files (GitHub truncates the list).
3. Group by path. Keep only paths added by 2+ PRs.
4. For each such pair, check whether one PR's head contains the other's (compare A...B status `ahead` or `identical`). That means stacked, which is fine. If neither contains the other, mark it `independent (add/add conflict)`.
5. For every independent overlap: name one owner PR for the file, and have the other PR rebase onto it or drop its copy. Do not send either PR to proof until this is settled.
6. Report one line per independent overlap: path, PRs, chosen owner, action. Stacked overlaps get one summary line. If none, say "no independent add/add overlap (base X)".

## Reference script (bash + gh + jq)

```bash
#!/usr/bin/env bash
# Usage: pr-added-path-overlap.sh <owner/repo> <base>
set -euo pipefail
repo="$1"; base="$2"
work="$(mktemp -d)"; trap 'rm -rf "$work"' EXIT
gh pr list -R "$repo" --state open --limit 200 --json number,headRefOid -q '.[]|"\(.number) \(.headRefOid)"' > "$work/prs"
: > "$work/added"
while read -r num sha; do
  json="$(gh api "repos/$repo/compare/$base...$sha")"
  [ "$(jq '.files|length' <<<"$json")" -ge 300 ] && echo "warn: #$num compare truncated" >&2
  jq -r --arg n "$num" '.files[]|select(.status=="added" or .status=="renamed")|"\(.filename)\t\($n)"' <<<"$json" >> "$work/added"
done < "$work/prs"
sha_of() { awk -v n="$1" '$1==n{print $2}' "$work/prs"; }
contains() { local st; st="$(gh api "repos/$repo/compare/$(sha_of "$2")...$(sha_of "$1")" -q .status)"; [ "$st" = ahead ] || [ "$st" = identical ]; }
sort "$work/added" | awk -F'\t' '{p[$1]=p[$1]" #"$2; c[$1]++} END{for(k in p) if(c[k]>1) print k"\t"substr(p[k],2)}' | sort > "$work/overlap"
[ -s "$work/overlap" ] || { echo "no added path is shared by two open PRs (base $base)"; exit 0; }
while IFS=$'\t' read -r path prs; do
  set -- $prs; rel=""
  for a in "$@"; do for b in "$@"; do [ "$a" = "$b" ] && continue
    contains "${a#\#}" "${b#\#}" && rel="$rel $a-stacks-on-$b"; done; done
  echo -e "$path\t$prs\t${rel:- independent (add/add conflict)}"
done < "$work/overlap"
```

The script makes one compare call per PR plus one per overlapping pair, so it is slow on big batches (~15 min for ~40 PRs). To speed up, cache each PR's added-path list keyed by head SHA and only recompute PRs whose head changed.

## Don't

- Don't treat stacked overlaps as conflicts.
- Don't resolve the overlap by editing code yourself if you are a coordinator; assign it to the PR owner.
