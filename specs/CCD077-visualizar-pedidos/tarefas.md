# Tarefas — CCD077 Visualizar Pedidos

- **Plano:** [plano.md](plano.md) · **User story:** AB#1390
- Ordem de execução de cima para baixo. `[P]` = pode ser feita em paralelo com a anterior.
- Branches saem da `develop`, que já tem a CCD072 (pedidos, `orders.code` e o `GET /orders/:id`, backend #57 e frontend #43).

## Backend — `apps/cromocard-backend`, branch `feature/1390-visualizar-pedidos`

- [x] **T1** · Criar service da lista e do detalhe dos pedidos do comprador — R1, R3–R11, R14–R16 · CA1–CA4, CA7, CA12, CA16 · AB#1391
  - Pronto quando: `buyer-orders.service.spec.ts` e `order-release.spec.ts` cobrem filtro, paginação, contagens, linha do tempo, liberação, cancelado e reembolso; o seed dá à Ana pedidos em todos os status, com as datas e o rastreio.
- [x] **T2** · Criar endpoint GET /orders e estender GET /orders/:id — R1, R3–R11, R14 · CA1–CA3, CA7, CA8, CA12 · AB#1392
  - Pronto quando: as rotas aparecem no `/docs`, o detalhe mantém os campos do `OrderResult` da CCD072 e `tests/integration/marketplace/buyer-orders.spec.ts` cobre `200`, `400`, `401` e o `404` do pedido de outro.

## Frontend — `apps/cromocard-frontend`, branch `feature/1390-visualizar-pedidos`

- [x] **T3** [P] · Criar tipos, api, queries e rótulos dos pedidos — R3–R11, R13, R16 · CA13, CA14 · AB#1393
  - Pronto quando: o typecheck passa e `orders.api.spec.ts` e `orders.format.spec.ts` passam.
- [x] **T4** · Criar página Meus pedidos com abas por status — R2–R5, R10, R12, R14 · CA1, CA2, CA6, CA9, CA10, CA12 · AB#1394
  - Pronto quando: `MyOrdersPage.spec.tsx` cobre lista, abas, paginação, vazia, carregando e erro, e o item no menu lateral; print em 1280 px igual ao frame `1112-8445` e sem quebra de 320 a 1920 px.
- [x] **T5** · Criar página de detalhe do pedido — R5–R9, R11–R13, R15, R16 · CA3–CA5, CA7, CA11, CA13–CA16 · AB#1395
  - Pronto quando: `OrderDetailPage.spec.tsx` e `OrderTimeline.spec.tsx` cobrem aguardando pagamento, pago, enviado, entregue, concluído e cancelado; print em 1280 px igual ao frame `1112-8820` e sem quebra de 320 a 1920 px.

## Fechamento — workspace

- [x] **T6** · Atualizar os ponteiros `apps/*` e marcar a spec como `Implementada` · AB#1396
  - **Feita em 30/11/2026:** codaqui/cromocard-backend#62 (`c5ca5e2`) e codaqui/cromocard-frontend#47 (`cd46514`), mergeados no `develop` em 30/11/2026.
  - Pronto quando: os PRs dos apps estão mergeados em `develop` e o índice de `specs/README.md` foi atualizado.

## Cobertura

| Requisito | Tarefas |
|---|---|
| R1 | T1, T2 |
| R2, R10, R14 | T4 |
| R3, R4, R5 | T1, T2, T3, T4 |
| R6–R9, R11, R13, R15, R16 | T1, T2, T3, T5 |
| R12 | T4, T5 |
