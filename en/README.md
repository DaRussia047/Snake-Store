---
description: Official Snake Scripts documentation for QBCore FiveM servers.
---

<figure><img src="../.gitbook/assets/banner.svg" alt="Snake Scripts"><figcaption></figcaption></figure>

# 🐍 Introduction

This is the official documentation for **Snake Scripts** — premium resources for **QBCore** servers.

Each script has its own section in the sidebar with installation steps, configuration options, commands, and feature details. Use this page as a starting point to find the right resource and get it running on your server.

## 📦 Script catalog

| Script | Type | Summary |
| --- | --- | --- |
| [🏪 ssnake_stores](scripts/ssnake-stores/overview.md) | Standalone | Create and run custom stores in-game — shelves, checkout, NPCs, doors, and buyable businesses |
| [📊 ssnake_marketwork](scripts/ssnake-marketwork/overview.md) | Addon | Management layer for ssnake_stores — stock, staff, sales simulation, CCTV, and incidents |
| [🐾 ssnake_pets](scripts/ssnake-pets/overview.md) | Standalone | Pet adoption, care, and sync across routing buckets |
| [💈 ssnake_barber](scripts/ssnake-barber/overview.md) | Standalone | Ownable barbershop with finances and NUI |

{% hint style="warning" %}
**ssnake_marketwork** requires **ssnake_stores** installed and at least one store created. It is not a standalone script.
{% endhint %}

## ⚙️ First-time setup

If you are setting up a script for the first time on your server:

1. Check [Requirements](getting-started/requirements.md) — framework, inventory, and target dependencies
2. Follow [General installation](getting-started/installation.md) — folder structure and `server.cfg` order
3. Open the script's own **Installation** page in the sidebar
4. Edit `config.lua` to match your inventory and target setup
5. Restart the resource and test in-game before going live

## 🔌 Works with your stack

All Snake Scripts resources support common QBCore setups out of the box:

* **Target:** `ox_target` or `qb-target` — set in `config.lua`
* **Inventory:** `ox_inventory` or `qb-inventory` — set in `config.lua`
* **Persistence:** JSON files by default; MySQL only where the script requires it (e.g. ssnake_pets)
* **Languages:** pt, en, es, fr, de, it, pl, ru, tr, ar

No need to fork or patch the scripts — pick the options that match what you already run.

## 💬 Support

Check [Support & FAQ](getting-started/support.md) first. Most issues come from wrong dependency order, a target/inventory mismatch in config, or an incorrect item image path.

When opening a ticket, send the script name, your inventory and target setup, and any F8 or server console errors.
