# ssnake_pets — Funcionalidades

## Loja de pets

- NPC na loja com target para comprar
- 10 raças com preços configuráveis
- Pet salvo no MySQL após compra

## Gestão (/pets)

- Invocar e guardar pet a qualquer momento
- Ver estatísticas de todos os pets
- Avatar customizado ou ícone da variação

## Necessidades

| Barra | Comportamento |
|-------|---------------|
| Fome | Cai 1% a cada 2 min |
| Sede | Cai 1% a cada 2 min |
| Obediência | Cai 2% a cada 30 min; sobe ao alimentar |
| Necessidades | Sobe 1% a cada 3 min |

### Banheiro (💩)

- Pet obediente (≥50%): avisa aos 80%, faz sozinho aos 100%
- Pet desobediente (<50%): faz sem avisar, por probabilidade
- Prop `prop_big_shit_01` spawnado no chão
- Qualquer jogador pode limpar via target

## Obediência e fuga

- Abaixo de **30% obediência**: chance de fugir a cada 10s
- Chance aumenta com distância do dono (+0.25% por metro)
- Além de **100m**: pet entra em estado **Perdido**
- Reencontro a menos de **2m**: pet se acalma

## Veículos

- Entrada fluida no banco de passageiros
- Animação de sentar nativa do GTA V
- Saída posicionada a distância segura da porta

## Fetch (bola)

- Usa WEAPON_BALL nativa do jogo
- Pet corre atrás da bola arremessada
- Prop clonado na boca com offset por raça
- Gatos ignoram (realista)
- Bola devolvida ao inventário após truque

## Adestramento

- Truques desbloqueados por progresso
- Sistema de fadiga (3 sessões → exaustão)
- Cooldown de 1 hora para recuperar foco total
- Temperamento por raça (Husky nasce teimoso)

## Vida por raça

- Pugs: ~50 HP
- Cães grandes: até 250 HP
- Interface mostra % corretamente (contorna limite nativo de 100)

## Routing buckets

- Monitora mudança de dimensão a cada 1.5s
- Deleta pet antigo e respawna no novo interior
- Sem clones fantasmas em instâncias

## Futuro (roadmap)

- Trabalho de veterinário
- Pets atacando sob comando
- Sistema K9 policial
