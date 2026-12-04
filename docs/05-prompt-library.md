# Prompt library

Words in `[BRACKETS]` are filled from the studio database. Append the style lock from the universe bible wherever `[STYLE LOCK]` appears.

## P1 · Story pitch (ChatGPT)

```
You are head of story for the Sparkverse, a family animated universe. Canon: [PASTE UNIVERSE + RULES + CAST CARD FOR HERO]. Pitch 5 episode ideas for [SERIES], season [N]. For each give: title, one-line logline, the hero's flaw being tested, the set-piece, the heart moment, the Nullo clue, and a cliffhanger. Every idea must feel different in location and story type (mystery, race, rescue, comedy of errors, competition). No real brands or people.
```

## P1-R · Retold pitch (ChatGPT or Claude)

```
You are head of story for the Sparkverse. Canon: [PASTE UNIVERSE + CAST CARD FOR HERO]. Pitch 5 Retold ideas: a famous story retold with [HERO] in the lead and one big what-if twist. Use only public-domain sources (author died 70+ years ago and first published before 1930, e.g. Alice in Wonderland, the Oz book, Robin Hood, King Arthur, myths, fairy tales) or a generic movie-genre trope (magic school, heist, space rebellion). Never use names, spells, songs, costumes or designs from any film or from a copyrighted book. For each give: title, source (title, author, year) or trope, the what-if in one line, the classic moment we open on, how the hero's flaw bends three familiar beats, the new ending, and the 60-second vertical cut.
```

## P2 · Episode script (ChatGPT)

```
Write episode [ID] "[TITLE]" of [SERIES]. Canon: [UNIVERSE + CAST CARDS]. Previous episode summary: [SUMMARY]. Length: [3–5] minutes, about [25–40] shots of 8 seconds. Structure: cold-open hook in the first 5 seconds, 3 acts, a heart moment, a cliffhanger. Output a table with columns: Shot #, Location, Characters in shot (max 3), Action (one visual beat), Camera (angle and move), Dialogue (speaker: line, max 15 words per shot), SFX/Music cue. Then a 2-sentence episode summary for continuity.
```

## P3 · Shot prompt (Google Flow, Veo 3.1 Ingredients to Video)

```
Ingredients: [CHARACTER REF 1], [CHARACTER REF 2 or LOCATION REF], [STYLE REF].
[CAMERA], [LOCATION, time of day, lighting]. [CHARACTER] [ACTION, one clear beat]. [EXPRESSION/EMOTION]. [ENVIRONMENT DETAIL in motion]. Duration 8 seconds. [ASPECT 16:9 for episodes, 9:16 for Shorts]. [STYLE LOCK]. No on-screen text. No dialogue audio (voices added separately).
```

## P4 · Location reference (Nano Banana Pro)

```
LOCATION SHEET, [NAME]: [DESCRIPTION]. Wide establishing view, plus 2 close-up detail views. No characters. [STYLE LOCK]
```

## P5 · Voice (ElevenLabs)

- Design once with Voice Design using the character's Voice field; save it; store the voice ID on the character.
- Generate each line with Text to Speech and audio tags, e.g. `[excited] Spark it up! [laughs]`.
- File names: `[EPISODE]_[SHOT]_[CHARACTER].mp3`.

## P6 · Music and SFX (ElevenLabs)

```
Music: [HERO] theme, [MOOD], orchestral-pop, [BPM], 30-second loop with clear 4-note motif. Instrumental only.
SFX: [SOUND], cartoon-style, clean, [LENGTH] seconds.
```

## P7 · Thumbnail (Canva brand template per hero)

```
Key frame: the most emotional close-up from the episode. Layout: hero face large on one third, big readable expression, the problem visible behind (e.g. a grey drained island), 2–4 word hook in the hero's colour, series logo bottom corner. Check it at phone size.
```

## P8 · YouTube metadata (ChatGPT)

```
For episode [ID] "[TITLE]" write: 3 title options under 60 characters that make a curiosity gap without clickbait; a 150-word description with the series playlist link placeholder and chapters from the shot table; 10 tags; a pinned comment question for viewers. Audience: family. Made for kids: No.
```

## P9 · Review checklist (before Approved)

- [ ] Characters on-model in every shot (face, outfit, colours)
- [ ] Voices match each character's saved voice
- [ ] Hook in the first 5 seconds and a cliffhanger
- [ ] Meaningfully different from the last 3 uploads
- [ ] No glitches: extra fingers, melting faces, text artefacts
- [ ] Thumbnail readable at phone size; title is honest
- [ ] Altered or synthetic content disclosure set
