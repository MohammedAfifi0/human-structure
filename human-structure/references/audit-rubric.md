# Fresh-Context LLM Judge Rubric (Pass 3)

Give a fresh-context LLM reviewer **ONLY `## Final Script`**, target format/length, and verified source facts. NEVER give it `## Anchor`, `## Tail Sampling`, or `## Story Graph`.

## Cold Judge Brief

1. Strip surface style and compress `## Final Script` into a 5-7 bullet **English discourse-role outline** first.
2. Read the full text aloud for natural spoken Egyptian Arabic (`reel-ar` / `skit-ar`) or English narrative/prose craft (`fiction-en` / `essay-en`).
3. Score every applicable gate below (`PASS` or `REVISE`), then output `VERDICT: PASS` or `VERDICT: REVISE` with at most **5 concrete line-level edits** (cap at 2 review rounds).

## 8-Gate LLM Checklist

In the basis column, paper names point to the studies under `## Sources` in `SKILL.md`. "Blind tests" means the skill author's own blind comparisons of drafts written with and without this skill, not published research.

| Gate | Paper / Eval Basis | Question to Ask | Fix if REVISE |
|---|---|---|---|
| **0. Viewer Value & Status Badge (`reel-ar` / `skit-ar`)** | Creator advice on why viewers share | Why would a viewer proudly share or save this (`status`, `time saved`, `money/skill edge`)? Does it avoid a creator-centered *"look at my setup"* frame? | Shift entry and payoff onto viewer identity, edge, and time/work saved. |
| **1. Swap Test & Domain Anchor** | IdeaLens (`2610.06778`) | If I swap the tool, workflow, or setting name for another subject, do half the lines still fit? Does a cold viewer understand *why* the problem matters immediately? | Name the specific stack, table, place, or constraint, and define technical pain in 5-8 plain words. |
| **2. Math, Scope Binding & Mechanical Logic** | IdeaLens + blind tests | Do counts/ratios reconcile without repeating across adjacent turns, does every stat AND named model stay bound to its exact sample/language/study and starting baseline, does every deduction follow stated premises, and is every physical/log-category/engineering cause accurate? | Fix sample/entity binding, baseline-before-delta, premise-before-deduction order, and mechanical logic. |
| **3. Bounded, Counter-Balanced & Cost-Preserved Spine** | IdeaLens (`2610.06778`) | Are setup/claim bounds accurate, is any **thesis-limiting counter-beat** preserved in the final third rather than peaked early or dropped, is any **residual operational unknown** preserved (`skit-ar`), and does every catch resolve? | Preserve thesis-limiting counter-beats (3-5 Reel figures) and unresolved root causes; tighten bounds; avoid early peaking. |
| **4. Escalation & Full Entry/Middle Inversion** | StoryScope + Echoes | Does the opening enter on **immediate viewer stakes**, AND are middle catches reordered/fused so no 3-step run copies Line 0? Does Beat N raise tension over Beat N-1 with a defender motive or real middle catch? | Invert opening into active friction AND reorder middle catches; ground defender motives. |
| **5. Restraint & Anti-Button Check** | StoryScope (closing morals, epilogues) + blind tests (dashes, pivots, buttons) | Zero em dashes, zero closing morals, zero closing `"يعني..."` or `"المشكلة إن ... لازم ..."` summary wrappers, zero double-told emotion, zero staged pivots/parallel echo lines, `<=1` loaded desk gesture, and clear unambiguous reaction lines? | Cut dashes, narrator/summary wrappers, symmetrical buttons, and extra desk gestures; clarify reactions. |
| **6. Natural Read-Aloud Voice & Pacing** | ALHD + Beyond Checkmate + blind tests | Read aloud: authentic Egyptian Arabic (use `خطّطها إنسان`, `لسه بتدفعها`, `الـagent`, `وقت ما تحتاجه`, spoken `أول ديسمبر`; no `٫`, `macro-F1`, `علّم`, `نجمة`, `يحارب مشكلة`; consistent `task` vs `مهمة`; no consecutive same-speaker skit lines), audible Opening/Middle/Close rhythm shifts, dry concrete texture without similes, and no fiction speech >55 words or >5 uninterrupted pure-math turns? | Rewrite stiff/ambiguous Arabic natively; vary cadence naturally; break long monologues and math streaks. |
| **7. Tight Additive CTA (`reel-ar`)** | Keyword-CTA practice + IdeaLens + blind tests | Is the CTA short, offering a genuinely new next-step artifact rather than recapping all spoken points or offering a public URL already shown? | Trim recaps out of the CTA; name one keyword + one concrete artifact. |
