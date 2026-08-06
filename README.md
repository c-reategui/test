# test

Sandbox repo for trying out GitHub's auto-merge.

## How auto-merge is wired here

1. `Settings > General > Pull Requests > Allow auto-merge` is enabled.
2. A ruleset on `main` requires the `ci` status check to pass.
3. `.github/workflows/ci.yml` runs on every pull request and sleeps for a
   minute before passing, which leaves a window to enable auto-merge while
   the check is still pending.

With those in place, a PR can be queued with `gh pr merge --auto --squash`
and GitHub merges it on its own as soon as `ci` goes green.

## Change under test

This line was added by the auto-merge trial PR.

Someone else pushed this to main after PR A was armed.
