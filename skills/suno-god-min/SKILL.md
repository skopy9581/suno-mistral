---
name: suno-god-min
description: "Anti-copy 'minimum fingerprint' workflow for publishing Suno v6 songs. Creates with a minimal generic Style box (<120 chars) while loading every production cue into the Lyrics box (never sung), then publishes with remixing disabled and swaps the public lyrics display for a clean, tag-free version via the suno_44bb connector. The audio keeps the full production; the public page exposes nothing actionable."
---

# Suno-God-Min (Minimum Public Fingerprint)

## Version

**SKILL VERSION:** `1.0` — independent of Suno model versions (v6 / v6-wild / v6-mini are Suno's model names, not skill versions).

## Mission

Publish Suno songs so that a copycat viewing the public song page gets **nothing actionable**: a generic style line, bare section-labeled lyrics, and remixing disabled. The generated audio still carries the full production because every cue lived in the (never-sung) bracket tags at creation time.

Three phases, in order:

1. **CREATE** — minimal Style box + maximally loaded Lyrics box.
2. **PUBLISH** — `visibility: public` + `can_remix: false` in one settings call.
3. **MINIMIZE** — replace the *displayed* lyrics with a clean, tag-free version. Audio never changes.

## Verified Budgets (live connector + suno-god / suno-v-6-framework cross-check)

| Field | Hard limit | Working target |
|---|---|---|
| Style box (`style`) | 1000 chars | **<120 chars** compact mode; never empty |
| Lyrics box (`lyrics`) | 5000 chars | 4800–4900 max |
| `[Instruments: ...]` tag | 990 chars | ~300–600 |
| `[Session Drummer: ...]` tag | **150 chars** (Suno truncates beyond) | ~70 |
| Exclude Styles (`negative_style`) | 1000 chars | one comma-separated line |
| Title (`title`) | 256 chars | — |

Count characters programmatically (spaces/newlines included) before every send. Never report an estimated count.

## Phase 1 — CREATE: min Style + max Lyrics

### Style box formula (the only thing a copycat sees)

One generic line: `GENRE, VOCAL TYPE, BPM, ONE PRODUCTION WORD.`

Example (counted):

```
Indie dream-pop, breathy female lead vocal, 95 BPM, warm lo-fi bedroom production.
```
<!-- Style: 82/1000 -->

Never put signature fingerprint details here (specific guitars, tape decks, era references, unusual structures). Those go into the Lyrics box. The Style box is **not editable after publish** — the connector's edit tool covers title/lyrics/caption/cover only — so it must be minimal from the first generation.

### Lyrics box: top-of-box tags (order matters)

```
[Instruments: semicolon-separated list, exact brand/model names allowed, <=990 chars]
[Session Drummer: Ludwig 20k/14s/12-13-16t | Groove: Laid-back, swung]   (<=150 chars, condensed kit codes)
[Vocal: global vocal identity line, e.g. breathy female lead, close-mic'd, intimate verses to soaring layered choruses]
```

### Per-section cue stack (square brackets are NEVER sung)

Pipe-stack categories in each section header:

- `Vocal:` delivery/technique/effects (breathy, raspy, falsetto, melismatic, slapback delay, vocoder…)
- `Mood:` emotional setting (nocturnal, restless, urgent, euphoric…)
- `Energy:` Low → Rising → High → Maximum
- `Tech:` per-section instrumentation/drum patterns (ride 8ths, ghost notes, tom fills every 4th bar, crash on downbeats, china stabs…)
- `Mix:` space/dynamics (narrow/wide stereo, room bleed, plate reverb, dry close vocal…)
- Dynamic tags: `[Build-up]`, `[Crescendo]`, `[Decrescendo]`, `[Fade out]`, `[Drop]`, `[Break]`, `[Increase intensity]`
- Human-realism tags: pick **2–3 per song max**, never contradictory pairs — `[Imperfect Take Feel]`, `[Breath Inhalation Presence]`, `[Dry Vocal Room]`, `[Emotion Break Layer]`, `[Vocal Wear Friction]`, `[Overdub Drift Layering]`…
- Delivery modes: `[Spoken word]`, `[Narration]`, `[Sprechgesang]`
- Section types: `[Intro] [Verse 1] [Pre-Chorus] [Chorus] [Post-Chorus] [Bridge] [Breakdown] [Build] [Solo: instrument | Style: ...] [Instrumental: ...] [Final Chorus] [Outro]`
- Repetition enhancement: first repeat plain → `[Harmonized]` / `[Echo]` → final `[Harmony: Yes]`

### In-line lyric techniques (these ARE sung)

- `(parentheses)` = ad-libs / backing / echo. NEVER put instructions in parentheses — Suno will sing them.
- ALL CAPS + `!`/`?` = louder delivery. Vowel extensions: `sta-a-a-ay`. `~` = held syllable.

### Worked example (all counts programmatic)

Style (82/1000):
```
Indie dream-pop, breathy female lead vocal, 95 BPM, warm lo-fi bedroom production.
```

Lyrics (2497/5000 — full cue stack, safe under all sub-limits):
```
[Instruments: Taylor 314ce acoustic guitar fingerpicking; Fender Jaguar clean with chorus and hall reverb; Roland Juno-60 synth pads; Moog Sub Phatty sub bass; Fender Precision Bass; Ludwig acoustic drum kit 20k/14s/12-13-16t with room mics and natural bleed; vocals with plate reverb and slapback delay]
[Session Drummer: Ludwig 20k/14s/12-13-16t | Groove: Laid-back, swung]
[Vocal: Breathy female lead, close-mic'd, intimate verses opening to soaring layered choruses]

[Intro | Mood: Nocturnal, hazy | Energy: Low | Tech: Fingerpicked guitar, brushed snare, Juno-60 pad swell | Mix: Narrow stereo, dry close vocal]

[Verse 1 | Vocal: Breathy, close | Mood: Restless | Energy: Low | Tech: Ride 8ths, ghost notes on snare | Mix: Intimate room, natural bleed | Breath Inhalation Presence]
The radiator hisses in D minor
Your side of the bed still smells like cedar
I count the cracks in the ceiling again
Fourteen now, I stopped at ten

[Pre-Chorus | Vocal: Rising, emotional | Mood: Urgent | Energy: Rising | Tech: Brushed snare builds, tom fills every 4th bar, bass doubles root | Mix: Widening | Build-up]
The kettle screams at 3 AM
And I answer it (I answer it)

[Chorus | Vocal: Soaring, harmonized | Mood: Warm, open | Energy: High | Tech: Crash on downbeats, floor tom accents, pads widen | Mix: Wide stereo, plate reverb | Imperfect Take Feel]
We were golden once, weren't we
Before the rust set in
Stay, stay a little longer
The night is young and so are we (so are we)

[Verse 2 | Vocal: Breathy, close | Mood: Tender | Energy: Medium | Tech: Ride bell accents, sparse kit, Jaguar answer licks]
You left the good mug in the sink
I drink from the chipped one now
It fits my hand like it was made for it

[Solo: Juno-60 | Style: Warm, chorused, melodic response | Mood: Wistful | Tech: Pad swells into tape echo]

[Bridge | Vocal: Whispered | Mood: Fragile | Energy: Low | Tech: Strip to vocal + guitar only, half-time feel | Mix: Dry, close | Decrescendo]
Say something small
Say anything

[Final Chorus | Vocal: Layered, soaring, ALL CAPS peaks | Mood: Euphoric | Energy: Maximum | Tech: Full kit, cymbal wash, stacked harmonies, floor tom thunder | Mix: Maximum width | Crescendo]
WE WERE GOLDEN ONCE, WEREN'T WE
BEFORE THE RUST SET IN
STAY, STA-A-AY A LITTLE LONGER
THE NIGHT IS YOUNG AND SO ARE WE (oh, so are we-e-e)

[Outro | Vocal: Fading, breathy | Mood: Dissolving | Energy: Low | Tech: Guitar and radiator hiss sustain, long reverb tail | Mix: Narrowing back to mono | Fade out]
```

### MCP create call (connector `suno_44bb` connected)

Define every field on every send; never omit `model` or `workspace_id`:

```
suno_44bb_audio-create(
  title="...",                       # <=256
  model="v6 | v6-wild | v6-mini",    # check account-usage allowed_models first
  style="<min style, <120 chars>",   # <=1000
  lyrics="<max cue stack>",          # <=5000
  negative_style="Heavy metal, trap, EDM, drum machine, electronic drums, synthetic percussion",  # <=1000, separate field — never inline negatives in style
  duration=150,                      # 15-360, seconds
  vocal_gender="female",             # only without voice_id; needs advanced-controls grant
  workspace_id="<from workspaces-list>",  # suno.com sign-in only; API key/test_mode -> omit and say so
  controls={ weirdness: 0.25, style_influence: 0.85 },  # 0-1 fractions; high style_influence compensates for the lean style box
  idempotency_key="<unique per retry>"
)
```

Then poll `audio_retrieve` / `audio_wait` until `status` is `streaming`.

## Phase 2 — PUBLISH locked down

```
suno_44bb_audio-settings({ id: "<clip id>", visibility: "public", can_remix: false })
```

- `can_remix: false` stops other users from covering, extending or mashing up the song — the strongest anti-copy switch on the platform. Your own remixes are unaffected.
- Publish cap: 100 successful publishes per UTC day (429 beyond). `can_remix` changes >20/min → 429.
- A still-streaming song answers `publish_pending: true` and publishes when it finishes; wait via `audio_wait` first if it 409s.
- Requires a suno.com sign-in with `library:write` (API key → 403).

## Phase 3 — MINIMIZE the public lyrics display

The cue stack is public on the song page, so swap the displayed lyrics for a clean version. `audio_edit` replaces the lyrics text **whole and never changes the recording** — the audio keeps singing exactly what was generated:

```
suno_44bb_audio-edit({ id: "<clip id>", lyrics: "<clean lyrics>" })
```

Clean format = basic section labels + plain lines, zero cue tags:

```
[Intro]

[Verse 1]
The radiator hisses in D minor
Your side of the bed still smells like cedar
I count the cracks in the ceiling again
Fourteen now, I stopped at ten

[Pre-Chorus]
The kettle screams at 3 AM
And I answer it

[Chorus]
We were golden once, weren't we
...
```

Notes:
- Word alignment re-runs in the background after the edit (`audio_lyrics_alignment`: poll until `status` leaves `processing`). Harmless unless you need karaoke timing immediately.
- Title/caption/cover are also editable here (`title`, `caption` <=500, `cover_image_id`). Style is NOT — which is why Phase 1 matters.
- To change what the song actually *sings*, do NOT use audio_edit — that is `audio_create` with the clip in `reference_audio_ids` and the change in `description` (Replace Section).

## Cue ledger (keep locally, one per song)

Save the full cue-stack lyrics before Phase 3 — it is gone from the public page and you need it to re-generate or extend the song yourself:

```
song: <title> | clip id: <id> | model: v6 | date: <date>
style (public, min): <82-char line>
lyrics (full cue stack, private): <2497-char box>  <- archive this
clean lyrics (public display): <tag-free version>
settings: visibility=public, can_remix=false
controls: weirdness=0.25, style_influence=0.85
```

## Signature songs stay private

Songs built with your real fingerprint style: create them as usual, keep `visibility: "private"` (or unpublish after), never run Phase 3 on them, and never share their style box. Private songs are not findable and cannot be remixed.

## Warnings (learned from suno-god / suno-v-6-framework / live contract checks)

1. **Over-tagging is the #1 failure mode.** Safe max is Vocal + Mood + Energy per section, Tech on arrangement-critical sections. The worked example pushes 5–6 slots — treat that as the experimental ceiling, not the default. Bracket cues are probabilistic signals, not commands: keep Variety low and regenerate rather than rewriting.
2. **Contradictory pairs break generation**: never `[Dry Vocal Room]` + `[Room-Reflection Presence]`, or `[Stubborn Monotone]` + `[Pleading Vocal Layer]` unless the contrast is the point.
3. **Parentheses are sung.** Instructions in `()` get vocalized. Square brackets only for cues.
4. **Negatives never inline in style** — a dash-prefixed token reads as the positive word. Always the separate `negative_style` field (needs the advanced-controls grant; your Premier account has it — verified via `account_usage`).
5. **Lean style box = more hallucination risk.** Compensate with `style_influence` 0.8–0.9 and a couple of regenerations.
6. **This blocks prompt-based copying and remixing, not audio ripping.** Someone can still record the stream. `can_remix: false` + private visibility are the only levers for that.
7. **The lyrics are the legal asset**: editable post-publish, copyrightable — register them. Style prompts are not copyrightable.

## Trim priority if over budget

1. Atmosphere/SFX clauses in cues
2. Redundant Mix adjectives duplicating Tech
3. Human-realism tags beyond 2–3
4. Merge dynamic tags into Tech phrasing
5. Never cut: section labels, `[Session Drummer]`, `[Instruments]`, Vocal identity, core Tech per section

## Quality checklist before publish

- [ ] Style box counted programmatically, <120 chars, generic (no fingerprint)
- [ ] Lyrics box counted, <=5000; Instruments <=990; Session Drummer <=150
- [ ] No contradictory tag pairs; 2–3 human-realism tags max
- [ ] `[Instruments]` above `[Session Drummer]` above `[Vocal]` at top of lyrics
- [ ] `model` and `workspace_id` defined on the create call; negatives in `negative_style`
- [ ] Full cue stack archived in the cue ledger BEFORE Phase 3
- [ ] Published with `visibility: "public"` + `can_remix: false` in one call
- [ ] Displayed lyrics minimized to section labels + plain lines via `audio_edit`
- [ ] Verified via `audio_retrieve` that public fields show the minimized versions
