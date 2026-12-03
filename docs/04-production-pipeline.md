# Production pipeline

## 12 production stages (Notion `Stories.Status`)

| # | Stage | Done when | Who / what |
| --- | --- | --- | --- |
| 1 | Ideation | Logline and hook fields filled | ChatGPT (P1) |
| 2 | Greenlit | Founder picks it | Founder |
| 3 | Cast selection | Characters linked; refs and voices locked | Flow + ElevenLabs |
| 4 | Scripting | Beat sheet and shot table done | ChatGPT (P2) |
| 5 | Voice & narration | All lines generated | ElevenLabs |
| 6 | Animation | All shots Approved | Google Flow (manual) or Veo API |
| 7 | Edit | Cut, transitions, music, SFX | CapCut / DaVinci Resolve |
| 8 | Packaging | Thumbnail and metadata | Canva (P7), ChatGPT (P8) |
| 9 | In review | Checklist run | Founder (P9) |
| 10 | Approved | Founder approves | **Triggers upload** |
| 11 | Scheduled | Uploaded with publish time | Make |
| 12 | Published | Live | YouTube |

Notion formulas: `Stage no` (1–12), `Progress` (▰▰▰▱… %), `Next action` (what to do next).

## The 12 stations inside every story (templates)

| # | Station | Decide | Output |
| --- | --- | --- | --- |
| 0 | Category | Spark / Spotlight / Chain / Saga, and why | Category |
| 1 | Name | ID, title, thumbnail words | Title options |
| 2 | Characters | Who, what state, which refs | Cast list + ingredients |
| 3 | Hooks | Opening hook, open loop, payoff, cliffhanger | 4 hook fields |
| 4 | Script | Beats in the format's formula, then shots | Beat sheet + shot table |
| 5 | Narration | Does the Lamplighter speak? | Lines ≤ 12 words |
| 6 | Voice-over text | Every spoken line with delivery tags | Line sheet + file names |
| 7 | Video | Shots generated and approved | Approved clips |
| 8 | Transitions | How each cut moves | Transition map |
| 9 | Audio | Music, SFX, sonic logo, mix | Final mix |
| 10 | Packaging | Thumbnail, title, description, pinned comment | Upload package |
| 11 | Review and publish | Checklist, then Approved | Live on YouTube |

## Studio toolkit

### Signature transitions

| Transition | When | How |
| --- | --- | --- |
| Colour Drain | Nullo appears / things go wrong | Desaturate to grey over 12 frames, cut; Nullo's whisper |
| Shard Flash | Power moments, reveals | 4-frame flash in the hero's colour + "ting-whoom" |
| Hero Wipe | Scene changes | Wipe of the hero's element: sparks, leaves, splash, smoke, stars |
| Match Look | Between characters or places | Character looks up → cut to what they see |
| Loop Cut | End of a Spark | Last frame matches the first |
| Iris to Shard | End of episode or film | Circle-close onto the glowing shard |

### Audio identity

- **Five-Note Prism:** each hero's theme owns one note of a 5-note motif; all five together form the chord only in crossovers.
- **Sonic logo:** "ting-whoom" — crystal ting into a deep bloom.
- **Nullo's motif:** reversed whisper, low hum, music drops out.
- **Chain sting:** 3 rising notes cut off mid-phrase.

### Naming

| Format | ID | Title pattern |
| --- | --- | --- |
| Sparks | SP-01 | A question or impossible claim |
| Spotlights | TU-01, FILM-01 | A bold name |
| Chains | GD-01 | "The Grey Door · Part 3: Melt It" |
| Sagas | PB-101 | "Pip & Bolt · Ep 2: Static Shock" |

## Approve → YouTube automation (Make) — planned, not built [SPV-AUT-FEAT-003]

1. Trigger: Notion *Watch database items* (Stories), Status = Approved.
2. Download Final video and Thumbnail.
3. YouTube *Upload a video*: title, description, tags; privacy Private; publish at Release date; made for kids from checkbox.
4. YouTube *Set thumbnail*.
5. YouTube *Add to playlist* (series playlist).
6. Notion *Update item*: YouTube URL, Status = Scheduled.

Then confirm the altered/synthetic content setting in YouTube Studio. Test with one unlisted upload first [SPV-QA-TEST-003].
