# ssnake_stores — Configuração

Referência das principais opções do `config.lua`.

## Geral

| Opção | Padrão | Descrição |
|-------|--------|-----------|
| `Config.Language` | `"en"` | Idioma (`"pt"`, `"en"`, etc.) |
| `Config.Currency` | `"$"` | Símbolo monetário exibido na UI |
| `Config.InteractionType` | `"ox_target"` | `"ox_target"` ou `"qb_target"` |
| `Config.InventoryType` | `"ox"` | `"ox"` ou `"qb"` |
| `Config.ItemImagePath` | URL ox | Caminho das imagens de itens |

## Permissões

```lua
Config.Permissions = {
    openMenu = { "moderator", "admin", "god" },
    createStore = { "moderator", "admin", "god" },
    deleteStore = { "moderator", "admin", "god" }
}
```

## Portas

| Opção | Descrição |
|-------|-----------|
| `Config.EnableDoorLockSystem` | Ativa sistema de trancar portas |
| `Config.DoorLockMethod` | `"key"` (tecla) ou `"item"` (item no inventário) |
| `Config.DoorLockKey` | Tecla padrão: `"L"` |
| `Config.OwnershipMethod` | `"citizenid"`, `"job"` ou `"metadata"` |
| `Config.DoorLockProximityRadius` | Raio para trancar portas duplas juntas (3.5m) |

## Checkout e carrinho

| Opção | Padrão | Descrição |
|-------|--------|-----------|
| `Config.UseCheckoutSystem` | `true` | Pagamento no caixa em vez de compra instantânea |
| `Config.EnableCartLimits` | `true` | Limites físicos de capacidade |
| `Config.CartLimits.none` | `2` | Itens com mãos livres |
| `Config.CartLimits.basket` | `8` | Itens com cestinha |
| `Config.CartLimits.cart` | `50` | Itens com carrinho |

## Tempo e turnos

| Opção | Descrição |
|-------|-----------|
| `Config.TimeType` | `"game"` (horário GTA) ou `"real"` (horário real) |
| `Config.Timezone` | Fuso horário se usar `"real"` (ex: `-3` para Brasília) |

## Celular (lb-phone)

```lua
Config.UsePhone = true
Config.PhoneResource = "lb-phone"
Config.PhoneIcon = "./assets/img/icons/apps/BB.png"
```

## Categorias de loja

Categorias pré-definidas em `Config.Categories`:

- Mercearia / Conveniência
- Loja de Armas
- Ferragens
- Farmácia
- Distribuidora de Bebidas

Categorias customizadas podem ser criadas pelo painel admin (`/storeadmin` → Criador de Categorias).

## NPCs

`Config.NpcCategories` organiza modelos de Peds por tipo:

- Lojista
- Restaurante / Bar
- Stripper
- Outros (médico, policial, etc.)

## Portas, caixas e câmeras

`Config.Doors` lista todos os props disponíveis no criador:

- Portas simples e duplas
- Portões
- Grades
- Caixas registradoras
- Terminais de pagamento
- Computadores
- Câmeras CCTV

## Sons de compra

```lua
Config.PurchaseSounds = {
    enable = false,
    peds = {
        ["mp_m_shopkeep_01"] = "male_thanks.mp3"
    }
}
```

Arquivos `.mp3` devem estar em `html/sounds/`.

## Logs Discord

```lua
Config.Logs = {
    enabled = true,
    storeCreationWebhook = "SEU_WEBHOOK",
    storePurchaseWebhook = "SEU_WEBHOOK",
    storeCheckoutWebhook = "SEU_WEBHOOK",
    farmingThreshold = 400,
    farmingMultiplier = 10
}
```

O sistema detecta tentativas de farming (preços abusivos) e alerta no webhook de checkout.
