# Requisitos

Antes de instalar qualquer script Snake Scripts, confirme que seu servidor atende aos requisitos abaixo.

## Framework obrigatório

| Dependência | Versão mínima |
|-------------|---------------|
| **QBCore** | Última estável recomendada |
| **FiveM** | Artifact recente (Cerulean+) |

## Dependências por script

### ssnake_stores

- **qb-core**
- **ox_target** ou **qb-target** (configurável)
- **ox_inventory** ou **qb-inventory** (configurável)
- **lb-phone** (opcional — extrato bancário)

### ssnake_marketwork

- **ssnake_stores** (obrigatório — addon)
- **lb-phone** (opcional — app CCTV e notificações)
- **qb-policejob** ou **ps-dispatch** (opcional — alertas de furto/assalto)

### ssnake_pets

- **qb-core**
- **oxmysql**
- **ox_lib**
- **ox_target** ou **qb-target** (configurável)

### ssnake_barber

- **qb-core**
- Asset pack (`/assetpacks`)

## Permissões QBCore

Os scripts usam grupos de permissão do QBCore. Grupos comuns:

- `moderator`
- `admin`
- `god`

Configure os grupos permitidos em cada `config.lua` conforme a política do seu servidor.

## Banco de dados

| Script | SQL necessário? |
|--------|-----------------|
| ssnake_stores | Não — usa `stores.json` |
| ssnake_marketwork | Não — usa arquivos JSON |
| ssnake_pets | Sim — execute `ssnake_pets.sql` |
| ssnake_barber | Conforme documentação do recurso |

## Itens no inventário

Para o **ssnake_stores** com sistema de checkout realista, adicione estes itens ao seu inventário:

- `cestinha` — aumenta capacidade do carrinho de compras
- `carrinho` — capacidade máxima de itens no carrinho

Os nomes podem ser alterados em `Config.CartItems` no `config.lua`.
