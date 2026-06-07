# ssnake_marketwork — Features

## Dashboard

- Clickable cards (Stock, Employees, Rating)
- **OPEN** / **CLOSED** status toggle
- Dark mode (moon button)
- Real-time clock (24h format)

## Stock

- Item view with inventory images
- Resale price editing (blocked when store is open)
- Supermarket Simulator-style orders
- Shopping cart with unified delivery
- Physical shelf/fridge replenishment

## Employees

- **21 unique NPC candidates** with profiles
- Profile modal with pros/cons
- Hiring ($300), firing ($150)
- 3-shift schedule without duplication
- Offline sales simulation per shift
- Automatic salary payments

## Transactions

- Colors: green (cash), blue (card), red (expenses)
- Filters: All / Employees / Sales
- Detailed receipt (info modal) with sold products

## Ratings

Decimal system from **0.0 to 5.0**:

| Category | Influence |
|----------|-----------|
| Cleanliness | Employees + floor mess |
| Service | Employees + incidents |
| Speed | Employees at register |
| Variety | Stock catalog |
| Prices | NPC complaints |

## Incidents

Random events per shift (40% chance/hour):

- Star gains (good performance)
- Star losses (poor performance)
- Stock theft (night shift)
- Broken goods (afternoon shift)

## Shoplifting (players)

- ALT → **Steal** on shelves (store open)
- Maximum **2 items** per attempt
- **5 minute** cooldown
- Detection based on clerk proximity
- Reactions: fight, fear, or call police

## Robberies

- Announce robbery at register
- Clerk packs money
- NPC customers panic
- Store auto-closes if clerk is knocked out
- Auto clock-out for player employees

## Cleaning

- NPCs may mess the store (10% chance)
- Dry trash: quick pickup
- Crushed can: 15s sweep with broom
- Cleaning recovers +0.10 cleanliness stars

## CCTV

- Black and white analog filter
- PS-MDT style HUD (clock, IP, CONNECTED)
- Auto screenshot if clerk is attacked
- Multiple webhooks (police + admin)
- **CCTV** app on lb-phone for owners

## Player jobs

- Time clock (ALT → Access Time Clock)
- Shelf replenishment
- Mess cleaning
- Hourly wage and commission
- Auto clock-out on robbery/close

## Simulated NPC customers

- Enter store, grab basket, buy or leave
- Return basket if they don't buy
- Maximum **4 items** per NPC customer
- Respect configured prices and satisfaction
