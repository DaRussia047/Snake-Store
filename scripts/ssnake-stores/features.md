# ssnake_stores — Funcionalidades

## Criador de lojas

- Interface NUI transparente e responsiva
- ID único com auto-formatação (minúsculas, sem espaços)
- Validação de duplicidade no servidor
- Barra de busca em tempo real
- Teleporte integrado na listagem
- Modal de exclusão com confirmação

## NPCs e cenários

- Galeria de Peds por categoria (lojista, bar, stripper, etc.)
- Posicionamento com **raycast** (mira) + rotação com scroll
- Até **5 NPCs decorativos** por loja
- Troca de turno com animação de entrada/saída (via marketwork)

## Carrinhos e cestas

- **6 modelos** de carrinho com offsets calibrados
- Animação de empurrar carrinho
- Cestinha e carrinho via target (prop 3D ou ícone)
- Limites de capacidade configuráveis

## Portas e grades

- Portas simples, duplas e portões
- Trancamento por tecla `L` ou item
- Grades com comando `/sporta` (some/aparece no mapa)
- Apenas donos podem abrir/fechar grades

## Gôndolas e geladeiras

- Configuração individual por prateleira (checkbox de itens)
- Busca de itens no painel de configuração
- Reposição física de estoque (com marketwork)
- Limites: **200 itens** (gôndola) / **100 itens** (geladeira)

## Sistema de checkout

Quando `Config.UseCheckoutSystem = true`:

1. Jogador adiciona itens ao carrinho nas gôndolas
2. Vai ao caixa registradora
3. Finaliza pagamento no modal de checkout
4. Proteção contra inventário cheio (estorno automático)
5. Faturamento vai para o cofre da loja (se houver dono)

## Propriedade e finanças

- Lojas compráveis ou públicas (prefeitura)
- Painel financeiro independente do admin
- Modo **Venda** (loja à venda) e **Proprietário** (saldos)
- Saques em espécie e transferências bancárias
- Compra de estabelecimento direto pelo painel

## Segurança

- Travas anti-manipulação no servidor
- Validação de eventos sensíveis
- Logs Discord configuráveis
- Detecção anti-farming de preços

## Assaltos e furtos

> Funcionalidades avançadas integradas com **ssnake_marketwork**

- Furtar itens nas gôndolas (máx. 2 itens, cooldown 5 min)
- Assalto ao atendente NPC
- Reação de clientes NPCs (pânico e fuga)
- Câmeras CCTV com print no Discord

## Idiomas suportados

| Código | Idioma |
|--------|--------|
| `pt` | Português (BR) |
| `en` | English |
| `es` | Español |
| `fr` | Français |
| `de` | Deutsch |
| `it` | Italiano |
| `pl` | Polski |
| `ru` | Русский |
| `tr` | Türkçe |
| `ar` | العربية |

Altere `Config.Language` e reinicie o resource.
