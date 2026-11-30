# Tarefas — CCD110 Confirmar Entrega e Liberar Pagamento

- **Plano:** [plano.md](plano.md) · **User story:** AB#922
- Ordem de execução de cima para baixo. `[P]` = pode ser feita em paralelo com a anterior.
- Tasks no Azure criadas em 22/11/2026 (Sprint 08), AB#1528–1539. Refeitas no texto em 29/11/2026 com as decisões L1–L18:
  os `AB#` continuam onde a tarefa corresponde (os títulos no Azure ainda são os antigos), e as tarefas novas (T13–T21)
  estão como "AB# a criar". Os IDs T1–T12 não mudam, por isso a lista não segue a ordem numérica.
- Branches: `feature/922-confirmar-entrega-e-liberar-pagamento` nos dois apps, a partir de
  `origin/feature/921-gerar-etiqueta-de-envio`.
- **Dois desenvolvedores em paralelo:** o contrato da API está fechado no plano. O backend segue T21 → T8; o frontend
  começa no T19 sem esperar o backend, usando o contrato do plano, e só a validação na tela (CA13, CA14, CA20) precisa da
  API de pé.

## Backend — `apps/cromocard-backend`

- [ ] **T21** · Atualizar a branch da CCD110 com o origin/develop — base · AB# a criar
  - Pronto quando: o merge do `origin/develop` (PRs #57 e #61) está na `feature/922-…`, sem conflito, com lint, tipos e
    testes verdes.
- [ ] **T13** · Criar migration add_release_failed_at_to_orders — R10 · AB# a criar
  - Pronto quando: `schema.prisma` tem `releaseFailedAt` (`@map("release_failed_at") @db.Timestamptz(6)`), a migration
    roda no banco local e o `prisma generate` passa.
- [ ] **T14** [P] · Levar PAYMENT_RELEASE_DAYS e MELHOR_ENVIO_WEBHOOK_SECRET ao compose e ao deploy — R23 · CA24 · AB# a criar
  - Pronto quando: a âncora `x-marketplace` do `infra/docker-compose.yml` tem as duas (`PAYMENT_RELEASE_DAYS` com padrão 7),
    o `deploy.yml` grava as duas no `.env` e o `compose-validate` passa. Commit `ci` ou `build` próprio.
- [ ] **T2** · Acrescentar ao prazo de liberação a transferência, o problema relatado e o repasse pendente — R3, R4, R8, R10, R14, R17, R25 · CA1, CA7, CA9, CA18 · AB#1529
  - Pronto quando: `order-release.spec.ts` cobre `releaseAt` (7 dias, 0 dias, nulo com problema), `canConfirmReceipt` com e
    sem transferência e com problema, `canReportProblem` em `SHIPPED`, `DELIVERED` e nos outros status,
    `isReleasePending` e `isReleaseDue` (6 e 7 dias, falha registrada, problema).
- [ ] **T1** [P] · Acrescentar a transferência por pedido ao PaymentProvider — R6, R7, R10 · CA4, CA9, CA27 · AB#1528
  - Pronto quando: Stripe e provider falso têm `createTransfer`; o `StripeClient` inclui `transfers`; os `.spec.ts`
    cobrem `source_transaction`, `transfer_group`, a chave `release-<orderId>`, a transferência reaproveitada pelo
    `transfers.list`, a falha como `PaymentProviderError` e a recusa do falso pela `FAKE_REJECTED_TRANSFER_ACCOUNT`.
- [ ] **T4** [P] · Generalizar o webhook do Melhor Envio para postagem e entrega — R1, R22 · CA1, CA2, CA23 · AB#1531
  - Pronto quando: `parseShipmentEvent` substitui o `parsePosting` no Melhor Envio, no falso e nos doubles; as datas são
    lidas no fuso de Brasília (função nova em `time-zone.ts`, com teste); `order.undelivered` e `order.cancelled` devolvem
    `null` com o log do tipo e da etiqueta; a assinatura inválida continua `InvalidShippingSignatureError`.
- [ ] **T16** [P] · Criar e-mails de carta entregue e de pagamento liberado — R3, R20 · CA1, CA4 · AB# a criar
  - Pronto quando: `order-delivered.mail.spec.ts` e `payment-released.mail.spec.ts` cobrem os assuntos decididos (L14), o
    número `#PED-…`, a data da liberação (e o e-mail sem ela, ponto em aberto 3), carta, valor, taxa, líquido e os links,
    com o HTML escapado.
- [ ] **T5** · Criar service de liberação do pagamento ao vendedor — R6–R11, R19, R20, R25, R26 · CA4, CA5, CA7–CA10, CA18, CA21, CA26 · AB#1532
  - Pronto quando: `payment-release.repository.ts` tem a trava `FOR UPDATE`, `markReleased`, `markReleaseFailed` e
    `findDueIds`; o `orders.errors.ts` tem os erros novos; `payment-release.service.spec.ts` cobre o valor e a taxa, o
    tempo-limite de 3 × `STRIPE_TIMEOUT_MS`, `COMPLETED` com `release_failed_at` nulo, o e-mail depois do commit, a
    recusa com `release_failed_at`, a conta sem `READY` e o pagamento sem `charge_id` sem chamar a Stripe, o status
    inválido, a liberação única, o `releaseDue` (vencido, falha, problema, pedido que mudou dentro da trava, erro de um
    pedido sem parar os outros) e `isReleasePending` exposto.
- [ ] **T3** · Criar service de entrega do pedido com e-mail ao comprador — R1, R3, R17 · CA1, CA2, CA19 · AB#1530
  - Pronto quando: `markDelivered` faz o update condicional `SHIPPED` → `DELIVERED`; `shipping-delivery.service.spec.ts`
    cobre a entrega, o aviso repetido, a etiqueta desconhecida, o pedido com problema relatado e o e-mail só depois do
    commit.
- [ ] **T15** · Ligar a entrega ao webhook e à simulação local — R1, R21, R22 · CA1, CA2, CA22, CA23 · AB# a criar
  - Pronto quando: `ShippingEventsService` despacha postagem e entrega; o controller responde `200` depois de gravar; o
    simulador aplica a entrega alguns segundos depois da postagem com o frete falso em desenvolvimento; o `sales.module.ts`
    monta tudo; o `/docs` descreve o `order.delivered` e os eventos ignorados; `shipping-events.service.spec.ts` passa.
- [ ] **T17** · Criar service de confirmação e relato do comprador com os campos novos do detalhe — R3, R4, R11, R12, R14–R18 · CA11, CA16–CA19 · AB# a criar
  - Pronto quando: o select do detalhe traz `stripeTransferId`, `problemReportedAt` e `releaseFailedAt`; o `OrderDetail`
    traz `canReportProblem` e `problemReportedAt`; `reportProblemSchema` recusa vazio, só espaços e 501 caracteres;
    `buyer-order-actions.service.spec.ts` cobre a confirmação (dono, `404`, chamada ao `release`, detalhe atualizado) e o
    relato (grava, `404`, `PROBLEM_ALREADY_REPORTED`, `INVALID_ORDER_STATUS`).
- [ ] **T6** · Criar endpoints POST /orders/:id/confirm-receipt e POST /orders/:id/problem — R12 · CA11 · AB#1533
  - Pronto quando: as rotas usam `authenticate`, o controller recebe o `BuyerOrderActionsService`, o `orders.module.ts`
    exporta o `paymentReleaseService`, e as duas rotas e os campos novos do `OrderDetail` aparecem no `/docs`.
- [ ] **T7** · Criar job release-payments de hora em hora — R8, R10 · CA7, CA9 · AB#1534
  - Pronto quando: `release-payments.job.ts` agenda `0 * * * *` no fuso `America/Sao_Paulo`, registra início, fim,
    duração e as contagens, e não derruba o processo no erro; está no `startJobs()`; `release-payments.job.spec.ts` passa.
- [ ] **T18** · Ajustar custódia, liquidado e Livro Razão do Dashboard financeiro — R24 · CA25 · AB# a criar
  - Pronto quando: a custódia conta `PAID`, `SHIPPED` e `DELIVERED` sem transferência; o liquidado e a "Liberação" do
    Livro Razão usam `COMPLETED` por `released_at`; o retido continua igual; `finance.service.spec.ts` e
    `tests/integration/admin-finance.spec.ts` passam. Commit próprio, e o Lucca avisado.
- [ ] **T8** · Criar testes de integração da entrega, da confirmação, do relato e da liberação — R1, R3–R12, R16–R19, R22, R26 · CA1, CA2, CA4, CA7–CA11, CA16–CA19, CA21, CA23, CA26 · AB#1535
  - Pronto quando: `sales.spec.ts` (webhook `order.delivered` e eventos ignorados), `orders-webhook.spec.ts` (confirmação
    e relato, inclusive duas confirmações simultâneas), `buyer-orders.spec.ts` (campos novos do detalhe) e `orders.spec.ts`
    (liberação pelo job contra o banco) passam, com 90% de cobertura nos arquivos alterados.

## Frontend — `apps/cromocard-frontend`

- [ ] **T19** · Atualizar a branch da CCD110 com o origin/develop — base · AB# a criar
  - Pronto quando: o merge do `origin/develop` (PR #41, notificações) está na `feature/922-…`, sem conflito, com lint,
    tipos e testes verdes.
- [ ] **T9** [P] · Acrescentar a confirmação e o relato à api, às queries, aos tipos e aos textos de pedidos — R5, R12, R14–R18 · CA11 · AB#1536
  - Pronto quando: `OrderDetail` tem `canReportProblem` e `problemReportedAt`; `orders.api.spec.ts` cobre
    `confirmReceipt` e `reportProblem`; as mutations atualizam o detalhe e invalidam as listas; `orders.schemas.ts` tem o
    `reportProblemSchema`; o typecheck passa.
- [ ] **T10** · Criar diálogo Confirmar recebimento — R5, R13, R18 · CA6, CA12, CA14, CA21 · AB#1537
  - Pronto quando: `ConfirmReceiptDialog.spec.tsx` cobre "Cancelar" sem chamada, o carregamento sem segundo clique, o
    `502` com o texto da L2 e o `422` com a mensagem da API; print em 1280 px igual ao frame `1112-9136` e sem quebra em
    375/768/1024 px.
- [ ] **T20** · Criar modal Relatar problema — R13, R15, R16 · CA15–CA17 · AB# a criar
  - Pronto quando: `ReportProblemDialog.spec.tsx` cobre o texto, o contador, "Cancelar", "Descreva o problema." com vazio
    e só espaços, o limite de 500 e o envio da descrição; o modal segue o estilo do `1112-9136` e não quebra em
    375/768/1024/1280 px.
- [ ] **T11** · Acrescentar ao detalhe do pedido a confirmação, o relato e o aviso de sucesso — R3, R4, R13, R14, R16, R18 · CA1, CA13, CA15, CA17, CA20 · AB#1538
  - Pronto quando: "Confirmar recebimento" abre o diálogo (sem a rota provisória e sem `paths.orderConfirmReceipt`); o
    aviso com "Relatar problema" aparece no Enviado e no Entregue sem problema; o status de problema relatado mostra a data;
    o toast aparece nos dois sucessos; `OrderDetailPage.spec.tsx` e `marketplace.routes.spec.ts` passam; print em 1280 px
    igual ao frame `1112-8820` (salvo o texto do link) e sem quebra em 375/768/1024 px.

## Fechamento — workspace

- [ ] **T12** · Ajustar o Figma, atualizar os ponteiros `apps/*` e marcar a spec como `Implementada` · AB#1539
  - Pronto quando: o link do `1112-8820` diz "Relatar problema" e o modal, o aviso de sucesso e o status de problema estão
    desenhados pelo Playwright (com backup da versão); os PRs dos apps estão mergeados em `develop`; o índice de
    `specs/README.md` foi atualizado; o Lucca foi avisado da mudança no Dashboard (L18).

## Cobertura

| Requisito | Tarefas |
|---|---|
| R1 | T4, T3, T15, T8 |
| ~~R2~~ | removido (L6) |
| R3 | T2, T16, T3, T17, T8, T11 |
| R4 | T2, T17, T8, T11 |
| R5 | T9, T10 |
| R6 | T1, T5, T8 |
| R7 | T1, T5 |
| R8 | T2, T5, T7, T8 |
| R9 | T5, T8 |
| R10 | T13, T2, T1, T5, T7, T8 |
| R11 | T5, T17, T8 |
| R12 | T17, T6, T8, T9 |
| R13 | T10, T20, T11, T12 |
| R14 | T2, T17, T9, T11, T12 |
| R15 | T17, T9, T20 |
| R16 | T17, T8, T9, T20, T11 |
| R17 | T2, T3, T17, T8, T9 |
| R18 | T17, T9, T10, T11 |
| R19 | T5, T8 |
| R20 | T16, T5 |
| R21 | T15 |
| R22 | T4, T15, T8 |
| R23 | T14 |
| R24 | T18 |
| R25 | T2, T5, T6 |
| R26 | T5, T8 |
