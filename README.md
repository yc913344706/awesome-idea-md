# awesome-idea-md

**A structured idea validation framework for developers and indie hackers.**

Drop `IDEA.md` into your project. Ask your AI editor to evaluate your idea. Get a clear, honest, structured report — not just vibes.

---

## Why

You have an idea. You ask ChatGPT. It says "great idea!" and lists 10 bullet points.

That's not evaluation. That's encouragement.

`IDEA.md` gives your AI a battle-tested framework: soul questions, opportunity scoring, NUF analysis, risk checks, and a weighted final verdict. The same framework that stops you from building the wrong thing.

---

## Quick Start

1. Copy `IDEA.md` into your project (or anywhere your AI editor can see it)
2. Reference it and describe your idea:

**In any AI editor (Claude Code, Cursor, Windsurf, Copilot Chat, etc.):**
```
@IDEA.md validate my idea: "your idea here"
```

Or point to a file:
```
@IDEA.md validate my idea: @docs/project-description.md
```

**In any AI chat (ChatGPT, Claude.ai, Gemini, etc.):**
Paste the contents of `IDEA.md`, then say `validate my idea: "your idea here"`

You'll get a structured evaluation with scores, red flags, and a final verdict.

**Want output in Chinese?** Add `请用中文输出` to your message.

---

## What You Get

A full evaluation across 5 dimensions:

| Phase | What it checks |
|-------|---------------|
| **Soul Questions** | 5 binary questions that catch fatal flaws in 5 minutes |
| **Opportunity Assessment** | Market size, frequency, pain intensity, competition, timing, barriers |
| **Value Assessment** | Willingness to pay, monetization clarity, retention, market ceiling |
| **NUF Score** | Novel / Useful / Feasible — the classic 3-axis framework |
| **Final Checklist** | 10 sanity checks before you commit |

Final score out of 130, with a clear verdict: 🟢 Go / 🟡 Caution / 🟠 High Risk / 🔴 Stop.

Plus **instant veto conditions** — because some ideas should be killed regardless of their total score.

---

## Example

```
/validate-idea "A daily check-in app that alerts your emergency contacts 
if you don't check in — for people living alone"
```

Output: **101/130 🟢 Strong Go**

See the full example in [IDEA.md](./IDEA.md).

---

## Inspired By

- [awesome-design-md](https://github.com/philipbelesky/awesome-design-md) — the pattern of a single `.md` file that makes AI smarter about a domain
- [oh-my-claude](https://github.com/nicholasgasior/oh-my-claude) — Deep Interview mode: structured AI questioning beats open-ended prompting
- Sahil Lavingia's *The Minimalist Entrepreneur* — the methodology behind the soul questions
- Real projects, real failures — the framework was built from post-mortems, not theory

---

## Repo Structure

```
/
├── IDEA.md              # The framework — drop this into your project
├── README.md            # This file
└── examples/            # Real evaluations using the framework (coming soon)
```

---

## Roadmap

- [ ] `IDEA-interview.md` — interactive mode: AI asks one question at a time, reduces ambiguity score before evaluating
- [ ] `examples/` — real idea evaluations as reference
- [ ] README-zh.md — Chinese README

---

## Contributing

Found a gap in the framework? Evaluated an idea and the scores felt off? Open an issue or PR.

The framework improves through real usage. Edge cases welcome.

---

## License

MIT

---

*If this saved you from building the wrong thing, give it a ⭐*

---

> **中文简介**
>
> `IDEA.md` 是一个给独立开发者和创业者用的创意评估框架。把文件放进项目，在 AI 编辑器里输入 `/validate-idea "你的想法"`，AI 会按照结构化框架输出评估报告——比直接问 AI 更系统、更冷静、更有用。
