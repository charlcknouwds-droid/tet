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
- **Human involvement**: checkpoint after outline and after each act.
- **Embedder**: local `bge-small-en` (no extra API cost).

**Open decisions for you**
1. Target length & genre — any hard preference, or infer from premise?
2. How hands-on? (approve-outline-only vs. approve every act vs. fully auto)
3. Local embedder OK, or is a hosted embeddings provider preferred?
4. Export format priority: Markdown / EPUB / DOCX?
```
