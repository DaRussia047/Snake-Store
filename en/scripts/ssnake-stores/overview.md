# ssnake_stores — Overview

**ssnake_stores** is the main customizable store system for QBCore. Create, edit, and manage full businesses in-game without importing SQL.

## Highlights

- **NUI store creator** — premium interface with dark theme and lime green accents
- **JSON persistence** — stores saved automatically in `stores.json`
- **Configurable NPCs** — clerks, decorative scenarios, shift changes
- **Doors and gates** — native lock with `L` key or item
- **Shelves and fridges** — per-shelf item configuration
- **Physical checkout** — shopping cart with payment at register
- **Buyable stores** — ownership with integrated finance panel
- **10 languages** — pt, en, es, fr, de, it, pl, ru, tr, ar

## Who is it for?

- Roleplay servers wanting immersive Supermarket Simulator-style stores
- Admins who need to create stores without restarts or SQL
- Business owners who want to manage finances in-game

## Relationship with ssnake_marketwork

**ssnake_marketwork** is a **required addon** for advanced features:

| ssnake_stores | ssnake_marketwork |
|---------------|-------------------|
| Store creation | Stock management |
| Shelf purchases | Employee hiring |
| Basic checkout | NPC sales simulation |
| Doors and gates | Ratings and incidents |
| Finance panel | CCTV and robberies |

Install both for the full experience.

## Important files

| File | Purpose |
|------|---------|
| `config.lua` | General settings |
| `stores.json` | All store data |
| `categories.json` | Product categories |
| `item_prices.json` | Suggested item prices |
| `item_satisfaction.json` | NPC purchase satisfaction |
| `locales/*.txt` | Translations |
