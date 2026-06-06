# ssnake_pets — Configuração

## Geral

| Opção | Padrão | Descrição |
|-------|--------|-----------|
| `Config.Target` | `'ox_target'` | Sistema de target |
| `Config.Currency` | `'R$'` | Símbolo monetário |
| `Config.PetInvincible` | `false` | Pets imortais |
| `Config.PhotoPets` | `true` | Fotos customizadas no painel |
| `Config.RequiresTraining` | `true` | Truques precisam ser adestrados |

## Necessidades (timers)

| Opção | Padrão | Descrição |
|-------|--------|-----------|
| `HungerThirstDrainInterval` | 2 min | Fome/sede caem 1% |
| `NeedsIncreaseInterval` | 3 min | Necessidade banheiro sobe 1% |
| `ObedienceDrainInterval` | 30 min | Obediência cai 2% |

## Fadiga no adestramento

```lua
Config.TrainingFatigue = {
    enabled = true,
    maxSessions = 3,
    cooldownTime = 3600,  -- 1 hora para 100% foco
    multipliers = {
        [0] = 1.0,   -- 1ª tentativa: 100%
        [1] = 0.50,  -- 2ª: 50%
        [2] = 0.25,  -- 3ª: 25%
        [3] = 0.00   -- 4ª+: bloqueado
    }
}
```

## Fuga por desobediência

```lua
Config.PetEscape = {
    enabled = true,
    obedienceLimit = 30,  -- abaixo disso, pode fugir
    fleeChance = 10,      -- % a cada 10 segundos
    safeDistance = 60.0
}
```

## Alimentação

Cada alimento em `Config.Foods` define:

- Quanto enche fome/sede
- Efeito na vida (doces podem causar dano)
- Bônus de obediência

## Raças

Cada entrada em `Config.Pets` inclui:

- `model` — modelo do Ped
- `price` — preço na loja
- `maxHealth` — vida máxima (Pug: 50, Bully: 250)
- `startObedience` — obediência inicial
- `canFetch` — reage à bola (gatos: false)
- `mouthOffset` — posição da bola na boca

## Limpeza de cocô

```lua
Config.PoopCleanReward = { enabled = false, money = 50 }
Config.PoopCleanItem = nil  -- ex: 'trash_bag'
```

## Barras do painel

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

Desative barras que não quiser exibir no painel ALT.
