# ssnake_barber — Visão geral

O **ssnake_barber** é um sistema de barbearias para QBCore com propriedade, finanças e interface NUI.

## Destaques

- Barbearias configuráveis no `config.lua`
- Sistema de propriedade (compra por players)
- Painel financeiro (espécie e cartão)
- Integração com **illenium-appearance** ou sistemas similares
- Localização em múltiplos idiomas

## Dependências

- QBCore
- Asset pack (`/assetpacks`)

## Idiomas

Arquivos de locale em `locales/`:

- pt, en, es, fr, de, it, pl, ru, tr, ar

## Configuração

Edite `config.lua` para definir:

- Localização das barbearias
- Preços de serviços
- Valor de compra do estabelecimento
- Permissões de admin

## Arquivos editáveis (escrow_ignore)

| Arquivo | Função |
|---------|--------|
| `config.lua` | Configuração geral |
| `locales/*.lua` | Traduções |
| `client/cl_editable.lua` | Customizações client |
| `server/sv_editable.lua` | Customizações server |

## Relação com ssnake_stores

O painel financeiro do **ssnake_stores** foi inspirado no sistema financeiro do ssnake_barber, compartilhando o mesmo padrão de UX (saques, transferências, modo venda/proprietário).

## Instalação rápida

```cfg
ensure ssnake_barber
```

Configure as coordenadas e blips no `config.lua` antes de iniciar.

> Documentação detalhada em expansão. Consulte o `config.lua` e arquivos `*_editable.lua` para customizações avançadas.
