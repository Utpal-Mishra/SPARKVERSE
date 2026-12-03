# Research, YouTube rules and risks

## External evidence [SPV-RES-EVD-001] — reviewed 2026-12-03

| Finding | Source |
| --- | --- |
| Veo 3.1 "Ingredients to Video" keeps characters consistent across scenes using reference images; available in Flow (Jan 2026). | [Google blog](https://blog.google/innovation-and-ai/technology/ai/veo-3-1-ingredients-to-video/) |
| Flow requires a Google AI Pro or Ultra subscription. | [Flow FAQ](https://labs.google/fx/tools/flow/faq) |
| YouTube (Jul 2026) clarified three kinds of non-monetisable "inauthentic content": generic/repetitive/template, off-putting/distressing, AI personas on sensitive topics. AI video itself is allowed. | [TechCrunch](https://techcrunch.com/2026/07/20/youtube-clarifies-policies-around-ai-slop-and-upsetting-videos/), [YouTube Help](https://support.google.com/youtube/answer/1311392) |
| Videos uploaded through `videos.insert` from unverified API projects are locked private until audit; `containsSyntheticMedia` and `selfDeclaredMadeForKids` can be set on upload. | [YouTube Data API](https://developers.google.com/youtube/v3/docs/videos/insert) |

## YouTube rules built into review [SPV-SEC-REQ-001]

- Made for kids = **No** (family audience) unless targeting under-13s.
- Disclose altered or synthetic content.
- Each video meaningfully different from the last 3 uploads.
- No real brands, people or other studios' characters.

## Risk register

| ID | Risk | Probability | Impact | Mitigation |
| --- | --- | --- | --- | --- |
| SPV-RSK-RISK-001 | Uploads from an unaudited YouTube API project lock private | High (own project) | High | Upload through Make's audited app; test one unlisted upload |
| SPV-RSK-RISK-002 | Demonetisation as "inauthentic content" | Medium | High | Human review gate; original, varied stories; Founder edit |
| SPV-RSK-RISK-003 | Character drift in AI video | Medium | Medium | Locked refs; ≤ 3 characters per shot; retakes |
| SPV-RSK-RISK-004 | Flow has no public API (manual bottleneck) | High | Medium | Manual for pilot; evaluate Veo API later |
| SPV-RSK-RISK-005 | Notion studio is a private draft with no location | Low | Low–Medium | Founder names a location |

## Growth playbook (proposed) [SPV-MKT-PLN-001]

1 episode + 3 Shorts weekly; hook in 5 seconds; playlists per series plus a "watch in order" universe playlist; post-credit stings; catchphrases; comment prompts. KPIs to be defined once the channel exists.
