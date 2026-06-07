# General installation

This guide covers the standard installation flow for all Snake Scripts resources.

## Step 1 — Download

1. Download the script from your store (Tebex or official Snake Scripts channel)
2. Extract the ZIP file
3. Place the folder inside `resources/[qb]/` (or your server's resources folder)

## Step 2 — server.cfg

Add resources in the correct order. Example:

```cfg
ensure qb-core
ensure oxmysql
ensure ox_lib
ensure ox_target
ensure ox_inventory

# Snake Scripts
ensure ssnake_stores
ensure ssnake_marketwork
ensure ssnake_pets
ensure ssnake_barber
```

> **Important:** `ssnake_marketwork` must start **after** `ssnake_stores`.

## Step 3 — Configuration

1. Open each script's `config.lua`
2. Set `Config.Language` (e.g. `"en"` for English, `"pt"` for Portuguese)
3. Set `Config.InteractionType` (`"ox_target"` or `"qb_target"`)
4. Set `Config.InventoryType` (`"ox"` or `"qb"`)
5. Adjust `Config.ItemImagePath` for your inventory image path

## Step 4 — Restart

```cfg
refresh
ensure ssnake_stores
```

Or fully restart the server after the first install.

## Step 5 — Verification

| Script | How to test |
|--------|-------------|
| ssnake_stores | `/storeadmin` (admin) |
| ssnake_marketwork | Access a store computer |
| ssnake_pets | `/pets` |
| ssnake_barber | Go to a configured barbershop |

## Recommended install order

```
1. ssnake_stores     → Create your stores
2. ssnake_marketwork → Manage stock, employees, finances
3. ssnake_pets       → Install SQL and configure pet shop
4. ssnake_barber     → Configure barbershops in config
```

See each script's installation page for additional details.
