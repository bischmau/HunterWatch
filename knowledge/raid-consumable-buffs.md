---
type: concept
---

# Raid consumable buffs

The localized name of spell 19705 matches Well Fed across stat variants. Food can grant Well Fed after several seconds of eating, separately from its immediate item-use effect. [Forever item data](https://www.wowhead.com/forever/item%3D250072/swiftstrike-steak)

For elixirs and flasks, the configured supply item IDs resolve to spell IDs through [C_Item.GetItemSpell](https://warcraft.wiki.gg/wiki/API%3AC_Item.GetItemSpell). One timer schedules the earliest pending warning from readable aura expiration times. Player aura updates reschedule it when buffs are refreshed or removed. The timer warns once per remaining-minute threshold, from five to one, and skips missed thresholds.
