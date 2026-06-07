# ssnake_marketwork — Overview

**ssnake_marketwork** is the business management addon for stores created with **ssnake_stores**. It turns establishments into full **Supermarket Simulator**-style businesses.

## Highlights

- **Windows 11-style computer** — dashboard, stock, employees, transactions
- **NPC hiring** — 21 models with traits, pros, and salaries
- **Offline simulation** — automatic sales even when owner is offline
- **Decimal ratings** — 2.5 to 5.0 system like Uber/Google Maps
- **Theft and robbery** — roleplay mechanics with NPC reactions
- **CCTV** — cameras with Discord screenshots and lb-phone app
- **Player jobs** — time clock, stockers, and commissions

## Dependency

```
ssnake_stores  →  ssnake_marketwork
```

marketwork **does not work** without stores created by ssnake_stores.

## Available exports

Other scripts can use:

| Export | Function |
|--------|----------|
| `CheckStock` | Check item stock |
| `RemoveStock` | Remove item from stock |
| `AddStoreRevenue` | Add revenue to store |
| `GetProductPrice` | Get resale price |
| `IsStoreOpen` | Check if store is open |
| `GetEmployees` | List employees |
| `GetCandidates` | List candidates |
| `HireCandidate` | Hire candidate |

## Data files

| File | Purpose |
|------|---------|
| `marketwork_data.json` | Management data per store |
| `transactions_data.json` | Transaction history |
| `employees_data.json` | Hired employees |
