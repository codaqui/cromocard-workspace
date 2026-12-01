# Tarefas — CCD085 Editar Anúncio (agrupa CCD086, CCD087 e CCD088)

- **Plano:** [plano.md](plano.md) · **User stories:** AB#344, AB#345, AB#346, AB#347
- Ordem de execução de cima para baixo. `[P]` = pode ser feita em paralelo com a anterior.
- Tasks no Azure criadas em 22/11/2026 (Sprint 08). Revisado em 29/11/2026 com as decisões do PO: os IDs e os `AB#` foram
  mantidos; a lista e a página "Meus Anúncios" passaram para a CCD076, e a T2 e a T9 mudaram de escopo.
- Parte da CCD076 (backend#63, frontend#48): comece depois do merge dela ou a partir da branch dela.

## Backend — `apps/cromocard-backend`, branch `feature/344-editar-anuncio`

- [x] **T1** · Acrescentar ao seed um anúncio esgotado e um com pedido aguardando pagamento — R12, R17 · AB#1461
  - Pronto quando: o vendedor do seed tem anúncio ativo, pausado, esgotado e um ativo com pedido `AWAITING_PAYMENT`.
- [x] **T2** · Criar detalhe do anúncio do vendedor (GET /me/listings/:id) — R1, R3 · CA11 · AB#1462
  - Pronto quando: `getDetail` devolve o anúncio com fotos, taxa, líquido e `updatedAt`, e o `404` de outro vendedor ou
    excluído está coberto. (A lista passou para a CCD076.)
- [x] **T3** · Criar edição de anúncio com troca de fotos — R3–R5, R15, R18 · CA2, CA3, CA22 · AB#1463
  - Pronto quando: o service grava condição, preço, quantidade, descrição e fotos, recusa status inválido e foto de outro
    vendedor, e o pedido aberto mantém o valor.
- [x] **T4** · Criar exclusão de anúncio com soft delete — R7–R9, R15 · CA4, CA19 · AB#1464
  - Pronto quando: `deleted_at` é gravado no anúncio e nas fotos, e pedido `AWAITING_PAYMENT`, `PAID`, `SHIPPED` ou
    `DELIVERED` bloqueia com `422 LISTING_HAS_OPEN_ORDERS`.
- [x] **T5** · Criar ações pausar e reativar anúncio — R10–R15 · CA6–CA10, CA23 · AB#1465
  - Pronto quando: o service cobre a pausa bloqueada só por `AWAITING_PAYMENT`, a conta Stripe não pronta, a reativação
    sem estoque e as transições inválidas (`seller-listings.status.spec.ts`).
- [x] **T6** · Criar rotas GET, PATCH e DELETE /me/listings/:id e POST /pause e /reactivate — R1 · CA11 · AB#1466
  - Pronto quando: as cinco rotas aparecem no `/docs` com os erros do plano.
- [x] **T7** · Criar testes de integração da gestão de anúncios — R1–R15 · CA2–CA11, CA19, CA22, CA23 · AB#1467
  - Pronto quando: a integração passa, inclusive o anúncio pausado ou excluído fora da listagem pública, com 90% de
    cobertura nos arquivos alterados.

## Frontend — `apps/cromocard-frontend`, branch `feature/344-editar-anuncio`

- [x] **T8** [P] · Criar api, queries, schema e textos da gestão de anúncios — R3–R14 · AB#1468
  - Pronto quando: o typecheck passa, o `.api.spec.ts` cobre as cinco chamadas e as mutações invalidam a lista.
- [x] **T9** · Acrescentar a coluna Ações em Meus Anúncios — R2, R10, R13, R17 · CA1, CA8, CA20, CA23 · AB#1469
  - Pronto quando: `SellerListingActions.spec.tsx` cobre as ações por status, "Repor estoque" no esgotado e a reativação
    direta com o aviso; print em 1280 px igual ao frame `675-1452`, fora as diferenças aceitas, e sem quebra em
    375/768/1024 px. (A página passou para a CCD076.)
- [x] **T10** · Criar modal Editar anúncio — R3–R6, R17, R18 · CA2, CA3, CA14, CA20, CA21 · AB#1470
  - Pronto quando: `EditListingModal.spec.tsx` cobre CA2, CA3 e CA21 e o foco na quantidade; print em 1280 px igual ao
    frame `675-4218` e sem quebra em 375/768/1024 px.
- [x] **T11** · Criar diálogo Excluir anúncio — R7–R9 · CA4, CA5, CA15, CA18, CA19 · AB#1471
  - Pronto quando: `DeleteListingDialog.spec.tsx` cobre a caixa que habilita o botão, o cancelar e o bloqueio; print em
    1280 px igual ao frame `675-2112` e sem quebra em 375/768/1024 px.
- [x] **T12** · Criar diálogo Pausar anúncio e a reativação — R10–R14, R19 · CA6–CA9, CA16, CA17, CA24 · AB#1472
  - Pronto quando: `PauseListingDialog.spec.tsx` e `useSellerListingActions.spec.tsx` cobrem pausar, cancelar, a pausa
    bloqueada e a reativação recusada; print em 1280 px igual ao frame `675-2808` e sem quebra em 375/768/1024 px.

## Correções da revisão — 30/11/2026 (PRs #78 e #57)

- [ ] **T14** · Gravar a descrição vazia como `null` no editar — R4 · L9, L18 · AB#1463 (backend) e AB#1470 (frontend)
  - Pronto quando: a integração e o `EditListingModal.spec.tsx` cobrem "apagar a descrição grava vazio".
- [ ] **T15** · Dar o código `ACCOUNT_RESTRICTED` ao erro da reativação — R14 · L18 · AB#1465 (backend) e AB#1472 (frontend)
  - Pronto quando: o Swagger e os testes usam o código novo, e o frontend mostra a mensagem da API.
- [ ] **T16** · Mostrar "Última edição" como hoje, ontem ou data — R3 · L17 · AB#1470
  - Pronto quando: `listings.labels.spec.ts` cobre os três casos com o relógio fixo.
- [ ] **T17** · Igualar a coluna Ações, o "Reativar" e o modal de editar ao Figma e dar 40 px de toque às ações até 1024 px — R16 · CA13, CA14 · AB#1469 e AB#1470
  - Pronto quando: os prints em 1440 px batem com `675-1452` e `675-4218`, e a matriz de responsividade passa.
- [ ] **T18** · Travar "Reativar" enquanto salva e aplicar os opcionais da revisão — R13 · AB#1472 (frontend) e AB#1465 (backend)
  - Pronto quando: dois cliques rápidos em "Reativar" fazem uma requisição só.

## Fechamento — workspace

- [ ] **T13** · Atualizar os ponteiros `apps/*` e marcar a spec como `Implementada` · AB#1473
  - Pronto quando: os PRs dos apps estão mergeados em `develop` e o índice de `specs/README.md` foi atualizado.

## Cobertura

| Requisito | Tarefas |
|---|---|
| R1 | T2, T6, T7 |
| R2 | T9 |
| R3 | T2, T3, T8, T10 |
| R4, R5 | T3, T8, T10 |
| R6 | T10 |
| R7, R8, R9 | T4, T8, T11 |
| R10, R11, R12 | T5, T7, T8, T9, T12 |
| R13, R14 | T5, T8, T9, T12 |
| R15 | T3, T4, T5, T7 |
| R16 | T9, T10, T11, T12 |
| R17 | T1, T9, T10 |
| R18 | T3, T10 |
| R19 | T12 |
