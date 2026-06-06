# ssnake_marketwork — Configuração

## Geral

| Opção | Descrição |
|-------|-----------|
| `Config.Language` | Idioma do script |
| `Config.Currency` | Símbolo monetário |
| `Config.AppNames` | Nome exibido no computador |

## Cargos de funcionários

```lua
Config.EmployeeRanks = {
    [1] = { id = "repositor", label = "Repositor", payrate = 1.0, ... },
    [2] = { id = "dono", label = "Dono", payrate = 2.0, ... }
}
```

## Entregas e pedidos

```lua
Config.Delivery = {
    costMultiplier = 1.0,  -- 100% do preço admin
    orderTimer = 60          -- segundos até entrega
}
```

## Funcionários NPC

| Opção | Descrição |
|-------|-----------|
| `Config.Employees.NameLanguage` | `"BR"` ou `"US"` para nomes gerados |
| `Config.Employees.PersonalityTraits` | Traços, salários e reações |

Salários variam de **R$ 7/h** a **R$ 14/h**. Turno noturno (22h–06h) paga **2x**.

## Limites de prateleira

```lua
Config.ShelfLimits = {
    gondola = 200,
    fridge = 100
}
```

## Furtos (Shoplifting)

```lua
Config.Shoplifting = {
    Cooldown = 300,  -- 5 minutos entre furtos
    MaxItems = 2     -- máximo por tentativa
}
```

## CCTV

Configure webhooks, dispatch policial e vida dos NPCs em combate. Opções incluem:

- `qb-policejob`
- `ps-dispatch`
- Webhooks múltiplos (polícia + staff)

## Satisfação de preços NPC

O sistema usa `item_satisfaction.json` e `item_prices.json` do ssnake_stores:

| Diferença de preço | Comportamento NPC |
|--------------------|-------------------|
| Até +R$ 1 | Compra normalmente |
| +R$ 2–3 | Hesita |
| +R$ 4+ | Raramente compra |
| +R$ 5+ | Nunca compra |

## Custos de RH

| Ação | Custo padrão |
|------|--------------|
| Contratar funcionário | R$ 300 |
| Demitir funcionário | R$ 150 (rescisão) |

## Turnos

| Turno | Horário | Foco |
|-------|---------|------|
| Manhã | 06:00–14:00 | Atendimento |
| Tarde | 14:00–22:00 | Agilidade (rush) |
| Madrugada | 22:00–06:00 | Segurança (2x salário) |

Cada turno aceita **apenas 1 funcionário**.
