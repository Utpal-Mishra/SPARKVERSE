# Google Flow credit playbook

Written 2026-12-05 (SPV-PRD-DEC-012). Source: Google Flow Help, "Manage your Google Flow credits" (stored copy retrieved 2026-12-04 18:58 UTC). Google says costs can change; the Settings menu in Flow shows current costs.

## What changed on 5 December 2026
Veo 3.1 Fast and Veo 3.1 Quality are retired. Flow's video models are now **Veo 3.1 Lite** and **Omni Flash 1.2**. Our old rule "final takes on full Veo 3.1" no longer applies.

## Costs that matter to us
| What | Cost |
| --- | --- |
| Free credits (everyone) | 50 per day; the refresh starts with your first generation of the day; unused credits don't roll over |
| Monthly credits | Plus 200, Pro 1,000, Ultra 10,000 or 25,000; refresh with the billing cycle; no roll-over |
| Veo 3.1 Lite (4, 6 or 8 s, 720p) | 10 credits per clip, same price for 4 s or 8 s (5 on Ultra) |
| Omni Flash 1.2, 360p | 1 credit per second (8 s = 8 credits) |
| Omni Flash 1.2, 720p | 3 credits per second (8 s = 24 credits) |
| Upscale Omni Flash 1.2 to 1080p | free for 1-10 s clips (paid plans only) |
| One request | can create more than one video, and each is charged |

Non-subscribers may be unable to generate around 2-5 PM UTC.

## Our workflow
1. **Prompt first, credits second.** Send the prompt to Claude before generating; most retakes so far came from missing references, not bad luck.
2. **Always attach the references** (Ingredients). Shot 2 went off-model because the Nullo sheet wasn't attached.
3. **One video per request.** Set outputs per prompt to 1 in Flow settings.
4. **Draft cheap:** Omni Flash 1.2 at 360p, only as long as the shot needs (4 s = 4 credits).
5. **Final:** when the draft is right, either Omni Flash 1.2 at 720p and the free 1080p upscale (paid plans), or Veo 3.1 Lite at 8 s (10 credits, 720p). Compare once on one shot and keep the winner.
6. **Lite is flat-priced:** if using Lite, always ask for 8 s and trim in the edit.
7. **Use the free 50 every day** (about 6 Omni 360p drafts, or 5 Lite clips).
8. **Reuse good footage:** e.g. the first 4 s of shot 2 draft 1 as fog B-roll.
9. **Watch the daily budget:** log each generation in the shot's take log.

## SV-000 estimate (12 clips)
| Approach | Credits |
| --- | --- |
| Draft each clip once at Omni 360p (about 6 s average) | about 72 |
| One retake draft for half of them | about 36 |
| Finals at Omni 720p (about 6 s average) | about 216 |
| **Total** | **about 324** (about 7 days of free credits alone, or a third of one Pro month) |
