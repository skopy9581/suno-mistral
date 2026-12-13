# Suno Songwriter & Album Concept Designer

A suite of Vibe Code skills specialized for AI music creation, heavily optimized for Suno AI prompts.

## Included Skills

### 1. Suno Songwriter
Specialized in formatting and enriching lyrics with technical Suno AI tags (`[Verse]`, `(ad-libs)`, etc.). It preserves your lyrics while adding proper meta tags and structural elements for high-quality music generation.
- **Location**: `skills/suno-songwriter/SKILL.md`

### 1b. Suno-God (v6 God Mode)
A Premier power-user Suno v6 prompt engineer (v6 / v6-wild / v6-mini) optimized for Premier + Studio 2.0. It designs high-detail, producer-grade Style prompts, lyric structures, section cues, vocal direction, and arrangement targets with **no artificial prompt ceilings**. It emits a `MODEL / STYLE PROMPT / LYRICS / SETTINGS` brief and includes a Studio 2.0 prompting layer. It interoperates with `suno-music-researcher` (research files) and `album-concept-designer` (`musical_identity.md` instrumentation) just like Suno Songwriter.
- **Location**: `skills/suno-god/SKILL.md`

### 1c. Suno Cover Artist

A cover-transformation specialist. Paste an existing song's Style box and Lyrics box — or, when the Suno MCP connector is connected, a suno.com song link, which the skill reads for title, style, lyrics, and audio analysis — name a target aesthetic (e.g. "cover to indie chamber-folk"), and it emits a clean prose Style prompt, a plain comma-separated Exclude Styles list, and lyrics formatted with whitespace phrasing notation (gap-spacing, word isolation, vowel sustain, mantra loops). It also repairs the classic cover-prompt failure modes: inlined `‑negatives` that inject banned genres, self-negated style descriptors, tag-soup formatting, and character-budget overflow.
- **Location**: `skills/suno-cover-artist/SKILL.md`

### 1d. Suno-God-Min (Minimum Public Fingerprint)
An anti-copy publishing workflow for Suno v6. Creates songs with a minimal generic Style box (<120 chars) while loading every production cue into the never-sung bracket tags of the Lyrics box, then publishes with `can_remix: false` and swaps the public lyrics display for a clean tag-free version via the `suno_44bb` connector. The audio keeps the full production; the public page exposes nothing actionable. Includes verified field budgets, a worked max-cue example, the connector call shapes, a per-song cue ledger, and trim/warning rules.
- **Location**: `skills/suno-god-min/SKILL.md`

### 2. Album Concept Designer
A creative director for building complex conceptual albums. It handles world-building, storyline, character profiles, and narrative tracklists. It generates an "Album Bible" and track specifications.
- **Location**: `skills/album-concept-designer/SKILL.md`

### 3. Suno Music Researcher
A studio-grade music research specialist. Provides deeply detailed technical breakdowns of musical styles, instrumentation, production techniques, and sonic characteristics.
- **Location**: `skills/suno-music-researcher/SKILL.md`

## Installation

### For Vibe Code

Simply reference the skills directory when setting up your Vibe Code environment:

```
Skills Directory: /path/to/suno-mistral/skills
```

Or copy individual SKILL.md files to your Vibe Code skills folder.

## Usage

### Suno Music Researcher
Use when you need comprehensive musical analysis to inform your album design or track creation.

**Example Input:**
```
Analyze 90s alternative rock style
```

**Output:** Complete 12-section technical profile with studio-grade instrumentation details.

### Album Concept Designer
Use when you want to build a cohesive album story, define characters, set the musical style, create a tracklist, or generate an Album Bible.

**Example Input:**
```
Let's create a concept album about urban alienation
```

**Output:** Interactive workflow guiding you through concept, world-building, characters, narrative arc, and musical identity.

### Suno Songwriter
Use when you have raw lyrics or need to finalize a song prompt with proper Suno AI formatting.

**Example Input:**
```
LYRICS:
Staring at the ceiling at 3 AM
Thoughts racing through my head again

STYLE:
Indie pop, emotional, female vocals, 95 BPM, melancholic but hopeful
```

**Output:** Formatted Style Block + Enriched Lyrics with meta tags ready for Suno AI.

## Workflow Integration

The three skills work together seamlessly:

1. **Suno Music Researcher** → Generates detailed musical profiles
2. **Album Concept Designer** → Uses research to create Album Bible with track specifications
3. **Suno Songwriter** → Formats final lyrics with proper Suno AI tags

## License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Development Guidelines

### Path Conventions
**CRITICAL:** All file paths in skill instructions must use **relative paths** from the skill's own directory, NOT absolute paths.

- ✅ **Correct:** `research/[artist_name].md` (relative to skill directory)
- ❌ **Wrong:** `/home/user/skills/suno-music-researcher/research/[artist_name].md` (absolute)
- ❌ **Wrong:** `/workspace/github__skopy9581__suno-mistral/skills/suno-music-researcher/research/[artist_name].md` (absolute)

**Why:** Vibe Code runs skills from their installed directory. Users pull updates from GitHub to their local skills folder. Absolute paths will not work across different installations.

**Cross-Skill References:**
- suno-songwriter and suno-god both look for research files in: `suno-music-researcher/research/[artist_name].md`
- album-concept-designer creates files in its own directory
- suno-music-researcher writes to: `research/[artist_name].md`

### Testing Paths
After updating any skill that references file paths:
1. Verify the path is relative to the skill directory
2. Test that the dependent skill can find the file
3. Ensure no absolute paths remain in the code

### Connector Contract Tests
Run the Suno MCP connector send-contract tests (Python 3 stdlib only) from the repo root:

```
python3 testing/test_connector_negatives.py
```

They verify that negatives (Exclude Styles / Negative Styles) are always sent as the separate `negative_style` field on `suno_44bb` create calls — never dropped, never inlined in the Style box. See `testing/README.md`.

