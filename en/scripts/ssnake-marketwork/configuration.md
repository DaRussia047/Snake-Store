# ssnake_marketwork — Configuration

## General

| Option | Description |
|--------|-------------|
| `Config.Language` | Script language |
| `Config.Currency` | Currency symbol |
| `Config.AppNames` | Name shown on computer |

## Employee ranks

```lua
Config.EmployeeRanks = {
    [1] = { id = "repositor", label = "Stocker", payrate = 1.0, ... },
    [2] = { id = "dono", label = "Owner", payrate = 2.0, ... }
}
```

## Deliveries and orders

```lua
Config.Delivery = {
    costMultiplier = 1.0,  -- 100% of admin price
    orderTimer = 60          -- seconds until delivery
}
```

## NPC employees

| Option | Description |
|--------|-------------|
| `Config.Employees.NameLanguage` | `"BR"` or `"US"` for generated names |
| `Config.Employees.PersonalityTraits` | Traits, salaries, and reactions |

Salaries range from **$7/h** to **$14/h**. Night shift (10 PM–6 AM) pays **2x**.

## Shelf limits

```lua
Config.ShelfLimits = {
    gondola = 200,
    fridge = 100
}
```

## Shoplifting

```lua
Config.Shoplifting = {
    Cooldown = 300,  -- 5 minutes between thefts
    MaxItems = 2     -- maximum per attempt
}
```

## CCTV

Configure webhooks, police dispatch, and NPC combat health. Options include:

- `qb-policejob`
- `ps-dispatch`
- Multiple webhooks (police + staff)

## NPC price satisfaction

The system uses `item_satisfaction.json` and `item_prices.json` from ssnake_stores:

| Price difference | NPC behavior |
|------------------|--------------|
| Up to +$1 | Buys normally |
| +$2–3 | Hesitates |
| +$4+ | Rarely buys |
| +$5+ | Never buys |

## HR costs

| Action | Default cost |
|--------|--------------|
| Hire employee | $300 |
| Fire employee | $150 (severance) |

## Shifts

| Shift | Hours | Focus |
|-------|-------|-------|
| Morning | 6 AM–2 PM | Customer service |
| Afternoon | 2 PM–10 PM | Speed (rush hour) |
| Night | 10 PM–6 AM | Security (2x salary) |

Each shift accepts **only 1 employee**.
