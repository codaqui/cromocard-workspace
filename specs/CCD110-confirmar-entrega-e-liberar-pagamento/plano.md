# Plano — CCD110 Confirmar Entrega e Liberar Pagamento

- **Spec:** [spec.md](spec.md), aprovada em 2026-11-29 (L1–L18 decididas)
- **Repositórios:** backend · frontend, lidos da branch `origin/feature/921-gerar-etiqueta-de-envio` dos dois apps (CCD109,
  empilhada na CCD077 e na CCD072)
- **Data:** 2026-11-22, refeito em 2026-11-29 · **Autor:** Daniel Andrade

## Solução

O Melhor Envio avisa a entrega (`order.delivered`) no webhook da CCD109 (`POST /api/v1/shipping/webhook`). Um despachante
manda o evento para a postagem (CCD109) ou para a entrega, que marca o pedido `DELIVERED` num update condicional, responde
`200` e, depois do commit, manda ao comprador o e-mail com a data da liberação. No detalhe do pedido (CCD077), o comprador
confirma o recebimento (`POST /api/v1/orders/:id/confirm-receipt`) ou relata um problema (`POST /api/v1/orders/:id/problem`).
A confirmação, o job `release-payments` (de hora em hora) e o "Liberar agora" da CCD111 chamam o `PaymentReleaseService`,
que trava o pedido, confere a conta e a cobrança, cria a transferência na Stripe (carta menos 5%) e grava `COMPLETED`, ou
grava `release_failed_at` quando a transferência falha ou não pode ser tentada. O Dashboard financeiro (CCD097) passa a
contar a custódia e o liquidado pela liberação real.

## Base e dependências

- **Branches:** `feature/922-confirmar-entrega-e-liberar-pagamento` sai de `origin/feature/921-gerar-etiqueta-de-envio`
  nos dois apps. As duas bases estão atrás do `develop`: o frontend 27 commits (PR #41, notificações) e o backend 11
  (PRs #57 e #61). O primeiro passo de cada app é o merge do `origin/develop` (T19 e T21).
- **CCD072 (Comprar):** `orders`, `payments` (`charge_id` gravado no `checkout.session.completed`), o `PaymentProvider`
  (`stripe.payment-provider.ts`, `fake.payment-provider.ts`, `PaymentProviderError`), `STRIPE_TIMEOUT_MS` e o padrão
  `ORDER_TRANSACTION_TIMEOUT_MS = STRIPE_TIMEOUT_MS * 3` de `orders.service.ts`, `runInTransaction(work, { timeout })` e
  `afterCommit` de `src/lib/transaction.ts`, `formatOrderCode`.
- **CCD077 (Visualizar Pedidos):** `GET /api/v1/orders/:id` (`buyer-orders.repository.ts`, `buyer-order.view.ts`,
  `buyer-orders.service.ts`), `orders/order-release.ts` (`releaseOf` → `{ releaseAt, canConfirmReceipt }`),
  `PAYMENT_RELEASE_DAYS` no `env.ts` e, no frontend, o `OrderDetailPage`, o `OrderDetailSummary` (`ConfirmReceipt`) e o
  `orders.timeline.ts`. Esta spec troca o link "Falar com o suporte" (R9 e CA15 da CCD077) por "Relatar problema" (R14).
- **CCD109 (Gerar Etiqueta):** o webhook (`sales/shipping-webhook.{controller,routes}.ts`, `ShippingPostingService`,
  `src/providers/shipping/shipping-webhook.ts` com HMAC-SHA256 em base64), `ShippingLabelProvider.parsePosting`,
  `local-posting-simulator.ts`, `MELHOR_ENVIO_WEBHOOK_SECRET` (opcional no `env.ts`) e o `lockForLabel` de
  `sales/shipping-labels.repository.ts`, modelo da trava.
- **CCD108:** `users.stripe_account_id` e `stripe_account_status` do vendedor. **CCD084:** `shared/platform-fee.ts`.
- **CCD111:** chama `paymentReleaseService.release` no "Liberar agora", usa `isReleasePending` no selo e a mesma trava no
  cancelamento (L16, L17). **CCD097:** `admin/finance/finance.repository.ts` (L18).
- **ADRs:** 010 e 020 (jobs em `src/jobs/`), 066 (item 4), 067, 074, 077, 080 e 081.

## Dados

| Tabela | Já no `schema.prisma`? | Migration | Observação |
|---|---|---|---|
| `orders` | sim (CCD072), sem `release_failed_at` | `add_release_failed_at_to_orders` | `releaseFailedAt DateTime? @map("release_failed_at") @db.Timestamptz(6)`, copiada do DBML (ADR-081); grava `SHIPPED` → `DELIVERED` → `COMPLETED`, `delivered_at`, `platform_fee`, `stripe_transfer_id`, `released_at`, `problem_description`, `problem_reported_at` |
| `payments` | sim (CCD072) | — | só leitura: `charge_id` |
| `users` | sim | — | só leitura: `email`, `name`, `stripe_account_id`, `stripe_account_status` |

A migration segue o padrão da `20261128120000_add_code_to_orders` (`ALTER TABLE "orders" ADD COLUMN …`). O seed não muda
(L8).

## Regras

- **Prazo e ações do detalhe** (R3, R4, R8, R10, R14, R17), funções puras em `orders/order-release.ts`:
  - `ReleasableOrder` = `{ status, deliveredAt, stripeTransferId, problemReportedAt, releaseFailedAt }`;
    `releaseAtOf(deliveredAt, days)` = `deliveredAt + days × 24 h` (L7).
  - `releaseOf(order, days)` → `{ releaseAt, canConfirmReceipt, canReportProblem }`. `releaseAt`: `DELIVERED`, com
    `deliveredAt`, sem transferência e sem problema relatado; senão `null`, porque com o problema a liberação automática
    fica suspensa (L9). `canConfirmReceipt`: `DELIVERED`, com `deliveredAt` e sem `stripeTransferId`; o problema não
    bloqueia (L9). `canReportProblem`: `SHIPPED` ou `DELIVERED`, sem `stripeTransferId` e sem `problemReportedAt`.
  - `isReleasePending(order)` = `DELIVERED`, sem `stripeTransferId`, com `releaseFailedAt` e sem `problemReportedAt`
    (R10, R17; exposto à CCD111).
  - `isReleaseDue(order, now, days)` = `DELIVERED`, sem `stripeTransferId`, sem `problemReportedAt` e
    (`now ≥ releaseAtOf` ou com `releaseFailedAt`) (R8, R10).
- **Evento do Melhor Envio** (R1, R22): `parseShipmentEvent(rawBody, signature)` substitui o `parsePosting` no
  `ShippingLabelProvider` (Melhor Envio, falso e doubles) e devolve
  `{ type: 'posted' | 'delivered', labelId, at, trackingCode? } | null`. A assinatura continua em `shipping-webhook.ts`
  (inválida → `InvalidShippingSignatureError`, `400 INVALID_SIGNATURE`). `order.posted` lê `posted_at` e `tracking`;
  `order.delivered` lê `delivered_at`. As datas do Melhor Envio (`AAAA-MM-DD HH:MM:SS`, sem fuso) passam a ser lidas no
  fuso de Brasília (`BRASILIA_TIME_ZONE`), por uma função nova de `src/shared/utils/time-zone.ts`; hoje o `postedAtOf`
  usa o fuso do servidor. Data ausente ou inválida vira a hora atual. `order.undelivered`, `order.cancelled` e outros
  eventos devolvem `null`, e `shipping-webhook.ts` registra no log o tipo e a etiqueta (L13), com o `logger` da config,
  como o `stripe.payment-provider.ts`.
- **Despachante** (R1, R22): `ShippingEventsService` (no lugar do `ShippingPostingService.receive`) tem
  `receive(rawBody, signature)`, que lê o evento e chama `apply(event)`: `posted` → `ShippingPostingService.apply` (CCD109,
  sem mudança de regra); `delivered` → `ShippingDeliveryService.apply`; `null` → nada. O controller espera o `receive` e
  só então responde `200 { received: true }` (L11).
- **Entrega** (R1, R3, R17), `sales/shipping-delivery.service.ts`: numa transação, `markDelivered(tx, { labelId,
  deliveredAt })` faz o `updateMany` condicionado a `shippingLabelId = labelId`, `status = SHIPPED` e não excluído, com
  `status: DELIVERED` e `deliveredAt` (ADR-077, como o `applyPosting`). Zero linhas = evento repetido ou etiqueta
  desconhecida: nada muda e nenhum e-mail sai (CA2). Uma linha: lê o pedido para o e-mail e agenda, com `afterCommit`,
  `void` o envio do `order-delivered.mail.ts` (L11, L14). O problema relatado não impede a entrega (L9). O log registra
  `{ labelId, applied }`.
- **Simulação local** (R21): `localPostingFor` vira `localShipmentFor(runtime, events)`: com `SHIPPING_DRIVER=fake` e
  `NODE_ENV=development`, aplica a postagem 5 s depois da compra (como hoje) e a entrega `LOCAL_DELIVERY_DELAY_MS` (5 s)
  depois da postagem, pelo `ShippingEventsService.apply`.
- **Liberação** (R6, R7, R10, R11, R19, R20, R25, R26; ADR-081), `orders/payment-release.service.ts`:
  1. `release(orderId)` abre `transaction(work, { timeout: RELEASE_TRANSACTION_TIMEOUT_MS })`, com
     `RELEASE_TRANSACTION_TIMEOUT_MS = STRIPE_TIMEOUT_MS * 3` (L16).
  2. `lockForRelease(tx, orderId)`: `SELECT id FROM orders WHERE id = … FOR UPDATE` e a leitura do pedido com a carta, o
     vendedor (`email`, `name`, `stripeAccountId`, `stripeAccountStatus`) e o pagamento (`chargeId`), no padrão do
     `lockForLabel`. Sem pedido → `OrderNotFoundError`.
  3. Fora de `DELIVERED` ou já com `stripeTransferId` → `InvalidOrderStatusError` (R11; a segunda de duas chamadas
     simultâneas cai aqui, R26).
  4. Sem `stripeAccountId` com `stripeAccountStatus = READY` → `markReleaseFailed(tx, orderId, now)` e o resultado
     `SellerAccountNotReadyError`; sem `payment.chargeId` → `markReleaseFailed` e `PaymentChargeMissingError` (R19). A
     Stripe não é chamada.
  5. `fee = platformFeeOf(toCents(itemsAmount))` e `net = toCents(itemsAmount) − fee` (`shared/platform-fee.ts`): R$
     1.750,00 → R$ 87,50 e R$ 1.662,50; R$ 10,99 → R$ 0,54 e R$ 10,45. O frete não entra.
  6. `provider.createTransfer({ orderId, amountInCents: net, destinationAccountId, sourceChargeId })`. Um
     `PaymentProviderError` → `markReleaseFailed` e o resultado é o próprio erro (R10).
  7. Com o `transferId`: `markReleased(tx, { orderId, transferId, platformFee, releasedAt: now })` grava `COMPLETED`,
     `stripeTransferId`, `platformFee`, `releasedAt` e `releaseFailedAt: null`, e agenda com `afterCommit` o
     `payment-released.mail.ts` ao vendedor (R20).
  8. A transação termina (o `release_failed_at` fica gravado) e só então o serviço lança o erro do resultado, se houver
     (ADR-081, item 7). O log registra `{ orderId, outcome }`.
  - `releaseDue()`, chamado pelo job: `findDueIds(now, days)` busca os `DELIVERED` sem `stripe_transfer_id`, sem
    `problem_reported_at`, não excluídos, com `delivered_at ≤ now − days × 24 h` ou `release_failed_at` preenchido, do
    mais antigo para o mais novo. Cada um passa pela mesma liberação, um por vez, com a condição extra de, dentro da trava,
    `isReleaseDue` continuar verdadeiro (senão é pulado sem erro). O erro de um pedido não para os outros. Devolve
    `{ released, failed, skipped }`.
- **Transferência** (R7, L15): no `StripePaymentProvider`, o `StripeClient` passa a incluir `'transfers'`. O
  `createTransfer` chama `transfers.list({ transfer_group: orderId, limit: 1 })` e devolve a que existir; senão,
  `transfers.create({ amount, currency: 'brl', destination, source_transaction, transfer_group: orderId, metadata: {
  orderId } }, { idempotencyKey: 'release-' + orderId })`. Falhas viram `PaymentProviderError` pelo `failureOf` (com o
  log). O `FakePaymentProvider` guarda as transferências por pedido (`transfers`), devolve a mesma para o mesmo pedido e
  recusa com `PaymentProviderError` a conta `FAKE_REJECTED_TRANSFER_ACCOUNT`.
- **Confirmação** (R4, R11, R12, R18): `BuyerOrderActionsService.confirmReceipt(orderId, buyerId)` confere que o pedido é
  do comprador (`findDetail` nulo → `404 ORDER_NOT_FOUND`), chama `paymentReleaseService.release(orderId)` e devolve o
  `findDetail` atualizado.
- **Relato** (R15–R17): `BuyerOrderActionsService.reportProblem(orderId, buyerId, description)` faz o `updateMany`
  condicionado a `id`, `buyerId`, `status IN (SHIPPED, DELIVERED)`, `stripeTransferId` nulo, `problemReportedAt` nulo e
  não excluído, com `problemDescription` (já sem os espaços das pontas) e `problemReportedAt = now`. Uma linha → devolve o
  `findDetail`. Zero linhas → pedido do comprador inexistente: `404`; com `problemReportedAt`: `422
  PROBLEM_ALREADY_REPORTED`; senão `422 INVALID_ORDER_STATUS`. O update espera a trava de uma liberação em andamento e
  reavalia o `WHERE` depois dela (ADR-077), então um relato que chega durante a liberação recebe `422`.
- **Dashboard** (R24, L18), em commit próprio: `custodyCents` passa a `o.status IN ('PAID', 'SHIPPED', 'DELIVERED') AND
  o.stripe_transfer_id IS NULL`; o "liquidado" passa a uma consulta nova `releasedTotals(range)` (`COMPLETED` com
  `released_at` no período); a entrada `RELEASE` do `movementsOf` passa a `o.status = 'COMPLETED'` com `o.released_at` no
  dia e `at = o.released_at`, o que vale também para o relatório diário (`dailyVolume`). O retido em garantia continua com
  o `deliveredTotals` atual (`DELIVERED` na janela de 7 dias), sem mudança (ponto em aberto 1).
- **Configuração** (R23, L4): `infra/docker-compose.yml`, âncora `x-marketplace`: `PAYMENT_RELEASE_DAYS:
  ${PAYMENT_RELEASE_DAYS:-7}` e `MELHOR_ENVIO_WEBHOOK_SECRET: ${MELHOR_ENVIO_WEBHOOK_SECRET:-}`. Como o `.env` do servidor
  é gerado pelo `deploy.yml`, ele passa a gravar `PAYMENT_RELEASE_DAYS=${{ vars.PAYMENT_RELEASE_DAYS }}` e
  `MELHOR_ENVIO_WEBHOOK_SECRET=${{ secrets.MELHOR_ENVIO_WEBHOOK_SECRET }}`; o environment `hml` do GitHub recebe
  `PAYMENT_RELEASE_DAYS=0` e o segredo (ação manual, fora do código).

## Contrato da API

Convenções do ADR-011: `/api/v1`, `{ data }`, JSON camelCase, dinheiro como string decimal, datas ISO, erros
`{ error, message, details? }` (`details` = lista de `{ field, message }`, como no `AppError`).

### `POST /api/v1/orders/:id/confirm-receipt` — R4–R7, R9–R12, R18, R19, R26

- **Acesso:** `authenticate`; só o comprador do pedido (`buyer_id` do token), como o `GET /orders/:id`.
- **Entrada:** sem corpo.
- **Sucesso:** `200` `{ "data": OrderDetail }`, o mesmo do `GET /orders/:id`, com `status: "COMPLETED"`,
  `timeline.releasedAt`, `canConfirmReceipt: false` e `canReportProblem: false`.
- **Erros:**

  | Status | `error` | Quando | Requisito |
  |---|---|---|---|
  | 400 | `VALIDATION_ERROR` | `:id` não é UUID | ADR-011 |
  | 401 | `UNAUTHORIZED` | sem token | R12 |
  | 404 | `ORDER_NOT_FOUND` | pedido inexistente, excluído ou de outro comprador | R12 |
  | 422 | `INVALID_ORDER_STATUS` | pedido fora de `DELIVERED` ou já com transferência (inclusive `CANCELED`, `COMPLETED`, `SHIPPED` e a segunda de duas confirmações simultâneas) | R9, R11, R26 |
  | 422 | `STRIPE_ACCOUNT_NOT_READY` | conta conectada do vendedor sem `READY`; grava `release_failed_at` | R19 |
  | 422 | `PAYMENT_CHARGE_MISSING` | pagamento sem `charge_id`; grava `release_failed_at` | R19 |
  | 502 | `PAYMENT_PROVIDER_ERROR` | a Stripe recusou ou não respondeu; o pedido continua `DELIVERED`, com `release_failed_at` | R10 |

### `POST /api/v1/orders/:id/problem` — R12, R14–R17

- **Acesso:** `authenticate`; só o comprador do pedido.
- **Entrada:**

  ```json
  { "description": "A carta chegou com a borda dobrada." }
  ```

  `description`: texto, sem os espaços das pontas, de 1 a 500 caracteres.
- **Sucesso:** `200` `{ "data": OrderDetail }`, com `problemReportedAt` preenchido e `canReportProblem: false`.
- **Erros:**

  | Status | `error` | Quando | Requisito |
  |---|---|---|---|
  | 400 | `VALIDATION_ERROR` | `description` ausente, vazia, só com espaços ou com mais de 500 caracteres (`details` no campo `description`, mensagem "Descreva o problema." quando vazia) | R15, R17 |
  | 401 | `UNAUTHORIZED` | sem token | R12 |
  | 404 | `ORDER_NOT_FOUND` | pedido inexistente, excluído ou de outro comprador | R12 |
  | 422 | `PROBLEM_ALREADY_REPORTED` | o pedido já tem `problem_reported_at` | R17 |
  | 422 | `INVALID_ORDER_STATUS` | pedido fora de `SHIPPED` e `DELIVERED`, ou já com transferência | R17 |

### `GET /api/v1/orders/:id` (CCD077) — R3, R4, R14, R16, R17

- Mesmo contrato da CCD077, com dois campos novos e as regras novas de `releaseOf`:

  ```ts
  OrderDetail = { /* campos da CCD077 */
    releaseAt: string | null;          // nulo com problema relatado (liberação automática suspensa)
    canConfirmReceipt: boolean;        // DELIVERED sem transferência, mesmo com problema relatado
    canReportProblem: boolean;         // novo: SHIPPED ou DELIVERED, sem transferência e sem problema relatado
    problemReportedAt: string | null;  // novo: data do relato
  }
  ```

  A descrição do problema não volta para o comprador (nenhum requisito a mostra).

### `POST /api/v1/shipping/webhook` (CCD109) — R1, R21, R22

- **Acesso:** público, com `X-ME-Signature` (HMAC-SHA256 em base64 do corpo cru com `MELHOR_ENVIO_WEBHOOK_SECRET`).
- **Entrada:** o evento do Melhor Envio. `order.delivered` (`data.id` = id da etiqueta, `data.delivered_at`) passa a
  marcar a entrega; `order.posted` continua da CCD109; `order.undelivered`, `order.cancelled` e outros são ignorados com
  log.
- **Sucesso:** `200` `{ "received": true }`, depois de gravar.
- **Erros:** `400 INVALID_SIGNATURE` (assinatura ausente ou inválida) — R1.

### Mensagens dos erros novos (`orders.errors.ts`)

| Classe | Status e `error` | Mensagem proposta (aparece no diálogo nos `422`, L2) |
|---|---|---|
| `InvalidOrderStatusError(message)` | `422 INVALID_ORDER_STATUS` | confirmar: "Este pedido não pode mais ser confirmado."; relatar: "Não é possível relatar problema neste pedido." |
| `ProblemAlreadyReportedError` | `422 PROBLEM_ALREADY_REPORTED` | "O problema deste pedido já foi relatado." |
| `SellerAccountNotReadyError` | `422 STRIPE_ACCOUNT_NOT_READY` | "A conta de recebimento do vendedor ainda não está pronta. O valor fica retido e é liberado assim que ela estiver." |
| `PaymentChargeMissingError` | `422 PAYMENT_CHARGE_MISSING` | "Não encontramos a cobrança deste pedido. O valor fica retido até o suporte analisar." |

O `502` reaproveita o `PaymentProviderError` (`502 PAYMENT_PROVIDER_ERROR`); no diálogo, o frontend mostra o texto
decidido na L2, e não a mensagem da API.

## Backend — `apps/cromocard-backend`

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `database/schema.prisma` · `database/migrations/<data>_add_release_failed_at_to_orders/migration.sql` | coluna `release_failed_at` | R10 |
| `infra/docker-compose.yml` · `.github/workflows/deploy.yml` | `PAYMENT_RELEASE_DAYS` e `MELHOR_ENVIO_WEBHOOK_SECRET` na âncora `x-marketplace` e no `.env` gerado | R23 |
| `src/shared/utils/time-zone.ts` (+ `.spec.ts`) | ler `AAAA-MM-DD HH:MM:SS` no fuso de Brasília | R1 |
| `src/providers/shipping/shipping.provider.ts` | `ShipmentEvent` e `parseShipmentEvent` no lugar de `ShipmentPosting` e `parsePosting` | R1, R22 |
| `src/providers/shipping/shipping-webhook.ts` (+ `.spec.ts`) | `order.posted` e `order.delivered`, datas no fuso de Brasília, log dos eventos ignorados | R1, R22 |
| `src/providers/shipping/melhor-envio.shipping-provider.ts` · `fake.shipping-provider.ts` (+ `.spec.ts`, `melhor-envio.labels.spec.ts`) | `parseShipmentEvent` | R1 |
| `src/providers/payment/payment.provider.ts` | `CreateTransferInput` (`orderId`, `amountInCents`, `destinationAccountId`, `sourceChargeId`) e `createTransfer` → `{ transferId }` | R6, R7 |
| `src/providers/payment/stripe.payment-provider.ts` (+ `.spec.ts`) | `'transfers'` no `StripeClient`; `transfers.list` e `transfers.create` com a chave `release-<orderId>` | R7, R10 |
| `src/providers/payment/fake.payment-provider.ts` (+ `.spec.ts`) | transferências por pedido e recusa pela `FAKE_REJECTED_TRANSFER_ACCOUNT` | R6, R10 |
| `src/providers/mail/templates/order-delivered.mail.ts` (+ `.spec.ts`) | e-mail ao comprador, no padrão do `order-shipped.mail.ts` | R3 |
| `src/providers/mail/templates/payment-released.mail.ts` (+ `.spec.ts`) | e-mail ao vendedor, com carta, valor, taxa, líquido e link | R20 |
| `src/domains/marketplace/orders/order-release.ts` (+ `.spec.ts`) | `ReleasableOrder` com `stripeTransferId`, `problemReportedAt` e `releaseFailedAt`; `releaseOf` com `canReportProblem`; `isReleasePending`; `isReleaseDue` | R3, R4, R8, R10, R14, R17, R25 |
| `src/domains/marketplace/orders/orders.errors.ts` | `InvalidOrderStatusError`, `ProblemAlreadyReportedError`, `SellerAccountNotReadyError`, `PaymentChargeMissingError` | R11, R17, R19 |
| `src/domains/marketplace/orders/payment-release.repository.ts` | `lockForRelease`, `markReleased`, `markReleaseFailed`, `findDueIds` | R6, R8, R10, R19, R26 |
| `src/domains/marketplace/orders/payment-release.service.ts` (+ `.spec.ts`, `payment-release.doubles.ts`) | `release`, `releaseDue` e a reexportação de `isReleasePending` | R6–R11, R19, R20, R25, R26 |
| `src/domains/marketplace/orders/buyer-orders.repository.ts` · `buyer-order.view.ts` · `buyer-orders.doubles.ts` | `stripeTransferId`, `problemReportedAt` e `releaseFailedAt` no select; `reportProblem` condicional; `canReportProblem` e `problemReportedAt` no `OrderDetail` | R3, R4, R14, R16, R17 |
| `src/domains/marketplace/orders/buyer-order-actions.service.ts` (+ `.spec.ts`) | `confirmReceipt` e `reportProblem` | R4, R11, R12, R15–R18 |
| `src/domains/marketplace/orders/orders.validator.ts` | `reportProblemSchema` (`description` com `trim`, 1 a 500, "Descreva o problema.") | R15, R17 |
| `src/domains/marketplace/orders/orders.controller.ts` · `orders.routes.ts` | `confirmReceipt` e `reportProblem` (`OrdersController(service, cancellation, buyerOrders, actions)`), rotas `POST /:id/confirm-receipt` e `POST /:id/problem` com `authenticate` | R12 |
| `src/domains/marketplace/orders/orders.swagger.ts` · `buyer-orders.swagger.ts` | as duas rotas e os campos novos do `OrderDetail` | R12, R14, R16 |
| `src/domains/marketplace/orders/orders.module.ts` | monta e exporta `paymentReleaseService` (job e CCD111) e o `BuyerOrderActionsService` | R25 |
| `src/domains/marketplace/sales/shipping-labels.repository.ts` · `shipping-labels.doubles.ts` | `markDelivered` condicional e a leitura do pedido para o e-mail | R1, R3 |
| `src/domains/marketplace/sales/shipping-delivery.service.ts` (+ `.spec.ts`) | entrega e e-mail depois do commit | R1, R3, R17 |
| `src/domains/marketplace/sales/shipping-events.service.ts` (+ `.spec.ts`) · `shipping-posting.service.ts` | despachante; a postagem fica só com o `apply` | R1, R22 |
| `src/domains/marketplace/sales/shipping-webhook.controller.ts` · `local-posting-simulator.ts` · `sales.module.ts` · `sales.swagger.ts` | controller com o despachante, entrega simulada, montagem e documentação do webhook | R1, R21, R22 |
| `src/jobs/release-payments.job.ts` (+ `.spec.ts`) · `src/jobs/index.ts` | `RELEASE_PAYMENTS_SCHEDULE = '0 * * * *'`, `scheduleReleasePayments(releaser, logger, scheduleTask)` e o registro no `startJobs()` | R8, R10 |
| `src/domains/admin/finance/finance.repository.ts` · `finance.service.ts` (+ `finance.service.spec.ts`) | custódia, `releasedTotals` e a entrada `RELEASE` | R24 |
| `tests/integration/marketplace/{orders,buyer-orders,orders-webhook,sales}.spec.ts` · `tests/integration/admin-finance.spec.ts` | integração | R1, R3–R12, R16–R19, R22, R24, R26 |

`src/routes.ts` e `src/app.ts` não mudam: os módulos `orders` e `shippingWebhook` e o corpo cru do webhook já existem.

## Frontend — `apps/cromocard-frontend`

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `src/features/marketplace/orders/orders.types.ts` | `canReportProblem` e `problemReportedAt` no `OrderDetail` | R14, R16 |
| `src/features/marketplace/orders/orders.api.ts` (+ `.api.spec.ts`) | `confirmReceipt(orderId)` → `api.post<OrderDetail>('/orders/:id/confirm-receipt')` e `reportProblem(orderId, description)` → `api.post<OrderDetail>('/orders/:id/problem', { description })` | R12 |
| `src/features/marketplace/orders/orders.queries.ts` | `useConfirmReceipt(orderId)` e `useReportProblem(orderId)`, que gravam o `OrderDetail` devolvido em `ordersKeys.detail(id)` e invalidam `ordersKeys.detail(id)` e `ordersKeys.lists()` | R18 |
| `src/features/marketplace/orders/orders.labels.ts` · `orders.schemas.ts` (novo) | textos do diálogo, do modal, do aviso, do erro `502` e do status de problema relatado; `reportProblemSchema` (sem os espaços das pontas, 1 a 500, "Descreva o problema."); `talkToSupport` sai e entra `reportProblem: 'Relatar problema'` | R5, R14–R18 |
| `components/ConfirmReceiptDialog/` (+ `.spec.tsx`) | frame `1112-9136` com o `ConfirmDialog`: título, texto com "Depois disso não é possível pedir reembolso pela CromoCard.", "Cancelar" e "Confirmar recebimento" em carregamento e sem segundo clique; erro dentro do diálogo (`502` → texto da L2; `422` → mensagem da API) | R5, R13, R18 |
| `components/ReportProblemDialog/` (+ `.spec.tsx`) | modal sem frame, no estilo do `1112-9136`, com `OverlayDialog`, `Textarea` com contador, `FormError` e o schema próprio (o `requireReason` do `ConfirmDialog` exige 3 caracteres e fala em "motivo") | R13, R15, R16 |
| `components/OrderDetailSummary/OrderDetailSummary.tsx` | o `ButtonLink` de `ConfirmReceipt` vira `Button` que abre o `ConfirmReceiptDialog`; o aviso com o link "Relatar problema" (botão com aparência de link, que abre o `ReportProblemDialog`) aparece com `canReportProblem`, também no pedido Enviado | R4, R5, R14 |
| `hooks/useOrderReceiptActions.ts` (novo) | estado dos dois diálogos, das mutations e do aviso (toast) | R18, R16 |
| `pages/OrderDetailPage/OrderDetailPage.tsx` (+ `.spec.tsx`) | status "Problema relatado. O pagamento fica retido até o suporte analisar." com a data do relato (`formatOrderDateTime`) quando há `problemReportedAt` em pedido não concluído; o `Toast` de sucesso ("Recebimento confirmado. O valor foi liberado ao vendedor." e "Problema relatado. O pagamento fica retido até o suporte analisar.") | R13, R16, R18 |
| `src/features/marketplace/marketplace.routes.ts` (+ `.spec.ts`) · `src/routes/paths.ts` | sai o `underConstructionRoute` da CCD110 e `paths.orderConfirmReceipt` (e o tipo dele em `orderPathFor`) | R4 |

- **Componentes reaproveitados:** `ConfirmDialog`, `OverlayDialog`, `Button`, `Textarea`, `FormError`, `Toast`. A etapa
  "Concluído" da linha do tempo já existe (`orders.timeline.ts`): com `releaseAt` nulo ela fica sem a frase da data.
- O frame `1112-8820` só muda no texto do link; o modal, o aviso e o status de problema seguem o estilo da tela até o
  desenho (Telas da spec).

## Testes

| Critério | O que o teste verifica | Onde |
|---|---|---|
| CA1 | `order.delivered` assinado → `200`, `DELIVERED` com `delivered_at` no fuso de Brasília, e-mail com `#PED-…`, data e link; data da liberação 7 dias depois e no mesmo dia com 0 | `shipping-webhook.spec.ts` · `shipping-delivery.service.spec.ts` · `order-delivered.mail.spec.ts` · `order-release.spec.ts` · `sales.spec.ts` · `OrderDetailPage.spec.tsx` |
| CA2 | assinatura inválida → `400` sem mudança; o mesmo aviso duas vezes muda uma vez e manda um e-mail; etiqueta desconhecida → `200` | `shipping-webhook.spec.ts` · `shipping-delivery.service.spec.ts` · `sales.spec.ts` |
| CA4 | transferência de R$ 1.662,50 com `source_transaction`, `transfer_group` e a chave; `COMPLETED` com taxa, id e data; e-mail ao vendedor com os valores e o link | `payment-release.service.spec.ts` · `stripe.payment-provider.spec.ts` · `payment-released.mail.spec.ts` · `orders-webhook.spec.ts` |
| CA5 | R$ 10,99 → taxa R$ 0,54 e líquido R$ 10,45 | `platform-fee.spec.ts` · `payment-release.service.spec.ts` |
| CA6 | "Cancelar" no diálogo não chama a API | `ConfirmReceiptDialog.spec.tsx` |
| CA7 | 7 dias sem confirmação liberam; 6 dias não; com problema relatado, não | `order-release.spec.ts` · `payment-release.service.spec.ts` · `release-payments.job.spec.ts` · `orders.spec.ts` |
| CA8 | pedido cancelado não é liberado e a confirmação responde `422` | `payment-release.service.spec.ts` · `orders-webhook.spec.ts` |
| CA9 | recusa → `DELIVERED` com `release_failed_at` e pendente; nova execução libera e zera a coluna | `payment-release.service.spec.ts` · `fake.payment-provider.spec.ts` · `orders.spec.ts` |
| CA10 | `SHIPPED` e `COMPLETED` → `422` sem transferência | `payment-release.service.spec.ts` · `orders-webhook.spec.ts` |
| CA11 | `401` sem token; `404` para outro cliente nas duas rotas; o sucesso devolve o `OrderDetail` | `orders-webhook.spec.ts` |
| CA12 | botão em carregamento e sem segundo clique; `502` com o texto da L2; `422` com a mensagem da API | `ConfirmReceiptDialog.spec.tsx` |
| CA13, CA14 | print em 1280 px igual aos frames `1112-8820` e `1112-9136`, sem quebra em 375/768/1024 px | navegador (Fases 6 e 7 da `/cromocard-desenvolver`) |
| CA15 | o link aparece no Enviado e no Entregue sem problema; abre o modal com o texto, o campo, o contador e os botões; "Cancelar" não grava | `OrderDetailPage.spec.tsx` · `ReportProblemDialog.spec.tsx` |
| CA16 | vazio ou só espaços → "Descreva o problema." sem chamar a API; a API responde `400` a vazio e a 501 caracteres | `ReportProblemDialog.spec.tsx` · `orders-webhook.spec.ts` |
| CA17 | relato grava descrição e data, devolve o detalhe, mostra o aviso e o status com a data, esconde o link, sem e-mail | `buyer-order-actions.service.spec.ts` · `orders-webhook.spec.ts` · `OrderDetailPage.spec.tsx` |
| CA18 | relato repetido → `422 PROBLEM_ALREADY_REPORTED`; o job não libera; a confirmação libera; `isReleasePending` falso | `buyer-order-actions.service.spec.ts` · `order-release.spec.ts` · `payment-release.service.spec.ts` · `orders-webhook.spec.ts` |
| CA19 | `order.delivered` depois do relato marca `DELIVERED` e o job não libera; relato em `PAID`, `COMPLETED` e `CANCELED` → `422 INVALID_ORDER_STATUS` | `shipping-delivery.service.spec.ts` · `buyer-order-actions.service.spec.ts` · `orders-webhook.spec.ts` |
| CA20 | `200` fecha o diálogo, mostra o aviso e recarrega o detalhe Concluído | `OrderDetailPage.spec.tsx` |
| CA21 | conta sem `READY` ou pagamento sem `charge_id` → Stripe não chamada, `release_failed_at`, `422` com a mensagem; o job libera quando a conta fica pronta | `payment-release.service.spec.ts` · `orders-webhook.spec.ts` · `ConfirmReceiptDialog.spec.tsx` |
| CA22 | com o frete falso em desenvolvimento, a entrega simulada vem depois da postagem simulada | `shipping-events.service.spec.ts` (para onde vão os testes do simulador, hoje em `shipping-posting.service.spec.ts`) · conferência manual no Ethereal |
| CA23 | `order.undelivered` e `order.cancelled` → `200`, sem mudança, com o log do tipo e da etiqueta | `shipping-webhook.spec.ts` · `sales.spec.ts` |
| CA24 | `docker compose config` com e sem `PAYMENT_RELEASE_DAYS` | workflow `compose-validate.yml` · conferência no `infra/` |
| CA25 | custódia com `DELIVERED` e sem `COMPLETED`; liquidado e Livro Razão por `released_at` | `finance.service.spec.ts` · `tests/integration/admin-finance.spec.ts` |
| CA26 | duas liberações simultâneas → uma transferência; a segunda `422` ou pulada no job | `payment-release.service.spec.ts` · `orders-webhook.spec.ts` |
| CA27 | transferência já existente no `transfer_group` é reaproveitada | `stripe.payment-provider.spec.ts` · `fake.payment-provider.spec.ts` |

## Decisões técnicas

- **Entrega no domínio `sales`**, ao lado da postagem da CCD109, porque é o mesmo webhook e a mesma tabela de etiquetas; a
  liberação fica em `orders`, junto do pedido do comprador, com repositório próprio (`payment-release.repository.ts`), e
  o `orders.module.ts` exporta o `paymentReleaseService` para o job e para a CCD111 (L17).
- **Entrega sem trava**, só com o update condicional (ADR-077): ela não chama provider pago. A liberação usa a trava
  (ADR-081, item 7) porque chama a Stripe.
- **Falha gravada antes do erro:** a liberação pega a falha dentro da transação, grava `release_failed_at`, deixa a
  transação terminar e só então lança o erro, porque lançar dentro dela desfaria a gravação (ADR-081, item 7).
- **`INVALID_ORDER_STATUS` próprio em `orders.errors.ts`:** o de `sales.errors.ts` fala em "aguardando envio".
  `STRIPE_ACCOUNT_NOT_READY` ganha classe própria pelo mesmo motivo: o de `connected-accounts.errors.ts` fala com o
  vendedor ("Conecte sua conta…").
- **Log dos eventos ignorados no provider** (`shipping-webhook.ts`), para o `parseShipmentEvent` continuar devolvendo
  `ShipmentEvent | null` e o despachante não precisar de um terceiro tipo.
- **Fuso do Melhor Envio:** a leitura no fuso de Brasília corrige também a data da postagem da CCD109 (R21 de lá).
- **Modal do relato fora do `ConfirmDialog`:** o campo obrigatório do `ConfirmDialog` usa o `reasonSchema` (mínimo de 3
  caracteres, "O motivo…"), que contraria a L9 ("obrigatório, não aceita só espaços").
- **Mutations com o `OrderDetail` devolvido:** como o sucesso devolve o detalhe (L10), a query do detalhe é atualizada na
  hora e invalidada para o refetch, e a lista "Meus pedidos" é invalidada.

## Pontos decididos depois do plano

Os sete pontos abaixo ficaram em aberto na primeira versão do plano e foram decididos como propostos (Daniel, 29/11/2026; L19 da spec).

1. **Retido em garantia da CCD097** (R4 e L1 de lá): continua `DELIVERED` nos últimos 7 dias fixos (`GUARANTEE_DAYS`),
   agora dentro da custódia e sem usar `PAYMENT_RELEASE_DAYS`. A L18 não mexe nele; o plano mantém.
2. **Etapa "Concluído" com problema relatado:** `releaseAt` volta nulo (a liberação automática está suspensa, L9), e a
   etapa fica sem "O valor é liberado ao vendedor em…". Não há texto decidido para esse caso.
3. **E-mail de entrega de um pedido com problema relatado** (relatado quando estava Enviado): sem `releaseAt`, o e-mail
   sai sem a linha da data da liberação.
4. **Data do relato no status:** formato e posição não decididos; o plano usa o `formatOrderDateTime` do detalhe.
5. **Textos das mensagens dos `422`** (tabela acima): propostos; o diálogo mostra a mensagem da API (L2).
6. **Aviso depois do relato:** com `canReportProblem` falso, o plano esconde o aviso inteiro, não só o link.
7. **Nome do erro sem a cobrança:** a L8 diz "o equivalente"; o plano usa `PAYMENT_CHARGE_MISSING`.
