---
status: Accepted
date: 2026-11-28
scope: [.gitignore, infra/]
summary: "This repo's GitHub settings stay managed by the todofixthis Terraform module from infra/github/, through the template's files as cookiecutter-py ADR 025 decides: template-owned main.tf, this project's values in terraform.tfvars, state on the maintainer's machine, plans by hand before an infra PR merges, and the maintainer, never an agent, applying from an up-to-date develop after; never by hand in the GitHub UI, and never a hand-written main.tf of this project's own."
revisit-when: This project stops taking template updates; the template supersedes or renumbers cookiecutter-py ADR 025; a condition in cookiecutter-py ADR 025's revisit-when arises in this project.
---

# 007: Defer GitHub Settings to cookiecutter-py's Terraform

## Context

[005-manage-github-settings-with-the-todofixthis-terraform-module.md][] adopted
the todofixthis Terraform module here by hand, as a pilot, ahead of the
template. Its first revisit condition, "cookiecutter-py ships infra files to
generated projects", has fired: template 2.0.0 ships `infra/github/` as
[cookiecutter-py ADR 025][] decides, citing this repo's pilot. The template's
`main.tf` is template-owned, and `.agents/rules/template-owned.md` lists it.
Its decision matches 005's on everything of 005's still in force: module from
`infra/github/`, local state, plans by hand, applies from `develop` after
merge. It adds a split 005 lacked: this project's description, homepage and
topics move to `terraform.tfvars`, which copier writes on first copy only.

[006-defer-to-cookiecutter-py-s-template-decisions-adr-tooling-included.md][]
already has this project defer to the template in the files it owns, so 005
now records a second copy of a decision the template owns.

## Options

### Option 1: Do nothing

Keep 005 in force beside cookiecutter-py ADR 025.

**Cons:** Two records of one decision, which can only drift. 005's summary
calls the setup this project's own, ahead of the template, which no longer
holds.

### Option 2: Defer to cookiecutter-py ADR 025, and supersede 005 (Accepted)

**Cons:** A reader follows a link to another repository for the reasoning.
This project can pass the module only the inputs the template's `main.tf`
exposes; any other (`visibility`, or one a later module release adds) needs a
template change, or an ADR here diverging from cookiecutter-py ADR 025.

### Option 3: Discharge 005's trigger and keep 005 in force

**Cons:** 005's summary would stay in force while describing a hand-written
`main.tf` that the template's has replaced.

## Decision

Option 2, as 006 did for ADR tooling. The template now owns these files and
records the decision about them, so a copy here can only fall behind.
Superseding rather than discharging, because 005's summary itself describes
the hand-written setup.

005's other revisit conditions, an infra change merging unplanned and lost
state or a second planner, are among cookiecutter-py ADR 025's own, so this
ADR points to that list rather than restating it.

## Consequences

- The template's `main.tf` replaces the hand-written one. `terraform.tfvars`
  holds the repo's live description, no homepage and no topics, so the
  module receives the same inputs, at the same ref, under the same address
  and provider lock, as at the last apply, and the first plan after the
  update should show no changes. A change means a value is wrong or a
  setting drifted since the last apply; find out which before applying.
- `.gitignore`'s Terraform state lines, this project's own under 005, are
  the template's too, which spends 005's "template candidate" consequence.
- 005's state-loss recovery holds, for the maintainer to run: re-add the
  `import` blocks in a file of this project's own, such as
  `infra/github/imports.tf`, never the template-owned `main.tf`, including one
  for the `tags-release` ruleset, which is
  safe because the module's push step pushes only branches the remote lacks. cookiecutter-py ADR 025 doesn't
  record the `tags-release` import.
- `.terraform.lock.hcl` stays this project's own, as 005 committed it.
- 005's consequences for how the maintainer works (no Admin bypass on
  `main`, `tags-release`, resolved review threads, push protection) are the
  module's settings and are unchanged.
- A condition from cookiecutter-py ADR 025's `revisit-when` seen here goes to
  cookiecutter-py as a `docs/backlog/` item (its ADR 011), unless the reason is
  specific to this project, which needs its own ADR here naming ADR 025.
- The link below pins the 2.0.0 tag, the release this project recorded when
  this ADR was written.

[005-manage-github-settings-with-the-todofixthis-terraform-module.md]: 005-manage-github-settings-with-the-todofixthis-terraform-module.md
[006-defer-to-cookiecutter-py-s-template-decisions-adr-tooling-included.md]: 006-defer-to-cookiecutter-py-s-template-decisions-adr-tooling-included.md
[cookiecutter-py ADR 025]: https://github.com/todofixthis/cookiecutter-py/blob/2.0.0/docs/adr/025-ship-github-settings-as-terraform-planned-by-hand.md
