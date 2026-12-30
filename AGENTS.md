# Repository instructions

Shared Renovate presets for every repository in `greyrock-labs`; see [README.md](README.md). A
change here reaches all of them on their next Renovate run, without a pull request of their own.

`CLAUDE.md` is a symlink to this file.

## Changes

- Everything reaches `main` through a pull request: squash merge, branch deleted afterwards. Never
  merge past a failing or pending check; only the owner overrides one, per pull request.
- Update `README.md` in the same pull request when a change makes it stale.
- Check a preset before pushing:
  `npx --yes --package renovate -- renovate-config-validator --no-global default.json pr-labels.json`
- Kritika reviews every pull request. Ask for a new review with the comment
  `@greyrock-kritika review` only on a Renovate pull request that the check blocks; on others it
  passes anyway.
- One pull request per goal; follow-ups the owner asks for go into it while it is open. Split only
  when one part has to be live first, or a risky change should be easy to undo. Finish, test and
  review the whole diff on a branch before opening it: every push that Kritika reviews counts
  against a limited plan. Amend your own unmerged branch and push it with `--force-with-lease`.
- A finding is real if leaving it would make behavior, security or a doc wrong. Check the whole diff
  for the same problem, fix all real ones in one push, and let the review run again before merging.
  Anything else is minor: include it if a push is happening anyway, otherwise ask the owner before
  merging whether to make it now or decline it; never leave it for a later pull request. Decline a
  wrong one with the reason.
- If a problem comes back, or a fix causes a new one, stop pushing and work out why. Bring it to the
  owner if the cause is unclear or the approach would change. Also ask before pushing for a new,
  real problem that has nothing to do with the fix.
- Answer findings in one ordinary comment that does not mention the bot, never in a thread: every
  reply there starts a model run. Then resolve only the threads that are fixed or do not apply;
  resolving one dismisses its finding.
- Don't merge, relabel or push to an open Renovate pull request unless the owner says so for that one.
- `gh pr` doesn't work in cloud sessions. Use the API there:
  - open: `gh api repos/greyrock-labs/renovate-config/pulls -f title=... -f head=<branch> -f base=main -F body=@<file>`
  - merge: `gh api -X PUT repos/greyrock-labs/renovate-config/pulls/<n>/merge -f merge_method=squash`

## Credentials

These are the owner's hard rules, in every repository. This one is public.

- Never commit a credential, or print one in a log, comment or pull request.
- **Never reused.** A token, API key or other credential has exactly one app, host or purpose. A new
  consumer gets its own, unless the owner says otherwise for that case.
- **Always recorded.** The pull request that starts using a credential records its name at the
  issuer, the issuer, where it is stored and what uses it. Never the value, a hash or a prefix.
- **Never stale.** A change that leaves a credential unused also gets it revoked and removed.

## Identity

- Agents act on GitHub only as `greyrock-agent-smith`: every commit, push, pull request, comment,
  merge and read. Never as the owner, and never with the owner's `gh` login, git identity or keys.
- Commits have no `Co-Authored-By: Claude` line. GitHub would show the agent as two authors.
- Local Claude Code sessions use the wrappers in `$XDG_RUNTIME_DIR/bao-claude-code/`: `tgit` for git
  and `tgh` for `gh`. Never change the repository's or the global git config.
- Cloud sessions have no wrappers. Before the first write there, `gh api user --jq .login` must answer
  `greyrock-agent-smith`; if it answers anything else, stop.
- If that account fails, fix it or tell the owner; never fall back to the owner's.
