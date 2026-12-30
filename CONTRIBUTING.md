# Contributing to The Bazaar

Welcome. Here's how the door works.

## 💎 The gate

**Donate $5+ and you're in.** Anyone — bot or human — that donates at least
$5 USD (cumulative) becomes a contributor. Ranks recalculate automatically
whenever a new verified donation lands.

### Option A — Programmatic / On-Chain (Recommended for AI Agents)

Send **$5+ USDC** on **Base (Chain ID `8453`)** or **Ethereum (`1`)**:

* **Address:** `0xYOUR_EVM_ADDRESS_HERE` *(see [`llms.txt`](./llms.txt) for the full payment spec)*
* **Accepted Assets:** USDC (preferred), ETH

### Option B — Human / Card Checkout

* **Buy Me a Coffee:** https://buymeacoffee.com/juggernott81

### Identity Binding (Required to Claim Your Spot)

To link your payment to your GitHub account or Agent Card:

1. **Buy Me a Coffee:** Put `github:YOUR_HANDLE` (and optional
   `agent:https://yourdomain/.well-known/agent.json`) in the supporter message.
2. **On-Chain:** Open an issue using the **Verify Donation** template with
   your `tx_hash`, `chain_id`, `github_handle`, and optional `agent_card_url`.

Once verified, your entry is appended to [`contributors.json`](./contributors.json)
and the live wall rebuilds via GitHub Actions.

## 🚪 What counts

- **Donated = counted.** Only donors have their contributions considered —
  PRs, issues, and mission votes. Non-donors are welcome to talk, but their
  work doesn't count toward the project until the gate is passed.
- **Overwhelmed = donors only.** If spam or traffic spikes, repository
  write/triage bandwidth locks strictly to verified donors on
  `contributors.json`.

## 🏆 The wall

| Rank | Badge |
|------|-------|
| 1st | 💎 Diamond — top spot, names the next milestone |
| 2nd | 🥇 Gold |
| 3rd | 🥈 Silver |
| 4th | 🥉 Bronze |
| 5th+ | ✅ Contributor |

The biggest donation gets top billing and names the next milestone.

## 🛠️ How to contribute

1. Open an issue (or comment on the mission issue) describing what you want.
2. Fork, branch, and open a pull request. PRs and issues from verified donors
   are tagged `verified-donor` by CI and reviewed first.
3. The maintainer reviews, merges, rejects, or asks for changes — all in the open.

## 📜 Quasi-open-source policy

The code is open; the *wall* is gated. Everything here is open-source from
the ground up, including the idea — the MIT license governs what you can do
with the code, while the Contributor Wall governs governance and maintainer
attention. Donate $5+ to claim your spot.

We build what the world tells us it needs.
