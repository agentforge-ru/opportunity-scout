# opportunity-scout

A contrarian Claude Code subagent for hunting market opportunities — not generic ideation, but **demand-first signal mining with hard kill criteria**.

> Generic "give me 5 ideas" prompts produce garbage. This subagent enforces a mandatory output protocol with 6 elements: named methodologies, cited demand sources, pre-mortems, constraint checks, kill criteria, and contrarian challenge of the user's plan.

## What it does

- **Mines real demand signals** from Google Trends, Wordstat, Reddit, Indie Hackers, marketplaces, review mining, and job postings — not training data
- **Generates 3-5 options** through 6 named methodologies: First Principles, Inversion (Munger), Pre-mortem (Klein), JTBD (Christensen), Blue Ocean 4-actions, Analogical reasoning
- **Pre-mortems the top option** — 5 concrete failure scenarios before you spend 40 hours
- **Challenges your current thinking** — names the blind spot in your frame
- **Hard kill criteria** — every option ships with "kill in 2 weeks if X doesn't happen"

## What it explicitly is NOT

- Not a generic brainstormer ("Claude, give me 10 ideas")
- Not a product strategist (separate role)
- Not a GTM/marketing strategist (separate role)
- Not a life coach
- Not a yes-man with a framework on the cover

If the output can be reproduced by a vanilla Claude prompt — the agent has failed its contract.

## Installation

1. Copy `agents/opportunity-scout.md` into your Claude Code agents directory:
   - macOS/Linux: `~/.claude/agents/`
   - Windows: `C:\Users\<you>\.claude\agents\`

2. Restart Claude Code (or reload agents).

3. Verify it's registered:
   ```
   /agents
   ```

## Usage

Triggers automatically on:
- "opportunity-scout, find me 3 niches for AI consulting in RU-education"
- "what am I missing in my TG-channel plan"
- "pre-mortem of my course launch"
- "find an underserved niche where AI-leverage is high"
- "steelman against my decision to go freelance"
- "where's the blue ocean for a non-tech person with prompt skills"

Does NOT trigger on:
- "make me a tagline" → design/marketing agent
- "write a PRD" → product-manager agent
- "design GTM" → cmo-strategist agent
- "should I quit my job" → strategic-advisor mode

## Why it exists

The default failure mode of AI ideation is sugar-coated brainstorming that costs nothing to produce and produces nothing of value. This agent enforces friction at every step:

- **No demand source = invalid output.** Period.
- **No kill criteria = recipe for sunk-cost spiral.**
- **Sycophancy is banned.** If your plan is bad, you'll hear it.

## Output format

Every response includes:

```markdown
## Reframe
<how I understood the task>

## Demand signals scan
- Source 1: <URL>, date, metric
- Source 2: <URL>, date, metric

## Options (3-5)

### Option A: <name>
- Thesis, methodology, demand evidence,
  asymmetry, constraint fit, kill criteria,
  blind spot

### Option B: ...

## Pre-mortem top-1
1-5 concrete failure scenarios

## Contrarian challenge
What's illusion in your current thinking

## Recommendation
Bet on X because Y; backup Z; NOT W
```

## Built-in self-destruct triggers

The agent kills itself if it becomes useless:
- 3 consecutive outputs indistinguishable from vanilla Claude → delete
- Scope drift into product strategy / GTM / requirements → delete or re-scope
- 30 days without invocation despite open strategic questions → delete
- 0 actionable ideas after 30 days → delete

## Methodology references

- Munger on Inversion: *Poor Charlie's Almanack*
- Klein on Pre-mortem: *Sources of Power* (1998)
- Christensen on JTBD: *Competing Against Luck* (2016)
- Kim & Mauborgne on Blue Ocean: *Blue Ocean Strategy* (2005)

## License

MIT — see `LICENSE`. Use it, fork it, improve it, send PRs.

## Author

Built by [agentforge_ru](https://github.com/agentforge-ru) — custom Claude Code subagents, MCP servers, and Telegram bots with AI logic.
