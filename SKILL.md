---
name: light-phone-tool
description: Use when planning, building, testing, sideloading or debugging a Light Phone III (LightOS) tool with the Light SDK, when judging whether an app idea or a third-party API or library can work on the Light Phone, or when a Light SDK build fails on allow-lists, lint bans, serverPackage, KSP or signing.
---

# Building a Light Phone tool

A Light Phone III "tool" is a Kotlin/Compose Android app built against the Light SDK, which
restricts Android APIs, permissions and libraries. Most of the hard decisions are about what
those limits allow, so settle feasibility before designing anything.

This is a living playbook. It was first written from light-audible (an Audible audiobook tool
with a companion server, Nov 2026, SDK v0.2.7).

## Workflow

1. **Feasibility first.** Before brainstorming UI, answer:
   - Can the feature run inside the SDK's limits? Check `references/sdk-fundamentals.md`
     (banned APIs, permission/capability/dependency allow-lists).
   - Which third-party API or library supplies the data or content? Run the discovery and
     evaluation in `references/third-party-evaluation.md` and write the result to
     `docs/research/<date>-<service>.md` in the new project.
   - Does it need a companion server (sign-in that can't happen on the phone, DRM or format
     conversion, secrets, a library that only exists in Python/JS)? See
     `references/companion-server.md`.
   If the answer is "not possible", say so with the evidence and stop. Don't force a design.
2. **Brainstorm, then a spec.** Use superpowers:brainstorming. Write the spec to
   `docs/superpowers/specs/`. Record which SDK facts were verified at which tag.
3. **Plan.** superpowers:writing-plans. List the risky edge cases up front with the test
   that covers each one.
4. **Set up the build** from `references/build-and-sideload.md`, using the scripts in
   `scripts/`. Build a placeholder screen and a smoke test first; `assembleDebug` is what
   catches lint and allow-list violations.
5. **Build test-first.** Keep SDK types behind small interfaces so JVM tests use fakes
   (see "Testability" in `references/sdk-fundamentals.md`).
6. **Design to LightOS conventions** (`references/design-conventions.md`), and compare
   against the built-in LightOS tool closest to yours.
7. **Check on the emulator, then sideload to the phone.** Keep a device checklist in the
   tool's README and tick items off on real hardware.
8. **PR, follow-ups as GitHub issues.**

## Quick reference

| Need | Where |
|---|---|
| What a tool can and can't call | `references/sdk-fundamentals.md` |
| Worktree build, emulator, sideload, 401s | `references/build-and-sideload.md` |
| Picking and vetting a third-party API/library | `references/third-party-evaluation.md` |
| Server for sign-in, conversion, sync | `references/companion-server.md` |
| Top/bottom bars, icons, player layout | `references/design-conventions.md` |
| Build wrapper, worktree, device-key scripts | `scripts/` |

## Common mistakes

- Designing screens before checking the SDK can do it (Bluetooth was designed, then put on hold).
- Trusting a fact from an older SDK tag. Allow-lists and APIs change per release; re-check
  at the tag you pin and note the tag next to the fact.
- Building against the SDK's `main` or your own main checkout. Pin a tag in a separate worktree.
- Forgetting KSP in `tool/build.gradle.kts`: the app builds but crashes on launch.
- Leaving `serverPackage` on the emulator value when building for the phone (or the reverse).
- Using test libraries that aren't allowed: the allow-list applies to test configurations too.

## Keeping this playbook current

This playbook lives in its own git repo (see `README.md`), linked into `~/.claude/skills/`.
When a project learns something about the SDK, the device or a workflow that would have saved
time, update the matching reference file in the same session:

- Put the fact in the reference file it belongs to, with the SDK tag and date it was verified.
- Fix or delete anything it proves wrong. Don't leave two versions.
- Keep project-specific details (ids, URLs, server routes) in that project, not here.
- Commit in the playbook repo with a message naming the project it came from, and tell the
  user what changed.
