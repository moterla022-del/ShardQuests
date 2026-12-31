# ShardQuests

> **Official Addon for [ShardMarket](https://github.com/moterla022-del/ShardMarket)** — Rotating Daily & Weekly Shard Quests, Completion Bonus Chests, Daily Streaks, and a 100% In-Game Visual Quest Editor for Spigot, Paper, Purpur, and Folia (`1.8.8` – `26.1.x`).

*(Public documentation, configuration previews, changelog, and issue tracker repository. Commercial plugin binaries are distributed exclusively via BuiltByBit.)*

---

## Highlights

* **Requires ShardMarket:** Hooks directly into `ShardMarketAPI`, `ShardEarnEvent`, and `BlackMarketPurchaseEvent` for zero-dupe Shard payouts and Shard-economy objectives.
* **5 Active Daily Quests + 3 Active Weekly Quests:** Ships with **12 balanced Daily templates** and **8 balanced Weekly templates** out of the box, with synchronized countdown timers and weighted non-duplicate rolls.
* **Completion Bonus Chests & Streaks:** Completing all active Daily quests unlocks the **Daily Mastery Chest** (and increments the player's Daily Streak); completing all active Weekly quests unlocks the **Weekly Grand Vault**.
* **100% In-Game Visual Quest Editor (`/squestsadmin editor`):** Create, edit, or delete Daily/Weekly quests, swap icons and target filters with your held item, adjust active counts (`1–7` Daily / `1–5` Weekly), and configure bonus chests live — powered by Paper Native Dialogs on `1.21.6+` (Java 21 Multi-Release JAR) with chat fallback on `1.8.8–1.21.5`.
* **Zero-Lag Guarantee:** Strictly zero `PlayerMoveEvent` listeners, zero main/region-thread database I/O (async SQLite WAL & MySQL with periodic write-behind batch flushing), and a fixed-size ring buffer preventing place-and-break mining farms.
* **Auto-Claim & Quick Claim:** Players can toggle automatic Shard payouts or claim quests individually / all at once via `/squests claim`.

---

## Quick Links

* Full AI & Admin Configuration Guide: [`AI_GUIDE.md`](AI_GUIDE.md)
* Reference Config: [`configs/config.yml`](configs/config.yml)
* Reference Messages: [`configs/messages.yml`](configs/messages.yml)
* Release Notes: [`CHANGELOG.md`](CHANGELOG.md)
* Report a Bug / Request a Feature: [Issues](../../issues)
