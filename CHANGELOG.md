# Changelog

## 2026-12-05

### Added
- Two lines, 3D and 2D (SPV-PRD-DEC-011): Notion Style/Line fields, 2D style lock, highlight characters Glint, Thimble (3D) and Doodle, Crease (2D), new stories DD-01, CR-01, GL-01. Studio app picks the style lock automatically.

## 2026-12-04

### Added
- Fifth format **Retold**: public-domain classics and movie-genre tropes with a Sparkverse twist (docs/03-formats.md). Notion: Category option, Source story, Rights check, "New Retold" template, RT-01–04.
- Website: Retold format card, slate entries and P1 prompt rules.
- Nullo voice saved in ElevenLabs and linked in Notion.
- Pip voice: ElevenLabs library voice "Candy" (American accent), linked in Notion (SPV-PRD-DEC-008).

### Added (16:10 standing rules)
- docs/11-copyright-policy.md; Rights check gate on every story; "Copyright clear" in all Notion templates and the Studio app review checklist.
- README standing rules: no copyright issues; sync everything to Asana and GitHub.

### Fixed
- Removed a film-studio name from the Claude canon prompt and the Notion hub; prompts now forbid naming films, studios, artists or songs.

### Changed (18:40)
- Art style back to 3D (SPV-PRD-DEC-010) after the Mossy test; 2D sheets superseded. Quality rule: drafts low, finals 1080p.

### Changed (17:45)
- Art style: 3D → clean 2D cartoon (SPV-PRD-DEC-009). Ember redesigned; Pip's shirt and glove fixed.
- Reference sheets: Kai, Zia, Mossy locked (assets/references/approved); Pip, Ember, Nullo v1 rejected (assets/references/rejected).

### Decided
- Keep Cast in the emblem; keep the crystal Prism Core in the story.

## 2026-12-03 (evening)

### Added
- Studio app (Production office) inside the website: stage bar, Story room, Cast, Shots, Review and publish.
- Integrations: Notion read/write, Claude writing (P1, P2, P8), ElevenLabs voice search and line generation.
- docs/10-studio-app.md.

### Fixed
- Shot loading: filter by story in the page (Notion connector can't filter on the relation).

## 2026-12-03

### Added
- Studio Blueprint: universe, cast, stack, release model, prompt library, slate, automation plan.
- Notion studio: Characters, Locations, Series & Films, Stories, Shots databases; hub page.
- Four formats with formulas and hook banks; 4 story templates with 12 production stations.
- 12 production stages with Stage no, Progress and Next action; Production line board.
- First Chain "The Grey Door" (5 parts), Sparks SP-01–03, narrator The Lamplighter.
- Sparkverse Studios website (`website/index.html`): intro countdown, hero emblem, ticker, formats, slate posters, live production line, cast, credits.
- Asana Founder OS project with 30 workstreams.
- This repository's documentation.

### Changed
- Story stages renamed from Idea/Scripted… to the 12-stage production line.
- Website moved from indigo tracker to a black cinematic studio site.
- Emblem: crystal and five shards → camera lens with Story, Cast, Camera, Sound, Edit; headline "Five crafts. One universe."
- Slate posters and cast cards: crystal diamonds → lens apertures and element badges.

### Fixed
- Notion Progress formula failing on a not-yet-saved dependency.
- Website text overflow at phone width.
