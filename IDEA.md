# IDEA.md — Idea Validation Framework for Developers

> Drop this file into your project. Then ask your AI to validate your idea —
> it will follow this framework and output a structured, honest evaluation report.
>
> **Prefer output in Chinese?** Add "请用中文输出" to your message.

---

## How to Use

### In any AI editor (Claude Code, Cursor, Windsurf, Copilot Chat, etc.)

Reference this file and describe your idea:

```
@IDEA.md validate my idea: "your idea description"
```

Or point to a file that describes your idea:

```
@IDEA.md validate my idea: @docs/project-description.md
```

### In any AI chat (ChatGPT, Claude.ai, Gemini, etc.)

Paste the contents of this file, then say:

```
validate my idea: "your idea description"
```

### Full template (for a more thorough evaluation)

```
@IDEA.md validate my idea:
Assumption: We believe [this product/feature]
Customer:   Will help [type of user]
When:       They are [doing what / facing what situation]
Problem:    By solving [specific problem]
Value:      So that they can [benefit]
```

---

## Instructions for AI

When the user asks you to validate an idea, follow this framework step by step and fill in all scores. Be honest, direct, and critical. Your job is not to encourage — it's to help the user make a clear-headed decision before investing time and money.

If the idea description is vague, ask ONE clarifying question before proceeding. Do not ask multiple questions at once.

Work through every phase in order. Show your reasoning for each score. End with the Scoring Summary and Final Verdict.

---

## Phase 1 — Quick Filter (5 minutes)

Answer these 5 questions. If 3 or more answers are "No" or "Uncertain", recommend stopping or pivoting before going further.

### The 5 Soul Questions

| # | Question | Scoring |
|---|----------|---------|
| 1 | **Will users open it again tomorrow?** | Does the product give users a reason to return? Tools have natural retention; toys don't. |
| 2 | **Will users pay for it?** | Does it solve a problem worth paying for, or is "free is enough"? |
| 3 | **Does the need exist without a trending topic?** | If the news event that inspired this idea fades, do users still need this? |
| 4 | **Can you explain the value in one sentence?** | If you can't make a stranger understand "what this is for" in one sentence, the value isn't clear enough. |
| 5 | **How are users solving this problem today?** | No alternatives at all may mean it's not a real problem. Bad alternatives mean opportunity. |

**Score: ___ / 5** (count "Yes" answers)

> ⚠️ Instant veto: If questions 1 and 2 are both "No", stop here regardless of other scores.

---

## Phase 2 — Deep Evaluation

### 2.1 Opportunity Assessment — Is this market worth entering?

Rate each item 1–5. Focus on external conditions.

| Item | Description | Score (1–5) |
|------|-------------|-------------|
| **Target user size** | How many people have this need? Niche or mass market? | |
| **Usage frequency** | How often does a user need this? Daily / weekly / once? | |
| **Pain intensity** | Is this a must-have or a nice-to-have? How much does it hurt? | |
| **Competitive landscape** | How many competitors? Are they good? Is there a clear gap? | |
| **Timing** | Is now a good time? Any policy, tech, or social tailwinds? | |
| **Entry barrier** | How easy is it for others to copy you? What's your edge? | |

**Subtotal: ___ / 30**

> ⚠️ Note: Opportunity assessment has an expiration date. A blue ocean today can be red ocean in 6 months. Always note when you're evaluating and whether a dominant player already exists.

---

### 2.2 Value Assessment — Can this product make money?

Rate each item 1–5. Focus on business model viability.

| Item | Description | Score (1–5) |
|------|-------------|-------------|
| **Willingness to pay** | Will users pay? How much? One-time or recurring? | |
| **Reason to pay** | Are they paying to solve a real problem, or just for novelty? | |
| **Monetization clarity** | Can you clearly explain how you make money? (subscription / one-time / ads / upsell) | |
| **Acquisition cost** | How much does it cost to get one user? Any organic/viral potential? | |
| **Retention & repurchase** | Will users keep using / paying, or use once and leave? | |
| **Market ceiling** | What's the maximum this product can earn? Small business or big opportunity? | |

**Subtotal: ___ / 30**

> Key insight: Tool products solve ongoing problems → users pay repeatedly. Toy products satisfy curiosity → monetize through virality or not at all. Know which one you're building.

---

### 2.3 NUF Score

| Dimension | Question | Score (1–10) |
|-----------|----------|--------------|
| **N — Novel** | How different is this from existing solutions? Any truly original angle? | |
| **U — Useful** | Does it genuinely solve a user's pain? What changes in their life after using it? | |
| **F — Feasible** | Can you actually build this given your time, skills, and resources? | |

**NUF Total: ___ / 30**

| Score | Interpretation |
|-------|----------------|
| 25–30 | Go all in |
| 18–24 | Promising, but optimize weak dimensions |
| 12–17 | High risk — reconsider |
| < 12  | Abandon or treat as a learning exercise |

> ⚠️ Instant veto: If U (Useful) ≤ 2, stop regardless of other scores.

---

## Phase 3 — Feasibility Check

### 3.1 Technical Feasibility

| Item | Your Assessment |
|------|----------------|
| Do you have the core technical skills? | |
| Does it require a backend / server? | |
| Does it depend on third-party APIs or services? | |
| Can you ship an MVP in 2 weeks? | |

### 3.2 Resource Feasibility

| Item | Your Assessment |
|------|----------------|
| Solo or team? | |
| Budget (server, domain, distribution, marketing)? | |
| Time commitment (full-time or side project)? | |
| Any platform approval risks (App Store, etc.)? | |

### 3.3 Risk Assessment

| Risk Type | Questions to Answer |
|-----------|---------------------|
| **Legal / regulatory** | Does it touch health, finance, or other regulated domains? Any licensing required? |
| **Reputational** | Could the name or content trigger negative press? |
| **Platform risk** | Could it be removed from app stores or blocked by policy? |
| **Competition risk** | If a big player copies this, do you still have an advantage? |

**Phase 3 result: Pass / Fail**

> ⚠️ Any hard blocker in Phase 3 is an instant veto, regardless of scores above.

---

## Final Checklist

- [ ] 1. Have you identified a real, persistent user pain point?
- [ ] 2. Is the pain strong enough that users will pay or return repeatedly?
- [ ] 3. Is your solution meaningfully better than existing alternatives?
- [ ] 4. Can you explain the product's value to a stranger in one sentence?
- [ ] 5. Does the need exist independent of any trending news or event?
- [ ] 6. After using it once, does the user have a reason to come back?
- [ ] 7. Is your monetization path clear? Why would users pay?
- [ ] 8. Can you ship an MVP within your technical and resource constraints?
- [ ] 9. Are there any legal, policy, or reputational risks?
- [ ] 10. If this fails, what do you walk away with? (skills / process / insight)

**Checklist score: ___ / 10**

---

## Scoring Summary

| Dimension | Score | Max | Weight |
|-----------|-------|-----|--------|
| Phase 1 — Soul Questions | | 5 | ×4 = 20 |
| Phase 2 — Opportunity Assessment | | 30 | ×1 = 30 |
| Phase 2 — Value Assessment | | 30 | ×1 = 30 |
| Phase 2 — NUF Score | | 30 | ×1 = 30 |
| Phase 3 — Feasibility | Pass/Fail | — | Veto if fail |
| Final Checklist | | 10 | ×2 = 20 |
| **Total** | | **130** | |

> Soul Questions and Checklist are weighted higher because they directly reflect the product's survival fundamentals.

### Final Verdict

| Score | Verdict | Recommended Action |
|-------|---------|-------------------|
| 100–130 | 🟢 Strong Go | Start MVP immediately, validate fast |
| 75–99  | 🟡 Promising but has gaps | Identify low-scoring areas, see if they can be fixed. If Soul Questions < 3, be cautious. |
| 50–74  | 🟠 High risk | Not recommended for serious investment. OK as a learning project. |
| < 50   | 🔴 Do not proceed | Abandon or pivot entirely |

### Instant Veto Conditions

Regardless of total score, veto immediately if any of the following are true:

- ❌ Phase 3 reveals an insurmountable legal or policy blocker
- ❌ Soul Questions 1 ("open tomorrow?") AND 2 ("willing to pay?") are both "No"
- ❌ NUF Useful score ≤ 2
- ❌ You cannot write a convincing "Problem" and "Value" in the idea template

---

## Idea Description Template

Before evaluating, write out your idea clearly. Vague ideas produce vague evaluations.

```
Assumption: We believe [this product/feature]
Customer:   Will help [type of user]
When:       They are [doing what / facing what situation]
Problem:    By solving [specific problem]
Value:      So that they can [benefit]
```

> If you can't write a convincing "Problem" and "Value", the idea probably isn't ready yet.

---

## Example Evaluation

**Idea:** A daily check-in app that automatically alerts your emergency contacts if you don't check in — for people living alone.

```
Assumption: We believe [a daily check-in + auto-alert app]
Customer:   Will help [young professionals and students living alone]
When:       They are [worried about emergencies going unnoticed]
Problem:    By solving [the gap between "I'm alive" check-ins and real emergency alerts]
Value:      So that they can [feel safe, and give their families peace of mind]
```

| Dimension | Score | Notes |
|-----------|-------|-------|
| Soul Questions | 4/5 | Daily use ✅, pays for safety ✅, need persists ✅, clear value ✅, alternatives exist but incomplete ⚠️ |
| Opportunity | 23/30 | Large audience, daily frequency, high pain, low competition at launch |
| Value | 22/30 | Strong willingness to pay for safety, clear subscription model |
| NUF | 24/30 | N=7, U=9, F=8 |
| Checklist | 8/10 | |
| **Total** | **101/130** 🟢 | |

---

*IDEA.md — [github.com/yuchuan/awesome-idea-md](https://github.com/yuchuan/awesome-idea-md)*
*If this helped you, give it a ⭐*
