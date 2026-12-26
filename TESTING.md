# Testing and known bugs

This file feeds the repo's GitHub issues. Each `###` entry under **Known bugs** becomes a Bug issue, and each one under **To test** a Testing issue. After adding entries, run `python3 scripts/sync_issues.py <path to this checkout>` from [ucucraft/.github](https://github.com/ucucraft/.github). It opens the missing issues and writes their numbers after the headings. When an issue is closed, remove its entry.

## Known bugs

None known.

## To test

### Refill lifecycle in game · #3

**Kind:** Needs testing · **Environment:** scratch Paper 26.4 server, real client

- [ ] `/lootchest set <table>` fills the chest at once
- [ ] Taking anything and closing starts the timer once; `looted-when: empty` waits for an empty chest
- [ ] Refill after `respawn ± noise`, never below `min-delay`, in loaded chunks and when an unloaded chunk loads or the chest is opened
- [ ] Server downtime counts toward the refill
- [ ] Double chests fill as one; barrels, shulker boxes and dispensers work
- [ ] Breaking or blowing up a loot chest removes it from `chests.yml`; hoppers and hopper minecarts can't pull from it
- [ ] A `vanilla:` table fills before the entries
