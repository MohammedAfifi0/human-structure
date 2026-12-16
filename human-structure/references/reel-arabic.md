# Branch Guide: Egyptian Arabic Short-Form Video (`reel-ar` & `skit-ar`)

## Rule 0: Viewer Value & Status Badge (Before Pass 0)

People like, comment, save, and share content that reflects who *they* want to be in front of everyone (status, skill edge, or real time/money saved), not creator-centered setups (*"look at my laptop"*).

Before drafting `## Anchor`, lock these two lines:
1. **Viewer Badge:** Who feels proud to share or save this as a statement about themselves?
2. **Concrete Value:** What time saved, money saved, or practical edge does the viewer walk away with?

Before scripting, write the specific action someone can try without commenting and a way to check the result, and keep both with your planning notes. A look at the creator's private process is only useful when the audience can apply a step. Showing a paid service or a follow-up offer requires proof of availability.

Plan phrases that fit one or two lines under the face. Frame for a 1080 x 1920 canvas, origin top left. These are conservative working values, not official platform numbers: app controls shift across devices, surfaces, and caption lengths, so check the real posting view before release.

- Words, prices, units, results, and actions stay inside x 108-900, y 160-1536.
- Presenter window: x 216-792, y 496-928, with the eyes near y 640.
- Caption band: x 108-900, y 944-1136, centered at x 504, y 1040. One short line, two at most.
- The right edge (x 900-1080) holds the app's action buttons, and the bottom (y 1536-1920) holds the description and audio. Keep the ending, the keyword, and captions out of both.

Keep units, English names and numbers together and out of the platform controls.

## Egyptian Arabic for the microphone

Write in the speaker's own conversational Egyptian Arabic. Keep a regional expression where the speaker would say it naturally. Preserve English tool names in Latin letters and use standard decimal points on screen.

| Meaning | Watch out for | Wording to try in Egyptian Arabic |
|---|---|---|
| False positives | Broad claims of perfect accuracy | `ولا مرة قال على كلام كتبه بني آدم إنه AI` when the data support that scope |
| Flagged or caught | `علّم` is ambiguous | `لقط` / `كشف` / `اتكشف` |
| Planned by X | Unvoweled `خطتها` (*reads as handwriting!*) | `خطّطها إنسان` / `خطّطها AI` |
| Unremoved cost | `تكلفة ما انحلّت` | `لسه بتدفعها` |
| Agent / on-demand | Formal MSA `الوكيل` / `عند الطلب` | `الـagent` / `وقت ما تحتاجه` |
| Task vs task noun | Mixing `task` and `مهمة` back-to-back | Pick one term consistently across the skit |
| Evaluation metric | Speaking `macro-F1` aloud | `بدقة 93.2%` / `فرز 93.2%` |
| Prose vs outline | `بسبب النثر` / `الأسلوب المنمّق` | `أسلوب الكلام` / `الكلام المصفصف` |
| Judgments / readers | `في 81% من الأحكام` | `عند 81% من القراء` / `81% من اللي قروها`, only when the source counted readers rather than judgments |
| GitHub stars | `نجمة` | `ستار` (`3,806 ستار`) |
| Know, who, nobody, negation, still | Imposing a stock regional vocabulary | `عارف` / `مين` / `محدّش` / `مش` / `لسه` |
| Cold-viewer clarity | Jumping straight to `"مشكلة السياق"` or an unanchored tool state | Define the pain in 5-8 plain words inside the opening stakes |
| Setup accuracy | Overstating `"جهاز Linux كامل"` | Say the exact boundary: `"محتاج Linux FUSE أو Linux VM"` |
| Calendar dates in speech | Latin `1 Dec` inside an Arabic spoken line | Write spoken Arabic: `أول ديسمبر` or `1 ديسمبر` |
| Natural verb & bare closer | `يحارب مشكلة` / closing `"يعني..."` or `"والمشكلة إن... لازم..."` | `يحل مشكلة` / deliver the final cost or unresolved fact directly without a summary wrapper |

## Anti-Template Spine, Scope Binding & Additive CTA (`reel-ar`, 35-45 s)

- **Target length:** **85-135 spoken words** (~2.7 words/s; keep within 75-150 words). Opening hook **<= 14 words**.
- **Immediate-stake opening + full middle reorder:** Never match `Hype metric -> How it works -> Catch 1, 2, 3 -> Verdict`, AND do not swap only the first line while leaving middle catches in Line 0's sequence. Open in the first 3 seconds on active friction, failure, or paradox so the viewer feels why it matters right away, then reorder or fuse the middle catches.
- **Fact-budget + entity/scope binding (3-5 numbers max):** Pick **3-5 load-bearing numbers** and keep **every number AND named model bound to its exact dataset, language, and starting baseline**:
  - **Never drop the thesis-limiting counter-beat** to stay under 4 numbers: if a second detector (e.g., in IdeaLens's Arabic set, `Pangram 4` still flags `89.4%` of pages an AI wrote from a human page's outline) proves human planning alone is not enough when wording stays AI-written, keep that counter-beat in the **final third** with its exact rate rather than dropping it for unanchored side trivia (like mentioning `Claude` without stating which study, language, or rate tested it).
  - Never merge Dataset A's sample onto Dataset B's finding (e.g., in IdeaLens, `arXiv:2610.06778`: `68%` in *TwiceTold* is 50 stories humans wrote from AI outlines, NOT general Arabic web pages unless stated cleanly without mixing samples; `734 Arabic pages` + `97.3% -> 0.1%` is the Arabic part of `IdeaShift-X`).
  - Never cite a point drop without stating its starting baseline (e.g., `"من 95.5% نزل 1.6 نقطة بس"`), never peak on the main resolution in the opening half, and never replace an exact known figure with `"أغلب هالنصوص"`.
- **Additive CTA & zero closing wrappers:** Never end with `"يعني..."` summary wrappers or `"المشكلة إن ... لازم ..."` closer morals, never ask viewers to comment for a summary of catches already spoken, never recap all spoken catches again inside the CTA line, and never offer a public URL already shown on screen. Keep the CTA tight (one concise keyword + one concrete **next-step artifact** like commands, direction brief, or checklist).
- **Ban staged pivots:** Cut `"وهني اللي يغيّر الصورة"`, `"بس الصدمة"`, `"المفاجأة الكبرى"`. Deliver the twist straight.

## Mascot / 2-Character Skit Rules (`skit-ar`, 45-60 s)

- **Target length:** **115-175 spoken words** (~2.7 words/s; keep within 95-205 words).
- **Ground the domain & external stakes:** Name the concrete pipeline/table (e.g., `invoice-sync`) and real deadline (Sunday morning client handover).
- **Defender motive, wrong inference & spaced middle friction:** Give the defender an understandable engineering/business reason for adding the bad workaround (e.g., preventing pipeline stalls on API latency) plus a plausible wrong half-truth, rather than making them a passive foil. Space the second flaw and the causal refutation of a naive rerun into the **middle/second half** so escalation climbs through to the close.
- **Reconcile unit math once & keep the residual unknown:** Separate **rows** from **tasks** explicitly, state the true calculated rate once (never repeat the same ratio across consecutive turns), put root-cause code fixes *before* re-running, refute naive reruns causally (`same broken join + fallback produce the same bogus rows`), and preserve any **undiagnosed operational root cause** (e.g., why most tasks timed out) alongside unpaid weekend rework, stopping cold without a `"يعني..."` closing wrapper.
- **Unmistakable reactions & dry comedic bite:** When a character reacts with panic or denial to bad metrics, make the emotion unmistakable rather than flat (e.g., `"25%؟ وأنا أصبعي على زر الإرسال!"` instead of ambiguous `"25%. الرسالة جاهزة للإرسال."`). Keep one dry, character-driven comedic beat grounded in the absurdity (not sitcom bickering).
- **Keep dialogue gritty (alternate cleanly):** Never stack two consecutive turns from the same speaker (merge or alternate speakers). Avoid mirrored banter (`"إنت دايم... / وأنت دايم..."`), aphoristic mic-drops, parenthetical crutches `(بصوت واطي)`, `(شاشة خضراء)` (use `لوحة الدشبورد خضراء`), and 3-word staccato stacks.

## Clean Script Formatting

Put visual directions inside `[visual: ...]` brackets, speaker prefixes at line start (`المؤسس:` / `التميمة:`), and when delivering a Reel include separate `<= 6`-word On-Screen Text Cards mapped by beat.
