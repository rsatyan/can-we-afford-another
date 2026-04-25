# Can We Afford Another?

A decision-support tool for parents stress-testing the 2026 economy.

Four scenarios: another kid, parent moving in for care, AI layoff exposure, bigger house. Real-time interactive simulator. Personalized verdict written in plain English. Designed for the 11pm-anxiety moment, not the financial-advisor's office.

## What's in this repo

```
├── Decision_Simulator.html    Interactive tool — drag the levers, see the math
├── Archetype_Card.html        Single-page identity card, designed for screenshot
├── Verdict.md                 Personalized plain-English analysis
├── This_Week.md               5 concrete actions for the next 7 days
├── The_Talk.md                60-second pitch + 6 questions for one conversation
├── LinkedIn_Post.md           Three drafts for launch
└── README.md                  This file
```

## Usage

The HTML files are standalone — no build step, no dependencies, no server. Open in any browser. Drop into a static host (GitHub Pages, Netlify, Vercel) for distribution.

The markdown files are templates. In production, they'd be generated per-user by a Claude skill that conducts a 10-minute interview, gathers inputs, and renders personalized output. The included samples use a fictional couple ("Jess & Marco in Allegheny County") to illustrate the format.

## Privacy architecture

Everything runs client-side. The simulator computes results in JavaScript — no data leaves the browser. The personalized markdown and conversation outputs are generated in-session by the model and discarded when the chat ends. No accounts, no database, no persistence. The user's data lives in the user's browser; the conversation lives in the user's chat.

## Research grounding

Numbers are anchored to publicly cited 2026 data:

| Topic | Source |
|---|---|
| Cost of raising a child | LendingTree 2025 Cost of Raising a Child report |
| Tariff household impact | Yale Budget Lab (March 2026), Tax Foundation, Joint Economic Committee |
| Eldercare hourly rates | CareScout (formerly Genworth) Cost of Care Survey 2025 |
| Credit card debt and APR | Federal Reserve G.19 (April 2026) |
| Tech layoffs Q1 2026 | Challenger Q1 2026 report |
| Term life insurance | Policygenius / LIMRA Insurance Barometer Study 2025 |
| Housing prices and rates | National Association of Realtors (April 2026); Freddie Mac PMMS |
| Parental leave access | Bureau of Labor Statistics National Compensation Survey 2024 |
| High-yield savings | FDIC published rates April 2026 |

Every dollar figure in the personalized output is graded:
- 🟢 **Anchored** — drawn from a published source
- 🟡 **Industry estimate** — reasonable approximation, varies by region
- 🔴 **Illustrative** — used to demonstrate a mechanism, not a forecast

## Disclaimer

This is decision-support, not financial advice. Not a fiduciary, advisor, bank, or licensed professional. Decisions of this magnitude deserve a fee-only fiduciary planner ([napfa.org](https://www.napfa.org/find-an-advisor)), CPA, or your bank — not a tool on the internet. The tool is a starting point for that conversation.

## License

MIT. Build on it. Improve it. Ship it.

## Author

Built by [Avatara Consulting](https://avataragpt.com) — April 2026.
