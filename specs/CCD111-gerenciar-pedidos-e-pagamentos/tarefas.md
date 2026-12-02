# Tarefas — CCD111 Gerenciar Pedidos e Pagamentos

- **Plano:** [plano.md](plano.md) · **User story:** AB#923
- Ordem de execução de cima para baixo. `[P]` = pode ser feita em paralelo com a anterior.
- Tasks no Azure T1–T12 criadas em 22/11/2026 (Sprint 08), atribuídas a quem o plano final indica; T13–T16 e T18–T21 criadas
  em 30/11/2026, AB#1591–1598.
- **Dois desenvolvedores em paralelo:** o contrato da API (plano.md) está fechado, então o frontend começa junto com o
  backend, com os dados de teste das specs, sem esperar as rotas. As dependências da CCD110 (tarefas do
  [tarefas.md da CCD110](../CCD110-confirmar-entrega-e-liberar-pagamento/tarefas.md)) estão em cada tarefa.

## Backend — `apps/cromocard-backend`, branch `feature/923-gerenciar-pedidos-e-pagamentos` (sai da `feature/922-confirmar-entrega-e-liberar-pagamento`)

- [x] **T13** · Atualizar a branch da CCD111 com a CCD110 e o origin/develop — base · AB#1591
  - Pronto quando: a branch sai da `feature/922-confirmar-entrega-e-liberar-pagamento` e tem o `origin/develop` (PRs #57 e
    #61; a T21 da CCD110 já pode ter feito o merge), e `npm run lint`, `npm run typecheck` e `npm test` passam.
- [x] **T1** [P] · Acrescentar o reembolso ao PaymentProvider — R9, R22 · CA4, CA11 · AB#1540
  - Pronto quando: `refund({ orderId, chargeId, amountInCents })` existe na Stripe (`'refunds'` no `StripeClient`,
    `refunds.list` antes do `refunds.create` com a chave `refund-<orderId>`, `succeeded` e `pending` aceitos, os outros
    status e as falhas como `PaymentProviderError`) e no provider falso (mesmo reembolso para o mesmo pedido, recusa pela
    `FAKE_REJECTED_REFUND_CHARGE`), com os `.spec.ts`.
  - Depende de: T1 da CCD110 (o `PaymentProvider` com o `createTransfer`, para não conflitar no mesmo arquivo).
- [x] **T14** [P] · Acrescentar o cancelamento da etiqueta ao ShippingLabelProvider — R19 · CA23 · AB#1592
  - Pronto quando: `cancelLabel(labelId)` devolve `CANCELED` ou `NOT_CANCELLABLE` no Melhor Envio (status da etiqueta em
    `/orders/{id}`, depois `/shipment/cancellable` e `/shipment/cancel`; falha → `ShippingProviderError`) e no provider
    falso (`-postada` → não cancelável; `-fora-do-ar` → `ShippingProviderError`), com os `.spec.ts` dos dois.
  - Depende de: T4 da CCD110 (que troca o `parsePosting` pelo `parseShipmentEvent` nos mesmos arquivos).
- [x] **T15** [P] · Acrescentar as ações de pedido ao log de auditoria do backend — R9, R11 · CA4, CA6 · AB#1593
  - Pronto quando: `ORDER_REFUNDED` e `ORDER_PAYMENT_RELEASED` estão no `AUDIT_ACTIONS`, `ORDER_REFUNDED` exige motivo e o
    `audit-logs.service.spec.ts` cobre as duas.
- [x] **T16** [P] · Criar e-mail de pedido cancelado ao comprador e ao vendedor — R9 · CA4 · AB#1594
  - Pronto quando: `order-canceled.mail.ts` monta as duas mensagens (número `#PED-…`, carta, motivo, valor reembolsado ao
    comprador; "nada será transferido" ao vendedor; link de cada um), com o HTML escapado, e o `.spec.ts` passa.
- [x] **T2** · Acrescentar ao seed a cobrança, o repasse, o problema relatado e os pedidos dos critérios — R3–R5, R16–R18 · CA1, CA3, CA6, CA21–CA23 · AB#1541
  - Pronto quando: todo pagamento pago tem `charge_id`; os `COMPLETED` têm `platform_fee` e `stripe_transfer_id`; o
    `entregue-10d-vinicius` tem `release_failed_at`; um `DELIVERED` tem problema relatado; há um `DELIVERED` de R$ 1.750,00 +
    R$ 38,40 de vendedor `READY` e um `SHIPPED` com etiqueta `-postada`; `marketplace.seed.spec.ts` passa e o seed roda duas
    vezes sem duplicar.
  - Depende de: T13 da CCD110 (migration `add_release_failed_at_to_orders`).
- [x] **T3** · Criar totais, lista e detalhe dos pedidos do BackOffice — R3–R7, R12, R13, R15–R18 · CA1–CA3, CA7–CA9, CA20–CA22 · AB#1542
  - Pronto quando: validator, `admin-orders.search.ts`, repository (`summary`, `list`, `countByTab`, `findDetail`,
    `findStatus`), `admin-orders.status-detail.ts`, `admin-order.view.ts` e `admin-orders.service.ts` existem, e os
    `.spec.ts` cobrem os 4 totais da L1 (com o problema relatado fora), as abas com `PROBLEM_REPORTED`, a busca pelo número e
    pelos nomes, o período, os selos, cada linha de apoio, a prévia da taxa, a categoria e as ações por status.
  - Depende de: T2 da CCD110 (`releaseOf` com problema relatado e `isReleasePending`) e T13 de lá.
- [x] **T4** · Criar cancelamento com reembolso, etiqueta, estoque e auditoria — R8–R10, R12, R19, R20, R22 · CA4, CA5, CA8, CA11, CA23–CA25 · AB#1543
  - Pronto quando: `admin-order-cancellation.service.ts`, `lockForCancel` e `markCanceled` existem, e o `.spec.ts` cobre a
    ordem etiqueta → reembolso → gravação, a etiqueta cancelável, postada, já cancelada e fora do ar, o estoque no `PAID` e
    no `SHIPPED` cancelado, a recusa da Stripe sem mudança, `ORDER_ALREADY_CLOSED`, `INVALID_ORDER_STATUS`,
    `PAYMENT_CHARGE_MISSING`, o `audit_logs` na transação, o tempo-limite de 3 × `STRIPE_TIMEOUT_MS` e os e-mails só depois
    do commit.
  - Depende de: T1, T14, T15 e T16 desta lista e T5 da CCD110 (`InvalidOrderStatusError(message)` e
    `PaymentChargeMissingError` em `orders.errors.ts`).
- [x] **T5** · Criar Liberar agora com auditoria — R11, R12, R20–R22 · CA6, CA8, CA26, CA27 · AB#1544
  - Pronto quando: o `PaymentReleaseService.release` da CCD110 aceita `{ onReleased }` (chamado dentro da transação, com
    teste no `payment-release.service.spec.ts`), e `admin-order-release.service.ts` confere o status antes, grava
    `ORDER_PAYMENT_RELEASED` pelo gancho, deixa passar `STRIPE_ACCOUNT_NOT_READY`, `PAYMENT_CHARGE_MISSING` e
    `PAYMENT_PROVIDER_ERROR` sem auditoria e transforma o `INVALID_ORDER_STATUS` do pedido que fechou em
    `ORDER_ALREADY_CLOSED`, com o `.spec.ts`.
  - Depende de: T1 e T5 da CCD110 (`createTransfer` e `PaymentReleaseService`) e da T15 desta lista.
- [x] **T6** · Criar rotas GET /admin/orders, /summary, /:id e POST /:id/cancel e /:id/release — R1 · CA10 · AB#1545
  - Pronto quando: controller, rotas (`router.use(authenticate, authorize('ADMIN'))`), swagger e
    `admin-orders.module.ts` (`basePath: '/admin/orders'`) existem, o módulo está em `sharedModules` de `src/routes.ts` e as
    5 rotas aparecem no `/docs` com os erros do plano.
- [x] **T7** · Criar testes de integração de pedidos e pagamentos do admin — R1, R3–R13, R15–R22 · CA1–CA11, CA20–CA27 · AB#1546
  - Pronto quando: `tests/integration/admin-orders.spec.ts` (no padrão do `admin-finance.spec.ts`, com os providers falsos)
    passa com o PostgreSQL de pé, inclusive as chamadas simultâneas do CA25, e os arquivos alterados têm 90% de cobertura.

## Frontend — `apps/cromocard-frontend`, branch `feature/923-gerenciar-pedidos-e-pagamentos` (sai da `feature/922-confirmar-entrega-e-liberar-pagamento`)

- [x] **T18** · Atualizar a branch do frontend da CCD111 com a CCD110 e o origin/develop — base · AB#1595
  - Pronto quando: a branch sai da `feature/922-confirmar-entrega-e-liberar-pagamento` e tem o `origin/develop` (PR #41; a T19
    da CCD110 já pode ter feito o merge), e `npm run lint`, `npm run typecheck` e `npm test` passam.
- [x] **T19** [P] · Exportar pelo índice do marketplace os helpers de pedido — R4, R7, R18 · AB#1596
  - Pronto quando: `src/features/marketplace/index.ts` exporta `orderStatusLabels`, `OrderStatusBadge`, `orderCodeOf`,
    `formatMoney`, `formatOrderDate`, `formatOrderDateTime`, `initialsOf`, `sellerHandleOf`, `OrderTimeline`, `OrderStatus` e
    `TimelineStep`, e o lint de fronteiras da feature passa.
- [x] **T20** [P] · Acrescentar ao log de auditoria do frontend as ações de pedido e as que faltam — R9, R11 · AB#1597
  - Pronto quando: `AUDIT_ACTIONS`, `AUDIT_ACTION_META`, `AUDIT_ENTITY_TYPES` e `AUDIT_ENTITY_TYPE_LABELS` têm
    `ORDER_REFUNDED`, `ORDER_PAYMENT_RELEASED` e `ORDER`, mais `USER_WARNED`, `USER_BLOCKED`, `USER_ACTIVATION_RESENT`,
    `GROUP_WARNED` e os 4 `SELLER_*` que o backend já grava, e o `audit-logs.helpers.spec.ts` cobre os rótulos novos.
- [x] **T8** [P] · Criar rota, item de menu, tipos, api e queries de pedidos e pagamentos — R1–R13, R15–R22 · CA1 · AB#1547
  - Pronto quando: "Pedidos e pagamentos" aparece entre Catálogo e Comunidades com o `menu-orders.svg` (teste no
    `AdminLayout.spec.tsx`), `/backoffice/orders` abre só para `ADMIN`, `admin-orders.types.ts`, `.api.ts` (com o
    `.api.spec.ts` dos 5 endpoints e do `pageSize: 8`), `.queries.ts` e `.labels.ts` existem e o typecheck passa.
- [x] **T9** · Criar página Pedidos e pagamentos com totais, filtros, abas, tabela e vazio — R2–R6, R13–R17 · CA1, CA2, CA9, CA12, CA13, CA19–CA22 · AB#1548
  - Pronto quando: `AdminOrdersPage.spec.tsx` e `admin-orders.format.spec.ts` cobrem os 4 totais, a busca, o período (abre
    em 30 dias, com 7, 90 e "Todos"), as abas com "Todos" e "Problema relatado", os selos, as linhas de apoio, a paginação
    de 8, o vazio com "Limpar filtros", o carregamento e o erro; print em 1280 px igual aos frames `1157-29979` e
    `1157-35305`, salvo as diferenças decididas, e sem quebra em 375/768/1024 px.
- [x] **T10** · Criar painel lateral do detalhe do pedido — R7, R8, R11, R12, R14, R17, R18 · CA3, CA7, CA8, CA12, CA14, CA22 · AB#1549
  - Pronto quando: `OrderDetailDrawer.spec.tsx` e `admin-orders.timeline.spec.ts` cobrem a linha da carta, a linha do tempo
    com "Prevista para … (N dias após a entrega)", o pagamento com `ch_…` e "Aguardando liberação", o envio, o bloco do
    problema relatado, "Comprador e vendedor" com "conta Stripe pronta", as ações por status, o aviso de encerrado e o
    `AWAITING_PAYMENT` sem ações nem aviso; print em 1280 px igual ao frame `1157-30793`, salvo as diferenças decididas, e
    sem quebra em 375/768/1024 px.
- [x] **T11** · Criar diálogos Cancelar e reembolsar e Liberar agora com o aviso de sucesso — R8–R11, R14, R19, R21, R22 · CA4–CA6, CA11, CA15–CA18, CA26, CA27 · AB#1550
  - Pronto quando: `CancelRefundDialog.spec.tsx` e `ReleaseNowDialog.spec.tsx` cobrem o motivo vazio e curto, o limite de
    255, o botão em carregamento sem segundo clique, os sucessos ("Pedido #PED-… cancelado e reembolsado…" e "Pagamento do
    pedido #PED-… liberado…"), "A conta Stripe do vendedor não está pronta" e os `502`; print em 1280 px igual aos frames
    `1157-31707`, `1157-32634`, `1157-33562` e `1157-34488` e sem quebra em 375/768/1024 px.

## Fechamento — workspace

- [x] **T21** [P] · Ajustar os frames da CCD111 no Figma — R14 · AB#1598
  - Pronto quando: com backup de versão, pelo Playwright, os frames mostram `#PED-` no lugar de `#CC-` (e "PED-99999" no
    vazio), `ch_…` em "Pagamento na Stripe", a linha "Pago" sem "cartão final 4242", o selo, a aba e o bloco do problema relatado, o detalhe encerrado com "Pedido
    encerrado: não há ações disponíveis.", o sucesso do "Liberar agora", os erros dos diálogos e o motivo curto (Telas da
    spec).
  - Figma ajustado em 30/11/2026 (backup na versão "Backup antes dos ajustes da CCD055, CCD057 e CCD111", resultado em "CCD055, CCD057 e CCD111 — textos ajustados às specs"): `#CC-` → `#PED-` nos 7 frames de pedidos e pagamentos (o vazio mostra "PED-99999"), `pi_…` → `ch_…` e sem "• cartão final 4242". Estados desenhados em 30/11/2026 como clones dos frames existentes (backups nas versões "Backup antes de desenhar os estados das CCD055, CCD057 e CCD111" e "Backup antes dos estados de motivo curto e erro da Stripe da CCD111"; resultados em "CCD055, CCD057 e CCD111 — estados desenhados conforme as specs" e "CCD111 — motivo curto e erro da Stripe no Liberar agora"): problema relatado na lista, com o selo e a aba "Problema relatado (1)", `1489-809`; problema relatado no detalhe `1489-1168`; pedido encerrado `1489-1635`; sucesso do "Liberar agora" `1489-2103`; erro da Stripe no cancelar `1489-2463` e no "Liberar agora" `1490-850`; conta Stripe não pronta `1489-2932`; motivo curto `1490-381`. Com problema relatado, a lista e o detalhe não mostram "Libera em…" nem "Prevista para…", porque a liberação fica suspensa.
- [ ] **T12** · Atualizar os ponteiros `apps/*` e marcar a spec como `Implementada` · AB#1551
  - Pronto quando: os PRs dos apps estão mergeados em `develop` e o índice de `specs/README.md` foi atualizado.

## Cobertura

| Requisito | Tarefas |
|---|---|
| R1 | T6, T7, T8 |
| R2 | T8, T9 |
| R3 | T2, T3, T7, T9 |
| R4 | T3, T7, T8, T9, T19 |
| R5 | T2, T3, T9 |
| R6 | T3, T7, T8, T9 |
| R7 | T3, T7, T10, T19 |
| R8 | T4, T10, T11 |
| R9 | T1, T4, T7, T11, T15, T16, T20 |
| R10 | T4, T7, T11 |
| R11 | T5, T7, T10, T11, T15, T20 |
| R12 | T3, T4, T5, T7, T10 |
| R13 | T3, T9 |
| R14 | T9, T10, T11, T21 |
| R15 | T3, T7, T8, T9 |
| R16 | T2, T3, T9 |
| R17 | T2, T3, T7, T9, T10 |
| R18 | T2, T3, T10, T19 |
| R19 | T4, T7, T11, T14 |
| R20 | T4, T5, T7 |
| R21 | T5, T7, T11 |
| R22 | T1, T4, T5, T7, T11 |
