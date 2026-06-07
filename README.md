---
description: Documentação oficial da Snake Scripts — recursos premium para servidores FiveM com QBCore.
---

<figure><img src=".gitbook/assets/banner.svg" alt="Snake Scripts"><figcaption></figcaption></figure>

# 🐍 Bem-vindo à Snake Scripts

Bem-vindo à documentação oficial da **Snake Scripts** — recursos premium e prontos para produção em servidores **QBCore** FiveM.

A Snake Scripts desenvolve sistemas imersivos de roleplay com interfaces NUI polidas, arquitetura Lua limpa e documentação feita para donos de servidor que precisam de tudo funcionando no primeiro deploy.

{% hint style="success" %}
**Primeira vez aqui?** Comece pelos [Requisitos](getting-started/requirements.md) e siga a [Instalação geral](getting-started/installation.md) antes de configurar qualquer script.
{% endhint %}

## 🚀 O que desenvolvemos

A Snake Scripts cria sistemas completos de gameplay para comunidades de roleplay sérias:

* **Lojas e economia** — simulação de supermercado com propriedade, funcionários NPC e painel financeiro
* **Gestão de negócios** — estoque, funcionários, CCTV, incidentes e simulação de clientes NPC
* **Estilo de vida e imersão** — pets avançados, barbearias com finanças e suporte multilíngue
* **Ferramentas para admins** — criadores in-game, persistência em JSON e zero SQL quando possível

Cada recurso é pensado para parecer nativo ao QBCore — não um patch improvisado.

## 🧠 Nossa filosofia

Acreditamos que scripts premium para FiveM devem ser **estáveis**, **legíveis** e **imersivos**:

* **Estabilidade em primeiro lugar** — validação server-side, eventos seguros e persistência previsível
* **SQL só quando necessário** — a maioria dos scripts salva em JSON; MySQL apenas quando a feature exige
* **Flexibilidade de framework** — suporte a **ox_target** / **qb-target** e **ox_inventory** / **qb-inventory**
* **Localização desde o início** — vários idiomas prontos, não como extra posterior
* **Documentação que acompanha o produto** — instalação clara, tabelas de config e FAQ com respostas reais

## 🔧 Stack tecnológica

| Camada | O que usamos |
| --- | --- |
| **Framework** | QBCore |
| **Backend** | Lua (client + server), persistência JSON, MySQL quando necessário |
| **Frontend** | NUI customizada — interfaces responsivas com tema escuro |
| **Targeting** | ox_target ou qb-target (configurável) |
| **Inventário** | ox_inventory ou qb-inventory (configurável) |
| **Idiomas** | pt, en, es, fr, de, it, pl, ru, tr, ar |

## 🎯 Feito para servidores sérios

Seja uma comunidade média ou uma cidade grande focada em economia, a Snake Scripts é para quem se importa com:

* **Performance** — loops otimizados, spawn inteligente e sync por routing bucket quando necessário
* **Propriedade** — jogadores compram e gerenciam negócios com ferramentas financeiras reais in-game
* **Imersão** — checkout físico, cenários NPC, portas trancáveis e grades de fechamento noturno
* **Manutenção** — configs estruturados, comandos documentados e arquivos JSON seguros para atualização

## 📦 Scripts disponíveis

{% cards %}
{% card title="ssnake_stores" %}
Sistema completo de lojas — criador NUI, gôndolas, checkout, NPCs, portas e negócios compráveis.

[**Ver documentação →**](scripts/ssnake-stores/overview.md)
{% endcard %}

{% card title="ssnake_marketwork" %}
Addon de gestão — estoque, funcionários, simulação de vendas NPC, CCTV, avaliações e incidentes.

[**Ver documentação →**](scripts/ssnake-marketwork/overview.md)
{% endcard %}

{% card title="ssnake_pets" %}
Sistema avançado de pets para QBCore — adoção, cuidados, sync por bucket e ferramentas de admin.

[**Ver documentação →**](scripts/ssnake-pets/overview.md)
{% endcard %}

{% card title="ssnake_barber" %}
Barbearia com propriedade, finanças e NUI — mesmo padrão de UX financeira do ssnake_stores.

[**Ver documentação →**](scripts/ssnake-barber/overview.md)
{% endcard %}
{% endcards %}

## 📖 Começar rapidamente

1. Leia os [Requisitos](getting-started/requirements.md) e confirme suas dependências
2. Siga a [Instalação geral](getting-started/installation.md) para o layout do seu servidor
3. Abra o script adquirido na seção **Scripts** na barra lateral
4. Configure o `config.lua`, reinicie o resource e teste in-game

{% hint style="info" %}
**ssnake_stores + ssnake_marketwork:** instale ambos para a experiência completa de supermercado. O Marketwork é a camada de gestão sobre o Stores.
{% endhint %}

## 💬 Documentação e suporte

Antes de abrir um ticket, consulte [Suporte e FAQ](getting-started/support.md) — a maioria dos problemas é ordem de dependências, target/inventário incorreto ou caminhos no config.

Ao reportar um bug, inclua versão do script, framework, inventário/target usados, passos para reproduzir e logs do F8 ou console do servidor.

---

> **Snake Scripts** — sistemas estruturados para servidores estruturados.
