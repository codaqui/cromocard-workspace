# Tarefas — CCD092 Visualizar Total de Vendas

- **Plano:** [plano.md](plano.md) · **User story:** AB#351
- Ordem de execução de cima para baixo. `[P]` = pode ser feita em paralelo com a anterior.
- Tasks no Azure criadas em 22/11/2026 (Sprint 08). Revisado em 01/12/2026 com as decisões do PO: os IDs e os `AB#` foram
  mantidos; o resumo reaproveita o domínio `seller-metrics` e o período da CCD093.

## Backend — `apps/cromocard-backend`, branch `feature/351-visualizar-total-de-vendas`

- [x] **T1** · Acrescentar ao seed os pedidos do vendedor em todos os status — R3, R9 · AB#1492
  - Pronto quando: a Elisa tem, no mês, um pedido liberado (`COMPLETED` com `released_at`) e um pago ainda não liberado.
- [x] **T2** · Criar service do resumo de vendas do vendedor — R3–R6, R9, R11 · CA1, CA12, CA13 · AB#1493
  - Pronto quando: `seller-sales.service.spec.ts` cobre o total, a variação, o liberado, a série diária com os dias
    vazios, o melhor dia e hoje.
- [x] **T3** · Criar endpoint GET /me/sales-summary — R1, R8 · CA5 · AB#1494
  - Pronto quando: a rota aparece no `/docs` com o período e os erros do plano.
- [x] **T4** · Criar testes de integração do resumo de vendas — R1, R3, R8, R9 · CA1, CA2, CA5, CA11, CA12 · AB#1495
  - Pronto quando: a integração passa, com 90% de cobertura nos arquivos alterados.

## Frontend — `apps/cromocard-frontend`, branch `feature/351-visualizar-total-de-vendas`

- [x] **T5** [P] · Criar api, queries e formatação do resumo de vendas e a opção Este Mês no filtro — R3–R6, R8, R9, R11 · AB#1496
  - Pronto quando: o `PeriodFilter` aceita as opções do vendedor sem mudar o admin, e o `seller-metrics.api.spec.ts` cobre o período.
- [x] **T6** · Criar cartões, gráfico e destaques da Visão geral do vendedor — R2, R4–R11 · CA1, CA3, CA4, CA6, CA7–CA9, CA11–CA14 · AB#1497
  - Pronto quando: `SalesSummaryCards.spec.tsx`, `SalesChart.spec.tsx` e `SellerDashboard.spec.tsx` cobrem os CAs; print
    em 1280 px igual aos frames `492-2007`, `1112-9866` e `1112-10347` e sem quebra em 375/768/1024 px.

## Fechamento — workspace

- [x] **T7** · Atualizar os ponteiros `apps/*` e marcar a spec como `Implementada` · AB#1498
  - Pronto quando: os PRs dos apps estão mergeados em `develop` e o índice de `specs/README.md` foi atualizado.

## Cobertura

| Requisito | Tarefas |
|---|---|
| R1 | T3, T4 |
| R2 | T6 |
| R3 | T1, T2, T4, T5 |
| R4 | T2, T5, T6 |
| R5 | T2, T5, T6 |
| R6 | T2, T5, T6 |
| R7 | T6 |
| R8 | T3, T4, T5, T6 |
| R9 | T1, T2, T4, T5, T6 |
| R10 | T6 |
| R11 | T2, T5, T6 |
