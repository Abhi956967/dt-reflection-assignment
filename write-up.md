# Write-Up: Design Rationale — The Daily Reflection Tree

**Author:** Abhishek | **Assignment:** DT Fellowship R1 | **Part A**

---

## Why These Questions

The hardest constraint in this assignment is the one that makes it most interesting: **no free text, no LLM, no ambiguity**. Every question had to present options that are genuinely distinguishable — where two employees with different psychological orientations would pick different answers *honestly*, not strategically.

I spent the majority of design time on question framing, not on code.

### Axis 1 — Locus: Opening with Metaphor

The opening question — *"If today had a weather report, what would it say?"* — is not a trick. It's a design choice. A direct prompt like "Rate your productivity 1–5" triggers self-evaluation anxiety in a tired employee. A weather metaphor does two things:

1. **Lowers defensiveness.** Describing a storm isn't an admission of failure. It's descriptive. Employees answer more honestly.
2. **Seeds the vocabulary.** "Stormy" and "foggy" already encode external-locus framing ("things happened to me"). "Clear skies" encodes internal agency ("things moved the way I intended"). The branching follows naturally — no judgment imposed.

The follow-up questions (A1_Q_AGENCY_HIGH / A1_Q_AGENCY_LOW) deepen the diagnosis. Rotter's Locus of Control scale works by asking about response tendencies, not beliefs. I followed the same logic: not "do you believe you control outcomes?" but "what did you *actually do* when things went wrong?"

Carol Dweck's growth mindset appears in the second-layer Axis 1 questions — particularly in "What did you tell yourself in that moment?" The options ("What's the next move?" vs "Why does this keep happening to me?") mirror the fixed/growth mindset dichotomy directly, without naming it.

### Axis 2 — Orientation: Making the Invisible Visible

Entitlement is invisible to the person holding it. This is Campbell et al.'s key finding — entitled individuals don't experience themselves as entitled; they experience themselves as undervalued. The design challenge: surface this without triggering shame.

My solution: the opening question (A2_OPEN) presents four options where the entitlement-coded options ("I felt underrecognized," "I spent energy comparing") are *validating in their framing*. "Underrecognized" is not a character flaw — it's a feeling. Choosing it opens a branch that gently interrogates what the employee actually wanted, before reframing.

The contribution-path questions (A2_Q_CONTRIB_HIGH) do something more subtle: they ask *why* the employee helped. Options include "I hoped they'd return the favour" and "I wanted to be seen as a team player" — both technically positive behaviors with entitlement-adjacent motivations. Organ's Organizational Citizenship Behavior research distinguishes between intrinsic and instrumental prosocial behavior. I built that distinction into the options.

### Axis 3 — Radius: Self-Transcendence as Concrete Question

Maslow's 1969 paper is often reduced to a vague "give back to the world" exhortation. What I found useful is his specificity: self-transcendence isn't about grand purpose, it's about the act of *perspective-taking* — Batson's contribution. The question "when you think about today's hardest moment — who comes to mind?" forces this concretely.

The A3 axis is the shortest, intentionally. By this point in the session, the employee is tired and has already done the harder psychological work. The Axis 3 questions are more reflective, less branchy. The goal is widening, not interrogating.

---

## Branching Design — Trade-offs

### The Dominant Signal System

Each node carries a `signal` tag (e.g., `axis1:internal`). State accumulates these. The summary node fires based on which signals dominated across the session.

**Trade-off:** A full decision tree would branch every option into a unique path, producing dozens of leaf nodes. That's auditable but unwieldy to design well. I chose a **three-layer approach**:

- Layer 1: Opening question branches into two or three paths (internal/external; contribution/neutral/entitlement; self/altrocentric)
- Layer 2: One follow-up question per path, deepening the signal
- Layer 3: A single reflection node per dominant signal, then bridge

This keeps the tree at 40+ nodes while keeping every path traceable in under 60 seconds of reading.

### The Mixed Path

The `axis1:mixed` path is a deliberate design choice. Most employees won't be clean archetypes. A tree that forces a binary (internal OR external) on every employee would produce less honest results. The mixed path — triggered when answers are ambiguous — produces a reflection that itself sits on the spectrum: "you owned some; circumstances owned some."

**Trade-off:** More paths = more complexity. I decided 3 paths per axis (high/mixed/low) was the right ceiling. Adding a 4th (very high / high / low / very low) would add precision but hurt conversational naturalness.

### Connection Between Axes

The bridge nodes are not just transitions — they carry a thematic arc:
- Bridge 1→2: *"You've looked at how you showed up. Now let's look at what you gave."* — shifts from internal/external to self/other-directed
- Bridge 2→3: *"You've looked inward — at your agency, your giving. Now: who else was in your day?"* — explicitly widens the frame

This follows the assignment's insistence that the three axes are *one conversation*, not three quizzes.

---

## Psychological Sources

- **Julian Rotter (1954):** Internal–External Locus of Control scale — for Axis 1 question design
- **Carol Dweck (2006), "Mindset":** Growth vs fixed mindset — for Axis 1 second-layer options
- **Campbell et al. (2004):** Psychological Entitlement scale — for Axis 2 framing
- **Dennis Organ (1988):** Organizational Citizenship Behavior — for Axis 2 contribution questions
- **Abraham Maslow (1969):** Self-transcendence as the peak above self-actualization — for Axis 3 arc
- **Daniel Batson (2011):** Perspective-taking vs empathy — for Axis 3 question design

---

## What I'd Improve With More Time

1. **Time-of-day weighting.** An employee who answers at 10pm (exhausted) should have the tree recognize that fatigue distorts locus perception — a tired person reads more external. A contextual note ("It's late — your answers might look different in the morning") could be injected without breaking determinism.

2. **Longitudinal tracking.** The tree produces a daily summary. With 30 days of data, a separate (offline) analysis layer could show drift patterns — is someone moving toward internal locus over time? That's the real organizational value.

3. **The "Axis 2 Honest Accounting" gap.** The contribution/entitlement axis is the hardest to measure without self-report bias. A real improvement would be cross-validating with a peer signal — someone else noting "Priya helped me today" — and comparing it against Priya's self-report. Not in scope here, but the right design direction for a production system.

4. **More reflection texture.** The current reflections are one paragraph each. With more time, I'd write 2–3 variants per reflection node, selected based on secondary signals. Same determinism; more personalization.

---

*Total nodes: 41 | Question nodes: 12 | Decision nodes: 5 | Reflection nodes: 9 | Bridge nodes: 2 | Summary nodes: 4 | Start/End: 2*
