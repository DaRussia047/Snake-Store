# ssnake_stores — Configuration

Reference for main `config.lua` options.

## General

| Option | Default | Description |
|--------|---------|-------------|
| `Config.Language` | `"en"` | Language (`"pt"`, `"en"`, etc.) |
| `Config.Currency` | `"$"` | Currency symbol shown in UI |
| `Config.InteractionType` | `"ox_target"` | `"ox_target"` or `"qb_target"` |
| `Config.InventoryType` | `"ox"` | `"ox"` or `"qb"` |
| `Config.ItemImagePath` | ox URL | Item image path |

## Permissions

```lua
Config.Permissions = {
    openMenu = { "moderator", "admin", "god" },
    createStore = { "moderator", "admin", "god" },
    deleteStore = { "moderator", "admin", "god" }
}
```

## Doors

| Option | Description |
|--------|-------------|
| `Config.EnableDoorLockSystem` | Enable door lock system |
| `Config.DoorLockMethod` | `"key"` (keybind) or `"item"` (inventory item) |
| `Config.DoorLockKey` | Default key: `"L"` |
| `Config.OwnershipMethod` | `"citizenid"`, `"job"`, or `"metadata"` |
| `Config.DoorLockProximityRadius` | Radius to lock double doors together (3.5m) |

## Checkout and cart

| Option | Default | Description |
|--------|---------|-------------|
| `Config.UseCheckoutSystem` | `true` | Pay at register instead of instant purchase |
| `Config.EnableCartLimits` | `true` | Physical capacity limits |
| `Config.CartLimits.none` | `2` | Items with free hands |
| `Config.CartLimits.basket` | `8` | Items with basket |
| `Config.CartLimits.cart` | `50` | Items with cart |

## Time and shifts

| Option | Description |
|--------|-------------|
| `Config.TimeType` | `"game"` (GTA time) or `"real"` (real time) |
| `Config.Timezone` | Timezone if using `"real"` (e.g. `-3` for Brasília) |

## Phone (lb-phone)

```lua
Config.UsePhone = true
Config.PhoneResource = "lb-phone"
Config.PhoneIcon = "./assets/img/icons/apps/BB.png"
```

## Store categories

Predefined categories in `Config.Categories`:

- Grocery / Convenience
- Gun store
- Hardware
- Pharmacy
- Beverage distributor

Custom categories can be created in the admin panel (`/storeadmin` → Category Creator).

## NPCs

`Config.NpcCategories` organizes Ped models by type:

- Shopkeeper
- Restaurant / Bar
- Stripper
- Others (doctor, police, etc.)

## Doors, registers, and cameras

`Config.Doors` lists all props available in the creator:

- Single and double doors
- Gates
- Security gates
- Cash registers
- Payment terminals
- Computers
- CCTV cameras

## Purchase sounds

```lua
Config.PurchaseSounds = {
    enable = false,
    peds = {
        ["mp_m_shopkeep_01"] = "male_thanks.mp3"
    }
}
```

Place `.mp3` files in `html/sounds/`.

## Discord logs

```lua
Config.Logs = {
    enabled = true,
    storeCreationWebhook = "YOUR_WEBHOOK",
    storePurchaseWebhook = "YOUR_WEBHOOK",
    storeCheckoutWebhook = "YOUR_WEBHOOK",
    farmingThreshold = 400,
    farmingMultiplier = 10
}
```

The system detects farming attempts (abusive prices) and alerts via checkout webhook.
