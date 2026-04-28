# Daily Reflection Tree — DT Fellowship R1 Submission

**Candidate:** Abhishek | **Assignment:** The Daily Reflection Tree | **Stack:** HTML/JS + JSON

---

## What's In This Repository

```
/tree/
  reflection-tree.json     ← Part A: The full deterministic tree (41 nodes)
  tree-diagram.md          ← Part A: Mermaid visual diagram of all branches

/agent/
  reflection-agent.html    ← Part B: Single-file web app (no server needed)

/transcripts/
  persona-1-transcript.md  ← Victor / Contributor / Altrocentric path
  persona-2-transcript.md  ← Victim / Entitled / Self-Centric path

write-up.md                ← Design rationale (2 pages)
README.md                  ← This file
```

---

## How to Read the Tree

**`reflection-tree.json`** is the canonical source of truth. To trace any conversation path:

1. Start at node `START`
2. Follow the `next` field for non-question nodes
3. At `question` nodes, pick any option and follow its `next` field
4. At `decision` nodes, evaluate the `rules` array against current `state.answers`
5. At `reflection` nodes, follow `next` after reading
6. At `A3_D_SUMMARY`, tally all accumulated signals and pick the dominant per axis → route to the matching summary

Every question has 3–5 fixed options. Every option leads to a known node. Same answers → same path. Always.

---

## How to Run the Agent

**Part B is a single HTML file. No server, no dependencies, no build step.**

```bash
# Option 1: Open directly in browser
open agent/reflection-agent.html

# Option 2: Serve locally if needed
python3 -m http.server 8000
# Then open: http://localhost:8000/agent/reflection-agent.html
```

The agent:
- Loads the full tree from embedded JSON (no runtime API calls)
- Walks the tree, auto-advancing on bridges and reflections
- Branches deterministically based on your answers
- Accumulates axis signals and produces a personalized summary
- Shows a session transcript at the end

---

## Node Count

| Type | Count |
|------|-------|
| start | 1 |
| question | 16 |
| decision | 5 |
| reflection | 9 |
| bridge | 2 |
| summary | 4 |
| end | 1 |
| **Total** | **41** |

Minimum required: 25 total, 8 question, 4 decision, 4 reflection, 2 bridge, 1 summary. ✅ All met.

---

## Guardrails Against AI Hallucination (Assignment Requirement)

The assignment explicitly requires guardrails. Here's how they're built into the design itself:

1. **No LLM at runtime.** The agent makes zero API calls. All text is pre-authored. Hallucination is structurally impossible.
2. **Fixed options only.** No free text means no ambiguous input to misclassify.
3. **Deterministic routing.** Decision nodes use exact string matching, not semantic inference.
4. **Interpolation, not generation.** Reflection templates use `{placeholder}` substitution from captured answers — no generated text.
5. **Signal tallying.** The summary logic is a simple counter comparison — no model judgment involved.

---

## Psychological Sources

- Rotter, J.B. (1954). *Social Learning and Clinical Psychology* — Locus of Control
- Dweck, C. (2006). *Mindset: The New Psychology of Success* — Growth vs Fixed Mindset
- Campbell, W.K. et al. (2004). *Psychological Entitlement Scale* — Axis 2 framing
- Organ, D.W. (1988). *Organizational Citizenship Behavior* — Contribution questions
- Maslow, A. (1969). *The Farther Reaches of Human Nature* — Self-transcendence (Axis 3)
- Batson, C.D. (2011). *Altruism in Humans* — Perspective-taking

---

*Built for the DT Fellowship recruitment process. The tree is the product. The LLM was the power tool.*
