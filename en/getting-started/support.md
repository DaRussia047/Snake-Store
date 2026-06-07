# Support & FAQ

## Support channels

Before opening a ticket, check:

1. You read the specific script documentation
2. `config.lua` is configured correctly
3. Dependencies are installed and started in the right order
4. There are errors in F8 console or server terminal

## Frequently asked questions

### Script won't open / console error

- Confirm `qb-core` runs before the script
- Check `Config.InteractionType` matches your installed target
- Check `Config.InventoryType` matches your installed inventory

### Item images don't show

Adjust `Config.ItemImagePath` in `config.lua`:

```lua
-- ox_inventory
Config.ItemImagePath = "https://cfx-nui-ox_inventory/web/images/%item%.png"

-- qb-inventory
Config.ItemImagePath = "https://cfx-nui-qb-inventory/html/images/%item%.png"
```

Replace `%item%` with the placeholder — the script swaps it for the item ID automatically.

### ssnake_marketwork shows 0 employees

Make sure the **store ID** is lowercase and identical in both scripts. The system normalizes IDs automatically, but old IDs with uppercase may cause inconsistency — edit and save again via `/storeadmin`.

### Store appears closed even when open

1. Open the store computer and toggle status to **OPEN**
2. Confirm an NPC employee is on the current shift (or use manual open via dashboard)
3. Restart the resource: `ensure ssnake_stores`

### ssnake_pets — pet disappeared when entering a house

The script syncs pets with **routing buckets** automatically. If the pet is "lost", use `/pets` to check status or ask an admin to use `/petsperdidos`.

### Do I need SQL for stores?

No. **ssnake_stores** persists everything in `stores.json`. Only **ssnake_pets** requires MySQL.

## Reporting bugs

When reporting an issue, include:

- Script name and version
- Framework and version (QBCore)
- Inventory and target used
- Steps to reproduce
- Screenshot or error log (F8 / server console)
- Relevant `config.lua` section (no tokens or webhooks)

## Updates

When updating a script:

1. Backup `stores.json`, `categories.json`, and other custom JSON files
2. Backup your edited `config.lua`
3. Replace script files
4. Restore your configurations
5. Restart the resource
