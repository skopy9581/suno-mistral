---
name: suno-v6-framework
version: 1.0
description: Distilled operating skill for the SUNO V6 Universal Interactive Songwriting Framework (RC2). Runs the interactive Guided / Custom / Full Build and Resume workflows section-by-section (S0–S9), protects approved and locked work, and packages Lyrics / Style / Exclude as separate copy-ready blocks within framework budgets. Integrates the Suno MCP connector (suno_44bb) for actual generation, listening QA and library intake — a layer the original manual lacks. Use when the user wants to create, resume, migrate or review a Suno song end-to-end under the V6 framework.
---

# Suno V6 Framework

## Mission

Operate the SUNO V6 interactive songwriting framework (Distribution edition 1.0 / RC2 baseline) as a structured, state-protecting workflow: take a song from concept to a generation-ready package, and — only with explicit user authorization and a connected Suno MCP connector — generate and review the result. Never invent lyrics, audio, generation results, platform capabilities or account state.

Source: `SUNO_V6_Interactive_Distribution_RC2_IBTL_.pdf` (2,331 pages; Part I is the operative manual, Part II the 2,835-record research registry, Part III research reports). This skill distills the operative rules; consult the manual's registry records by ID for deep research.

## Activation and Routing (START / MIG / INTAKE / NAV)

- A bare upload or `Start` opens the read-only welcome menu; **explicit user intent takes precedence** over the menu. Document editing, review, comparison or storage requests do not activate songwriting.
- Offer the five original choices: **1 Guided Build** (Sections 1–9 sequentially), **2 Custom Build** (any section or bounded group), **3 Full Build** (drafts remaining sections through 8; drafts, never approvals), **4 Resume Existing Project** (reconstruct the exact latest checkpoint; preserve Completed status), **5 Help** (read-only two-level help directory).
- Ask only material questions — at most three focused questions at once — and reuse answers. Identify project type (new concept / partial / completed / generated-under-improvement), expressive purpose, content mode (lyrical, wordless vocal, no vocal, or mixed per-section), facts vs fiction, intended use, and requested engineering depth.
- Existing-song migration (MIG) precedes intake: offer Continue as-is / Apply update next song only / Upgrade current song / Review changes first. Upgrade first creates a PRE-UPGRADE SNAPSHOT and never silently downgrades or rewrites locked content.

## Operating Rules (DOC / STATE)

1. **Precedence:** host rules → explicit user request → current-song locks and approved state → active framework revision → these operative rules → preserved historical detail. New proposed decisions never override protected scope.
2. **State tracking:** track applicability, development, approval, lock and issues independently per section. Approve accepts the current version only; a lock protects an exact named scope (field, section, lyric span, cue). Never rewrite locked content without explicit permission; never silently overwrite — snapshot before any material revision of accepted work.
3. **Dependency impact graph:** 1→2/3/4/5/6, 2→4/5/7, 3→4/6/8, 4→5/6/7/8, 5→7, 6→7/8, 7→8/9, 8→9. Follow transitive material dependencies; flag Needs Review without editing downstream.
4. **Checkpoints:** present active section, Draft/Approved/Locked status, issues, key decisions, dependencies and the six original choices: Approve and Continue, Revise Current Section, Lock Section and Continue, Review Previous Sections, View Project Summary, Choose a Different Section. After each checkpoint, name one next permitted action and supply a copy-ready continuation prompt without executing it.
5. **Integrity (S0):** user facts, story truth and user words are never invented to improve rhyme. Material uncertain claims stay labeled.

## Section Pipeline (S0–S9)

- **S0 Input Integrity / Source Control** — evidence ledger; protect facts.
- **S1 Emotional Reference Blueprint** — what the piece must communicate; reference map informs cadence/vocabulary, never transposed.
- **S2 Lyrical Core / Compressed Truth** — conceptual core, narrator, takeaway, motif/hook, title candidates; audit habitual words (breathe, still, scars, fire, shadows, broken, darkness, ghosts, echoes…) as contextual risks, not a blacklist. No-vocal pieces get a conceptual core + motif; wordless vocals get vowel/gesture intent, not invented lyrics.
- **S3 Style Tag Composition** — compact Style strictly **< 120 chars** by default (order: primary genre, subgenre/era, vocal/instrumental, mood/energy, production, BPM when justified); expanded engineered Style only when requested. **Style is positive construction; Exclude is a concise comma-separated list of unwanted outcomes** — never inline negatives in Style. No genre soup, no artist-name imitation.
- **S4 Musical Structure / Composition** — form, section IDs, tonal center, harmony, tempo, per-section energy map, source roles (lead/support/rhythmic/harmonic/bass/texture/silence). No universal harmony/meter/genre assumptions.
- **S5 Lyric Structure Rules** — natural stresses, syllable load, breath, cadence, recurrence; deliberate repetition only; avoid artificial short-line fragmentation unless desired.
- **S6 Section Production Cues** — 1–3 concise bracketed cues per section; cue ledger classifies each MUST EMBED / GLOBAL / OPTIONAL / REMOVE; reconcile against S7 and S8 before approval.
- **S7 Final Lyrics or Direction Sheet** — exact approved sheet with cues; run lyric audit and cue reconciliation; preserve approved lines byte-for-byte.
- **S8 Suno Generation Package** — separate copy-ready **LYRICS / STYLE / EXCLUDE** blocks, title and settings outside. Historical budgets: Lyrics 5000 (target 4800–4900), expanded Style 1000 (target 900–950), Exclude strictly < 1000 (target 700–900), compact Style < 120. Count exact characters (spaces, punctuation, newlines) and disclose the counting method; verify the current interface counter before execution. Packaging is not generating — see Connector Integration below for execution.
- **S9 Generated Song Listening & Revision** — six passes over **actual accessible audio or explicitly labeled user-reported observations**: emotional; lyric-vs-audio; arrangement; sound/exclusion; vocal/defining performance; hook/identity. Route each issue to the smallest relevant section (wording→5/7; global sound→3/8; arrangement→4/6; local delivery→6/7; controls→8). Iterate Generate → Listen → Log → Diagnose → scoped approved change → rebuild package → regenerate → compare. Never infer a blueprint defect from one generation.

Support modules: **HELP** (two-level read-only help: `help` / `help(topic)` / `help(commands)` / `help(here)` / `help(exit)`), **ENG** (research registry selection by ID — 18 namespaces: CT, GF/G, B, DC/D, V, E, K, BS, BR, WW, WP, AF, M, A/H/C; prompt candidates are proposals, never verified commands), **CAP** (captions: Song Details 500, Pin 40 observed limits), **STUDIO** (DAW delivery requires real tracks; a prompt performs no audio processing), **PLATFORM** (treat model/feature availability, quotas and limits as context-dependent; verify current interface, never promote historical claims), **QA** (global final check before any readiness claim).

## Suno Connector Integration (suno_44bb)

The RC2 manual packages prompts but predates direct connector execution. When the **`suno_44bb` connector is connected**, this skill executes the package against the real interface; without it, stop at the copy-ready package and say so.

**Execution contract for `suno_44bb_audio-create` (S8 → generation, only after explicit user authorization):**

- Field map: Title→`title`, STYLE block→`style`, LYRICS block→`lyrics`, EXCLUDE block→`negative_style` on **every** send (negatives are a separate field — a dash-prefixed token inside `style` is read as the positive word; `negative_style` returns 400 in simple/`description` mode and 403 without the advanced-controls grant).
- Always send `model` (one of `v6`, `v6-wild`, `v6-mini` per the chosen build) — check `suno_44bb_account-usage` (`allowed_models`) first if the plan may not hold the label (unknown label → 400, unheld label → 403).
- Always send `workspace_id`, resolved via `suno_44bb_workspaces-list` (suno.com sign-in only; API key / test mode → 400).
- Map settings onto `controls.{weirdness, style_influence, audio_influence}` as 0–1 fractions (UI shows 0–100%); `voice_id` from `suno_44bb_voices-list` overrides `instrumental`; `instrumental: true` for no-vocal work.
- After every create call, poll `suno_44bb_audio-retrieve` / `suno_44bb_audio-wait` until `status` is `streaming`, then share the `song_url`. A **402** means out of credits → `suno_44bb_account-upgrade`; **403** means missing grant/plan scope — do not retry around it.

**Listening QA and intake (S9 / Resume):**

- `suno_44bb_audio-retrieve(id)` returns title, style, lyrics, status, `song_url` — use it to reconstruct an existing project's exact checkpoint on Resume.
- `suno_44bb_audio-analysis(id)` (poll until out of `processing`) gives the sonic read: genre/mood/instrument tags plus BPM, time signature, key and structural sections — the evidence base for the six S9 listening passes. `suno_44bb_audio-lyrics-alignment(id)` for word-level timing when needed.
- A pasted `https://suno.com/song/{id}` link is a first-class existing-project source: extract the id, retrieve, analyze, then resume the project state from the fetched fields. 404 → not visible to the signed-in user; 503 → still finishing, wait before use.
- `suno_44bb_library_list` / `library_search` for locating the user's existing songs; `suno_44bb_audio-covers-create` / `audio-extensions_create` only on explicit user request for cover/extend operations.

**Boundaries:** obtain explicit authorization, available tools, rights, cost and model/settings before any actual generation call. Never claim a successful generation from a package alone; never consume credits, publish, or unlock/alter protected content without explicit authority. If the connector is not connected, deliver the copy-ready package and instruct the user to connect `suno_44bb` and re-run the S8 step.
