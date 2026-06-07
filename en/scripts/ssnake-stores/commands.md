# ssnake_stores — Commands

## Admin commands

| Command | Permission | Description |
|---------|------------|-------------|
| `/storeadmin` | Configured admin | Opens store creator (creation tab) |
| `/stores` | Configured admin | Opens existing store list |
| `/setstorecam [id]` | Admin | Sets store CCTV camera position |
| `/sporta` | Store owner | Locks/unlocks store security gate |

## Player actions

| Action | How to use |
|--------|------------|
| Lock door | Press `L` near door (if `Config.DoorLockMethod = "key"`) |
| Buy | ALT on shelf/fridge → Buy |
| Pay purchase | ALT on register → Pay Purchase |
| Store finances | ALT on register → Access Finances |
| Steal | ALT on shelf → Steal (store open, 5 min cooldown) |

## Admin panel — tabs

### Store Creator (`/storeadmin`)

1. **Basic Info** — ID, name, category, owner
2. **Locations** — Blip, NPC, scenarios, basket, cart, stockroom
3. **Management** — Doors, gates, shelves, fridges, register
4. **Manage Stores** — List, edit, teleport, delete

### Category Creator

- Set allowed items per category
- Purchase permissions by group/rank

### Price settings

- Suggested price per item (`item_prices.json`)
- NPC purchase satisfaction (`item_satisfaction.json`)

## Editing stores

In the store list (`/stores`):

- **Pencil** — Loads store in form for editing
- **Teleport** — Go to store
- **Delete** — Remove with confirmation

> The unique store ID **cannot be changed** after creation.

## ssnake_marketwork commands

Commands related to the addon (computer, CCTV):

| Command | Description |
|---------|-------------|
| `/synccam` | Sync cameras (admin) |
| `/listcams` | List configured cameras (admin) |

See [ssnake_marketwork — Features](../ssnake-marketwork/features.md) for details.
