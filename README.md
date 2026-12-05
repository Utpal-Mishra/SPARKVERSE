# SPARKVERSE

**An animated shared universe for YouTube, run like a film studio.**

Five unlikely heroes, each with their own series, meet in crossover films, MCU-style, for a family audience. Every character, story and shot has its own prompt, so AI tools can generate it on-model. Nothing is published until the Founder approves it, and approval triggers a scheduled YouTube upload.

> Private and confidential. Founder Project Operating System v1.0.

## Where things live

| What | Authoritative system | Link |
| --- | --- | --- |
| Tasks, decisions, dates | Asana | [SPARKVERSE — Founder OS](https://app.asana.com/1/1220962813991493/project/1221147553931324) |
| Production data (cast, stories, shots, stages) | Notion | [Sparkverse Studio](https://app.notion.com/p/42bd9955580c81f386f2e72a38e30d19) |
| Strategy narrative | Claude doc | [Animated Universe Studio Blueprint](https://claude.ai/artifact/TdEZWxZDG694ZCBUyXxT8b) |
| Studio website (live from Notion) | Claude artifact | [Sparkverse Studios](https://claude.ai/artifact/PKUE7GVMG5atVvpfGmq183) |
| Documentation and website source | This repository | — |

## Standing rules (Founder, 2026-12-04 16:10)

1. **No copyright issues, ever.** Every story passes [`docs/11-copyright-policy.md`](docs/11-copyright-policy.md) and the Notion Rights check before Approved (SPV-BIZ-REQ-010).
2. **Everything is synced to Asana and GitHub, all the time** (SPV-BIZ-REQ-011): every interaction, discussion, decision, update, issue and fix is recorded before Claude ends its turn — the matching Asana record, the sync log SPV-PM-LOG-001, and a GitHub commit (docs/09-timeline.md plus any affected doc). Claude can only sync while it is working in a session; changes made directly in Notion, Flow or YouTube between sessions are picked up and recorded at the start of the next session. If a sync fails, it is logged as failed and retried, never reported as done.

## Repository map

| Path | Contents |
| --- | --- |
| [`docs/01-vision-and-decisions.md`](docs/01-vision-and-decisions.md) | Founder requirements and the decision log, with dates |
| [`docs/02-universe-bible.md`](docs/02-universe-bible.md) | World, rules, style lock, full cast with image and voice prompts |
| [`docs/03-formats.md`](docs/03-formats.md) | Sparks, Spotlights, Chains, Sagas, Retold: formulas and hook banks |
| [`docs/04-production-pipeline.md`](docs/04-production-pipeline.md) | 12 production stages, 12 stations, studio toolkit, upload automation |
| [`docs/05-prompt-library.md`](docs/05-prompt-library.md) | Prompts P1–P9 for every tool |
| [`docs/06-slate.md`](docs/06-slate.md) | Phase 1 slate (31 stories) and the pilot script |
| [`docs/07-research-and-risks.md`](docs/07-research-and-risks.md) | External evidence, risks, YouTube rules |
| [`docs/08-integrations.md`](docs/08-integrations.md) | Tool register, Notion schema, Asana structure |
| [`docs/09-timeline.md`](docs/09-timeline.md) | Chronological project history (UTC) |
| [`docs/10-studio-app.md`](docs/10-studio-app.md) | The Studio app: rooms, integrations, limits |
| [`docs/11-copyright-policy.md`](docs/11-copyright-policy.md) | Copyright and IP rules every story must pass |
| [`docs/12-sv000-shot-prompts.md`](docs/12-sv000-shot-prompts.md) | SV-000 shot prompts, copy-ready for Google Flow |
| [`docs/13-credit-playbook.md`](docs/13-credit-playbook.md) | How to spend Google Flow credits efficiently |
| [`website/index.html`](website/index.html) | Source of the Sparkverse Studios website and Studio app |
| [`CHANGELOG.md`](CHANGELOG.md) | Release-style change log |

## Status (2026-12-04)

- **Done:** Studio app (Notion, Claude and ElevenLabs integrations), blueprint, universe and cast, five formats (Sparks, Chains, Sagas, Spotlights, Retold), 12-stage pipeline, Notion studio (5 databases, templates, production board), studio website, Asana Founder OS project.
- **In progress:** pilot `SV-000 "The Shattering"` — scripted, 8 shot prompts, at stage 3 of 12 (Cast selection).
- **Next:** first video (SV-000): reference art, voices, shots, edit, manual YouTube upload.
- **Not started:** Make upload automation.
- **Open Founder decisions:** tool budget; Notion studio location.

## Stack

ChatGPT (scripts) → Nano Banana Pro (character art) → Google Flow / Veo 3.1 (shots) → ElevenLabs (voice, music, SFX) → CapCut or DaVinci Resolve (edit) → Canva (thumbnails) → Notion + Make (approval and upload) → YouTube.
