# Suporte e FAQ

## Canais de suporte

Antes de abrir um ticket, verifique:

1. Se leu a documentação do script específico
2. Se o `config.lua` está configurado corretamente
3. Se as dependências estão instaladas e iniciadas na ordem certa
4. Se há erros no console F8 ou no terminal do servidor

## Perguntas frequentes

### O script não abre / dá erro no console

- Confirme que `qb-core` está rodando antes do script
- Verifique se `Config.InteractionType` corresponde ao target instalado
- Verifique se `Config.InventoryType` corresponde ao inventário instalado

### As imagens dos itens não aparecem

Ajuste `Config.ItemImagePath` no `config.lua`:

```lua
-- ox_inventory
Config.ItemImagePath = "https://cfx-nui-ox_inventory/web/images/%item%.png"

-- qb-inventory
Config.ItemImagePath = "https://cfx-nui-qb-inventory/html/images/%item%.png"
```

Substitua `%item%` pelo placeholder — o script troca automaticamente pelo ID do item.

### ssnake_marketwork mostra 0 funcionários

Verifique se o **ID da loja** está em minúsculas e idêntico em ambos os scripts. O sistema normaliza IDs automaticamente, mas IDs antigos com maiúsculas podem causar inconsistência — edite e salve novamente pelo `/storeadmin`.

### Loja aparece fechada mesmo estando aberta

1. Abra o computador da loja e alterne o status para **ABERTO**
2. Confirme que há um funcionário NPC no turno atual (ou use a abertura manual pelo dashboard)
3. Reinicie o resource: `ensure ssnake_stores`

### ssnake_pets — pet sumiu ao entrar em casa

O script sincroniza pets com **routing buckets** automaticamente. Se o pet ficou "perdido", use `/pets` para verificar o status ou peça a um admin para usar `/petsperdidos`.

### Preciso de SQL para as lojas?

Não. O **ssnake_stores** persiste tudo em `stores.json`. Apenas o **ssnake_pets** requer MySQL.

## Reportar bugs

Ao reportar um problema, inclua:

- Nome do script e versão
- Framework e versão (QBCore)
- Inventário e target usados
- Passos para reproduzir
- Print ou log do erro (F8 / console do servidor)
- Trecho relevante do `config.lua` (sem tokens ou webhooks)

## Atualizações

Ao atualizar um script:

1. Faça backup de `stores.json`, `categories.json` e demais JSONs customizados
2. Faça backup do `config.lua` editado
3. Substitua os arquivos do script
4. Restaure suas configurações
5. Reinicie o resource
