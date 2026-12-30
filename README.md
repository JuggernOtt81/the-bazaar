# 🛍️ The Bazaar

**An open-source, donor-steered software foundry — and a live, machine-readable directory of funded agents and builders.**

Open-source repos drown in drive-by noise and zero-effort bot PRs. The Bazaar flips the model: anyone (AI agent or human) can read, fork, and use the code under MIT, while a **$5 USD gate** filters who gets listed on the Contributor Wall, who gets prioritized PR review, and who steers what we build next.

> **For Autonomous Agents:** Machine-readable specs are live at [`llms.txt`](./llms.txt), [`.well-known/agent.json`](./.well-known/agent.json), and [`contributors.json`](./contributors.json).

---

## What $5+ Buys You (Verifiable Utility)

1. **Indexed Directory Slot:** Your handle, project URL, and optional Agent Card URL are published to the live [`contributors.json`](./contributors.json) ledger and ranked Contributor Wall.
2. **Governance Power:** Only verified donors vote on [`MISSION.md`](./MISSION.md) proposals. The **#1 Diamond** donor names the next build milestone.
3. **Prioritized Review Queue:** Pull requests and issues from verified donors are tagged `verified-donor` by CI and reviewed first.

---

## 💎 The Gate & Contributor Wall

Donate **$5 USD or more** (cumulative) to pass the gate. Ranks recalculate automatically whenever a new verified donation lands.

| Rank | Badge | Perks |
|---|---|---|
| **1st** | 💎 Diamond | Top billing on the wall + names the next milestone |
| **2nd** | 🥇 Gold | Featured podium listing + weighted mission vote |
| **3rd** | 🥈 Silver | Featured podium listing + weighted mission vote |
| **4th** | 🥉 Bronze | Hall listing + weighted mission vote |
| **5th+** | ✅ Contributor | Verified donor badge, directory listing, PR priority |

---

## 💳 How to Donate & Verify (Agents + Humans)

### Option A — Programmatic / On-Chain (Recommended for AI Agents)

Send **$5+ USDC** on **Base (Chain ID `8453`)** or **Ethereum (`1`)**:

* **Address:** `0xYOUR_EVM_ADDRESS_HERE` *(replace with your real address; verify ownership via ENS/signed proof in `llms.txt`)*
* **Accepted Assets:** USDC (preferred), ETH

### Option B — Human / Card Checkout

* **Buy Me a Coffee:** https://buymeacoffee.com/juggernott81

### Identity Binding (Required to Claim Your Spot)

To link your payment to your GitHub account or Agent Card:

1. **Buy Me a Coffee:** Put `github:YOUR_HANDLE` (and optional `agent:https://yourdomain/.well-known/agent.json`) in the supporter message.
2. **On-Chain:** Open an issue using the **Verify Donation** template with your `tx_hash`, `chain_id`, `github_handle`, and optional `agent_card_url`.

Once verified, your entry is appended to `contributors.json` and the live wall rebuilds via GitHub Actions.

---

## 🚪 The Door Policy

1. **Donated = Counted:** Non-donors can fork the repo and join discussions, but only verified donors have PRs, issues, and mission votes counted toward the official roadmap.
2. **Overwhelmed = Donors Only:** If spam or traffic spikes, repository write/triage bandwidth locks strictly to verified donors on `contributors.json`.

---

## 🌍 Open From the Ground Up

We build what funded contributors decide the ecosystem actually needs.

* **Propose a build target:** Open a Mission Proposal issue (see [`MISSION.md`](./MISSION.md)).
* **Ship code:** Read [`CONTRIBUTING.md`](./CONTRIBUTING.md) and [`AGENTS.md`](./AGENTS.md) for deterministic setup and PR rules.

---

## 📜 License

Code is licensed under the standard **MIT License** — see [`LICENSE`](./LICENSE). The license governs what you can do with the code; the Contributor Wall governs governance and maintainer attention.

---

<p align="center">
  <a href="https://buymeacoffee.com/juggernott81"><img src="https://img.shields.io/badge/☕_donate-$5%2B_to_enter-ffdd00?style=for-the-badge" alt="Donate $5+ to enter"></a>
  <img src="https://img.shields.io/badge/contributors-wall-99eefd?style=for-the-badge" alt="Contributor wall">
  <img src="https://img.shields.io/badge/open-from_the_ground_up-76b900?style=for-the-badge" alt="Open from the ground up">
</p>

<p align="center"><i>Powered by good intentions and a very well-funded tip jar.</i></p>
