# renovate-config

Renovate configuration presets for greyrock-labs, used by the hosted
[Mend Renovate app](https://github.com/apps/renovate). A repository uses them with
`"extends": ["local>greyrock-labs/renovate-config"]`.

`default.json` turns automerge on for every update. Renovate opens a pull request and turns on
GitHub's auto-merge (squash), so GitHub merges it once the checks required by the `Main` ruleset
pass: `Kritika / Review`, and `Build Success` where the repository has CI. Kritika fails its check
on a Renovate pull request below a confidence score of 5, so only updates it judges safe merge on
their own. A repository that must hold some updates for the owner sets `automerge: false` for them
in its own config (home-ops: `.renovate/autoMerge.json5`).

Before giving the app access to another repository, turn on the `Main` ruleset there or set
`automerge: false` in its config. Without required checks nothing holds an update back.

`rebaseWhen: "conflicted"` keeps Renovate from rebasing a pull request each time `main` moves.
Branches don't have to be up to date to merge, and every rebase would start the checks and the
review again.

`pr-labels.json` adds the labels for update type and datasource; `default.json` includes it.
