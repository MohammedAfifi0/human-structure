---
name: human-structure
description: Draft or audit Arabic Reel scripts, skits, and English or Arabic fiction and essays against AI structural and idea tells (StoryScope). Use when writing or restructuring a script or story.
---

# Human Structure: Ideation, Architecture, and LLM Audit

Surface word edits leave AI structure intact. Apply these four ordered passes so **viewer value**, **ideas**, **beat architecture**, **segment rhythm**, and **spoken flow** carry genuine human control without any code preprocessing.

**Boundary:** This skill improves writing craft, concrete originality, and viewer retention. Never use it to strip or hide watermarks.

## Leading Concepts

- **Viewer badge**: for Reels and social scripts, the status, time/money saved, or skill edge that makes a viewer proud to like, share, or save the post (`not` a creator bragging about their own hardware).
- **4-box anchor**: four sourced, scope-bound, arithmetic-checked specifics locked *before* outlining.
- **Tail sampling**: Verbalized Sampling (`k = 5` angles with typicality probabilities `p`), blocking the default entry spine and choosing from `p <= 0.15`.
- **Story graph**: beat table tracking what the viewer knows, what is withheld, premise-before-deduction order, QUD variety, and rising stakes.
- **Middle catch**: a mandatory verification, friction, or trade-off turn in the middle third.
- **Fresh LLM judge**: a separate cold LLM reviewer (reading ONLY `## Final Script`, never the planning notes) that grades the draft aloud on viewer value, outlines, math, and native flow.

## Pass 0: Viewer Value + 4-Box Anchor (IdeaLens Gate)

Before generating any outline or prose:
1. **Viewer Value & Status Badge (`reel-ar`, `skit-ar`):** Answer in two short lines: *Who would feel proud to share or save this as a badge of who they are? What concrete value (status, time saved, money/efficiency, or practical skill edge) do they gain (never a creator-centered "look at my laptop" angle)?*
2. **4-Box Anchor:** Build `## Anchor` from the user's seed or verified sources (repo, paper, browser check). Even for fictional scenarios/skits, name a concrete system/domain, real stakeholder deadline, and **reconcile all math and scope bindings** (exact sample/language per stat, starting baseline before every delta, exact percentages instead of `"most"`, reconciled denominators). Never invent real-world claims.

| Box | Requirement | Pass standard |
|---|---|---|
| **Decisive** | A domain-specific bug, mechanism, or physical constraint that breaks if swapped onto a rival tool or topic | Fails the swap test on rivals (`>= 8` words) |
| **Baseline** | A checkable number paired with its exact starting baseline, sample/language, and reconciled denominator | Reconciled units + scope (`>= 8` words) |
| **Boundary** | Exact scope where the claim holds or stops (OS, deadline, budget/warranty cutoff, organizational constraint) | Explicit scope limit (`>= 8` words) |
| **Cost** | Exact friction, unpaid rework, wear, or unsolved trade-off kept intact, plus exact fix order | No erased/overstated trade-offs (`>= 8` words) |

**Completion criterion:** For Reels/skits, `## Anchor` leads with a clear Viewer Badge & Value line; all four boxes name a specific domain/stakeholder, pass the swap test, reconcile every number/sample, and keep `>= 8` words each.

## Pass 1: Spine (Tail Sampling + Story Graph + Anti-Claude Contract)

Load `references/model-fingerprints.md` and the single branch guide that matches the ask:
- Arabic Reels (`reel-ar`) or mascot skits (`skit-ar`): `references/reel-arabic.md`
- Fiction or long-form essays (`fiction-en`, `essay-en`): `references/fiction-narrative.md`

Execute in order:
1. **Tail sampling:** State **Line 0 = the obvious default spine** (`p >= 0.35`) and **forbid reusing its entry point OR its middle beat order**. Write `k = 5` structurally distinct angles summing to `1.0`, including at least two `p <= 0.15` tail options with genuinely different entry frames, and pick/blend from `p <= 0.15`. Do NOT merely swap Line 1 for a quiet neutral fact while keeping middle caveats in Line 0's exact sequence: open on immediate friction, failure, or paradox so the viewer feels stakes in the first 3 seconds, and reorder or fuse middle beats.
2. **Story graph:** Map 5-7 beats as `## Story Graph` (`Beat | Event or Proof | QUD Move | Viewer Knows / Withheld | Escalation Delta`):
   - **Cold-viewer premise & knowledge order:** Define any technical pain in 5-8 plain words before or inside the opening friction so a cold viewer feels why it matters immediately. Ensure Beat `N` never deduces a conclusion before every required premise appeared in Beats `1..N-1` (or earlier in Beat `N`).
   - **Rising escalation & thesis-limiting counter-beat:** Beat 3 or 4 tests or breaks an earlier claim (`Verification / Catch`), never repeating three `Procedural`/`Consequence` beats in a row. Never peak on the biggest reversal in the first half and coast downward: save the **thesis-limiting counter-beat** (the evidence that restricts your own headline claim) or hardest unresolved operational unknown for the **final third** right before the stop/CTA.
   - **Fact-budget cap & entity/scope binding (Reels):** Keep **3-5 load-bearing numbers** in 35-45 s Reels. **Never drop the thesis-limiting caveat** just to cut a number; drop unanchored side trivia first. Every named model, rate, or sample must stay explicitly bound to the exact study/test that produced it (zero cross-dataset mixing, zero orphan trivia).
   - **Sharp stop (no summary wrappers):** End directly on the sharpest proof, unpaid/unresolved cost, or an **additive CTA** (offering a genuinely useful next artifact, never summarizing points just spoken). Zero closing morals, epilogues, or self-explaining summary wrappers (`"يعني ..."`, `"والمشكلة إن ... لازم ..."`, `"So basically..."`).

**Completion criterion:** `## Tail Sampling` rejects Line 0's entry and middle sequence; `## Story Graph` opens with immediate stakes, preserves premise-before-deduction and entity-to-study binding, keeps the thesis-limiting caveat intact in the final third, and ends without a moral or summary wrapper.

## Pass 2: Draft (Native Voice + Segment Shift)

Write `## Final Script` natively in the target voice directly from the Story Graph (never translate English prose into Arabic).

- **Action before emotion:** Show emotional shifts through physical actions, dry concrete sensory anchors, or clipped concessions; never double-tell after a sharp line or add poetic emotion qualifiers (`"clean fury"`, `"felt small"`).
- **Tight turns & TTS precision:** Keep spoken fiction turns under ~55 words (break complex explanations and long >5-turn math chains across interrupted exchanges grounded in logs or equipment). State exact setup costs without exaggeration (`Linux VM`, not `"an entire Linux machine"`).
  Keep Arabic read-aloud speech unambiguous (`خطّطها انسان` not unvoweled `خطتها`, `لسه بتدفعها` not `ما انحلّت`).
  Use tech terms that sound natural in the speaker's dialect (`الagent`, `وقت ما تحتاجه`, Latin `keyframes`/`captions`, never mixing `task` and `مهمة` back-to-back, never stacking two consecutive same-speaker skit lines).
  Write Arabic dates in spoken form (`اول ديسمبر` / `1 ديسمبر`, never Latin `1 Dec` inside Arabic speech).
  State calculated totals once without repeating across adjacent turns, and drop em/en dashes, staged pivots
  (`"وهني اللي يغيّر الصورة"`, `"بس الصدمة"`), symmetrical banter, mic-drop chiasms, and 3-word staccato stacks. Use standard `.` decimals (`93.2%`) and clock colons (`00:10`).
- **Segment cadence shift:** Vary sentence lengths across Opening (clipped entry), Middle (candid analytical friction/proof), and Close (sharp cutoff).

**Completion criterion:** Full draft sits cleanly under `## Final Script` with target length, natural spoken/prose cadence, zero info-dump speeches, and zero staged pivots.

## Pass 3: Fresh-Context LLM Judge (`## LLM Judge Review`)

Pure LLM verification: no Python scripts or code preprocessing.

1. **Cold judge review:** Spawn a fresh-context LLM reviewer (a separate review subagent/delegate; if subagents are unavailable in the current session, execute an explicit fresh cold-read pass) using the exact brief and 8 gates in `references/audit-rubric.md`.
2. **Strict blind input:** Pass the judge **ONLY `## Final Script`**, the target format/duration, and verified source facts for accuracy checking. NEVER pass `## Anchor`, `## Tail Sampling`, or `## Story Graph`, so structural gaps cannot hide behind good intentions.
3. **Judge protocol:** The judge extracts a cold 5-7 bullet English discourse-role outline first, verifies all math and dataset/model bindings, reads the full text aloud for natural Arabic or English flow and viewer value, and returns `VERDICT: PASS` or `VERDICT: REVISE` with `<= 5` specific line-level fixes.
4. **Revise & re-judge:** Apply surgical edits for any `REVISE` findings and run one follow-up cold check (cap at 2 judge rounds). Record the cold outline, gate table, edits applied, and final judge verdict under `## LLM Judge Review`.

**Completion criterion:** `## LLM Judge Review` records the cold judge's English outline, surgical fixes applied, and a final `VERDICT: PASS` across all applicable gates.

## Sources

- StoryScope: `arXiv:2604.03136`
- IdeaLens: `arXiv:2610.06778`
- Verbalized Sampling: `arXiv:2510.01171`
- QUDsim: `arXiv:2504.09373`
- Echoes in AI: `arXiv:2501.00273`
- Beyond Checkmate: `arXiv:2501.19301`
- Nonlinear Narrative ("Can LLMs Tell Stories Out of Order?"): `arXiv:2610.21468`
- Nonaka & Perry (LLM story character networks): `arXiv:2510.18932`
- ALHD (Arabic LLM-text detection): `arXiv:2510.03502`

Rules marked as blind tests come from the skill author's own blind comparisons of drafts written with and without this skill. They are not published research.
