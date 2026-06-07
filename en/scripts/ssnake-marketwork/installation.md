# ssnake_marketwork — Installation

## Prerequisite

Install and configure **ssnake_stores** first. Create at least one store with `/storeadmin`.

## 1. Extract the resource

```
resources/[qb]/ssnake_marketwork/
```

## 2. server.cfg

```cfg
ensure ssnake_stores
ensure ssnake_marketwork
```

## 3. Configure config.lua

```lua
Config.Language = "en"
Config.Currency = "$"

Config.AppNames = {
    Primary = "Distribution Network",
    Secondary = "MarketWork"
}
```

## 4. Store computer

When creating a store in `/storeadmin`, place a **computer** (`Config.Doors` → computer category). Owner interacts via ALT → **Access Computer**.

## 5. CCTV cameras (optional)

1. Place a camera in the store via creator
2. Use `/setstorecam [store_id]` to set angle
3. Configure webhooks in `Config.CCTV` in marketwork config

## 6. lb-phone — CCTV app (optional)

Register the `"store-cameras"` app in lb-phone's `config.json`. See CCTV section in [Features](features.md).

## 7. Employee avatars (optional)

Add PNG photos at:

```
ssnake_marketwork/html/assets/avatars/
```

Name by Ped model: `a_m_m_farmer_01.png`

## Verification

1. Buy or own a store
2. Access computer via ALT
3. Dashboard should show stock, employees, and transactions
