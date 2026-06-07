# ssnake_pets — Configuration

## General

| Option | Default | Description |
|--------|---------|-------------|
| `Config.Target` | `'ox_target'` | Target system |
| `Config.Currency` | `'$'` | Currency symbol |
| `Config.PetInvincible` | `false` | Invincible pets |
| `Config.PhotoPets` | `true` | Custom photos in panel |
| `Config.RequiresTraining` | `true` | Tricks must be trained |

## Needs (timers)

| Option | Default | Description |
|--------|---------|-------------|
| `HungerThirstDrainInterval` | 2 min | Hunger/thirst drop 1% |
| `NeedsIncreaseInterval` | 3 min | Bathroom need rises 1% |
| `ObedienceDrainInterval` | 30 min | Obedience drops 2% |

## Training fatigue

```lua
Config.TrainingFatigue = {
    enabled = true,
    maxSessions = 3,
    cooldownTime = 3600,  -- 1 hour for 100% focus
    multipliers = {
        [0] = 1.0,   -- 1st attempt: 100%
        [1] = 0.50,  -- 2nd: 50%
        [2] = 0.25,  -- 3rd: 25%
        [3] = 0.00   -- 4th+: blocked
    }
}
```

## Escape from disobedience

```lua
Config.PetEscape = {
    enabled = true,
    obedienceLimit = 30,  -- below this, may flee
    fleeChance = 10,      -- % every 10 seconds
    safeDistance = 60.0
}
```

## Feeding

Each food in `Config.Foods` defines:

- How much hunger/thirst it fills
- Health effect (sweets may cause damage)
- Obedience bonus

## Breeds

Each entry in `Config.Pets` includes:

- `model` — Ped model
- `price` — shop price
- `maxHealth` — max health (Pug: 50, Bully: 250)
- `startObedience` — starting obedience
- `canFetch` — reacts to ball (cats: false)
- `mouthOffset` — ball position in mouth

## Poop cleanup

```lua
Config.PoopCleanReward = { enabled = false, money = 50 }
Config.PoopCleanItem = nil  -- e.g. 'trash_bag'
```

## Panel bars

```lua
Config.PanelBars = {
    health = true,
    hunger = true,
    thirst = true,
    obedience = true,
    intelligence = true,
    needs = true
}
```

Disable bars you don't want shown in the ALT panel.
