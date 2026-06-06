# ssnake_pets — Instalação

## 1. Extrair o resource

```
resources/[qb]/ssnake_pets/
```

## 2. Banco de dados

Execute o arquivo SQL no seu MySQL:

```
ssnake_pets/ssnake_pets.sql
```

## 3. server.cfg

```cfg
ensure oxmysql
ensure ox_lib
ensure ssnake_pets
```

## 4. Configurar config.lua

```lua
Config.Target = 'ox_target'  -- ou 'qb-target'
Config.Currency = 'R$'
Config.PetInvincible = false
Config.PhotoPets = true
```

## 5. Loja de pets

Configure a localização da loja e NPC no `config.lua` (seção de loja/pet shop).

## 6. Fotos dos pets (opcional)

Se `Config.PhotoPets = true`, adicione imagens PNG em:

```
ssnake_pets/html/image/
```

## 7. Verificação

1. Vá até a loja de pets no mapa
2. Compre um pet via target no NPC
3. Use `/pets` para invocar o animal
