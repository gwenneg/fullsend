---
title: "110. Apply a central manifest to repositories that opt in"
status: Accepted
relates_to:
  - agent-infrastructure
  - governance
  - security-threat-model
topics:
  - installation
  - repos
  - mint
  - least-privilege
---

# 110. Apply a central manifest to repositories that opt in

Date: 2026-12-14

Amends: [ADR 0101](0101-apply-repos-yaml-on-merge-under-a-mint-installer-role.md)

## Status

Accepted

## Context

[ADR 0101](0101-apply-repos-yaml-on-merge-under-a-mint-installer-role.md)
applies `repos.yaml` after a merge, with a token from the mint `installer`
role. The token is only for the calling repository, so a merge in one
repository cannot change another. As a result, a central manifest repository
cannot apply to other repositories. ADR 0101 is decided but not implemented.

Some fleets keep the manifest of many repositories in one repository, so they
share one `defaults` block and one pull request changes all of them.
`fullsend-ai/.fullsend` keeps one manifest, `konflux-ci/.fullsend` keeps one
for each team, and
[#10013](https://github.com/fullsend-ai/fullsend/issues/10013) describes
another fleet with several manifests. These fleets apply their manifests with
a GitHub App private key in a repository secret or a deployment environment,
or by hand. ADR 0101 gives them no path to the mint, and
[ADR 0029](0029-central-token-mint-secretless-fullsend.md) aims to keep App
private keys only in the mint.

A repository can already let another repository get tokens for it by listing
it in its repo-level `FULLSEND_FOREIGN_<ROLE>_REPOS` variable
([ADR 0083](0083-repo-level-foreign-allow-list.md)). ADR 0101 refuses these
grants for `installer`. This ADR lifts that refusal, and the limit of ADR 0101
to the calling repository, for the repo-level variable and for repositories of
the same org.

## Options

- **Keep ADR 0101 unchanged.** A central fleet keeps an App private key
  outside the mint, or applies its manifests by hand.
- **Split the central manifest into one `repos.yaml` in each repository.** The
  fleet loses its shared `defaults` block, and one change needs a pull request
  in each repository.
- **Use the repo-level variable of ADR 0083 for `installer`.** A target
  repository opts in as for the other roles. Its risks are listed in
  [Scope and accepted exposure](#scope-and-accepted-exposure), and
  [#10380](https://github.com/fullsend-ai/fullsend/issues/10380) tracks the
  main one for all roles. This ADR chooses this option.
- **An opt-in file in each target repository, under the code owners rule and
  the branch protection of ADR 0101.** Only a reviewed merge in the target
  repository grants access, the `installer` token cannot change the file
  without one, and the file can name the central repository by its ID.
  [Experiment 0033](https://github.com/fullsend-ai/experiments/pull/75) found
  that this rule stops the `installer` App for `repos.yaml` (ADR 0101,
  Consequences). But `installer` would grant access differently from every
  other role, its token could still write the variables of the other roles
  (#10380), and each target repository would need one more reviewed merge.
  This is the alternative if the project does not accept the risks of the
  variable, ideally with a fix of #10380 for all roles.

## Decision

We let a central repository apply its `repos.yaml` to each repository of its
org (a target) that names it in its repo-level
`FULLSEND_FOREIGN_INSTALLER_REPOS` variable. A fleet with a central manifest
can then apply through the mint, with the grant that the other roles use.

- **One manifest for each central repository.** The central repository applies
  only its own `repos.yaml`, with the managed workflow of ADR 0101. This file
  lists the central repository and its targets.
- **The opt-in is the repo-level variable of ADR 0083.** For `installer`, the
  mint accepts the variable of a target only when it holds exactly one entry,
  and that entry names another repository (`org/repo`) of the same org. It
  refuses any other value, such as a second entry, or a bare org that would
  let every repository of the org get the token. The mint does not use the
  org-level variable of
  [ADR 0060](0060-cross-org-mint-authorization-via-org-variables.md), which
  grants installation-wide tokens. After an admin removes the entry, the mint
  stops issuing tokens once its cache expires.
- **For `write`, the target is protected as ADR 0101 requires, on every
  path.** Its rule is the rule of ADR 0101, and every path has an owner that
  GitHub enforces, so each pull request needs the approval of a code owner,
  which an App approval does not give
  ([Experiment 0033](https://github.com/fullsend-ai/experiments/pull/75)).
  GitHub enforces the owner of a path when, in the code owners file that
  GitHub uses, the last line that matches the path names an owner, no later
  line removes the owner of a path under it, and the code owners errors API
  reports no error for these lines. Before each `installer`/`write` token for
  a target, the verifier of ADR 0101 checks the rule and these owners on the
  target. It also checks the owners of `repos.yaml`, its local presets, the
  workflow directory and each code owners file in the central repository,
  because a merge there changes every target, and it refuses a local preset
  that is a symlink. For `read`, the variable is enough: a `read` token cannot
  change the repository.
- **The mint limits who gets a token for a target.** Each token is for one
  repository, and a `write` request from the central repository must pass the
  `installer`/`write` policy of ADR 0101. For a target, the mint gives `read`
  only to the reusable dry-run and status workflows, and `write` only to the
  reusable apply workflow, from `fullsend-ai/fullsend` at a release commit
  (the commit of a `vX.Y.Z` tag). These workflows run only the CLI and the
  actions of their own commit. They read the manifest as data and run nothing
  from the checkout of the central repository, such as `.defaults/`. So the
  author of a pull request
  ([ADR 0164](0164-run-the-shim-on-pull-request-for-same-repo-prs.md),
  [#10320](https://github.com/fullsend-ai/fullsend/issues/10320)) and the
  central repository choose only which release holds the token of a target.
- **The managed workflow of ADR 0101 runs in the central repository.** For
  each repository in `repos.yaml`, it requests a token for that repository,
  then runs the dry run, the apply or the status check. A glob entry (`org/*`)
  applies only to the central repository, because no token that the workflow
  holds can list the private repositories of the org. The dry run and `repos
  status` report each skipped glob entry. Install delivers scaffold changes to
  a target as a pull request. When the mint refuses a repository, the dry run
  and `repos status` report it, and apply fails for that repository only.
- **A target does not apply itself.** While the
  `FULLSEND_FOREIGN_INSTALLER_REPOS` variable of a repository is not empty,
  the mint refuses its `installer`/`write` request for itself. Install adds
  the managed caller only to the central repository. When a repository opts
  in, a person moves its entry, with its `trace_context`, to the central
  `repos.yaml`, then removes its own managed caller and `repos.yaml`. Until
  then, its dry run and `repos status` say that a central repository applies
  it, and open no drift issue.

Without the variable, a repository applies itself as under ADR 0101. The mint
reads the variable on each such request, and fails closed when the read fails.
The mint gives no token for a target until the verifier of ADR 0101 exists and
an experiment confirms these checks across two repositories.

## Scope and accepted exposure

- **An unreviewed grant.** An admin of the target sets the variable without a
  pull request or a code owner review, as for the other roles today (ADR
  0083).
- **The token can change its own grant.** An `installer`/`write` token has
  Variables write on the target. If the token leaks, it can replace the entry
  with another repository of the org, or restore an entry that an admin
  removed, and the change outlives the token. The new repository must still
  pass the `installer`/`write` policy of ADR 0101 and of this ADR: the
  reusable apply workflow at a release commit, a push to its default branch
  and its own branch protection. Any admin of a repository of the org can set
  that up. The same token can also write the foreign-grant variables of the
  other roles of the target
  ([#10380](https://github.com/fullsend-ai/fullsend/issues/10380)).
- **Environment secrets.** A leaked `installer`/`write` token can push a
  workflow on a new branch or tag, which reads the secrets of each environment
  that only a branch or tag name protects.
- **Old releases.** The mint accepts every release, so a release with a flaw
  that exposes its token keeps getting tokens for targets.
- **Names, not IDs.** The entry names the central repository. After the
  central repository is renamed or deleted, a new repository of the org with
  the old name gets the grant.
- **Trust in the central repository.** A target that opts in trusts the code
  owners of the central `repos.yaml`, local presets, workflow directory and
  code owners file as much as its own admins for install. A merge there
  changes the variables of the target, the secret that install creates and the
  scaffold. `repos.yaml` sets the repository and ref of the scaffold
  (`fullsend_repo`, `fullsend_ref`), so the merge chooses the workflow files
  that install pushes to a branch of the target. A workflow on a pushed branch
  can read the repository secrets before a code owner of the target approves
  the pull request (ADR 0164). A fleet with an App key gives its manifest
  repository the same reach today.
- **Admins of the central repository.** An admin can remove the branch
  protection rule, push a commit and restore the rule. The check at issuance
  sees the rule but cannot tell whether a review approved the commit. Today
  such an admin can expose the App private key of the fleet to any branch (ADR
  0101, Options). With this ADR they hold no key, but they can still run the
  reusable apply workflow on that commit.
- **The dry run.** A person with write access to the central repository, or an
  agent that pushes a branch there (an agent can change `repos.yaml` but not a
  workflow file, ADR 0164), can start a dry run for every target. Its `read`
  token can read the contents, the variable values and the secret names of the
  target. Every reader of the central repository can see the result, so when
  it is public, anyone can, also for a private target. An admin of a target
  accepts this by opting in.

## Forge scope

- **GitHub:** This ADR decides GitHub.
- **GitLab:** This ADR does not decide GitLab. GitLab CI cannot get tokens
  from the mint (ADR 0101), so no mint can check a grant there.
- **Forgejo:** This ADR does not decide Forgejo, because ADR 0101 gives
  Forgejo no managed apply.

## Consequences

- A fleet with a central manifest can apply through the mint, with no App
  private key outside it.
- A fleet with several manifests needs one central repository for each
  manifest, until a later ADR allows several manifests in one repository.
- Before the first install, a person adds the rule and the code owners entries
  to each target, and `repos.yaml` names each target in full. A fleet that
  pins `fullsend_ref` to a branch, such as `fullsend-ai/.fullsend` at `main`,
  pins a release first.
- `installer` uses the same repo-level variable as the other roles, so a fix
  of [#10380](https://github.com/fullsend-ai/fullsend/issues/10380) that
  changes where the mint reads foreign grants for all roles also covers it.
- Each token costs more GitHub API calls than under ADR 0101, and this ADR
  depends on the work that ADR 0101 leaves open
  ([#10343](https://github.com/fullsend-ai/fullsend/issues/10343),
  [#10320](https://github.com/fullsend-ai/fullsend/issues/10320),
  [#10382](https://github.com/fullsend-ai/fullsend/issues/10382) and
  [#10383](https://github.com/fullsend-ai/fullsend/issues/10383)).
