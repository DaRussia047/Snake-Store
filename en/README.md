---
description: Official documentation for Snake Scripts — premium FiveM resources built for QBCore roleplay servers.
---

<figure><img src="../.gitbook/assets/banner.svg" alt="Snake Scripts"><figcaption></figcaption></figure>

# 🐍 Welcome to Snake Scripts

Welcome to the official **Snake Scripts** documentation — the home of premium, production-ready resources for **QBCore** FiveM servers.

Snake Scripts focuses on immersive roleplay systems with polished NUI interfaces, clean Lua architecture, and documentation written for server owners who need things working on the first deploy.

{% hint style="success" %}
**New here?** Start with [Requirements](getting-started/requirements.md), then follow [General installation](getting-started/installation.md) before configuring any script.
{% endhint %}

## 🚀 What We Build

Snake Scripts develops end-to-end gameplay systems for serious roleplay communities:

* **Store & economy systems** — full supermarket simulation with ownership, NPC staff, and financial panels
* **Business management** — stock, employees, CCTV, incidents, and NPC customer simulation
* **Lifestyle & immersion** — advanced pets, barbershops with finances, and multi-language support
* **Admin-friendly tooling** — in-game creators, JSON persistence, and zero-SQL setups where possible

Every resource is designed to feel native to QBCore — not bolted on.

## 🧠 Our Philosophy

We believe premium FiveM scripts should be **stable**, **readable**, and **immersive**:

* **Stability first** — server-side validation, safe events, and predictable persistence
* **No unnecessary SQL** — most scripts save to JSON; MySQL only when the feature truly needs it
* **Framework flexibility** — support for **ox_target** / **qb-target** and **ox_inventory** / **qb-inventory**
* **Localization built in** — multiple languages out of the box, not as an afterthought
* **Documentation that ships with the product** — clear install paths, config tables, and real FAQ answers

## 🔧 Technology Stack

| Layer | What we use |
| --- | --- |
| **Framework** | QBCore |
| **Backend** | Lua (client + server), JSON persistence, MySQL when required |
| **Frontend** | Custom NUI — responsive, dark-themed interfaces |
| **Targeting** | ox_target or qb-target (configurable) |
| **Inventory** | ox_inventory or qb-inventory (configurable) |
| **Languages** | pt, en, es, fr, de, it, pl, ru, tr, ar |

## 🎯 Built for Serious Servers

Whether you run a mid-size community or a large economy-focused city, Snake Scripts is built for operators who care about:

* **Performance** — optimized loops, smart spawning, and bucket-aware sync where needed
* **Ownership** — players can buy and manage businesses with real in-game financial tools
* **Immersion** — physical checkout, NPC scenarios, lockable doors, and night shutters
* **Maintainability** — structured configs, documented commands, and upgrade-safe JSON files

## 📦 Available Scripts

{% cards %}
{% card title="ssnake_stores" %}
Full customizable store system — NUI creator, shelves, checkout, NPCs, doors, and buyable businesses.

[**View documentation →**](scripts/ssnake-stores/overview.md)
{% endcard %}

{% card title="ssnake_marketwork" %}
Store management addon — stock, employees, NPC sales simulation, CCTV, reviews, and incidents.

[**View documentation →**](scripts/ssnake-marketwork/overview.md)
{% endcard %}

{% card title="ssnake_pets" %}
Advanced pet system for QBCore — adoption, care, routing-bucket sync, and admin tools.

[**View documentation →**](scripts/ssnake-pets/overview.md)
{% endcard %}

{% card title="ssnake_barber" %}
Barbershop with ownership, finances, and NUI — same financial UX pattern as ssnake_stores.

[**View documentation →**](scripts/ssnake-barber/overview.md)
{% endcard %}
{% endcards %}

## 📖 Quick Start

1. Read [Requirements](getting-started/requirements.md) and confirm your dependencies
2. Follow [General installation](getting-started/installation.md) for your server layout
3. Open the script you purchased under **Scripts** in the sidebar
4. Configure `config.lua`, restart the resource, and test in-game

{% hint style="info" %}
**ssnake_stores + ssnake_marketwork:** install both for the full supermarket experience. Marketwork is the management layer on top of stores.
{% endhint %}

## 💬 Documentation & Support

Before opening a ticket, check [Support & FAQ](getting-started/support.md) — most issues are dependency order, target/inventory mismatch, or config paths.

When reporting a bug, include your script version, framework, inventory/target setup, steps to reproduce, and F8 or server console logs.

---

> **Snake Scripts** — structured systems for structured servers.
