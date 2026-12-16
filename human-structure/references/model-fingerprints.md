# Per-Model Structural Fingerprints & Counter-Moves

Measured in StoryScope (`arXiv:2604.03136`, v6, §5 and Table 17) across 61,608 stories: 10,272 published human stories plus stories written from the same prompts by Claude Sonnet 4.6, GPT-5.4, Gemini 3 Flash, DeepSeek V3.2, and Kimi K2.5, all English fiction of about 5,000 words. SHAP is a feature's mean importance for that source; uniqueness is that importance against the next-best source, not "N times more often". Rows marked *blind-test tell* come from the skill author's own blind tests, not from StoryScope. Treat every row as a tendency to check in a draft, not a law for every model version, language, or length.

## Claude (26 Measured Fingerprints + Over-Compliance Tells)

| Claude Tell | How it shows up in drafts | Positive Counter-Move |
|---|---|---|
| **Flat event escalation (uniqueness 22.4, SHAP 0.402)** | Parallel bullet lists (`Catch 1, Catch 2, Catch 3`) or scenes at equal intensity. | Every beat raises stakes or flips an earlier claim; merge parallel items into one escalating test. |
| **Narrow event-type diversity (uniqueness 10.7, SHAP 0.491)** | Repeats `claim -> proof` or `stat -> stat -> stat` across beats. | Alternate moves: Contradiction -> Test/Catch -> Consequence -> Recontextualizing Reveal. |
| **Epilogue / moralizing wrap-up (epilogue or flash-forward ending: uniqueness 8.9; theme spelled out: `77%` of stories across all five AI models vs `52%` human)** | Adds `"يعني المهم الخطة"`, `"مشروع حلو تتابعه"`, or reflective closing pages. | Stop cleanly on the final proof, unresolved operational cost, or exact CTA. |
| **Staged pivots & dialogue symmetry (blind-test tell)** | Writes `"وهني اللي يغيّر الصورة"`, `"بس الصدمة"`, mirrored retorts (`"إنت دايم... / وأنت دايم..."`), aphoristic chiasms (`"Dashboard counts X, I count Y"`), or 3-word staccato stacks. | Cut pivot labels and symmetrical quips; let the contradiction land directly in plain speech. |
| **Over-compensated emotion & neat buttons (blind-test tell)** | When told "plain emotion", writes `"That landed. He felt small."`, `"clean fury, the kind with arithmetic"`, or `"Nobody spoke."` + `"No. I had ships."` | Let action/concession carry emotion; keep any plain-feeling phrase unadorned. |
| **Uniform segment rhythm & translation-ese (blind-test tell)** | Hook/Middle/Close have identical sentence lengths; uses stiff Arabic (`إنذارات كاذبة`, `علّم`, `macro-F1`). | Compress hooks, use conversational Egyptian Arabic in the middle catch, vary segment cadence. |

## Other Model Families (Multi-Model Reference)

- **GPT (`11` fingerprints):** Overuses **gossip/rumor as a plot driver (`64%` of its stories vs `44-55%` for the other sources; uniqueness 22.1)**, distant retrospective framing, and subverted reader expectations (useful when you want a contrarian angle).
- **Gemini (`11` fingerprints):** Defaults to **bleak/oppressive mood (`88%`)**, tidy extended denouements, external character descriptions, and frequent flashbacks.
- **DeepSeek (`7`) & Kimi (`3`):** Front-load critical context too early (DeepSeek) or cluster at the generic center (Kimi).
