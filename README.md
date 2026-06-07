---
description: Documentação oficial da Snake Scripts para servidores FiveM com QBCore.
---

<figure><img src=".gitbook/assets/banner.svg" alt="Snake Scripts"><figcaption></figcaption></figure>

# 🐍 Introdução

Esta é a documentação oficial da **Snake Scripts** — recursos premium para servidores **QBCore**.

Cada script tem sua própria seção na barra lateral com instalação, configuração, comandos e funcionalidades. Use esta página para encontrar o recurso certo e colocá-lo no ar no seu servidor.

## 📦 Catálogo de scripts

| Script | Tipo | Resumo |
| --- | --- | --- |
| [🏪 ssnake_stores](scripts/ssnake-stores/overview.md) | Standalone | Crie e gerencie lojas in-game — gôndolas, checkout, NPCs, portas e negócios compráveis |
| [📊 ssnake_marketwork](scripts/ssnake-marketwork/overview.md) | Addon | Camada de gestão do ssnake_stores — estoque, funcionários, simulação de vendas, CCTV e incidentes |
| [🐾 ssnake_pets](scripts/ssnake-pets/overview.md) | Standalone | Adoção, cuidados e sincronização de pets entre routing buckets |
| [💈 ssnake_barber](scripts/ssnake-barber/overview.md) | Standalone | Barbearia com propriedade, finanças e interface NUI |

{% hint style="warning" %}
O **ssnake_marketwork** exige o **ssnake_stores** instalado e pelo menos uma loja criada. Não funciona sozinho.
{% endhint %}

## ⚙️ Primeira instalação

Se você está configurando um script pela primeira vez no servidor:

1. Confira os [Requisitos](getting-started/requirements.md) — framework, inventário e target
2. Siga a [Instalação geral](getting-started/installation.md) — estrutura de pastas e ordem no `server.cfg`
3. Abra a página de **Instalação** do script na barra lateral
4. Ajuste o `config.lua` para o seu inventário e target
5. Reinicie o resource e teste in-game antes de liberar para os jogadores

## 🔌 Compatibilidade

Todos os recursos da Snake Scripts funcionam com setups comuns de QBCore:

* **Target:** `ox_target` ou `qb-target` — definido no `config.lua`
* **Inventário:** `ox_inventory` ou `qb-inventory` — definido no `config.lua`
* **Persistência:** arquivos JSON por padrão; MySQL apenas onde o script exige (ex.: ssnake_pets)
* **Idiomas:** pt, en, es, fr, de, it, pl, ru, tr, ar

Não precisa modificar o código — escolha as opções que já usa no servidor.

## 💬 Suporte

Consulte [Suporte e FAQ](getting-started/support.md) antes de abrir ticket. A maioria dos problemas vem de ordem errada de dependências, target/inventário incorreto no config ou caminho de imagem de item errado.

Ao abrir ticket, envie o nome do script, seu inventário e target, e erros do F8 ou console do servidor.
