# ssnake_marketwork — Funcionalidades

## Dashboard

- Cards clicáveis (Estoque, Colaboradores, Avaliação)
- Status **ABERTO** / **FECHADO** com toggle
- Dark mode (botão lua)
- Relógio em tempo real (formato 24h BR)

## Estoque

- Visualização de itens com imagens do inventário
- Edição de preço de revenda (bloqueada com loja aberta)
- Pedidos estilo Supermarket Simulator
- Carrinho de compras com frete unificado
- Reposição física nas gôndolas/geladeiras

## Funcionários

- **21 candidatos NPC** com perfis únicos
- Modal de perfil com vantagens/desvantagens
- Contratação (R$ 300), demissão (R$ 150)
- Escala de 3 turnos sem duplicação
- Simulação de vendas offline por turno
- Pagamento automático de salários

## Transações

- Cores: verde (dinheiro), azul (cartão), vermelho (saídas)
- Filtros: Todas / Funcionários / Vendas
- Recibo detalhado (modal info) com produtos vendidos

## Avaliações

Sistema decimal de **0.0 a 5.0**:

| Categoria | Influência |
|-----------|------------|
| Limpeza | Funcionários + sujeira no chão |
| Atendimento | Funcionários + incidentes |
| Agilidade | Funcionários no caixa |
| Variedade | Catálogo em estoque |
| Preços | Reclamações de NPCs |

## Incidentes

Eventos aleatórios por turno (40% chance/hora):

- Ganho de estrelas (bom desempenho)
- Perda de estrelas (mau desempenho)
- Furtos de estoque (turno madrugada)
- Mercadorias quebradas (turno tarde)

## Furtos (players)

- ALT → **Furtar** nas gôndolas (loja aberta)
- Máximo **2 itens** por tentativa
- Cooldown de **5 minutos**
- Detecção baseada em proximidade do atendente
- Reações: combater, medo ou chamar polícia

## Assaltos

- Anunciar assalto no caixa
- Atendente empacota dinheiro
- Clientes NPCs entram em pânico
- Loja fecha automaticamente se atendente for nocauteado
- Clock-out automático de funcionários players

## Limpeza

- NPCs podem sujar a loja (10% chance)
- Lixo seco: recolhimento rápido
- Lata amassada: varrer 15s com vassoura
- Limpeza recupera +0.10 estrelas de limpeza

## CCTV

- Filtro analógico preto e branco
- HUD estilo PS-MDT (relógio, IP, CONECTADO)
- Print automático se atendente for agredido
- Webhooks múltiplos (polícia + admin)
- App **CCTV** no lb-phone para donos

## Trabalho para players

- Ponto eletrônico (ALT → Acessar Ponto)
- Reposição de prateleiras
- Limpeza de sujeiras
- Comissão e salário por hora
- Clock-out automático em assalto/fechamento

## Clientes NPC simulados

- Entram na loja, pegam cesta, compram ou desistem
- Devolvem cesta se não comprarem
- Máximo **4 itens** por cliente NPC
- Respeitam preços e satisfação configurados
