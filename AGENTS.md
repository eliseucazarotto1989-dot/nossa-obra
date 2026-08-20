# Regras da obra

## Não perder lançamentos

Os gastos e orçamentos lançados pela família são dados oficiais. Qualquer alteração no código deve **preservar** o que já existe.

- Nunca mudar as chaves `nossa_obra_gastos_v1`, `nossa_obra_orcamentos_v1` e `nossa_obra_codigo_v1`.
- Nunca inicializar `gastos` ou `orcamentos` com `[]` no lugar de carregar o que já está salvo.
- Nunca gravar orçamentos na chave de gastos, nem misturar orçamentos no path Firebase `obras/{codigo}/itens`.
- O snapshot oficial no Git é `obra-dados.js`. **Nunca esvaziar nem apagar itens desse arquivo.** Só acrescentar ou atualizar pelo `id`.
- Ao mudar o app, atualizar `obra-dados.js` com união (os itens antigos continuam; os novos entram). Se possível, puxar o que está no Firebase e unir com o arquivo atual.
- Backups `*.json` e planilhas continuam fora do Git (veja `.gitignore`). O arquivo versionado é só `obra-dados.js`.
