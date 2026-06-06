# ssnake_marketwork — Instalação

## Pré-requisito

Instale e configure o **ssnake_stores** primeiro. Crie pelo menos uma loja com `/storeadmin`.

## 1. Extrair o resource

```
resources/[qb]/ssnake_marketwork/
```

## 2. server.cfg

```cfg
ensure ssnake_stores
ensure ssnake_marketwork
```

## 3. Configurar config.lua

```lua
Config.Language = "pt"
Config.Currency = "R$"

Config.AppNames = {
    Primary = "Rede de distribuição",
    Secondary = "MarketWork"
}
```

## 4. Computador na loja

Ao criar a loja no `/storeadmin`, posicione um **computador** (`Config.Doors` → categoria computador). O dono interage via ALT → **Acessar Computador**.

## 5. Câmeras CCTV (opcional)

1. Posicione uma câmera na loja pelo criador
2. Use `/setstorecam [id_da_loja]` para definir o ângulo
3. Configure webhooks em `Config.CCTV` no config do marketwork

## 6. lb-phone — App CCTV (opcional)

Registre o app `"store-cameras"` no `config.json` do lb-phone. Consulte a seção de CCTV em [Funcionalidades](features.md).

## 7. Avatares de funcionários (opcional)

Adicione fotos PNG em:

```
ssnake_marketwork/html/assets/avatars/
```

Nomeie pelo modelo do Ped: `a_m_m_farmer_01.png`

## Verificação

1. Compre ou seja dono de uma loja
2. Acesse o computador via ALT
3. O dashboard deve exibir estoque, funcionários e transações
