# Pylon (`SoulCraft-Org` Building)

![Open-weight models flow through a guide, a sign-in and a spend stop into the OpenCode Desktop App](assets/hero.svg)

Open-weight compute supply building for [SoulCraft-Org](https://soulcraft.computer/). Wire local models (`Inkling`, `Gemma 4`, `OLMo 3.1`, `DeepSeek`, `Nemotron`), free credits, and `$0` spend stops into OpenCode or any coding peer. Sibling buildings: [tekton](https://github.com/SoulCraft-Org/tekton), [bastion](https://github.com/SoulCraft-Org/bastion), [lighthouse](https://github.com/SoulCraft-Org/lighthouse), [spire](https://github.com/SoulCraft-Org/spire), and [aurelius](https://github.com/SoulCraft-Org/aurelius).

## [📊 Open the live score page](https://soulcraft-org.github.io/pylon/) · [💳 Credits Explorer](https://soulcraft-org.github.io/pylon/credits/)

[![172 plans](https://img.shields.io/badge/plans-172-0b5fc4)](catalog/README.md) ![6 lanes](https://img.shields.io/badge/lanes-6-0b5fc4) [![66 sign-in vendors](https://img.shields.io/badge/sign--in_vendors-66-0b5fc4)](catalog/logins.json) ![167 verified](https://img.shields.io/badge/verified-167-2ea44f) [![4 starters](https://img.shields.io/badge/starters-4-c4572b)](#starters) [![Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-555)](LICENSE)

```mermaid
flowchart LR
  G[Pick a provider guide] --> S[Sign in] --> C[Set the spend stop] --> W[Wire into the OpenCode Desktop App] --> Q[Score it]
```

## Quickstart: keep your own list

| # | Do | Where |
|---|---|---|
| 1 | Copy the compute-list starter, with its `.gitignore`, into a private repo. Keep this repo beside it, read-only | [Starter](templates/compute-list/README.md) |
| 2 | In the copy, with `gh` signed in and `jq` installed, run `bash sync.sh "$(gh release view -R SoulCraft-Org/compute-crafter --json tagName -q .tagName)" && cp mine.example.json mine.json && bash sheet.sh vendor/plans.json mine.json` | [Starter](templates/compute-list/README.md) |

The newest release tag keeps the copy still until you sync again. `bash sync.sh` alone follows main. It uses `gh api` REST only, so it runs in a Claude cloud session, where GraphQL is refused.

Replace the example rows in `mine.json` with your plans. Give each a `lane` and a `rung`, add `--ladders` to the sheet command, and use the first rung with room. A paid rung waits for your yes. Write each plan's spend guard in `notes`. [Ladders](templates/compute-list/README.md#ladders)

## Provider guides

One guide per provider, opening with a table of account, free tier, login and guard. [All guides](guides/README.md).

## Starters

Copy one folder.

| Starter | You get |
| --- | --- |
| 🗂️ [compute-list](templates/compute-list/README.md) | A sheet and board of your plans |
| 🔐 [logins](templates/logins/README.md) | A sheet and board of your sign-ins |
| 📈 [quality](templates/quality/README.md) | Your Quality, Speed and Consumption page, pinned to this pack |
| 🗺️ [process](templates/process/README.md) | The six-step Spend map on your Process page |

## Two doors

| Door | Holds |
| --- | --- |
| 🔌 [pylon](https://github.com/SoulCraft-Org/pylon) | This repo: canonical [plan catalog](catalog/README.md), [3D Credits Explorer](https://soulcraft-org.github.io/pylon/credits/), provider guides and starters |
| 🚀 [startup-credits](https://github.com/Colorado-Startups/startup-credits) | Startup programs |

## Folder map

| Folder | Holds |
|---|---|
| `assets/` | Hero image, social preview |
| `catalog/` | Plan catalog, sign-ins, setup template |
| `collectors/` | Credits collector |
| `docs/` | Spend notes, handoffs, spec |
| `guides/` | Provider guides, checklist, CI guides |
| `ideals/` | The Credits tab's ideals |
| `maps/` | The spend map |
| `quality/` | Quality config, targets, process maps |
| `site/` | Wiring map and 3D Credits Explorer |
| `targets/` | The Credits tab's targets |
| `templates/` | The four starters |
| `tests/` | Explorer, logins, pack tests |
| `tools/` | Catalog, re-read agent, lint and privacy checks |

## Rules every page follows

| Rule | Source |
| --- | --- |
| Free credits and flat monthly plans with a lot of usage; never pay-per-use | [Compute rules](https://github.com/SoulCraft-Org/git-crafter/blob/main/rules/compute.md) |
| No key value in a session: CLI logins and OAuth first, env var names only | [Key rules](https://github.com/SoulCraft-Org/git-crafter/blob/main/rules/keys.md) |
| Every free-tier figure cites the vendor's own page and the date read | [CONTRIBUTING.md](CONTRIBUTING.md) |

## Built on

[Git Crafter](https://github.com/SoulCraft-Org/git-crafter) supplies the CI standard and Claude rules. The Credits pack (`pack.json`) moved from it ([NOTICE](NOTICE)). [pages.yml](.github/workflows/pages.yml) builds the Quality and Process pages after the [privacy gate](tests/privacy.mjs).

Published by [SoulCraft-Org](https://github.com/SoulCraft-Org) under [Apache-2.0](LICENSE).
