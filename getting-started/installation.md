# Instalação geral

Este guia cobre o fluxo padrão de instalação para todos os scripts Snake Scripts.

## Passo 1 — Download

1. Baixe o script na sua loja (Tebex ou canal oficial Snake Scripts)
2. Extraia o arquivo ZIP
3. Coloque a pasta dentro de `resources/[qb]/` (ou a pasta de recursos do seu servidor)

## Passo 2 — server.cfg

Adicione os recursos na ordem correta. Exemplo:

```cfg
ensure qb-core
ensure oxmysql
ensure ox_lib
ensure ox_target
ensure ox_inventory

# Snake Scripts
ensure ssnake_stores
ensure ssnake_marketwork
ensure ssnake_pets
ensure ssnake_barber
```

> **Importante:** `ssnake_marketwork` deve iniciar **depois** de `ssnake_stores`.

## Passo 3 — Configuração

1. Abra o `config.lua` de cada script
2. Defina `Config.Language` (ex: `"pt"` para português)
3. Defina `Config.InteractionType` (`"ox_target"` ou `"qb_target"`)
4. Defina `Config.InventoryType` (`"ox"` ou `"qb"`)
5. Ajuste `Config.ItemImagePath` para o caminho correto das imagens do seu inventário

## Passo 4 — Reiniciar

```cfg
refresh
ensure ssnake_stores
```

Ou reinicie o servidor completamente após a primeira instalação.

## Passo 5 — Verificação

| Script | Como testar |
|--------|-------------|
| ssnake_stores | `/storeadmin` (admin) |
| ssnake_marketwork | Acesse o computador de uma loja criada |
| ssnake_pets | `/pets` |
| ssnake_barber | Vá até uma barbearia configurada |

## Ordem de instalação recomendada

```
1. ssnake_stores     → Crie suas lojas
2. ssnake_marketwork → Gerencie estoque, funcionários e finanças
3. ssnake_pets       → Instale SQL e configure a loja de pets
4. ssnake_barber     → Configure barbearias no config
```

Consulte a página de instalação específica de cada script para detalhes adicionais.
