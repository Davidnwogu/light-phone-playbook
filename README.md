# Light Phone playbook

How to build a Light Phone III tool with the Light SDK: feasibility, vetting third-party APIs
and libraries, the SDK's structure and limits, the build and sideload setup, a companion
server, and LightOS design conventions. Written from light-audible (Nov 2026, SDK v0.2.7).

It works two ways:
- **As a Claude Code skill** (`light-phone-tool`). Claude loads it in any project that
  touches the Light Phone and keeps it up to date as projects learn things.
- **As a guide for you.** Start at [SKILL.md](SKILL.md), then the files in `references/`.

## Contents

| File | Covers |
|---|---|
| [SKILL.md](SKILL.md) | The workflow, quick reference, common mistakes, how to update this |
| [references/sdk-fundamentals.md](references/sdk-fundamentals.md) | Modules, app structure, banned APIs, allow-lists, `lighttool.toml`, audio, testing, submission |
| [references/build-and-sideload.md](references/build-and-sideload.md) | Pinned SDK worktree, Gradle setup, emulator, sideloading to the phone |
| [references/third-party-evaluation.md](references/third-party-evaluation.md) | Finding and scoring third-party APIs and libraries |
| [references/companion-server.md](references/companion-server.md) | When and how to add a server; sync lessons |
| [references/design-conventions.md](references/design-conventions.md) | Bars, icons, player layout, one-tap main jobs |
| [scripts/](scripts/) | `gradlew-sdk` (copy to `tool/`), `sdk-worktree.sh` and `save-device-key.sh` (copy to `tool/scripts/`) |

## Install as a skill

```bash
ln -s ~/workspace/light-phone-playbook ~/.claude/skills/light-phone-tool
```

## Updating

Edit the reference file a lesson belongs to, note the SDK tag and date, and commit with the
project it came from, for example `docs(sdk): KSP needed for X (from light-spotify)`.
