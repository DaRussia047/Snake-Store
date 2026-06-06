# ssnake_pets — Comandos

## Comandos de jogador

| Comando | Descrição |
|---------|-----------|
| `/pets` | Abre menu de gestão (invocar, guardar, ver pets) |
| `/petaction` | Ações rápidas no pet ativo |

## Target no pet (ALT)

| Ação | Descrição |
|------|-----------|
| Seguir | Pet segue o dono |
| Esperar | Pet fica parado no local |
| Livre | Pet explora em raio de 6m |
| Brincar | Arremesse a bola (WEAPON_BALL) |
| Alimentar | Dá comida do inventário |
| Cocô | Ordem de fazer necessidades (precisa adestrar) |

## Target no veículo

Se o pet estiver dentro do carro:

- **Mandar descer** — pet sai com animação segura

## Comandos de admin

| Comando | Descrição |
|---------|-----------|
| `/petsperdidos` | Lista pets perdidos no servidor |
| `/testball x y z` | Calibra offset da bola na boca (add-ons) |
| `/testped` | Teste de spawn de Ped |
| `/pethealth` | Debug de vida do pet |

### /petsperdidos — opções admin

- **Teleportar** até coordenadas do pet perdido
- **Entregar ao dono** — resgate forçado

## Truques adestráveis

Todos os truques começam bloqueados se `Config.RequiresTraining = true`:

- Seguir, Esperar, Livre, Cocô
- Progresso de aprendizado por barra no painel
- Fadiga reduz ganho após treinos repetidos

## Foto customizada

Comando `/fotopet` (se configurado) — permite ao dono definir foto do pet exibida no painel.
