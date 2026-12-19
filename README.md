# human-structure

A Claude skill for writing and checking Arabic Reel scripts, two-character skits, and English or Arabic fiction and essays.

دي الskill اللي بنيتها على بحث StoryScope وابحاث تانية

تنفع لو بتكتب سكريبت ريل بالعربي، او قصة او مقال بالعربي او الانجليزي

انا بشغلها قبل اي كتابة، والخطوات تحت بالانجليزي

ابعت لينك الصفحة دي لClaude وقوله يمشي عليها وهو بيكتبلك. ودي ملفات الskill نفسها:

- [SKILL.md](https://github.com/MohammedAfifi0/human-structure/blob/main/human-structure/SKILL.md)، الملف الاساسي
- [model-fingerprints.md](https://github.com/MohammedAfifi0/human-structure/blob/main/human-structure/references/model-fingerprints.md)
- [reel-arabic.md](https://github.com/MohammedAfifi0/human-structure/blob/main/human-structure/references/reel-arabic.md)، للريلز
- [fiction-narrative.md](https://github.com/MohammedAfifi0/human-structure/blob/main/human-structure/references/fiction-narrative.md)، للقصص والمقالات
- [audit-rubric.md](https://github.com/MohammedAfifi0/human-structure/blob/main/human-structure/references/audit-rubric.md)، للمراجعة في الاخر

## What it does

It works on the structure of a piece: what it opens on, the order of the beats, where the catch goes, and how it ends. Swapping words leaves that structure as the model chose it.

Claude goes through four passes:

1. Four checked specifics before any outline: a detail that only fits this topic, a number with its starting point, where the claim stops, and what it costs. Reels and skits also start with what the viewer gains.
2. Five possible angles, each with a rough probability. Claude names the obvious one and rules it out, then maps the beats in a table that tracks what the viewer knows at each point.
3. The draft, written straight in the target voice and never translated from English.
4. A fresh reviewer that sees only the final script, scores the gates that apply (8 in all), and returns PASS or REVISE with up to 5 line fixes.

For Reels it also covers spoken Arabic in the speaker's dialect, a budget of 3 to 5 numbers, a catch in the middle, and a short keyword CTA.

It's a writing tool. Don't use it to strip or hide watermarks.

## What it's based on

| Paper | What the skill takes from it |
|---|---|
| [StoryScope: Investigating idiosyncrasies in AI fiction](https://arxiv.org/abs/2604.03136) | Where AI fiction differs from human fiction in structure (themes spelled out, tidy endings) and each model's fingerprints, like Claude's flat escalation |
| [IdeaLens: Detecting AI Ideas in Long-form Writing](https://arxiv.org/abs/2610.06778) | The four checked specifics and the swap test |
| [Verbalized Sampling: How to Mitigate Mode Collapse and Unlock LLM Diversity](https://arxiv.org/abs/2510.01171) | Asking for five angles with probabilities and picking an unlikely one |
| [QUDsim: Quantifying Discourse Similarities in LLM-Generated Text](https://arxiv.org/abs/2504.09373) | Changing the move from beat to beat instead of repeating one template |
| [Echoes in AI: Quantifying lack of plot diversity in LLM outputs](https://arxiv.org/abs/2501.00273) | Spotting the opening and middle any model would write by default |
| [Beyond checkmate: exploring the creative chokepoints in AI text](https://arxiv.org/abs/2501.19301) | Changing rhythm across the opening, middle, and close, with a real catch in the middle |
| [Can LLMs Tell Stories Out of Order? A Corpus and Benchmark for Nonlinear Narrative Generation](https://arxiv.org/abs/2610.21468) | Planning reveals with a story graph instead of asking for flashbacks |
| [Evaluating LLM Story Generation through Large-scale Network Analysis of Social Structures](https://arxiv.org/abs/2510.18932) | Small casts with real friction between the characters |
| [ALHD: A Large-Scale and Multigenre Benchmark Dataset for Arabic LLM-Generated Text Detection](https://arxiv.org/abs/2510.03502) | Natural dialect wording instead of stiff standard Arabic |

Most of the rest comes from my own blind tests, where separate AI reviewers scored drafts written with and without the skill and didn't know which was which. The viewer-value check comes from creators' advice on why people share a post. In the skill, the judge rubric and the model fingerprints file mark which checks come from the blind tests.

StoryScope tested English fiction of about 5,000 words. For Arabic and short scripts, treat its numbers as tendencies to check.

## Install in Claude Code

Copy the `human-structure` folder from this repo, or from the release ZIP, into your personal skills folder (create it if it isn't there), so the main file sits at:

```
~/.claude/skills/human-structure/SKILL.md
```

To use it in one project only, put it at `.claude/skills/human-structure/SKILL.md` inside that project.

Claude Code picks up a new skill in the session you have open. If it doesn't show up, run `/reload-skills`. Claude uses the skill when your request fits its description, or you can call it with `/human-structure`.

## Install in the Claude apps

1. In Settings > Capabilities, turn on "Code execution and file creation" (called "Create and edit files" in the newer settings layout). On a Team or Enterprise plan, an organization owner has to allow skills first.
2. Download `human-structure.zip` from the [latest release](https://github.com/MohammedAfifi0/human-structure/releases/latest). It already holds the `human-structure` folder with `SKILL.md` inside. If you zip it yourself, zip the folder itself, not loose files.
3. Click Plugins in the sidebar (or go to claude.ai/plugins), click Add, choose Upload plugin, and upload the ZIP. If your sidebar still shows Customize, go to Customize > Skills, click +, choose + Create skill, then Upload a skill.
4. Make sure the skill is switched on in your skills list.

These steps follow Anthropic's docs as of 16 Dec 2026: [Claude Code skills](https://code.claude.com/docs/en/skills), [Using skills in Claude](https://support.claude.com/en/articles/12512180-using-skills-in-claude), and [How to create custom skills](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills).

## License

MIT. See [LICENSE](LICENSE).
