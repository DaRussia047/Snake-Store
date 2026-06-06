# ssnake_stores — Instalação

## 1. Extrair o resource

Coloque a pasta `ssnake_stores` em:

```
resources/[qb]/ssnake_stores/
```

## 2. Adicionar ao server.cfg

```cfg
ensure ssnake_stores
```

Se usar o addon de gerenciamento:

```cfg
ensure ssnake_stores
ensure ssnake_marketwork
```

## 3. Configurar config.lua

Abra `config.lua` e ajuste no mínimo:

```lua
Config.Language = "pt"
Config.Currency = "R$"
Config.InteractionType = "ox_target"  -- ou "qb_target"
Config.InventoryType = "ox"           -- ou "qb"
Config.ItemImagePath = "https://cfx-nui-ox_inventory/web/images/%item%.png"
```

### Permissões de admin

```lua
Config.Permissions = {
    openMenu = { "moderator", "admin", "god" },
    createStore = { "moderator", "admin", "god" },
    deleteStore = { "moderator", "admin", "god" }
}
```

## 4. Itens de inventário (checkout realista)

Se `Config.UseCheckoutSystem = true` e `Config.EnableCartLimits = true`, adicione ao inventário:

| Item | ID padrão | Função |
|------|-----------|--------|
| Cestinha | `cestinha` | Até 8 itens no carrinho |
| Carrinho | `carrinho` | Até 50 itens no carrinho |

Sem esses itens, o jogador só carrega **2 itens** (mãos livres).

## 5. Webhooks Discord (opcional)

Em `Config.Logs`, configure seus webhooks para:

- Criação de lojas
- Compra de lojas por players
- Transações de checkout

> **Segurança:** nunca compartilhe URLs de webhook publicamente.

## 6. Primeira loja

1. Entre no servidor como admin
2. Digite `/storeadmin`
3. Preencha o formulário de criação
4. Posicione blip, NPC, portas e gôndolas
5. Salve — a loja aparece em `stores.json`

## 7. Instalar ssnake_marketwork (recomendado)

Após criar lojas, instale o addon para estoque, funcionários e computador de gerenciamento. Veja [ssnake_marketwork — Instalação](../ssnake-marketwork/installation.md).
