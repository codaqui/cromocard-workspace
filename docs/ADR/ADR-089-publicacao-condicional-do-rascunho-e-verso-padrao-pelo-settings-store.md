# ADR-089 — Publicação do rascunho de carta por update condicional, com o verso padrão lido pelo `SettingsStore`

- **Status:** Proposto (aguardando validação do PO)
- **Data:** 2026-11-30
- **Decisores:** Lucas Oliveira Lima (proposta, na CCD106, L12 e L13); ajustes da revisão do código do PR
  codaqui/cromocard-backend#59 (L19 e L20); validação do PO pendente
- **Complementa:** ADR-004, ADR-034, ADR-083

## Contexto

A CCD106 publica um rascunho de carta pelo `POST /api/v1/admin/catalog/cards/:id/publish`, que recebe os campos do
formulário, valida os obrigatórios, grava o verso padrão quando o verso fica vazio e registra `CARD_PUBLISHED` em
`audit_logs` (L10 e L12 da spec). Na primeira versão, a checagem "já está `ACTIVE`" rodava fora da transação, o `update`
filtrava só pelo `id` e o log era gravado depois do commit. Com dois cliques ou duas abas, as duas requisições publicavam
e o log ficava com dois `CARD_PUBLISHED`; um rascunho excluído entre a leitura e o `update` voltava como `ACTIVE`; e, se o
log falhasse, a carta ficava publicada sem registro, contra o ADR-034 e o CA13.

O verso padrão de cada categoria fica na chave `catalog.default_backs` de `global_settings`, que é do domínio
`admin/settings` (CCD066 e CCD104). O catalog precisa lê-la ao publicar e ao editar uma carta publicada. Na primeira
versão, o leitor `settings-default-backs.reader.ts` recebia o `PrismaClient` e consultava `global_settings` direto: era um
repository com outro sufixo, importado pelo `catalog.module` (o ADR-004 só permite usar o que o `.module.ts` do outro
domínio exporta), repetia a leitura que o `SettingsStore` já faz e tratava o JSON quebrado de outro jeito (virava `{}`,
enquanto o store lança erro). O `settings.module` já importa o `catalog.module` (categorias padrão), então o catalog não
podia importar o `settings.module` sem criar um ciclo.

## Decisão

1. **Publicar é um update condicional.** `cards.publish(id, changes, tx)` faz um `updateMany` filtrado por `id`,
   `status = DRAFT` e `deleted_at IS NULL`, gravando os campos do formulário e `status = ACTIVE`. Zero linhas afetadas
   quer dizer que a carta já foi publicada ou excluída: `409 ALREADY_PUBLISHED`, sem nada gravado.
2. **O log entra na mesma transação.** O `catalog.service` roda o update e o `record` de `CARD_PUBLISHED` no mesmo
   `runInTransaction`. Se o log falha, a transação volta, a carta continua `DRAFT` e a API responde `500`.
3. **Efeitos fora do banco depois do commit.** A limpeza do cache da contagem de cartas por categoria (ADR-083) roda
   depois do commit, e só quando a publicação grava.
4. **O verso padrão é lido pelo `SettingsStore`.** O `settings-store.module.ts` monta o `SettingsStore` (só com `prisma`
   e `auditLogService`) e o `SettingsDefaultBacksReader`, que recebe a porta `{ findValue(key) }` do store e implementa a
   porta `DefaultBacksReader` do catalog (`catalog.ports.ts`). O `catalog.module` e o `settings.module` importam desse
   módulo, sem ciclo. O parse fica no `parseDefaultBacks` do `setting-schemas.ts`, usado pelo leitor e pelas categorias
   padrão.
5. **JSON quebrado é erro, como nas outras chaves.** Um valor que não é JSON em `catalog.default_backs` faz o `findValue`
   lançar erro (`500`); um JSON válido fora do formato `{ <id da categoria>: <url> }` vira `{}`, sem verso padrão.

## Alternativas consideradas

- **Checar o status fora da transação e gravar o log depois** (a primeira versão): mais simples, mas com a corrida e a
  publicação sem log descritas no Contexto.
- **Lock explícito** (`SELECT … FOR UPDATE`) no rascunho: funciona, mas o update condicional resolve com uma instrução
  só, a mesma técnica do ADR-077.
- **Leitor com o Prisma no settings, exportado pelo `settings.module`**: fica dentro do ADR-004, mas cria o ciclo
  `settings.module` ↔ `catalog.module` e mantém duas leituras da mesma chave.
- **O catalog ler `global_settings` pelo próprio repository**: o catalog passaria a depender de como o settings guarda o
  dado.
- **A API devolver o verso efetivo da categoria** (`effectiveBackImageUrl`) para a prévia do formulário: mudaria o
  contrato; o frontend busca todas as categorias e sobe a cadeia (L14 da spec).

## Consequências

- Publicar não grava duas vezes: o segundo clique, a segunda aba ou a publicação de um rascunho já excluído recebem
  `409 ALREADY_PUBLISHED`, e o log tem um `CARD_PUBLISHED` por carta publicada.
- Escrita do catálogo que precise do log com a mesma garantia passa o `tx` para o `CatalogAuditLog.record` (ADR-034).
- Outro domínio que precise ler uma chave de `global_settings` usa a porta `findValue` do `SettingsStore`, importando do
  `settings-store.module`.
- Um `catalog.default_backs` corrompido faz a publicação falhar com `500`, em vez de publicar a carta sem verso.

## Referências

- `docs/Casos-De-Uso/106-salvar-rascunho-de-carta.md` (FP 8 e Regras)
- `specs/CCD106-salvar-rascunho-de-carta/spec.md` (L10, L12, L13, L19 e L20; R5 e R9; CA13 e CA15)
- Código do backend: `src/domains/catalog/catalog.service.ts`, `catalog-cards.repository.ts`, `catalog.ports.ts` e
  `catalog.module.ts`; `src/domains/admin/settings/settings-store.module.ts`, `settings-default-backs.reader.ts`,
  `setting-schemas.ts` e `settings.store.ts`
- ADR-004, ADR-034, ADR-077, ADR-083
