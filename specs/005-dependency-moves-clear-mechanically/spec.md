---
id: "005-dependency-moves-clear-mechanically"
title: "A dependency version move clears the coupling gate mechanically"
status: draft
implementation: complete
created: "2026-11-30"
summary: >
  Every file of this workspace is owned by a spec, the root Cargo.toml
  included, so the coupling gate refuses a dependency version move unless a
  spec is edited or the owner writes a waiver. Neither says anything: the
  move changes no behavior a spec states. This spec turns on spec-spine's
  mechanical, fail-closed waiver for a change that is nothing but dependency
  version moves, and states the exception in the contract.
depends_on:
  - "002-statecraft-profile-14"
establishes:
  - "standards/spec/contract.md"
references:
  - { unit: { kind: file, path: "spec-spine.toml" }, role: "carries the setting" }
obligations:
  - id: "R-1"
    kind: requirement
    text: "spec-spine.toml sets [coupling] auto_waive_dependency_only to true, and the contract names the mechanical exception beside the two ways a changed code path otherwise clears."
    anchor: "3-behavior"
---

# 005: A dependency version move clears the coupling gate mechanically

## 1. Purpose

Constitution III says a change to behavior begins with a change to a spec,
and the coupling gate enforces it: a changed path needs an authoring edit to
an owning spec, or a waiver. A dependency version move is not a change to
behavior that any spec here states, yet the root `Cargo.toml` is owned by
specs 000, 001 and 004, so the gate refuses it. Measured on 2026-11-30: moving
`sha2` from 0.10 to 0.11 reports `C-001 'Cargo.toml' changed without an
authoring edit to any owning spec`.

The remaining choices were to edit an owning spec that has nothing to say,
or to ask the owner for a waiver per bump. Both spend the instrument on a
change it was not made for.

## 2. Territory

`spec-spine.toml` (`[coupling]`) and one item of
`standards/spec/contract.md`. No source file and no managed file changes.

## 3. Behavior

`[coupling] auto_waive_dependency_only = true`. The engine then clears a
change at the coupling gate when, and only when, every changed path that is
not bypassed is a dependency version move: a version requirement in a
manifest's dependency tables, the lockfile, or a workflow's pinned action
reference. It is judged over the whole change at the merge base and the
head. One path that is anything else, or any other edit inside a manifest
(a feature, a new dependency, the package version), refuses the waiver for
every path, and the drift is reported as before.

The gate's other rules are unchanged, and so is everything that judges the
new version: review, the test suite and the supply-chain checks.

The contract's list of how a changed code path clears names this exception
as its third item.

## 4. Out of scope

- A new dependency, a removed one, or a feature change. Each is a decision.
- `rust-version` and the pinned toolchain.

## 5. Resolved decisions

**2026-11-30: a spec, because the gate's behavior changes.** The setting is
one line of configuration, but it changes what the gate clears, and
Constitution III asks that such a change begin in a spec.

**2026-11-30: the engine's rule, not a local one.** The waiver is
spec-spine's (its specs 005 and 027), fail-closed and opt-in. This
repository adopts it and adds no rule of its own.

## Verification

Each line is one command.

```verify:cli
grep -qx 'auto_waive_dependency_only = true' spec-spine.toml
grep -qF 'auto_waive_dependency_only' standards/spec/contract.md
```
