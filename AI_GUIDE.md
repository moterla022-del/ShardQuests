# ShardQuests Configuration & AI Assistant Guide

**ShardQuests** is an official commercial addon for **ShardMarket** (`1.8.8` – `26.1.x` across Spigot, Paper, Purpur, and Folia). It strictly requires **ShardMarket** and integrates directly with `ShardMarketAPI`, `ShardEarnEvent`, and `BlackMarketPurchaseEvent` to deliver rotating Daily & Weekly Shard Quests, Completion Bonus Chests, Streaks, and a 100% In-Game Visual Quest Editor.

---

## Commands & Permissions

### Player Commands (`shardquests.use`, default `true`)
| Command | Aliases | Description |
| :--- | :--- | :--- |
| `/shardquests` | `/squests`, `/sq`, `/quests` | Open the Daily & Weekly Shard Quests GUI. |
| `/shardquests claim` | `/squests claim` | Claim all completed quest rewards and unlocked completion bonus chests at once. |
| `/shardquests stats [player]` | `/squests stats` | View Daily/Weekly quest completions, current & best streak, and lifetime Shards earned. |
| `/shardquests info` / `help` | `/squests info` | Show plugin status and clickable command directory. |

### Admin Commands (`shardquests.admin`, default `op`)
| Command | Aliases | Description |
| :--- | :--- | :--- |
| `/shardquestsadmin editor` | `/squestsadmin editor`, `/sqadmin` | Open the 100% In-Game Visual Quest & Settings Editor GUI (create/edit/delete quests, swap icons/targets with held items, edit counts & bonus chests). |
| `/shardquestsadmin reset <daily\|weekly\|all> [player]` | `/squestsadmin reset` | Force-reset active Daily, Weekly, or all quests for one player or every online player. |
| `/shardquestsadmin reroll <player> [daily\|weekly]` | `/squestsadmin reroll` | Assign a fresh randomized roll of Daily or Weekly quests to a player. |
| `/shardquestsadmin complete <player> <daily\|weekly> <slot\|all>` | `/squestsadmin complete` | Instantly complete a quest slot (`1..N`) or all slots in that category for a player. |
| `/shardquestsadmin progress <player> <daily\|weekly> <slot> <amount>` | `/squestsadmin progress` | Manually add progress to a player's active quest slot. |
| `/shardquestsadmin list [daily\|weekly]` | `/squestsadmin list` | List all configured Daily and Weekly quest templates in chat. |
| `/shardquestsadmin info` | `/squestsadmin info` | View runtime diagnostics, storage, input adapter, and pool counts. |
| `/shardquestsadmin update` | `/squestsadmin update`, `/squests update` | Check GitHub Releases (`moterla022-del/ShardQuests`) for newer versions. |
| `/shardquestsadmin reload` | `/squestsadmin reload` | Hot-reload `config.yml`, `messages.yml`, and quest pools. |

---

## PlaceholderAPI Placeholders

| Placeholder | Example | Description |
| :--- | :--- | :--- |
| `%shardquests_daily_completed%` | `3` | Number of active Daily Quests completed this cycle. |
| `%shardquests_daily_total%` | `5` | Active Daily Quest count configured in `config.yml`. |
| `%shardquests_weekly_completed%` | `2` | Number of active Weekly Quests completed this cycle. |
| `%shardquests_weekly_total%` | `3` | Active Weekly Quest count configured in `config.yml`. |
| `%shardquests_next_daily_reset%` | `14h 22m 08s` | Live countdown until the next Daily Quest reset. |
| `%shardquests_next_weekly_reset%` | `4d 11h 22m` | Live countdown until the next Weekly Quest reset. |
| `%shardquests_streak%` | `6` | Player's current Daily Mastery completion streak. |
| `%shardquests_total_earned%` | `4,850` | Lifetime Shards earned from quests & bonus chests. |

---

## Objective Types (`daily-pool` & `weekly-pool`)

| Objective | `target` Value Examples | Trigger |
| :--- | :--- | :--- |
| `MINE_BLOCKS` | `ANY` or `DIAMOND_ORE,DEEPSLATE_DIAMOND_ORE` | Breaking blocks (ignores player-placed blocks when `anti-place-farm: true`). |
| `KILL_MOBS` | `ANY` or `ZOMBIE,SKELETON` | Slaying mobs. |
| `PLACE_BLOCKS` | `ANY` or `STONE_BRICKS,OAK_PLANKS` | Placing blocks. |
| `CRAFT_ITEMS` | `ANY` or `IRON_SWORD,TORCH` | Crafting items in crafting tables / inventory. |
| `SMELT_ITEMS` | `ANY` or `IRON_INGOT,GOLD_INGOT` | Extracting smelted items from furnaces. |
| `PLAYTIME_MINUTES` | `ANY` | Active online playtime (checked cleanly on a 60s timer — zero `PlayerMoveEvent`). |
| `EARN_SHARDS` | `ANY` or `Mining,Mob Kill,AFK Pit` | Earning Shards via ShardMarket's `ShardEarnEvent`. |
| `BUY_BLACKMARKET` | `ANY` or specific Black Market item ID | Buying items in ShardMarket's Black Market (`BlackMarketPurchaseEvent`). |

---

## `config.yml` Quick Reference

- `storage.type`: `SQLITE` (default WAL mode) or `MYSQL`.
- `quests.active-daily-count` (`5`) & `quests.active-weekly-count` (`3`): Editable live via `/squestsadmin editor`.
- `quests.daily-reset-hours` (`24`) & `quests.weekly-reset-hours` (`168`): Synchronized global reset cycle lengths.
- `quests.daily-bonus` & `quests.weekly-bonus`: Completion bonus Shards & optional console command (`%player%` placeholder supported) when all active quests in a cycle are completed.
- `update-checker`: `{ enabled: true, notify-admins-on-join: true, github-repo: "moterla022-del/ShardQuests" }`.
