# ssnake_stores — Installation

## 1. Extract the resource

Place the `ssnake_stores` folder at:

```
resources/[qb]/ssnake_stores/
```

## 2. Add to server.cfg

```cfg
ensure ssnake_stores
```

If using the management addon:

```cfg
ensure ssnake_stores
ensure ssnake_marketwork
```

## 3. Configure config.lua

Open `config.lua` and adjust at minimum:

```lua
Config.Language = "en"
Config.Currency = "$"
Config.InteractionType = "ox_target"  -- or "qb_target"
Config.InventoryType = "ox"           -- or "qb"
Config.ItemImagePath = "https://cfx-nui-ox_inventory/web/images/%item%.png"
```

### Admin permissions

```lua
Config.Permissions = {
    openMenu = { "moderator", "admin", "god" },
    createStore = { "moderator", "admin", "god" },
    deleteStore = { "moderator", "admin", "god" }
}
```

## 4. Inventory items (realistic checkout)

If `Config.UseCheckoutSystem = true` and `Config.EnableCartLimits = true`, add to inventory:

| Item | Default ID | Purpose |
|------|------------|---------|
| Basket | `cestinha` | Up to 8 items in cart |
| Cart | `carrinho` | Up to 50 items in cart |

Without these items, players only carry **2 items** (free hands).

## 5. Discord webhooks (optional)

In `Config.Logs`, configure webhooks for:

- Store creation
- Store purchases by players
- Checkout transactions

> **Security:** never share webhook URLs publicly.

## 6. First store

1. Join the server as admin
2. Type `/storeadmin`
3. Fill in the creation form
4. Place blip, NPC, doors, and shelves
5. Save — store appears in `stores.json`

## 7. Install ssnake_marketwork (recommended)

After creating stores, install the addon for stock, employees, and management computer. See [ssnake_marketwork — Installation](../ssnake-marketwork/installation.md).
