# Integrations

## Tool register (2026-12-03)

| Tool | Purpose | Status | Sync |
| --- | --- | --- | --- |
| Asana | Tasks, decisions, dates (authoritative) | Connected | Per session |
| Notion "Sparkverse Studio" | Production database | Connected | Per session; website reads Stories every 60 s |
| GitHub `Utpal-Mishra/SPARKVERSE` | Docs and website source (authoritative for code) | Connected, push enabled (2026-12-03 18:54 UTC) | Per session |
| Claude artifacts | Blueprint doc, Studios website | Owned, private | — |
| Claude (`sample`) | Prompts P1, P2, P8 in the Studio app | Connected | On demand |
| ChatGPT | Optional alternative for prompts | Not connected | — |
| Google Flow / Veo 3.1 / Nano Banana Pro | Art and shots | Planned | — |
| ElevenLabs | Voices, music, SFX | Connected; used by the Studio app | On demand |
| Canva | Thumbnails | Connector available, unused | — |
| Make | Approved → YouTube | Planned, not built | — |
| YouTube | Distribution | Not connected | — |

## Notion schema

- **Characters** — Name, Role, Shard, Colour, Flaw, Catchphrase, Image prompt, Voice, Voice ID, Reference sheet, Ref status; relations Series, Stories.
- **Locations** — Name, Island, Description, Location prompt, Reference images; relation Shots.
- **Series & Films** — Name, Category, Phase, Heroes, Season arc, YouTube playlist; relation Stories.
- **Stories** — Title, Story ID, Category, Status (12 stages), Stage no, Progress, Next action, Series, Characters, Episode no, Length (sec), Logline, Opening hook, Open loop, Payoff, Cliffhanger, Signature transition, Nullo clue, Summary, Release date, Final video, Thumbnail, YouTube title / description / Tags, Made for kids, Synthetic disclosure, YouTube URL; relation Shots.
- **Shots** — Shot, Story, Shot no, Characters, Location, Action, Camera, Dialogue, SFX and music, Shot prompt, Aspect, Clip, Take status.

Templates in Stories: New Spark, New Spotlight, New Chain part, New Saga episode.

## Asana structure

Project `SPARKVERSE | Animated Universe Studio & YouTube Automation — Founder OS`, 30 workstreams (00 Command Centre … 29 Retrospectives). IDs `SPV-FUNC-TYPE-NNN`. Sync log: `SPV-PM-LOG-001`.

## Website

`website/index.html` is the source of the Sparkverse Studios page. It reads Notion `Stories` live through the Claude connector capability (`notion-query-data-sources`) when opened inside Claude, and otherwise shows a built-in 2026-12-03 snapshot. It is a single self-contained HTML file (Google Fonts only).
