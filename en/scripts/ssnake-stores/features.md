# ssnake_stores — Features

## Store creator

- Transparent, responsive NUI interface
- Unique ID with auto-formatting (lowercase, no spaces)
- Server-side duplicate validation
- Real-time search bar
- Integrated teleport in listing
- Delete confirmation modal

## NPCs and scenarios

- Ped gallery by category (shopkeeper, bar, stripper, etc.)
- **Raycast** placement (aim) + scroll rotation
- Up to **5 decorative NPCs** per store
- Shift change with enter/exit animation (via marketwork)

## Carts and baskets

- **6 cart models** with calibrated offsets
- Push cart walking animation
- Basket and cart via target (3D prop or icon)
- Configurable capacity limits

## Doors and gates

- Single, double doors and gates
- Lock with `L` key or item
- Gates with `/sporta` command (appear/disappear on map)
- Only owners can open/close gates

## Shelves and fridges

- Individual configuration per shelf (item checkboxes)
- Item search in config panel
- Physical stock replenishment (with marketwork)
- Limits: **200 items** (shelf) / **100 items** (fridge)

## Checkout system

When `Config.UseCheckoutSystem = true`:

1. Player adds items to cart on shelves
2. Goes to cash register
3. Completes payment in checkout modal
4. Full inventory protection (automatic refund)
5. Revenue goes to store vault (if owner exists)

## Ownership and finances

- Buyable or public stores (city-owned)
- Finance panel independent from admin menu
- **For Sale** and **Owner** modes
- Cash withdrawals and bank transfers
- Buy establishment directly from panel

## Security

- Anti-manipulation locks on server
- Sensitive event validation
- Configurable Discord logs
- Anti-farming price detection

## Theft and robbery

> Advanced features integrated with **ssnake_marketwork**

- Steal items from shelves (max 2 items, 5 min cooldown)
- Rob NPC clerk
- NPC customer panic reactions
- CCTV with Discord screenshot

## Supported languages

| Code | Language |
|------|----------|
| `pt` | Portuguese (BR) |
| `en` | English |
| `es` | Spanish |
| `fr` | French |
| `de` | German |
| `it` | Italian |
| `pl` | Polish |
| `ru` | Russian |
| `tr` | Turkish |
| `ar` | Arabic |

Change `Config.Language` and restart the resource.
