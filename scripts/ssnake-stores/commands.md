# ssnake_stores — Comandos

## Comandos de administrador

| Comando | Permissão | Descrição |
|---------|-----------|-----------|
| `/storeadmin` | Admin configurado | Abre o criador de lojas (aba de criação) |
| `/stores` | Admin configurado | Abre a listagem de lojas existentes |
| `/setstorecam [id]` | Admin | Configura posição da câmera CCTV da loja |
| `/sporta` | Dono da loja | Tranca/destranca a grade do estabelecimento |

## Comandos de jogador

| Ação | Como usar |
|------|-----------|
| Trancar porta | Pressione `L` próximo à porta (se `Config.DoorLockMethod = "key"`) |
| Comprar | ALT na gôndola/geladeira → Comprar |
| Pagar compra | ALT no caixa registradora → Pagar Compra |
| Finanças da loja | ALT no caixa → Acessar Finanças |
| Furtar | ALT na gôndola → Furtar (loja aberta, cooldown 5 min) |

## Painel admin — abas

### Criador de Lojas (`/storeadmin`)

1. **Informações Básicas** — ID, nome, categoria, dono
2. **Localizações** — Blip, NPC, cenários, cesta, carrinho, estoque
3. **Gerenciamento** — Portas, grades, gôndolas, geladeiras, caixa
4. **Gerenciar Lojas** — Listar, editar, teleportar, excluir

### Criador de Categorias

- Definir itens permitidos por categoria
- Permissões de compra por grupo/cargo

### Configurações de Preços

- Preço sugerido por item (`item_prices.json`)
- Satisfação de compra NPC (`item_satisfaction.json`)

## Edição de lojas

Na listagem de lojas (`/stores`):

- **Lápis** — Carrega a loja no formulário para edição
- **Teleporte** — Vai até a loja
- **Excluir** — Remove com confirmação

> O ID único da loja **não pode ser alterado** após criação.

## Comandos do ssnake_marketwork

Comandos relacionados ao addon (computador, CCTV):

| Comando | Descrição |
|---------|-----------|
| `/synccam` | Sincroniza câmeras (admin) |
| `/listcams` | Lista câmeras configuradas (admin) |

Veja [ssnake_marketwork — Funcionalidades](../ssnake-marketwork/features.md) para detalhes.
