# Tarefas — CCD093 Visualizar Cartas Mais Vendidas

- **Plano:** [plano.md](plano.md) · **User story:** AB#352
- Ordem de execução de cima para baixo. `[P]` = pode ser feita em paralelo com a anterior.
- Tasks no Azure criadas em 22/11/2026 (Sprint 08). Revisado em 30/11/2026 com as decisões do PO: os IDs e os `AB#` foram
  mantidos; o domínio `seller-metrics` e o período passaram a ser criados aqui (a CCD092 ainda não existe).

## Backend — `apps/cromocard-backend`, branch `feature/352-visualizar-cartas-mais-vendidas`

- [x] **T1** · Acrescentar ao seed as vendas por carta do vendedor — R3, R5 · AB#1499
  - Pronto quando: o pedido do seed tem `quantity`, e a Elisa tem vendas pagas no mês de 3 cartas, com faturamento e
    unidades em ordens diferentes, e uma venda só no mês passado.
- [x] **T2** · Criar service do ranking de cartas mais vendidas — R3–R6, R8 · CA1, CA3, CA9, CA10 · AB#1500
  - Pronto quando: `seller-metrics.service.spec.ts` e `seller-metrics.period.spec.ts` cobrem a ordem pelas duas opções, o
    limite de 5, o preço médio, a condição do selo, o `hasSalesEver` e o período.
- [x] **T3** · Criar endpoint GET /me/top-cards e os testes de integração — R1, R3, R5 · CA1–CA5, CA9, CA10 · AB#1501
  - Pronto quando: a rota aparece no `/docs` e a integração passa, com 90% de cobertura nos arquivos alterados.

## Frontend — `apps/cromocard-frontend`, branch `feature/352-visualizar-cartas-mais-vendidas`

- [x] **T4** [P] · Criar api e queries do ranking — R3–R6, R8 · AB#1502
  - Pronto quando: o typecheck passa e o `.api.spec.ts` cobre o período e a ordenação.
- [x] **T5** · Criar bloco Cartas mais vendidas na Visão geral — R2, R4–R8 · CA1, CA4, CA6–CA9 · AB#1503
  - Pronto quando: `TopCardsTable.spec.tsx` cobre CA1, CA4, CA6 e CA9; print em 1280 px igual aos frames `492-2007` e
    `1112-9866` e sem quebra em 375/768/1024 px.

## Fechamento — workspace

- [ ] **T6** · Atualizar os ponteiros `apps/*` e marcar a spec como `Implementada` · AB#1504
  - Pronto quando: os PRs dos apps estão mergeados em `develop` e o índice de `specs/README.md` foi atualizado.

## Cobertura

| Requisito | Tarefas |
|---|---|
| R1 | T3 |
| R2 | T5 |
| R3 | T1, T2, T3, T4 |
| R4 | T2, T4, T5 |
| R5 | T1, T2, T3, T5 |
| R6 | T2, T4, T5 |
| R7 | T5 |
| R8 | T2, T4, T5 |
