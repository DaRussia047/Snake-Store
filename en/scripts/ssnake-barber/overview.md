# ssnake_barber — Overview

**ssnake_barber** is a barbershop system for QBCore with ownership, finances, and NUI interface.

## Highlights

- Configurable barbershops in `config.lua`
- Ownership system (player purchase)
- Finance panel (cash and card)
- Integration with **illenium-appearance** or similar systems
- Localization in multiple languages

## Dependencies

- QBCore
- Asset pack (`/assetpacks`)

## Languages

Locale files in `locales/`:

- pt, en, es, fr, de, it, pl, ru, tr, ar

## Configuration

Edit `config.lua` to set:

- Barbershop locations
- Service prices
- Establishment purchase price
- Admin permissions

## Editable files (escrow_ignore)

| File | Purpose |
|------|---------|
| `config.lua` | General configuration |
| `locales/*.lua` | Translations |
| `client/cl_editable.lua` | Client customizations |
| `server/sv_editable.lua` | Server customizations |

## Relationship with ssnake_stores

The **ssnake_stores** finance panel was inspired by ssnake_barber's financial system, sharing the same UX pattern (withdrawals, transfers, sale/owner modes).

## Quick install

```cfg
ensure ssnake_barber
```

Configure coordinates and blips in `config.lua` before starting.

> Detailed documentation expanding soon. See `config.lua` and `*_editable.lua` files for advanced customizations.
