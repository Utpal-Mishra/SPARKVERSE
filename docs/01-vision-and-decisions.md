# Vision, requirements and decisions

All times UTC. Date accuracy: VERIFIED unless marked. Asana record IDs in brackets.

## Founder vision [SPV-STR-REQ-001] — 2026-12-03 07:49

Build animated short films the way a film studio works (scripting, casting, screening, development). Develop multiple characters, each with a dedicated 3–5 episode series, who come together in crossover movies — the MCU / Avengers model — with a Cocomelon-scale channel ambition (millions to billions of views).

The platform should work like film development: a cast, existing stories, stories in development, independent and sequel films, each with a dedicated prompt. Prompts feed the tools that animate, voice, refine and thumbnail the video. When a story is complete and reviewed by the Founder, it uploads to YouTube automatically.

Original tool plan: ChatGPT scripts, "Google Glow" video, "Evergen" audio, "Canvas" thumbnails — read as **Google Flow, ElevenLabs, Canva** (not corrected by the Founder).

## Requirements

| ID | Date | Requirement | Status |
| --- | --- | --- | --- |
| SPV-STR-REQ-001 | 2026-12-03 07:49 | Studio-style animated universe with prompts per item and auto-upload after review | Captured |
| SPV-BIZ-REQ-002 | 2026-12-03 15:27 | Dedicated sections for short videos, short films, short series, series of short films; a pipeline deciding category, name, characters, script, voice-over, video, transitions, audio, narration, hooks; more creative | Delivered |
| SPV-BIZ-REQ-003 | 2026-12-03 15:36 | An animation showing which production stage each story is in | Delivered |
| SPV-BIZ-REQ-004 | 2026-12-03 15:44 | Black-background cinematic website, like a movie production studio site | Delivered |
| SPV-BIZ-REQ-005 | 2026-12-03 18:03 / 18:06 | Replace emblem shards with 5 key elements of filmmaking; sync all crystal images | Delivered |
| SPV-BIZ-REQ-006 | 2026-12-03 18:22 | Asana integration under Founder OS, with historical date reconciliation | Delivered |
| SPV-BIZ-REQ-007 | 2026-12-03 18:34 | Record all discussions and plans in Asana and GitHub | Delivered |
| SPV-BIZ-REQ-008 | 2026-12-03 18:58 | Develop the application, make integrations, update GitHub and Asana; then first video to YouTube | App delivered; video next |

## Decision log

| Date | ID | Decision | Authority |
| --- | --- | --- | --- |
| 2026-12-03 ~13:40 (partially verified) | SPV-STR-DEC-001 | First deliverable: studio blueprint. Audience: family / all ages ("made for kids" = No). Universe from scratch. | Founder |
| 2026-12-03 ~13:45 | SPV-ARCH-DEC-001 | Tool stack (see README). Added character-art and edit steps; Shorts-first; human review gate; upload via an audited app (Make). | Agreed / planned |
| 2026-12-03 ~13:45 | SPV-PRD-DEC-002 | Universe: Lumenhaven, Prism Core, 5 heroes, Nullo and Static. | Proposed, adopted |
| 2026-12-03 14:53 | SPV-DATA-FEAT-001 | Notion is the studio database. | Implemented |
| 2026-12-03 15:27 | SPV-PRD-DEC-003 | Four formats: Sparks, Spotlights, Chains, Sagas (fifth, Retold, added 2026-12-04). Narrator The Lamplighter. | Implemented |
| 2026-12-03 15:37 | SPV-ARCH-DES-001 | 12 production stages from Ideation to Published; Approved triggers upload. | Implemented |
| 2026-12-03 15:44 | SPV-UX-FEAT-003 | Studio website on black, cinematic. | Implemented |
| 2026-12-03 18:03 | SPV-UX-FEAT-004 | Emblem: camera lens with Story, Cast, Camera, Sound, Edit. Headline "Five crafts. One universe." Supersedes crystal + shards. | Implemented |
| 2026-12-03 18:06 | SPV-UX-FEAT-005 | Poster and cast crystals replaced with lenses and element badges. | Implemented |
| 2026-12-03 18:22 | SPV-BIZ-REQ-006 | Adopt Founder OS v1.0 in Asana. | Implemented |
| 2026-12-03 ~19:00 | SPV-ARCH-DEC-002 | Studio app runs inside Claude first (connectors, no keys); first video uploaded manually; hosted app later. | Founder |
| 2026-12-04 15:33 | SPV-PRD-DEC-005 | Keep **Cast** in the emblem. | Founder |
| 2026-12-04 15:33 | SPV-PRD-DEC-006 | Keep the crystal Prism Core in the story; the lens stays the studio emblem only. | Founder |
| 2026-12-04 ~15:44 | SPV-PRD-DEC-007 | Fifth format **Retold**: public-domain classics and generic movie-genre tropes retold with our heroes and one what-if twist. Copyrighted films (e.g. Harry Potter) excluded because of copyright-strike risk. | Founder |

| 2026-12-05 18:11 | SPV-PRD-DEC-011 | Two lines: 3D and 2D, each with its own stories. Core cast shared across both; highlight characters unique to each line (proposed: Glint, Thimble for 3D; Doodle, Crease for 2D). | Founder |
| 2026-12-04 18:40 | SPV-PRD-DEC-010 | Art style back to 3D after the Mossy forest test (supersedes DEC-009). Draft takes in low quality, final takes in 1080p 9:16. All sheets regenerated in 3D with no labels. | Founder |
| 2026-12-04 ~17:45 | SPV-PRD-DEC-009 (superseded) | Art style switched from 3D to clean 2D cartoon, matching the first approved reference sheets. Ember redesigned and Pip's shirt changed for copyright safety. | Founder |
| 2026-12-04 17:10 | SPV-PRD-DEC-008 | Pip's voice: ElevenLabs library voice "Candy"; Pip's accent changes from British to American (Voice Design blocked twice). First take kept as reference. | Founder |
| 2026-12-04 16:10 | SPV-BIZ-REQ-010 | Standing rule: never have a copyright issue. Policy in docs/11; Rights check gate on every story. | Founder |
| 2026-12-04 16:10 | SPV-BIZ-REQ-011 | Standing rule: everything synced with Asana and GitHub all the time. | Founder |

## Open decisions (Founder)

| ID | Question | Recommendation |
| --- | --- | --- |
| SPV-FIN-REQ-001 | Monthly budget for Flow, ElevenLabs, Canva Pro, Make | Founder to set |
| SPV-RSK-RISK-005 | Where should the Notion studio live? | Founder to name a location |
