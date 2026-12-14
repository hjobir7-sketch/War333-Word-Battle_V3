# DATABASE SCHEMA — proposal only

**Ҳолат:** ҳозирча схема лойиҳаси; database code/migration қўшилмаган.

## Proposed entities

- Identity: `users`, `profiles`, `roles`, `permissions`, `user_roles`, `sessions`
- Learning: `languages`, `courses`, `units`, `lessons`, `words`, `word_senses`, `translations`, `examples`, `media_assets`, `exercises`, `user_progress`, `learning_history`, `user_vocabulary`, `review_schedule`, `mistakes`
- Battle: `battles`, `battle_players`, `battle_rounds`, `battle_answers`, `rankings`, `seasons`, `tournaments`, `teams`, `clans`
- Rewards: `achievements`, `user_achievements`, `inventory`, `shop_items`, `economy_transactions`, `daily_quests`
- AI/safety/operations: `ai_sessions`, `ai_usage`, `parental_controls`, `notifications`, `audit_logs`, `system_settings`

## Required constraints

- UUID/identity keys, foreign keys, unique constraints for account identity and idempotency keys.
- Indexes for user/time, language/lemma, battle/season/rank and due-review queries.
- Economy changes in ACID transactions; append-only transaction ledger.
- Versioned migrations with pre-migration backup and restore rehearsal.
- Do not trust client XP/tokens or silently import localStorage balances.
- Role and child/parent consent relationships must be enforced server-side.

Actual SQL DDL, migration order and retention policy require product-owner/data-design approval. No tables are claimed to exist.
