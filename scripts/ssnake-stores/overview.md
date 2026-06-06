# ssnake_stores — Visão geral

O **ssnake_stores** é o sistema principal de lojas customizadas para QBCore. Permite criar, editar e gerenciar estabelecimentos completos diretamente in-game, sem importar SQL.

## Destaques

- **Criador de lojas NUI** — interface premium com tema escuro e verde-limão
- **Persistência em JSON** — lojas salvas automaticamente em `stores.json`
- **NPCs configuráveis** — atendentes, cenários decorativos e troca de turno
- **Portas e grades** — trancamento nativo com tecla `L` ou item
- **Gôndolas e geladeiras** — configuração individual de itens por prateleira
- **Checkout físico** — carrinho de compras com pagamento no caixa
- **Lojas compráveis** — propriedade com painel financeiro integrado
- **10 idiomas** — pt, en, es, fr, de, it, pl, ru, tr, ar

## Para quem é?

- Servidores de roleplay que querem lojas imersivas estilo Supermarket Simulator
- Admins que precisam criar lojas sem reiniciar o servidor ou editar SQL
- Donos de estabelecimentos que querem gerenciar finanças in-game

## Relação com ssnake_marketwork

O **ssnake_marketwork** é um **addon obrigatório** para funcionalidades avançadas:

| ssnake_stores | ssnake_marketwork |
|---------------|-------------------|
| Criação de lojas | Gerenciamento de estoque |
| Compras nas gôndolas | Contratação de funcionários |
| Checkout básico | Simulação de vendas NPC |
| Portas e grades | Avaliações e incidentes |
| Painel financeiro | CCTV e assaltos |

Instale ambos para a experiência completa.

## Arquivos importantes

| Arquivo | Função |
|---------|--------|
| `config.lua` | Configurações gerais |
| `stores.json` | Dados de todas as lojas |
| `categories.json` | Categorias de produtos |
| `item_prices.json` | Preços sugeridos dos itens |
| `item_satisfaction.json` | Satisfação de compra NPC |
| `locales/*.txt` | Traduções |
