# ssnake_pets — Features

## Pet shop

- NPC at shop with target to buy
- 10 breeds with configurable prices
- Pet saved to MySQL after purchase

## Management (/pets)

- Summon and store pet anytime
- View stats for all pets
- Custom avatar or variation icon

## Needs

| Bar | Behavior |
|-----|----------|
| Hunger | Drops 1% every 2 min |
| Thirst | Drops 1% every 2 min |
| Obedience | Drops 2% every 30 min; rises when feeding |
| Bathroom | Rises 1% every 3 min |

### Bathroom

- Obedient pet (≥50%): warns at 80%, goes alone at 100%
- Disobedient pet (<50%): goes without warning, by probability
- Prop `prop_big_shit_01` spawned on ground
- Any player can clean via target

## Obedience and escape

- Below **30% obedience**: chance to flee every 10s
- Chance increases with distance from owner (+0.25% per meter)
- Beyond **100m**: pet enters **Lost** state
- Reunion within **2m**: pet calms down

## Vehicles

- Smooth entry to passenger seat
- Native GTA V sitting animation
- Exit positioned at safe distance from door

## Fetch (ball)

- Uses native WEAPON_BALL
- Pet runs after thrown ball
- Cloned prop in mouth with per-breed offset
- Cats ignore (realistic)
- Ball returned to inventory after trick

## Training

- Tricks unlocked by progress
- Fatigue system (3 sessions → exhaustion)
- 1 hour cooldown for full focus recovery
- Temperament per breed (Husky starts stubborn)

## Health per breed

- Pugs: ~50 HP
- Large dogs: up to 250 HP
- UI shows % correctly (works around native 100 limit)

## Routing buckets

- Monitors dimension change every 1.5s
- Deletes old pet and respawns in new interior
- No ghost clones in instances

## Roadmap

- Veterinarian job
- Pets attacking on command
- K9 police system
