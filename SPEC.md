# Spec: Multi-Agent AI Novel Writer on DeepSeek

A system that turns a short premise into a coherent, novel-length manuscript
by coordinating a team of specialized LLM sub-agents against the **DeepSeek
API**. Agents share a single source of truth (the **Story Bible**) plus a
vector memory, and are driven by a deterministic **Orchestrator** through a
develop → draft → revise → assemble pipeline.

---

## 1. Goals & non-goals

**Goals**
- From a short premise + a few knobs, produce a coherent **60k–120k word**
  manuscript.
- Hold continuity across the whole book: characters, world rules, timeline,
  who-knows-what, foreshadow/payoff, voice, POV, tense.
- Be **resumable, inspectable, and steerable** — a human can approve, edit
  the Bible, and request rewrites at checkpoints.
- Be **cheap and predictable** by exploiting DeepSeek's low token cost and
  context caching, with a hard budget guard.

**Non-goals**
- Not a real-time chat product. Not model fine-tuning. UI is out of scope —
  a CLI + library API is enough. No cover art / marketing.

---

## 2. Why DeepSeek, and how we use it

DeepSeek exposes an **OpenAI-compatible** API (`base_url=https://api.deepseek.com`),
so the standard `openai` SDK works with a different key + base URL.

**Two models, routed by task:**

| Model | Use for | Why |
|---|---|---|
| `deepseek-chat` (V3) | prose, summarization, fact extraction, formatting | fast, cheap, strong at long-form and structured output |
| `deepseek-reasoner` (R1) | planning, outlining, continuity checking, critique | explicit chain-of-thought; better at multi-constraint reasoning |

**Capabilities we lean on**
- **JSON output mode** (`response_format={"type":"json_object"}`) for every
  structured agent (Bible edits, outlines, continuity reports).
- **Tool/function calling** for agents that read/write specific Bible slices.
- **Context caching** — DeepSeek automatically caches repeated prompt
  prefixes. We order every prompt as `[stable system + Bible slice] → [volatile
  task]` so the expensive shared context is a cache hit.

**Important gap:** DeepSeek does **not** offer an embeddings endpoint. The
vector-memory layer therefore uses a **separate embedder** — default a local
`bge-small-en` / `sentence-transformers` model (no extra API cost, runs on
CPU), swappable for a hosted embeddings provider. This is the one hard
external dependency beyond DeepSeek.

---

## 3. Agent roster

Each agent is a pure function with a typed input/output contract. "Reasoning"
agents use R1; "generative/mechanical" agents use V3.

| # | Agent | Model | Responsibility | Reads | Writes |
|---|---|---|---|---|---|
| 0 | **Orchestrator** (Showrunner) | code + R1 for judgment | runs the state machine, builds scene briefs, routes agents, enforces budget, manages checkpoints | all | progress |
| 1 | **Concept** | R1 | premise → logline, genre, themes, tone, audience, comps, length target | meta | meta |
| 2 | **Worldbuilder** (Loremaster) | R1 | settings, rules (magic/tech), factions, geography, timeline anchors | meta | world |
| 3 | **Character architect** | R1 | cast, goals, arcs, relationships, distinct voices | meta, world | characters |
| 4 | **Plot architect** (Outliner) | R1 | act structure, chapter/scene list, beats, POV plan, tension curve | meta, world, characters | outline |
| 5 | **Prose writer** | V3 | drafts **one scene** from its brief + retrieved context + style guide | scene brief slice | manuscript (draft) |
| 6 | **Continuity checker** | R1 | validates a draft against the fact ledger + character knowledge-state; emits contradiction list | draft, canon, characters | flags |
| 7 | **Line editor** | V3 | polish prose, enforce style guide, POV/tense discipline, vary rhythm, kill AI-tells | draft, style | manuscript (clean) |
| 8 | **Critic** (dev editor) | R1 | per-chapter/act: pacing, stakes, arc progress; can demand rewrite or micro-replan | chapters, outline | flags |
| 9 | **Summarizer / Memory** | V3 | after each scene: extract events + state deltas + new facts, update Bible & write vector records | final scene | canon, characters, memory |

---

## 4. Shared state — the Story Bible

The single source of truth. Structured, versioned, persisted (SQLite +
JSON columns). Agents read **specific slices**, never the whole thing.

```
Bible
├─ meta         title, logline, genre, themes, tone, POV, tense, length_target
├─ world        locations[], rules[], factions[], timeline_anchors[]
├─ characters   [ {id, name, role, goal, arc, voice, relationships,
│                  knowledge_state, physical_traits} ]
├─ outline      acts[] → chapters[] → scenes[] {id, goal, beats[], pov,
│                  setting, enters_state, exits_state, status}
├─ canon        fact ledger: [ {fact, established_in: scene_id, subjects[]} ]
├─ open_loops   foreshadow/payoff, Chekhov's guns: {planted_in, pays_off_in?}
├─ manuscript   chapters → scenes → {draft, clean, revisions[]}
└─ progress     cursor, budget_spent, open_flags[], checkpoints[]
```

**Memory layers**

- **L1 Working context** — current scene brief + previous-scene summary. Small.
- **L2 Story Bible** — compressed structured facts, always available.
- **L3 Vector store** — chunked scene summaries + key passages for semantic
  recall ("find every prior mention of the locket").
- **L4 Cold manuscript** — full prose, retrieved only on demand.

The prose writer never sees the whole novel — it sees a **scene brief**
assembled deterministically from L1 + relevant L2 slices + L3 retrieval.

---

## 5. Pipeline & control flow

The Orchestrator is a finite state machine. Agents are typed steps; invalid
JSON triggers a repair-retry loop.

```
Phase 0  Intake      premise + knobs (genre, length, POV, tense, heat, comps)
Phase 1  Develop     Concept → Worldbuilder → Characters → Plot outline
                     ── CHECKPOINT: human approves/edits the outline ──
Phase 2  Draft loop  per scene, in outline order:
                       a. Orchestrator builds scene brief
                       b. Prose writer drafts
                       c. Continuity checker validates → flags
                       d. (if flags) writer revises the flagged parts
                       e. Line editor polishes
                       f. Summarizer updates Bible + vector memory
                       g. autosave / checkpoint
                     per chapter/act: Critic reviews → may trigger rewrite
                     or micro-replan by the Plot architect
Phase 3  Revise      global passes: continuity sweep, pacing/arc, style
Phase 4  Assemble    compile manuscript → Markdown / EPUB / DOCX + front matter
```

Scenes are drafted **sequentially** because each depends on prior state.
Independent Phase-1 work (individual character sheets, unrelated locations)
**can run in parallel**.

---

## 6. Coherence strategy (the hard part)

1. **Single source of truth.** All facts live in the Bible; agents receive
   slices, so nobody hallucinates from stale context.
2. **Fact ledger with provenance.** Every established fact records the scene
   that created it. The continuity checker diffs each new scene against it.
3. **Character knowledge-state.** Each character tracks what they know and
   when they learned it — prevents "characters knowing things they shouldn't."
4. **Rolling recap.** A "Previously…" summary is injected into every scene
   brief so the writer stays anchored without the full text.
5. **Retrieval for long-range callbacks.** L3 surfaces earlier mentions so
   setups pay off (open-loops tracker).
6. **Deterministic scene briefs.** The writer is constrained by an explicit
   brief (goal, entering/exiting state, POV, must-hit beats) — not free rein.
7. **Style guide everywhere.** POV, tense, tone, banned AI-tells; enforced by
   the line editor.

---

## 7. Cost & performance

- **Model routing** (R1 for thinking, V3 for bulk) keeps most tokens cheap.
- **Context caching**: stable-prefix ordering turns the repeated Bible into
  cache hits.
- **Per-scene token caps**; scenes target ~1,200–2,500 words.
- **Budget guard** in the Orchestrator: hard ceiling on tokens/$$ → stop and
  checkpoint rather than blow past.
- **Rate limits**: exponential backoff (tenacity).
- Order-of-magnitude: a ~90k-word novel with editing passes is a few dollars
  on DeepSeek pricing — cheap enough to iterate.

---

## 8. Failure modes & mitigations

| Failure | Mitigation |
|---|---|
| Invalid JSON from an agent | schema-validate (pydantic) → repair prompt → retry N times |
| Continuity drift | fact ledger + continuity checker gate before a scene is accepted |
| Repetitive "AI voice" | style guide, banned-phrase list, critic pass, temperature variety |
| Context overflow | summarize + retrieve; never dump full manuscript into a prompt |
| Runaway cost | budget guard halts and checkpoints |
| Rate limit / transient error | exponential backoff, resume from last checkpoint |
| Plot stalls / sagging middle | critic escalates to Plot architect for a scene-level micro-replan |

---

## 9. Suggested tech stack & layout

- **Python 3.11+**, `openai` SDK pointed at DeepSeek.
- **pydantic** for every agent I/O schema + validation/repair.
- **SQLite** for Bible + manuscript (JSON columns); **sqlite-vec / Chroma**
  for L3 with a local `bge-small` embedder.
- **tenacity** for retries/backoff; **typer** CLI; optional **FastAPI**.

```
storywriter/
├─ clients/deepseek.py        # V3/R1 wrappers, caching-aware prompt builder
├─ agents/                    # one module per agent, each a typed function
│   ├─ concept.py  world.py  characters.py  plot.py
│   ├─ prose.py  continuity.py  editor.py  critic.py  summarizer.py
├─ orchestrator/state_machine.py
├─ bible/  models.py  store.py  ledger.py     # pydantic + SQLite
├─ memory/ vector_store.py  embedder.py
├─ export/ markdown.py  epub.py  docx.py
├─ cli.py
└─ config.py                  # models, budgets, knobs, defaults
```

---

## 10. Milestones

- **M0** — DeepSeek client (V3+R1), Bible schema, SQLite store, config.
- **M1** — Develop phase: Concept → World → Characters → Outline, with the
  human checkpoint.
- **M2** — Single scene end-to-end: brief → draft → continuity → edit →
  summarize → Bible update.
- **M3** — Full drafting loop + vector memory + budget guard + resume.
- **M4** — Revision passes (continuity sweep, pacing, style) + export.
- **M5** — CLI, checkpoints, human steering ("regenerate scene", edit Bible).

---

## 11. Defaults chosen (override at intake)

- **Length**: 90k words · **Structure**: three-act, ~30 chapters.
- **POV/tense**: third-person limited, past tense.
- **Genre**: taken from the premise; no default imposed.
- **Human involvement**: **one checkpoint after the outline**; then autonomous
  drafting to completion or the budget cap. (Optional per-act checkpoints are
  available but off by default.)
- **Embedder**: local `bge-small-en` (no extra API cost).

**Open decisions for you**
1. Target length & genre — any hard preference, or infer from premise?
2. How hands-on? (approve-outline-only vs. approve every act vs. fully auto)
3. Local embedder OK, or is a hosted embeddings provider preferred?
4. Export format priority: Markdown / EPUB / DOCX?

---

## Appendix A — Agent I/O schemas

Every agent is a typed function: JSON in, validated JSON out (pydantic). On a
schema violation the Orchestrator sends a repair prompt and retries. Below are
the load-bearing contracts; the rest follow the same shape.

**A.1 Plot architect** (`plot.py`, R1) — turns the approved concept/world/cast
into the outline that drives everything downstream.

```jsonc
// INPUT
{
  "meta": { "logline": "...", "genre": "...", "themes": ["..."],
            "tone": "...", "length_target_words": 90000,
            "pov": "third_limited", "tense": "past" },
  "world": { "locations": [...], "rules": [...], "factions": [...] },
  "characters": [ { "id": "c1", "name": "...", "goal": "...", "arc": "..." } ],
  "structure": "three_act"
}
// OUTPUT
{
  "acts": [
    { "id": "a1", "purpose": "setup", "tension_target": 0.3,
      "chapters": [
        { "id": "ch1", "title": "...", "pov": "c1",
          "scenes": [
            { "id": "s1", "goal": "establish X and the inciting lack",
              "beats": ["...", "..."], "setting": "loc_harbor",
              "characters_present": ["c1", "c2"],
              "enters_state": "c1 does not know about the locket",
              "exits_state": "c1 possesses the locket",
              "plants_open_loop": "locket",
              "est_words": 1800 }
          ] } ] } ]
}
```

**A.2 Prose writer** (`prose.py`, V3) — drafts exactly one scene from a
deterministic brief. It never sees the whole novel.

```jsonc
// INPUT (the "scene brief", assembled by the Orchestrator)
{
  "scene": { /* one scene object from the outline */ },
  "style_guide": { "pov": "third_limited", "tense": "past",
                   "tone": "...", "banned_phrases": ["a testament to", "..."] },
  "previously": "One-paragraph rolling recap of the prior scene.",
  "retrieved_context": [
    { "source": "s1", "text": "Prior mention of the locket: ..." }
  ],
  "character_voices": { "c1": "clipped, wry, avoids feelings" },
  "constraints": { "target_words": 1800, "must_not_reveal": ["villain identity"] }
}
// OUTPUT
{ "scene_id": "s7", "prose": "…full scene text…", "word_count": 1846 }
```

**A.3 Continuity checker** (`continuity.py`, R1) — gates a draft before it is
accepted. Diffs the draft against the fact ledger + character knowledge-state.

```jsonc
// INPUT
{ "draft": { "scene_id": "s7", "prose": "..." },
  "canon": [ { "fact": "Mara's eyes are grey", "established_in": "s2",
               "subjects": ["c1"] } ],
  "knowledge_state": { "c2": { "knows_villain_identity": false } } }
// OUTPUT
{ "accept": false,
  "flags": [
    { "severity": "high", "type": "contradiction",
      "detail": "Mara's eyes described as brown; canon (s2) says grey.",
      "span": "…her brown eyes…", "suggested_fix": "grey" },
    { "severity": "medium", "type": "knowledge_leak",
      "detail": "c2 references the villain's name but has not learned it." }
  ] }
```

**A.4 Summarizer / Memory** (`summarizer.py`, V3) — the only agent that mutates
canon after a scene is accepted. Its output is applied as a Bible transaction.

```jsonc
// OUTPUT (applied atomically to the Bible)
{ "recap": "One-paragraph summary for the next scene's brief.",
  "new_facts": [ { "fact": "c1 now possesses the locket", "subjects": ["c1"] } ],
  "knowledge_updates": { "c1": { "knows_about_locket": true } },
  "open_loops": { "locket": { "status": "planted", "scene": "s7" } },
  "vector_records": [ { "id": "s7", "text": "…embed-ready summary…" } ] }
```

---

## Appendix B — Sequence diagrams

**B.1 Develop phase → outline checkpoint** (runs once)

```mermaid
sequenceDiagram
    actor U as Human
    participant O as Orchestrator
    participant C as Concept (R1)
    participant W as Worldbuilder (R1)
    participant Ch as Characters (R1)
    participant P as Plot architect (R1)
    participant B as Story Bible

    U->>O: premise + knobs
    O->>C: expand premise
    C-->>B: write meta
    O->>W: build world (reads meta)
    W-->>B: write world
    O->>Ch: design cast (reads meta, world)
    Ch-->>B: write characters
    O->>P: outline (reads meta, world, characters)
    P-->>B: write outline
    O-->>U: present outline
    U->>O: approve / edit  ── only checkpoint ──
    Note over O: proceed to autonomous drafting
```

**B.2 Per-scene drafting loop** (repeats for every scene, sequentially)

```mermaid
sequenceDiagram
    participant O as Orchestrator
    participant M as Memory (L3)
    participant Pr as Prose (V3)
    participant Co as Continuity (R1)
    participant Ed as Editor (V3)
    participant Su as Summarizer (V3)
    participant B as Story Bible

    O->>B: read scene + slices
    O->>M: retrieve long-range context
    M-->>O: relevant passages
    O->>Pr: scene brief
    Pr-->>O: draft
    O->>Co: validate draft vs canon
    alt flags found
        Co-->>O: flags
        O->>Pr: revise flagged spans
        Pr-->>O: revised draft
    else clean
        Co-->>O: accept
    end
    O->>Ed: polish (style guide)
    Ed-->>O: clean scene
    O->>Su: extract facts + summary
    Su-->>B: commit facts, knowledge, open_loops
    Su-->>M: write vector record
    O->>B: autosave / checkpoint
    Note over O: budget guard checked each iteration
```

---

## Appendix C — Prompt templates

Convention: a stable **system prompt** carries role + rules + the Bible slice
(cache-friendly prefix); a volatile **user prompt** carries the task. All
structured agents request `response_format={"type":"json_object"}`.

**C.1 Prose writer (V3)**

```
SYSTEM:
You are a novelist writing ONE scene of a larger book. Obey the style guide
exactly: {pov} POV, {tense} tense, tone "{tone}". Never use these phrases:
{banned_phrases}. Do not summarize or skip ahead — dramatize the scene fully
in the target length. You only know what is in this brief; do not invent
canon facts about the world or characters beyond it.

USER:
SCENE GOAL: {scene.goal}
BEATS TO HIT (in order): {scene.beats}
SETTING: {setting}   CHARACTERS PRESENT: {characters_present}
STATE AT START: {enters_state}
STATE AT END (must be true by the last line): {exits_state}
DO NOT REVEAL: {must_not_reveal}
PREVIOUSLY: {previously}
RELEVANT EARLIER DETAILS: {retrieved_context}
CHARACTER VOICES: {character_voices}
TARGET LENGTH: ~{target_words} words.
Return JSON: { "scene_id", "prose", "word_count" }.
```

**C.2 Continuity checker (R1)**

```
SYSTEM:
You are a continuity editor. Compare the draft ONLY against the provided
canon and knowledge-state. Report contradictions of established facts,
timeline errors, and knowledge leaks (a character acting on information they
have not yet learned). Do not critique prose quality. Be strict; when unsure,
flag as low severity. Reason step by step before answering.

USER:
CANON: {canon}
KNOWLEDGE STATE: {knowledge_state}
DRAFT: {draft.prose}
Return JSON: { "accept": bool, "flags": [ {severity, type, detail, span,
suggested_fix} ] }.  severity ∈ {low,medium,high}; type ∈
{contradiction, timeline, knowledge_leak, character_voice}.
```

**C.3 Summarizer / Memory (V3)**

```
SYSTEM:
You maintain the Story Bible. From the accepted scene, extract only NEW,
durable canon: facts that later scenes must respect, changes to what
characters know, and the status of any planted/paid-off setups. Do not
restate pre-existing canon. Keep the recap to one paragraph.

USER:
ACCEPTED SCENE: {clean_prose}
EXISTING OPEN LOOPS: {open_loops}
Return JSON: { "recap", "new_facts":[{fact,subjects}],
"knowledge_updates":{...}, "open_loops":{...}, "vector_records":[{id,text}] }.
```
```
