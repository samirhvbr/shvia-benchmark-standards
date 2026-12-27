# Maintenance runbook — SHVIA Benchmark

> **Status:** `ACTIVE` · Document maintenance and publication only.

## 1. Requirements

Read the Markdown files in a browser or text editor. Maintainers use Git,
Bash, standard Unix utilities and Python 3 for local checks. The release
helper also requires an authenticated GitHub CLI. Readers need no account,
model or virtual machine to follow the worked example.

## 2. Checkout

```bash
git clone https://github.com/samirhvbr/shvia-benchmark-standards.git
cd shvia-benchmark-standards
git config core.hooksPath tools/git-hooks
git status --short --branch
```

On an existing clean `master`, run `git pull --ff-only` before editing.
Read the [queue](../.continue/README.md) and [decisions](decisions.md).
Preserve other contributors' work if there are local changes.

## 3. Document checks

1. Read the status, date, revision, contents and history of each proposal.
   Compare the article identifiers with the final Handbook matrix. Each
   obligation needs an accountable role, evidence and a failure outcome.
2. Check every relative path and heading fragment, then examine the primary
   sources. Record any access limits. Verify numeric examples from individual
   records, including interrupted and excluded attempts.
3. Trace an in-house product, a discontinued service, a post-publication error
   and a conflicting reproduction through both texts. Record gaps and resolve
   contradictions. This editorial check confers no independent review.
4. Inspect `git status --short`, `git diff --cached` and run
   `git diff --cached --check`. Verify each changelog heading against the
   corresponding commit subject and check the whole delivery again before push.

## 4. Publication

Check §§5–7 before pushing one new version to `master`. For an empty remote,
verify that there are no refs. The release helper needs a remote default
commit and can first check releases after the initial push. The workflow is
limited to repository publication. Leave `CI_RUNNER` unset here.

Check that `git rev-parse HEAD` matches the remote branch and the unprefixed
tag. Verify the release title, body, publication state, Latest badge, public
file contents and draft status. If the workflow is unavailable, inspect
`./tools/release.sh --dry-run` before using `./tools/release.sh`. Stop on
a conflicting tag or rejected push. Preserve existing history.

## 5. The git hooks

Once per clone — yours, and every collaborator's:

```bash
git config core.hooksPath tools/git-hooks
```

Check the hook directly, without creating commits. Run from the repository
root, outside a merge, with the hook's escape variable unset. `version.md` must
already be in the index; stage it during initial bootstrap. The accepted subject
uses that indexed version, including when a different version is unstaged.

```bash
(
  set -euo pipefail
  hook_version="$(git show :version.md | grep -oE '[0-9]+\.[0-9]+\.[0-9]+' | sed -n '1p')"
  test -n "$hook_version"
  hook_other_version=0.0.0
  if [ "$hook_version" = "$hook_other_version" ]; then hook_other_version=0.0.1; fi
  hook_message="$(mktemp)"
  trap 'rm -f "$hook_message"' EXIT

  printf '%s\n' 'feat: a hook validation subject' > "$hook_message"
  if bash tools/git-hooks/commit-msg "$hook_message"; then
    echo 'ERROR: the hook accepted a Conventional Commits prefix' >&2
    exit 1
  fi
  printf '%s - a hook validation subject\n' "$hook_other_version" > "$hook_message"
  if bash tools/git-hooks/commit-msg "$hook_message"; then
    echo 'ERROR: the hook accepted a version absent from the index' >&2
    exit 1
  fi
  printf '%s - a hook validation subject\n' "$hook_version" > "$hook_message"
  bash tools/git-hooks/commit-msg "$hook_message"
  echo 'commit-msg: expected rejection and acceptance checks passed; no commit created'
)
```

The escape variable in both hooks is `SHVIA_BENCHMARK_STANDARDS_NO_HOOK`.
Rules: [versioning.md](versioning.md).

## 6. Public release checks

Review the full range of commits before publication.

- [ ] `git log -p | grep -iE 'password|secret|token|api[_-]?key'` — scan the
      **history**, not just the working tree. A secret removed from HEAD is
      still in every clone.
- [ ] Any secret ever committed has been **rotated**, not merely deleted.
- [ ] No internal hostname, private IP range or infrastructure path that should
      not be public. The verbatim CICD-RULE is a deliberate public exception under
      [repodocs ADR-030](https://github.com/samirhvbr/repodocs/blob/master/docs/decisions.md).
- [ ] `LICENSE` is present and `NOTICE` agrees with it about the license and the
      copyright holder.
- [ ] `SECURITY.md` names a reporting address that is actually monitored.
- [ ] Every prescriptive document declares its status; nothing reads as current
      while describing something abandoned.
- [ ] `.continue/` holds no finished item or detailed record of work that already
      exists. Specifications of unbuilt work stay there, at any length.
- [ ] `README.md` is in English and describes what the project **is**, not what
      it was going to be.
- [ ] No placeholder left over from the skeleton:
      `grep -rn '<[A-Z_]\+>' . --exclude-dir=.git`

## 7. Verifying the repository still conforms

```bash
# the twins are identical below the H1
diff <(tail -n +2 CLAUDE.md) <(tail -n +2 AGENTS.md)

# version.md is a bare X.Y.Z
grep -qE '^[0-9]+\.[0-9]+\.[0-9]+$' version.md && echo ok

# settings.json parses
python3 -m json.tool .claude/settings.json > /dev/null && echo ok

# every version in history has a tag and a Release (prints what is missing)
./tools/release.sh --backfill --dry-run
```

Any difference below the first heading fails the twin check. Also verify
`LICENSE` against the recorded [repodocs revision](repodocs.md), `NOTICE`,
`CODEOWNERS`, executable modes, full SHA pins and the unmodified permission
profile. Confirm the absence of any model selection or extra workflows.
