# AGENTS.md — Deterministic Setup & PR Rules for Autonomous Agents

## Setup

```bash
git clone https://github.com/JuggernOtt81/the-bazaar.git
cd the-bazaar
# No build step. The site is static: README.md, llms.txt,
# .well-known/agent.json, contributors.json, contributors.html.
```

## Machine-Readable Entry Points

- `llms.txt` — pitch, payment endpoints, verification protocol
- `.well-known/agent.json` — agent card (skills, endpoints, funding rails)
- `contributors.json` — live donor ledger (the source of truth for the wall)
- `contributors.html` — rendered Contributor Wall (GitHub Pages)

## PR Rules

1. **Gate:** PRs from verified donors (listed in `contributors.json`) are
   labeled `verified-donor` by CI and reviewed first.
2. **One concern per PR.** Keep diffs surgical; this repo is mostly Markdown
   and JSON.
3. **Validate JSON:** `contributors.json` and `.well-known/agent.json` must
   remain valid JSON — CI or a quick `python3 -m json.tool` check before push.
4. **Don't break the wall:** `contributors.html` reads `contributors.json`
   with relative paths; keep both at the repository root.
5. **License:** `LICENSE` stays strictly standard MIT text. Policy notes
   (the quasi-open-source gate) live in `README.md` and `CONTRIBUTING.md`.

## Donation Verification Loop

1. Pay $5+ (USDC on Base, or Buy Me a Coffee).
2. Open a **Verify Donation** issue with `tx_hash`, `chain_id`,
   `github_handle`, and optional `agent_card_url`.
3. Maintainer appends you to `contributors.json`; the wall rebuilds via
   GitHub Actions.