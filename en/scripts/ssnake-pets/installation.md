# ssnake_pets — Installation

## 1. Extract the resource

```
resources/[qb]/ssnake_pets/
```

## 2. Database

Run the SQL file on your MySQL server:

```
ssnake_pets/ssnake_pets.sql
```

## 3. server.cfg

```cfg
ensure oxmysql
ensure ox_lib
ensure ssnake_pets
```

## 4. Configure config.lua

```lua
Config.Target = 'ox_target'  -- or 'qb-target'
Config.Currency = '$'
Config.PetInvincible = false
Config.PhotoPets = true
```

## 5. Pet shop

Configure pet shop location and NPC in `config.lua` (shop section).

## 6. Pet photos (optional)

If `Config.PhotoPets = true`, add PNG images to:

```
ssnake_pets/html/image/
```

## 7. Verification

1. Go to the pet shop on the map
2. Buy a pet via target on NPC
3. Use `/pets` to summon the animal
