# Requirements

Before installing any Snake Scripts resource, make sure your server meets the requirements below.

## Required framework

| Dependency | Minimum version |
|------------|-----------------|
| **QBCore** | Latest stable recommended |
| **FiveM** | Recent artifact (Cerulean+) |

## Dependencies by script

### ssnake_stores

- **qb-core**
- **ox_target** or **qb-target** (configurable)
- **ox_inventory** or **qb-inventory** (configurable)
- **lb-phone** (optional — bank statements)

### ssnake_marketwork

- **ssnake_stores** (required — addon)
- **lb-phone** (optional — CCTV app and notifications)
- **qb-policejob** or **ps-dispatch** (optional — theft/robbery alerts)

### ssnake_pets

- **qb-core**
- **oxmysql**
- **ox_lib**
- **ox_target** or **qb-target** (configurable)

### ssnake_barber

- **qb-core**
- Asset pack (`/assetpacks`)

## QBCore permissions

Scripts use QBCore permission groups. Common groups:

- `moderator`
- `admin`
- `god`

Configure allowed groups in each `config.lua` according to your server policy.

## Database

| Script | SQL required? |
|--------|---------------|
| ssnake_stores | No — uses `stores.json` |
| ssnake_marketwork | No — uses JSON files |
| ssnake_pets | Yes — run `ssnake_pets.sql` |
| ssnake_barber | As per resource documentation |

## Inventory items

For **ssnake_stores** with the realistic checkout system, add these items to your inventory:

- `cestinha` — increases shopping cart capacity
- `carrinho` — maximum cart item capacity

Item names can be changed in `Config.CartItems` in `config.lua`.
