# Semantic Mapper — Architecture

A visualization platform for exploring the *fine structure* of word meaning: near-synonyms
that differ in subtle ways (`hesitate` vs. `baulk`), and words that resist translation
(`ṣāmid` صامد in Arabic). The goal is the "ah, I see" moment — a learner sees *why* two
similar words are not interchangeable, and picks up vocabulary through contrast rather
than definition.

---

## 1. Design principles

1. **Contrast is the unit of learning.** People don't learn `baulk` from its definition;
   they learn it from how it differs from `hesitate`. Every view is built around
   comparison, not lookup.
2. **Senses and usage frames are first-class.** `baulk at (doing) something` ≈ hesitate,
   while `baulk someone of something` ≈ thwart/deprive. One dot per word loses exactly
   the distinction we care about. Words split into **senses**, and senses carry
   **usage frames** (argument structure, prepositions, typical subjects/objects).
3. **Translation is lossy projection — show the loss.** A word like *ṣāmid* maps to a
   *region* of English (steadfast + resilient + unbowed + dignified endurance under
   siege), not a point. The platform visualizes coverage and what falls outside it,
   instead of pretending a single equivalent exists.
4. **Embeddings for layout, explicit features for explanation.** Vector embeddings place
   words in space ("these are neighbors"), but a learner needs *nameable* differences
   ("baulk implies stronger, often physical recoil; it's less formal in AmE spelling
   *balk*; it takes 'at' + gerund"). Both layers coexist: computed geometry + curated
   semantic dimensions.
5. **Static-first.** The MVP is a data pipeline that emits JSON + a static frontend.
   No servers to run until search/scale demands them.

---

## 2. The core abstraction: Semantic Neighborhoods

The atomic content unit is a **neighborhood**: a small cluster of senses around a shared
concept, annotated with what differentiates them.

```
Neighborhood: "reluctance / holding back" (en)
├── hesitate     — pause from uncertainty; neutral register; no strong object
├── baulk (at)   — recoil from, refuse to proceed; stronger, often visceral
├── waver        — oscillate between options; extended in time
├── balk (AmE)   — spelling variant of baulk
├── demur        — object mildly, formal, often speech-act
└── flinch       — physical/instinctive recoil; momentary
    differentiating dimensions: intensity, duration, formality,
    physicality, volitionality
```

A neighborhood is deliberately small (4–10 senses) — it is a *lesson*, not a thesaurus dump.

## 3. Data model

```mermaid
erDiagram
    LANGUAGE ||--o{ LEXEME : contains
    LEXEME ||--o{ SENSE : "has senses"
    SENSE ||--o{ USAGE_FRAME : "used as"
    SENSE ||--o{ EXAMPLE : "attested in"
    SENSE ||--o{ DIMENSION_SCORE : "scored on"
    DIMENSION ||--o{ DIMENSION_SCORE : defines
    NEIGHBORHOOD ||--o{ SENSE : groups
    NEIGHBORHOOD ||--o{ DIMENSION : "differentiated by"
    SENSE ||--o{ RELATION : "source of"
    RELATION }o--|| SENSE : targets
```

### Entities

| Entity | What it captures | Example |
|---|---|---|
| **Lexeme** | A word/phrase in one language | `baulk` (en), `صامد` (ar) |
| **Sense** | One meaning of a lexeme; carries a short gloss and an embedding vector | `baulk₁` "hesitate/recoil", `baulk₂` "thwart/deprive" |
| **UsageFrame** | Argument structure + prepositions + typical fillers | `baulk₁`: `[subject] baulk at [gerund/NP]`; `baulk₂`: `[subject] baulk [person/animal] of [goal/prey]` |
| **Dimension** | A nameable axis of contrast, scoped to a neighborhood | intensity, formality, duration, volitionality, physicality, register, emotional valence |
| **DimensionScore** | Where a sense sits on a dimension (−2..+2) plus a one-line justification | `baulk₁` intensity: +1 "stronger than hesitate — implies refusal, not just pause" |
| **Example** | Attested or curated sentence, with the target word marked; optionally a *minimal pair* (same sentence, swapped word, acceptability judgment) | "The horse **baulked** at the fence." / ✗ "The horse *hesitated* at the fence" (grammatical but loses the recoil) |
| **Relation** | Typed edge between senses | `near_synonym`, `hypernym`, `register_variant`, `spelling_variant`, `translation_of` (cross-language, with **fidelity 0–1** and a `loss_note`) |
| **Neighborhood** | Curated cluster of senses + the dimensions that differentiate them + a prose intro | "reluctance / holding back" |

### The untranslatability case

`translation_of` relations with fidelity < 1 are the mechanism. *ṣāmid* gets edges to
`steadfast` (0.7, "loses the context of endurance under siege/oppression"),
`resilient` (0.6, "loses the moral/dignity connotation"), etc. A sense whose best
outgoing translation fidelity is low is flagged **untranslatable** and rendered
specially (see Translation Lens below). The `loss_note` on each edge is the learning
content: it names exactly what the projection drops.

### Storage format

MVP: one JSON file per neighborhood, plus a global index — versioned in-repo, human-editable,
diffable in PRs (content contributions are code contributions):

```
data/
  index.json                      # all neighborhoods, languages, search index
  neighborhoods/
    en/reluctance-holding-back.json
    ar/sumud-steadfastness.json   # cross-language neighborhoods allowed
  schemas/neighborhood.schema.json  # JSON Schema, validated in CI
```

Later (phase 3+): Postgres + pgvector when full-text/semantic search over thousands of
neighborhoods outgrows a client-side index.

## 4. Pipeline (content production)

Content is **LLM-drafted, human-approved**. Subtle semantics is exactly where LLMs are
strong as drafters and unreliable as sole authorities, so the pipeline generates
candidates and a reviewer merges them via PR.

```mermaid
flowchart LR
    A[Seed word or word pair] --> B[Sense splitter\nLLM + Wiktionary/WordNet]
    B --> C[Neighborhood builder\nembedding kNN + LLM filter]
    C --> D[Dimension annotator\nLLM proposes axes + scores + justifications]
    D --> E[Example miner\ncorpora + LLM minimal pairs]
    E --> F[Embedding + 2D projection\nmultilingual model + UMAP]
    F --> G[JSON draft → PR → human review → merge]
```

- **Embeddings:** a multilingual sentence-embedding model, embedding each *sense in
  context* (gloss + example sentences averaged), not the bare word form — this is what
  separates `baulk₁` from `baulk₂`.
- **Projection:** UMAP to 2D, computed *per neighborhood* (local geometry is what
  matters; a global map is a phase-2 "atlas" feature). Precomputed in the pipeline —
  the frontend never runs ML.
- **Sources:** Wiktionary (senses, licenses permit), Tatoeba/OpenSubtitles (examples),
  LLM (dimensions, minimal pairs, loss notes — always marked as machine-drafted until
  reviewed).

## 5. Frontend & views

React + TypeScript + Vite, D3 for custom views. Static build, deployable on GitHub Pages.

### View 1 — Neighborhood map (the home of a lesson)
2D scatter of the neighborhood's senses (UMAP layout), sized by frequency, connected by
relation edges. Hovering a sense highlights its usage frames; the two senses of `baulk`
appear as *two distinct points* with a thin "same word" tether — which is itself the
lesson that one word straddles two meanings.

### View 2 — Contrast panel (the "ah, I see" view)
Select 2–3 senses → side-by-side comparison:
- **Dimension bars**: aligned diverging bars per dimension (e.g. intensity: hesitate ▮ vs baulk ▮▮▮), each with its one-line justification on hover.
- **Usage frames** side by side, differences highlighted (`at + gerund` vs bare complement).
- **Minimal pairs**: the same sentence with each word swapped in, marked ✓ / ✗ / "changes meaning to…". This is the highest-value learning artifact.

### View 3 — Translation lens (untranslatables)
Pick a source sense and a target language. The source sense renders as a **region** (a
hull over its partial translations in the target language's embedding space); each
covered word shows its fidelity, and the *uncovered remainder* is labeled with the loss
notes — a direct picture of "projection to a lower-dimensional space" and why *ṣāmid*
needs a paragraph in English.

### View 4 — Atlas (phase 2)
Zoomable global map of all neighborhoods (deck.gl if point count demands it); entry
point for browsing rather than searching.

### UX flow
```
search word → land on its neighborhood map → tap senses to build a contrast
panel → flip to translation lens if cross-language → save word to review list
```

## 6. System architecture by phase

```
Phase 1 (MVP)                      Phase 2                       Phase 3
─────────────                      ───────                       ───────
Python pipeline (offline)          + Atlas view                  + FastAPI backend
  → data/*.json in repo            + client-side search index    + Postgres/pgvector search
React static site (GH Pages)       + review-list (localStorage)  + on-demand LLM explain
Human-curated ~10 neighborhoods    + contribution guide          + accounts, spaced repetition
```

**Deliberate MVP exclusions:** no backend, no auth, no live LLM calls, no global map.
The riskiest part of this product is *content quality and the contrast UX*, not
infrastructure — Phase 1 exists to validate that a neighborhood + contrast panel
actually produces the "ah, I see" moment.

## 7. Repository layout

```
semantic_mapper/
├── pipeline/            # Python: sense splitting, embedding, UMAP, LLM drafting
│   ├── pyproject.toml
│   └── semantic_pipeline/
├── data/                # versioned content (JSON) + JSON Schemas
├── web/                 # React + TS + Vite frontend
│   └── src/
│       ├── views/       # NeighborhoodMap, ContrastPanel, TranslationLens
│       ├── model/       # TS types mirroring the JSON schema
│       └── lib/
└── ARCHITECTURE.md
```

## 8. Open questions (to resolve before implementation)

1. **First language pair** — English-only neighborhoods first, or English↔Arabic from
   day one? (Arabic forces RTL, root-morphology display, and the translation lens early —
   harder, but it's the differentiating feature.)
2. **Dimension vocabulary** — fixed global set of dimensions vs. free per-neighborhood
   axes? (Proposal: free per-neighborhood, with a soft recommended list, since the
   *relevant* contrasts differ per cluster.)
3. **Acceptability judgments** in minimal pairs are prescriptive claims — how much
   hedging/citation do they need?
4. **Embedding model choice** — quality vs. pipeline weight; needs a small bake-off on
   ~5 hand-built neighborhoods.
