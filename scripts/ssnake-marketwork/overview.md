# ssnake_marketwork — Visão geral

O **ssnake_marketwork** é o addon de gerenciamento empresarial para lojas criadas com **ssnake_stores**. Transforma estabelecimentos em negócios completos estilo **Supermarket Simulator**.

## Destaques

- **Computador estilo Windows 11** — dashboard, estoque, funcionários, transações
- **Contratação de NPCs** — 21 modelos com traços, vantagens e salários
- **Simulação offline** — vendas automáticas mesmo com dono offline
- **Avaliações decimais** — sistema 2.5 a 5.0 estilo Uber/Google Maps
- **Furtos e assaltos** — mecânicas de roleplay com reações de NPCs
- **CCTV** — câmeras com print Discord e app no lb-phone
- **Trabalho para players** — ponto eletrônico, repositores e comissões

## Dependência

```
ssnake_stores  →  ssnake_marketwork
```

O marketwork **não funciona** sem lojas criadas pelo ssnake_stores.

## Exports disponíveis

Outros scripts podem usar:

| Export | Função |
|--------|--------|
| `CheckStock` | Verifica estoque de item |
| `RemoveStock` | Remove item do estoque |
| `AddStoreRevenue` | Adiciona receita à loja |
| `GetProductPrice` | Obtém preço de revenda |
| `IsStoreOpen` | Verifica se loja está aberta |
| `GetEmployees` | Lista funcionários |
| `GetCandidates` | Lista candidatos |
| `HireCandidate` | Contrata candidato |

## Arquivos de dados

| Arquivo | Função |
|---------|--------|
| `marketwork_data.json` | Dados de gerenciamento por loja |
| `transactions_data.json` | Histórico de transações |
| `employees_data.json` | Funcionários contratados |
