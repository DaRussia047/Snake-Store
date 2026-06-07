# ssnake_pets — Overview

**ssnake_pets** is a full pet system for QBCore, built from scratch with realistic roleplay in mind.

## Highlights

- **10 breeds** — Rottweiler, Husky, Golden, Cat, Pug, Westy, Poodle, German Shepherd, Chow Chow, Dobermann
- **MySQL persistence** — pets saved in database
- **Needs system** — hunger, thirst, obedience, intelligence, bathroom
- **Training** — tricks with fatigue and realistic cooldown
- **Escape and lost pets** — hardcore roleplay from low obedience
- **Vehicles** — pet enters/exits car with native animations
- **Ball fetch** — integration with GTA V WEAPON_BALL
- **Routing buckets** — pets follow owner in instanced interiors

## Dependencies

- QBCore
- oxmysql
- ox_lib
- ox_target or qb-target

## Available breeds

| Pet | Fetch | Starting obedience |
|-----|-------|-------------------|
| Rottweiler | Yes | Configurable |
| Husky | Yes | Low (stubborn) |
| Golden Retriever | Yes | High |
| Cat | No | — |
| Pug | Yes | — |
| Westy | Yes | — |
| Poodle | Yes | — |
| German Shepherd | Yes | — |
| Chow Chow | Yes | — |
| Dobermann | Yes | — |

Each breed has configurable `maxHealth`, `startObedience`, and mouth offsets in `config.lua`.
