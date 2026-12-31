# Changelog

## v1.0.0

### Initial Commercial Release
- Universal Multi-Release JAR supporting Minecraft `1.8.8` through `26.1.x` across Spigot, Paper, Purpur, and Folia (Java 8 root + Java 21 Paper Native Dialog module).
- Direct integration with **ShardMarket** (`ShardMarketAPI`, `ShardEarnEvent`, `BlackMarketPurchaseEvent`).
- 5 active Daily Quests (12 starter templates) and 3 active Weekly Quests (8 starter templates) with live countdown timers, 5-segment progress bars, Auto-Claim toggle, and Completion Bonus Chests (`Daily Mastery Chest` + `Weekly Grand Vault`).
- 100% In-Game Visual Quest & Settings Editor (`/squestsadmin editor`) supporting Paper Native Dialogs (`1.21.6+`) and chat fallback (`1.8.8–1.21.5`).
- Full admin management commands (`reset`, `reroll`, `complete`, `progress`, `list`, `info`, `update`, `reload`).
- O(1) PlaceholderAPI placeholders (`%shardquests_daily_completed%`, `%shardquests_daily_total%`, `%shardquests_weekly_completed%`, `%shardquests_weekly_total%`, `%shardquests_next_daily_reset%`, `%shardquests_next_weekly_reset%`, `%shardquests_streak%`, `%shardquests_total_earned%`).
- Asynchronous GitHub Releases update checker with admin join alerts and `/squestsadmin update`.
