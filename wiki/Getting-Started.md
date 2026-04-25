# Getting Started

Install the skill and run your first analysis in under 10 minutes.

---

## Step 1 — Install the skill

Two options:

### Option A: Use the packaged skill

1. Download [`dist/can-we-afford-another.zip`](https://github.com/rsatyan/can-we-afford-another/raw/main/dist/can-we-afford-another.zip)
2. Unzip it to your Claude skills folder. ([Claude skills docs →](https://docs.claude.com/en/docs/claude-code/skills))
3. Restart Claude Code (or your Claude environment) so it picks up the new skill.

### Option B: Clone the repo

```bash
git clone https://github.com/rsatyan/can-we-afford-another.git
cd can-we-afford-another
# Copy SKILL.md and reference/ into your Claude skills folder
```

The skill consists of `SKILL.md` (the main definition), the `reference/` folder (research grounding), the `templates/` folder (output templates), and the `tools/` folder (the HTML deliverables).

---

## Step 2 — Invoke the skill

Open Claude and ask any of:

- *"Can my partner and I afford another kid?"*
- *"My mom needs care — can we afford to take her in?"*
- *"What happens financially if I get laid off in the next round?"*
- *"Should we upgrade to a bigger house?"*

Claude will load the skill and start the interview.

The interview takes about 10 minutes. It's conversational, not a form. You can answer in plain language — "around $200k household, decent emergency fund, locked our mortgage at 3% in 2021."

---

## Step 3 — What you'll get back

Five deliverables, generated in this order:

| File | What it is | When to use |
|---|---|---|
| **Verdict.md** | Personalized plain-English analysis (~700 words) | Read this first. 2 minutes. |
| **Decision_Simulator.html** | Interactive tool with your numbers pre-loaded | When you want to see what changes if a variable shifts |
| **Archetype_Card.html** | Single-page identity card, screenshot-friendly | Share with your partner, save for reference |
| **This_Week.md** | Five concrete actions for the next 7 days | When you want to start moving |
| **The_Talk.md** | 60-second pitch + 6 questions for one conversation | Date night, money talk |

Don't open them all at once. The verdict is the read. The simulator is the play. The rest are there when you're ready for them.

---

## Step 4 — Talk to a real professional

After running the analysis, the single most-leveraged thing you can do is book a one-time consult with a fee-only fiduciary financial planner. Find one at [napfa.org/find-an-advisor](https://www.napfa.org/find-an-advisor). Typical cost $200-400 for 30-45 minutes.

Bring:

- Last year's tax return
- Current 401k balances and contribution rates
- Estimated home equity
- The Verdict and This Week documents the skill generated
- Your list of questions

You're not buying ongoing service. You're buying a second opinion on the whole picture from someone *legally required* to act in your interest. That's it.

---

## Frequently asked

**Q: Does this skill store my financial data?**
No. Everything you tell the skill stays in the conversation context for the length of the chat and is discarded when the chat ends. The Decision Simulator runs entirely in your browser. No accounts, no database, no persistence.

**Q: Is this financial advice?**
No. It's decision-support — a starting point for a real conversation with a fiduciary planner.

**Q: Can the skill tell me whether to have a child?**
No. It can tell you what the math looks like under various scenarios. The decision is yours.

**Q: I'm in [country other than US]. Will this work?**
The current version is calibrated for US 2026 data (USD, US healthcare/employment, IRS/Medicare-based eldercare). The same architecture would work for other countries with different reference data — that would be a fork, not a parameter change.

**Q: Can I run multiple scenarios at once?**
Yes. "We're thinking about a third kid AND my mom might need care" runs both scenarios sequentially and surfaces the cumulative load. See [[Worked Examples]].

**Q: What if my situation doesn't fit any of the four scenarios?**
The skill will tell you so politely and decline. Most major family financial decisions map to one of the four — but not all. If yours doesn't, a fiduciary planner is the right next step.

---

## Next: [[The Four Scenarios]]
