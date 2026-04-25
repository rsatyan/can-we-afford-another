# Privacy and Disclaimers

The disclaimers are real. They are also not an excuse for vagueness — the skill delivers a directional read clearly, then points users to professionals for what's beyond scope.

---

## Privacy architecture

The skill is designed around three principles:

### 1. No persistence

Everything you tell the skill stays in the conversation context for the length of the chat and is discarded when the chat ends. The skill does not write to a database. It does not have user accounts. There is no "history" you can return to. Each conversation is independent.

### 2. Client-side computation

The Decision Simulator (`tools/Decision_Simulator.html`) runs entirely in the browser. JavaScript executes locally. No fetch calls, no API endpoints, no analytics, no tracking pixels. You can open it in airplane mode and it will work.

### 3. Static deliverables

The Archetype Card and the Markdown deliverables (Verdict, This Week, The Talk) are static once generated. Once they're on your device, they're yours. The skill does not reach back to update them or read from them.

---

## What this means in practice

| Question | Answer |
|---|---|
| Does the skill store my income? | No. |
| Does Anthropic see my numbers? | The conversation goes through Claude. Anthropic's standard data retention policies apply. Verify with [Anthropic's privacy policy](https://www.anthropic.com/privacy). |
| Does the skill have my email? | No, unless you typed it. The skill does not ask for it. |
| Does the skill remember me next session? | No. Each session is independent. |
| Can I use the simulator offline? | Yes. Once the HTML file is on your device, it works fully offline. |
| Are there third-party trackers? | No. The simulator imports Google Fonts (display only); no analytics, no pixels. |

---

## Disclaimers — what we will and won't do

### What this skill *will* do

- Provide directional cash-flow projections under defined assumptions.
- Highlight breaking-point months where multiple costs converge.
- Identify specific, often-overlooked levers (paid leave, car timing, COBRA-vs-ACA).
- Surface the long-term cost shape of a decision.
- Point users to the right professionals for the next step.

### What this skill *will not* do

- Tell you whether to have a child.
- Recommend specific financial products.
- Optimize your taxes.
- Pretend to be a fiduciary.
- Hide behind disclaimers when honest analysis is what's wanted.

---

## When the skill declines

The skill politely declines these requests:

| Request | Decline because |
|---|---|
| "Should I have a kid?" | Decision is yours; skill answers "can," not "should" |
| "Recommend an advisor by name" | Direct to NAPFA; never name specific advisors |
| "Recommend a lender / insurer / broker" | Categories only; no product endorsements |
| "Optimize my taxes" | Out of scope; refer to CPA |
| "Should I invest in [X]?" | Out of scope; refer to fiduciary |
| "Run a child support / divorce calculation" | Out of scope; refer to family law attorney |
| "I'm a minor" | Out of scope; redirect to parent or guardian |

The polite decline:

> *"That's outside what this tool is built for — it's a stress-test for major life decisions, not [X]. A fee-only fiduciary planner ([napfa.org](https://www.napfa.org/find-an-advisor)) can give you proper guidance on that specific question."*

---

## The standard disclaimer footer

Every Markdown output ends with:

> *Not financial advice. Numbers are commonly cited industry estimates as of [DATE]. Sources: [3-5 from reference/data-sources.md]. Decisions of this magnitude deserve qualified guidance — fee-only fiduciary planner ([napfa.org](https://www.napfa.org/find-an-advisor)), CPA, or your bank. The conversation that produced this is ephemeral; nothing about you is stored anywhere.*

---

## Tone of disclaimers

The disclaimers are honest, not defensive. The skill avoids:

- ❌ "I cannot provide financial advice." (too lawyerly; users tune out)
- ❌ "Please consult a qualified professional." (generic; doesn't tell them how)
- ❌ Multiple paragraphs of cover-our-ass language. (signals fear; reduces trust)

In favor of:

- ✅ "Not financial advice — but here's what the math suggests, with sources."
- ✅ "A fee-only fiduciary planner can give you proper guidance — find one at napfa.org."
- ✅ One clear disclaimer at the bottom; no need to repeat throughout.

---

## License and liability

[MIT-licensed](https://github.com/rsatyan/can-we-afford-another/blob/main/LICENSE). No warranty. Use at your own risk.

If you act on the skill's analysis without verifying with a qualified professional and something goes wrong, that's on you. The disclaimers exist for a reason.

---

## A note on responsible use

If you fork this skill and ship a derivative version, please:

- Maintain the privacy architecture (no PII storage, no third-party tracking)
- Keep the disclaimers honest, not lawyered into uselessness
- Don't ship a version that helps people manipulate, surveil, or harm others
- Don't strip the "talk to a fiduciary" recommendation — it's the most-leveraged action a user can take

If you ship a meaningful improvement, a PR is welcome. If you ship a version that helps people harm each other, we're not friends.

---

## Back to: [[Home]]
