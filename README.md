# PM Claude Skills

Eight Claude Skills for Product Managers who actually build, not just prompt.

This is not a prompt library. These are **Claude Skills** - structured capabilities Claude auto-invokes when your request matches their trigger description. You install them once, then Claude knows to use the right one without you naming it.

## The Stack

| Skill | What it does | When you reach for it |
|---|---|---|
| [`deep-market-research`](SKILLS/deep-market-research/SKILL.md) | Multi-phase market scan with competitor mapping, segment sizing, and explicit gap analysis | New market, fuzzy strategic question, "what's the white space" |
| [`social-signal-research`](SKILLS/social-signal-research/SKILL.md) | Turns public X conversation into PM evidence, themes, and launch or market implications | Launch pulse, category chatter, creator/customer complaints, social proof |
| [`synthetic-user-interview`](SKILLS/synthetic-user-interview/SKILL.md) | Generates calibrated personas and runs simulated discovery interviews against your hypothesis | Pre-research warm-up, sanity-check before real interviews, low-volume segments |
| [`prd-builder`](SKILLS/prd-builder/SKILL.md) | Problem to a structured PRD with hypothesis, success metrics, scope cuts, and open questions | Feature ask from leadership, fuzzy problem, "draft me something to react to" |
| [`prd-critic`](SKILLS/prd-critic/SKILL.md) | Skeptic + tech lead + customer red-team your PRD before you share it | After you draft a PRD, before sending to eng or exec review |
| [`product-trio-session`](SKILLS/product-trio-session/SKILL.md) | Simulates a PM + Designer + Engineer working session on a feature, surfacing real disagreements | Early discovery, before scheduling the actual trio call |
| [`feedback-triage`](SKILLS/feedback-triage/SKILL.md) | 200+ raw customer requests in, themed clusters with JTBD + sentiment + priority out | Quarterly backlog review, Intercom export, sales-team feedback dump |
| [`ai-eval-scorer`](SKILLS/ai-eval-scorer/SKILL.md) | Feature spec to test cases to LLM-judge rubric to scorecard for any AI feature | Before shipping an AI feature, when "it works on my examples" isn't good enough |

## Why these eight

PM tooling on AI gets two extremes: shallow prompt packs ("act as a PM") or end-to-end agents that do everything badly. These skills sit in the middle. Each one nails a specific step in the PM loop:

- **Discovery**: deep-market-research, synthetic-user-interview
- **Delivery**: prd-builder, prd-critic, product-trio-session
- **Pulse**: feedback-triage, social-signal-research
- **Quality**: ai-eval-scorer

The set is opinionated. It assumes you ship AI products, work in B2B, and care more about decision quality than about generating impressive-looking artifacts.

## Install

```bash
git clone https://github.com/euroconic/pm-claude-skills.git
cp -r pm-claude-skills/SKILLS/* ~/.claude/skills/
```

Restart Claude Code. The skills are now auto-discovered. You don't invoke them by name. Claude matches them against your request via their `description:` field.

To check they loaded:

```bash
ls ~/.claude/skills/ | grep -E 'deep-market|social-signal|synthetic|prd-|product-trio|feedback-triage|ai-eval'
```

## Using a skill

Just describe what you need. The matching skill fires automatically:

- "Run a market scan on AI coding assistants for enterprise dev teams" → triggers `deep-market-research`
- "I have 180 feedback items from last quarter, help me make sense of them" → triggers `feedback-triage`
- "Critique this PRD before I send it to my eng lead" → triggers `prd-critic`

If you want to force a specific skill, name it: "Use the ai-eval-scorer skill on this feature spec."

## What this is not

- **Not a magic PM-in-a-box.** Each skill produces a structured artifact. You still own the judgment.
- **Not a replacement for talking to users.** `synthetic-user-interview` calibrates your thinking before real interviews. It does not replace them.
- **Not benchmarked across providers.** Built and tested on Claude (Opus 4.7 and Sonnet 4.6). May behave differently on other models.

## Contributing

Found a sharp edge? Open an issue. Built your own skill in the same style? Open a PR with the SKILL.md and a one-line entry in this table.

## Author

Built by Andrew Tomin, Senior PM at EPAM, currently shipping AI-native PM tooling.

- LinkedIn: [Andrew Tomin](https://www.linkedin.com/in/andrew-tomin-senior-product-manager/)
- Substack: [andrewtomin.substack.com](https://andrewtomin.substack.com/)
- Telegram: [@AndrewTomin](https://t.me/AndrewTomin) (personal) and [@productiz](https://t.me/productiz) (product channel, Russian)
- Notes on building this set: see commit history

## License

MIT. Fork freely, no need to ask.
