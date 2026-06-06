# ssnake_pets — Visão geral

O **ssnake_pets** é um sistema completo de pets para QBCore, desenvolvido do zero com foco em roleplay realista.

## Destaques

- **10 raças** — Rottweiler, Husky, Golden, Gato, Pug, Westy, Poodle, Pastor Alemão, Chow Chow, Dobermann
- **Persistência MySQL** — pets salvos no banco de dados
- **Sistema de necessidades** — fome, sede, obediência, inteligência, banheiro
- **Adestramento** — truques com fadiga e cooldown realista
- **Fuga e pets perdidos** — roleplay hardcore por baixa obediência
- **Veículos** — pet entra/sai do carro com animações nativas
- **Fetch com bola** — integração com WEAPON_BALL do GTA V
- **Routing buckets** — pets seguem o dono em interiores instanciados

## Dependências

- QBCore
- oxmysql
- ox_lib
- ox_target ou qb-target

## Raças disponíveis

| Pet | Fetch | Obediência inicial |
|-----|-------|-------------------|
| Rottweiler | Sim | Configurável |
| Husky | Sim | Baixa (teimoso) |
| Golden Retriever | Sim | Alta |
| Gato | Não | — |
| Pug | Sim | — |
| Westy | Sim | — |
| Poodle | Sim | — |
| Pastor Alemão | Sim | — |
| Chow Chow | Sim | — |
| Dobermann | Sim | — |

Cada raça tem `maxHealth`, `startObedience` e offsets de boca configuráveis no `config.lua`.
