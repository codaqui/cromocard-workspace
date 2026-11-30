# Plano — CCD111 Gerenciar Pedidos e Pagamentos

- **Spec:** [spec.md](spec.md), aprovada em 2026-11-29 (L1–L21 decididas)
- **Repositórios:** backend · frontend, lidos da branch `origin/feature/921-gerar-etiqueta-de-envio` dos dois apps (CCD109,
  sobre a CCD077 e a CCD072) e do `origin/develop` (padrão do BackOffice); contrato da liberação lido do
  [plano da CCD110](../CCD110-confirmar-entrega-e-liberar-pagamento/plano.md)
- **Data:** 2026-11-22, refeito em 2026-11-29 · **Autor:** Daniel Andrade

## Solução

"Pedidos e pagamentos" (`/backoffice/orders`, entre Catálogo e Comunidades) mostra os 4 totais
(`GET /api/v1/admin/orders/summary`) e a lista paginada, com abas, busca e período (`GET /api/v1/admin/orders`). "Ver" abre o
painel lateral (`GET /api/v1/admin/orders/:id`). "Cancelar e reembolsar" (`POST /:id/cancel`) trava o pedido, cancela a
etiqueta no Melhor Envio quando o pedido está Enviado e ela ainda pode ser cancelada, reembolsa o total pela Stripe, grava
`CANCELED` e `REFUNDED`, devolve a unidade ao estoque quando cabe, grava `audit_logs` e, depois do commit, avisa as duas
partes. "Liberar agora" (`POST /:id/release`) chama o `PaymentReleaseService` da CCD110, que trava, transfere e grava
`COMPLETED`, com a auditoria na mesma transação.

## Base e dependências

- **Branches (L14):** `feature/923-gerenciar-pedidos-e-pagamentos` sai de `feature/922-confirmar-entrega-e-liberar-pagamento`
  nos dois apps, que sai da `feature/921-gerar-etiqueta-de-envio`. A 921 está atrás do `develop` nos dois apps (frontend 27
  commits, PR #41; backend 11, PRs #57 e #61); a CCD110 faz o merge do `origin/develop` nas tarefas T19 e T21 dela. Se a
  922 ainda não tiver o `develop` quando esta spec começar, o primeiro passo de cada app é o merge (T13 e T18).
- **CCD110 (código ainda não escrito; o plano dela é o contrato):**
  - migration `add_release_failed_at_to_orders` (`orders.release_failed_at`, ADR-081) — T13 de lá;
  - `orders/order-release.ts`: `releaseAtOf(deliveredAt, days)`, `releaseOf(order, days)` (com `releaseAt` nulo quando há
    problema relatado) e `isReleasePending(order)` = `DELIVERED`, sem `stripeTransferId`, com `releaseFailedAt` e sem
    `problemReportedAt` — T2 de lá;
  - `PaymentProvider.createTransfer` (Stripe com `'transfers'`, falso com recusa) — T1 de lá;
  - `orders/payment-release.service.ts`: `release(orderId)` com a trava (`lockForRelease`), `RELEASE_TRANSACTION_TIMEOUT_MS =
    STRIPE_TIMEOUT_MS * 3`, a conferência da conta e da cobrança, `release_failed_at`, `COMPLETED` e o e-mail
    `payment-released.mail.ts` ao vendedor, exportado pelo `orders.module.ts` como `paymentReleaseService` — T5 de lá;
  - `orders/orders.errors.ts`: `InvalidOrderStatusError(message)` (`422 INVALID_ORDER_STATUS`, com a mensagem por chamada),
    `SellerAccountNotReadyError` (`422 STRIPE_ACCOUNT_NOT_READY`) e `PaymentChargeMissingError` (`422
    PAYMENT_CHARGE_MISSING`) — T5 de lá;
  - `finance.repository.ts` com a custódia nova (`PAID`, `SHIPPED`, `DELIVERED` e `stripe_transfer_id` nulo) — T18 de lá.
- **CCD109:** `isShipmentLate`, `shipByOf` e `SHIPPING_DEADLINE_DAYS` (`orders/order-deadlines.ts`), o `ShippingLabelProvider`
  e o `MelhorEnvioLabels` (`/orders/{id}` já é lido para o rastreio), `ShippingProviderError` (`502 SHIPPING_PROVIDER_ERROR`)
  e o modelo da trava `lockForLabel` (`sales/shipping-labels.repository.ts`).
- **CCD072:** `orders.code` e `formatOrderCode` (`orders/order-code.ts`, ADR-076), `RESERVATION_MINUTES` (`orders.service.ts`),
  `PaymentProviderError` (`502 PAYMENT_PROVIDER_ERROR`), `STRIPE_TIMEOUT_MS` (`payment.factory.ts`), `runInTransaction` e
  `afterCommit` (`src/lib/transaction.ts`), `ListingPurchaseService.release(tx, listingId)` (devolve a unidade).
- **CCD077:** `PAYMENT_RELEASE_DAYS` (`env.ts`) e, no frontend, `orderStatusLabels`, `OrderStatusBadge`, `orderCodeOf`,
  `formatMoney`, `formatOrderDate`, `formatOrderDateTime`, `initialsOf`, `sellerHandleOf` e `OrderTimeline`.
- **CCD084:** `shared/platform-fee.ts` (`platformFeeOf`, `toCents`, `fromCents`, `calculatePlatformFee`).
- **CCD065:** `auditLogService.record(input, tx)` e as listas fechadas de ações (backend e frontend).
- **BackOffice no `develop`:** o domínio `src/domains/admin/finance/` (módulo com `basePath`, `router.use(authenticate,
  authorize('ADMIN'))`, registro em `sharedModules` de `src/routes.ts`) e, no frontend, `src/features/admin/` com
  `admin.routes.ts`, `app/layouts/AdminLayout/adminMenu.ts`, `audit-logs/`.

## Dados

| Tabela | Já no `schema.prisma`? | Migration | Observação |
|---|---|---|---|
| `orders` | sim (CCD072), `release_failed_at` com a CCD110 | — | lê `code`, valores, datas, `problem_description`, `problem_reported_at`, `release_failed_at`; o cancelamento grava `CANCELED` e `cancel_reason`; a liberação grava pela CCD110 |
| `payments` | sim | — | lê `charge_id` e `value`; o cancelamento grava `REFUNDED` e `refunded_at` |
| `listings` | sim | — | `available_quantity + 1` pelo `ListingPurchaseService.release` (L9) |
| `users` · `cards` · `albums` · `categories` · `card_conditions` | sim | — | comprador, vendedor (`stripe_account_status`), carta, "<categoria> • <álbum> • <condição>" (L6) |
| `audit_logs` | sim | — | `ORDER_REFUNDED` e `ORDER_PAYMENT_RELEASED`, `entity_type: 'ORDER'`; sem IP (L19) |

Nenhuma coluna nova (L5, L9, L13). A categoria da linha da carta é a do álbum (`albums.category_id`); para a carta avulsa
(`cards.album_id` nulo), a da carta (`cards.category_id`).

## Regras

- **Totais** (R3, R17; L1), `summary(now, releaseDays)` numa consulta com `FILTER`, sem os filtros da lista:
  - `custody`: pagamento `APPROVED`, pedido `PAID`, `SHIPPED` ou `DELIVERED` e `stripe_transfer_id` nulo (o mesmo `WHERE` da
    custódia do Dashboard depois da CCD110) → soma de `payments.value` (carta e frete) e quantidade;
  - `toReleaseIn7Days`: `DELIVERED`, `stripe_transfer_id` e `problem_reported_at` nulos e `delivered_at + releaseDays dias ≤
    now + 7 dias` → soma do líquido por pedido (centavos da carta menos `centavos × 5 / 100` em inteiro, a mesma conta do
    `platformFeeOf`) e quantidade;
  - `releasedThisMonth`: `COMPLETED` com `released_at ≥ startOfMonthIn(now, BRASILIA_TIME_ZONE)` → soma de `items_amount −
    platform_fee` e quantidade;
  - `pendingTransfers`: a forma SQL do `isReleasePending` (`DELIVERED`, `stripe_transfer_id` nulo, `release_failed_at`
    preenchido, `problem_reported_at` nulo) → quantidade.
- **Lista** (R4, R6, R15; L2, L11, L12):
  - `tab` = `ALL` (padrão), um `order_status` ou `PROBLEM_REPORTED` (= `problem_reported_at` preenchido e status `SHIPPED`
    ou `DELIVERED`); `ALL` não filtra status;
  - `period` = `7`, `30` (padrão), `90` ou `all`: `created_at ≥ daysBefore(now, n)`; `all` não filtra;
  - `q` (sem os espaços das pontas): `orderSearchOf(q)` reconhece o número (`/^#?(PED-)?0*(\d{1,9})$/i` → `code`) e sempre
    procura o texto, sem diferenciar maiúsculas, em `username` e `name` do comprador e do vendedor (contém, `mode:
    'insensitive'`); o pedido entra se casar o número **ou** o texto. "PED-99999" não casa nada (CA9);
  - `created_at desc`, `id desc` no desempate; 8 por página (`pageSize` padrão 8, máximo 100);
  - `counts` com os mesmos filtros de período e busca, uma contagem por aba (`groupBy` de status e uma contagem de
    `PROBLEM_REPORTED`); `meta.total` = `counts[tab]`, como na CCD077.
- **Selos e linha de apoio** (R5, R16, R17; L4), funções puras em `admin-orders.status-detail.ts`:
  - `late` = `isShipmentLate(order, now)`; `releasePending` = `isReleasePending(order)`; `problemReported` =
    `problemReportedAt` preenchido e status `SHIPPED` ou `DELIVERED` (o relato num pedido encerrado é histórico e não ganha
    selo, L13);
  - `statusDetail`: `AWAITING_PAYMENT` → `RESERVED_UNTIL` (`createdAt + RESERVATION_MINUTES`); `PAID` atrasado →
    `NO_LABEL_FOR` (`days` = dias inteiros desde `paidAt`); `PAID` no prazo → `SHIP_BY` (`shipByOf(paidAt)`); `SHIPPED` →
    `SHIPPED_VIA` (`shippingMethod`); `DELIVERED` com `releasePending` → `TRANSFER_FAILED`; `DELIVERED` com `releaseAt` →
    `RELEASES_ON`; `DELIVERED` com problema relatado (`releaseAt` nulo) → `null`; `COMPLETED` → `RELEASED_ON`
    (`releasedAt`); `CANCELED` com pagamento `REFUNDED` → `REFUNDED`; outro `CANCELED` → `null`.
- **Detalhe** (R7, R17, R18; L5, L6, L21): `timeline` com `paidAt`, `shippedAt`, `deliveredAt`, `releaseAt` (do
  `releaseOf` da CCD110), `releasedAt` e `canceledAt` (= `payments.refunded_at`); `releaseDays` = `PAYMENT_RELEASE_DAYS`;
  `payment.platformFee` e `sellerNetAmount` = os gravados no `COMPLETED`, senão a prévia de `calculatePlatformFee(items)`;
  `payment.chargeId` = `payments.charge_id`; `payment.transferId` = `stripe_transfer_id`; `problem` em qualquer status
  (histórico); `seller.stripeAccountReady` = `stripe_account_status = READY`; `actions.canCancel` = `PAID`, `SHIPPED` ou
  `DELIVERED`; `actions.canRelease` = `DELIVERED` (mesmo com problema relatado ou conta não pronta, L10, L13).
- **Cancelar e reembolsar** (R8–R10, R19, R20, R22; L9, L13, L15–L18), `AdminOrderCancellationService.cancel(orderId,
  adminId, reason)`, numa transação com `timeout: CANCEL_TRANSACTION_TIMEOUT_MS` (= `STRIPE_TIMEOUT_MS * 3`, L15):
  1. `lockForCancel(tx, orderId)`: `SELECT id FROM orders WHERE id = … AND deleted_at IS NULL FOR UPDATE` e a leitura do
     pedido com a carta, o comprador, o vendedor, o anúncio e o pagamento, no padrão do `lockForLabel`. Sem pedido →
     `404 ORDER_NOT_FOUND`.
  2. `COMPLETED` ou `CANCELED` → `422 ORDER_ALREADY_CLOSED` (a segunda de duas chamadas simultâneas cai aqui, R20);
     `AWAITING_PAYMENT` → `InvalidOrderStatusError('Só pedidos pagos, enviados ou entregues podem ser cancelados.')`; sem
     `payment.chargeId` → `PaymentChargeMissingError` (CCD110, L8 de lá).
  3. **Etiqueta** (só `SHIPPED`): `shipping.cancelLabel(shippingLabelId)` → `CANCELED` (devolve o estoque) ou
     `NOT_CANCELLABLE` (já postada: não devolve). `ShippingProviderError` sobe como `502 SHIPPING_PROVIDER_ERROR` e a
     transação desfaz. `PAID` devolve o estoque; `DELIVERED` não.
  4. **Reembolso:** `payments.refund({ orderId, chargeId, amountInCents: toCents(totalAmount) })` → `{ refundId }`.
     `PaymentProviderError` sobe como `502 PAYMENT_PROVIDER_ERROR` e a transação desfaz (CA11).
  5. **Gravação:** `markCanceled(tx, { orderId, reason, refundedAt: now })` (pedido `CANCELED` com `cancel_reason`;
     pagamento `REFUNDED` com `refunded_at`); `listingPurchase.release(tx, listingId)` quando cabe;
     `auditLogService.record({ adminId, action: 'ORDER_REFUNDED', entityType: 'ORDER', entityId: orderId, reason, details:
     { refundId, amount, labelCanceled, restocked } }, tx)`.
  6. `afterCommit(tx, …)`: `orderCanceledMail` ao comprador e ao vendedor, com o motivo e o valor reembolsado, sempre, sem
     consultar as preferências. Devolve o detalhe atualizado.
- **Liberar agora** (R11, R12, R20–R22; L10, L14), `AdminOrderReleaseService.release(orderId, adminId)`:
  1. `findStatus(orderId)`: sem pedido → `404`; `COMPLETED` ou `CANCELED` → `422 ORDER_ALREADY_CLOSED`; outro que não
     `DELIVERED` → `InvalidOrderStatusError('Só pedidos entregues podem ser liberados.')`.
  2. `paymentReleaseService.release(orderId, { onReleased: (tx, released) => auditLogService.record({ adminId, action:
     'ORDER_PAYMENT_RELEASED', entityType: 'ORDER', entityId: orderId, details: { transferId, platformFee, netAmount } },
     tx) })`. O `onReleased` é um parâmetro opcional novo do serviço da CCD110, chamado depois do `markReleased`, dentro da
     transação travada (T5).
  3. Erros do serviço sobem como estão: `422 STRIPE_ACCOUNT_NOT_READY` e `422 PAYMENT_CHARGE_MISSING` (o pedido fica com
     `release_failed_at`, pelo ADR-081, item 5) e `502 PAYMENT_PROVIDER_ERROR`. Um `InvalidOrderStatusError` do serviço
     (o pedido mudou entre o passo 1 e a trava) é relido: virou `COMPLETED` ou `CANCELED` → `422 ORDER_ALREADY_CLOSED`.
  4. Devolve o detalhe atualizado.
- **Reembolso no provider** (R9, R22; L16): `refund({ orderId, chargeId, amountInCents })` → `{ refundId }`. Stripe
  (`'refunds'` no `StripeClient`): `refunds.list({ charge, limit: 1 })` e reaproveita o reembolso que existir (a chave da
  Stripe dura 24 h, como o `createTransfer` da CCD110); senão, `refunds.create({ charge, amount, metadata: { orderId } }, {
  idempotencyKey: 'refund-' + orderId })`. Status `succeeded` ou `pending` = feito; `failed`, `canceled` ou
  `requires_action` → `PaymentProviderError`. Falhas da Stripe passam pelo `failureOf` (log). O `FakePaymentProvider`
  guarda os reembolsos por pedido, devolve o mesmo para o mesmo pedido e recusa com `PaymentProviderError` a cobrança
  `FAKE_REJECTED_REFUND_CHARGE`.
- **Cancelamento da etiqueta no provider** (R19; L9): `cancelLabel(labelId)` → `'CANCELED' | 'NOT_CANCELLABLE'`. Melhor
  Envio (`MelhorEnvioLabels`): `GET /api/v2/me/orders/{id}` com `status = canceled` → `CANCELED` (a etiqueta já foi
  cancelada numa tentativa anterior cujo reembolso falhou); senão `POST /api/v2/me/shipment/cancellable` (`{ orders: [id]
  }`): não cancelável → `NOT_CANCELLABLE`; cancelável → `POST /api/v2/me/shipment/cancel` (`{ order: { id, reason_id,
  description } }`, com o motivo de cancelamento que a documentação do Melhor Envio indicar) e, sem `canceled: true` na
  resposta, `ShippingProviderError` com a mensagem `LABEL_FAILURE_MESSAGE`. Rede, tempo esgotado ou resposta inesperada →
  `ShippingProviderError` (`502`). O `FakeShippingProvider` decide pelo id: terminado em `FAKE_POSTED_LABEL_SUFFIX`
  (`-postada`) → `NOT_CANCELLABLE`; em `FAKE_OFFLINE_LABEL_SUFFIX` (`-fora-do-ar`) → `ShippingProviderError`; outro →
  `CANCELED`.
- **Auditoria** (R9, R11): `ORDER_REFUNDED` e `ORDER_PAYMENT_RELEASED` entram no `AUDIT_ACTIONS` do backend
  (`audit-logs.validator.ts`), e `ORDER_REFUNDED` no `ACTIONS_REQUIRING_REASON`. No frontend, as duas entram em
  `AUDIT_ACTIONS` (`audit-logs.types.ts`) e `AUDIT_ACTION_META` ("Cancelou e Reembolsou Pedido", `warning`; "Liberou
  Pagamento do Pedido", `info`), e `ORDER` em `AUDIT_ENTITY_TYPES` ("Pedido"). O frontend já está atrás do backend nessa
  lista: faltam `USER_WARNED`, `USER_BLOCKED`, `USER_ACTIVATION_RESENT`, `GROUP_WARNED`, `SELLER_DOCUMENT_VALIDATED`,
  `SELLER_VERIFICATION_APPROVED`, `SELLER_VERIFICATION_REJECTED` e `SELLER_VERIFICATION_PENDING_NOTICE_SENT` (T20).
- **E-mail** (R9): `order-canceled.mail.ts`, no padrão do `order-paid-seller.mail.ts`: ao comprador, "Pedido #PED-…
  cancelado", a carta, o motivo e o valor reembolsado (carta e frete) "no cartão usado na compra"; ao vendedor, a carta, o
  motivo e que nada será transferido. Links para o detalhe do pedido (comprador) e para "Pedidos e envios" (vendedor).

## Contrato da API

Convenções do ADR-011: `/api/v1`, `{ data }` / `{ data, meta }`, JSON camelCase, dinheiro como string decimal (`"1788.40"`),
datas ISO, erros `{ error, message, details? }`. Todas as rotas: `authenticate` + `authorize('ADMIN')` (`401 UNAUTHORIZED`,
`403 FORBIDDEN` para `CUSTOMER` e `SELLER`, R1); `:id` fora do formato UUID → `400 VALIDATION_ERROR`.

### `GET /api/v1/admin/orders/summary` — R3, R17

- **Sucesso:** `200`

  ```json
  { "data": {
    "custody": { "amount": "18420.00", "orders": 23 },
    "toReleaseIn7Days": { "amount": "6180.00", "orders": 9 },
    "releasedThisMonth": { "amount": "41250.00", "orders": 38 },
    "pendingTransfers": { "orders": 1 }
  } }
  ```

### `GET /api/v1/admin/orders` — R4–R6, R13, R15–R17

- **Entrada (query):** `tab` (`ALL` padrão \| `AWAITING_PAYMENT` \| `PAID` \| `SHIPPED` \| `DELIVERED` \| `COMPLETED` \|
  `CANCELED` \| `PROBLEM_REPORTED`), `period` (`7` \| `30` padrão \| `90` \| `all`, no padrão do `period` da CCD109), `q`
  (opcional, 1 a 100 caracteres), `page` (padrão 1), `pageSize` (padrão 8, máximo 100).
- **Sucesso:** `200`

  ```json
  { "data": [AdminOrderListItem],
    "meta": { "page": 1, "pageSize": 8, "total": 312, "totalPages": 39,
      "counts": { "ALL": 312, "AWAITING_PAYMENT": 2, "PAID": 6, "SHIPPED": 8, "DELIVERED": 9,
                  "COMPLETED": 271, "CANCELED": 16, "PROBLEM_REPORTED": 1 } } }
  ```

- **Erros:** `400 VALIDATION_ERROR` (`tab`, `period`, `q`, `page` ou `pageSize` inválidos).

### `GET /api/v1/admin/orders/:id` — R7, R8, R11, R12, R17, R18

- **Sucesso:** `200` `{ "data": AdminOrderDetail }`.
- **Erros:** `404 ORDER_NOT_FOUND` (inexistente ou excluído).

### `POST /api/v1/admin/orders/:id/cancel` — R8–R10, R12, R19, R20, R22

- **Entrada:** `{ "reason": "string" }` — `warningReasonBodySchema` (sem os espaços das pontas, de 3 a 255 caracteres, L17).
- **Sucesso:** `200` `{ "data": AdminOrderDetail }`, com `status: "CANCELED"`, `cancelReason`, `timeline.canceledAt` e as
  ações desligadas.
- **Erros:**

  | Status | `error` | Quando | Requisito |
  |---|---|---|---|
  | 400 | `VALIDATION_ERROR` | `reason` ausente, vazio, com menos de 3 ou mais de 255 caracteres (`details` no campo `reason`) | R10 |
  | 404 | `ORDER_NOT_FOUND` | pedido inexistente ou excluído | R7 |
  | 422 | `ORDER_ALREADY_CLOSED` | pedido `COMPLETED` ou `CANCELED`, inclusive a segunda de duas chamadas simultâneas | R12, R20 |
  | 422 | `INVALID_ORDER_STATUS` | pedido `AWAITING_PAYMENT` | R12 |
  | 422 | `PAYMENT_CHARGE_MISSING` | pagamento sem `charge_id` (erro da CCD110) | R9 |
  | 502 | `SHIPPING_PROVIDER_ERROR` | o Melhor Envio não respondeu na consulta ou no cancelamento da etiqueta; nada muda | R19 |
  | 502 | `PAYMENT_PROVIDER_ERROR` | a Stripe recusou o reembolso ou não respondeu; nada muda | R22 |

### `POST /api/v1/admin/orders/:id/release` — R11, R12, R20–R22

- **Entrada:** sem corpo.
- **Sucesso:** `200` `{ "data": AdminOrderDetail }`, com `status: "COMPLETED"`, `payment.transferId`, `timeline.releasedAt`
  e as ações desligadas.
- **Erros:**

  | Status | `error` | Quando | Requisito |
  |---|---|---|---|
  | 404 | `ORDER_NOT_FOUND` | pedido inexistente ou excluído | R7 |
  | 422 | `ORDER_ALREADY_CLOSED` | pedido `COMPLETED` ou `CANCELED`, inclusive o que fechou durante a espera da trava | R12, R20 |
  | 422 | `INVALID_ORDER_STATUS` | pedido `AWAITING_PAYMENT`, `PAID` ou `SHIPPED` | R11 |
  | 422 | `STRIPE_ACCOUNT_NOT_READY` | conta do vendedor sem `READY` (`SellerAccountNotReadyError` da CCD110); grava `release_failed_at` | R21 |
  | 422 | `PAYMENT_CHARGE_MISSING` | pagamento sem `charge_id` (CCD110); grava `release_failed_at` | R11 |
  | 502 | `PAYMENT_PROVIDER_ERROR` | a Stripe recusou a transferência ou não respondeu; grava `release_failed_at` | R22 |

### Tipos

```ts
type AdminOrderTab = 'ALL' | OrderStatus | 'PROBLEM_REPORTED';

type StatusDetail =
  | { kind: 'RESERVED_UNTIL'; at: string }   // "Reserva até HH:MM"
  | { kind: 'SHIP_BY'; at: string }          // "Prazo até DD/MM"
  | { kind: 'NO_LABEL_FOR'; days: number }   // "Sem etiqueta há N dias"
  | { kind: 'SHIPPED_VIA'; service: string } // "Correios PAC"
  | { kind: 'RELEASES_ON'; at: string }      // "Libera em DD/MM"
  | { kind: 'TRANSFER_FAILED' }              // "Falha na Stripe"
  | { kind: 'RELEASED_ON'; at: string }      // "Liberado em DD/MM"
  | { kind: 'REFUNDED' };                    // "Reembolsado"

interface AdminOrderPerson { id: string; name: string; username: string | null }

interface AdminOrderListItem {
  id: string;
  code: number;                    // cru (ADR-076); o frontend mostra "#PED-00042"
  createdAt: string;
  status: OrderStatus;
  card: { name: string; frontImageUrl: string | null };
  buyer: AdminOrderPerson;
  seller: AdminOrderPerson;
  totalAmount: string;
  late: boolean;                   // selo "Atrasado"
  releasePending: boolean;         // selo "Repasse pendente" (isReleasePending)
  problemReported: boolean;        // selo "Problema relatado"
  statusDetail: StatusDetail | null;
}

interface AdminOrderDetail extends AdminOrderListItem {
  card: { name: string; frontImageUrl: string | null;
          category: string | null; album: string | null; condition: string };
  seller: AdminOrderPerson & { stripeAccountReady: boolean };
  timeline: { paidAt: string | null; shippedAt: string | null; deliveredAt: string | null;
              releaseAt: string | null; releasedAt: string | null; canceledAt: string | null };
  releaseDays: number;             // PAYMENT_RELEASE_DAYS (L21)
  payment: { itemsAmount: string; shippingAmount: string; shippingMethod: string; totalAmount: string;
             platformFee: string; sellerNetAmount: string; chargeId: string | null; transferId: string | null };
  shipping: { method: string; trackingCode: string | null; trackingUrl: string | null };
  problem: { description: string; reportedAt: string } | null;
  cancelReason: string | null;
  actions: { canCancel: boolean; canRelease: boolean };
}
```

### Erro novo

| Classe | Status e `error` | Mensagem |
|---|---|---|
| `OrderAlreadyClosedError` (`admin/orders/admin-orders.errors.ts`) | `422 ORDER_ALREADY_CLOSED` | "Pedido encerrado: não há ações disponíveis." |

Os demais reaproveitam: `OrderNotFoundError`, `InvalidOrderStatusError(message)`, `SellerAccountNotReadyError` e
`PaymentChargeMissingError` (`orders/orders.errors.ts`, CCD110), `PaymentProviderError` e `ShippingProviderError`. O diálogo
mostra a mensagem da API, salvo o `STRIPE_ACCOUNT_NOT_READY`, que o frontend troca pelo texto da L10 ("A conta Stripe do
vendedor não está pronta"), porque a mensagem da CCD110 fala com o comprador.

## Backend — `apps/cromocard-backend`

Domínio `src/domains/admin/orders/`, no modelo do `admin/finance/` (ADR-004), registrado em `sharedModules` de
`src/routes.ts`.

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `src/providers/payment/payment.provider.ts` | `RefundInput` (`orderId`, `chargeId`, `amountInCents`) e `refund` → `{ refundId }` | R9 |
| `src/providers/payment/stripe.payment-provider.ts` (+ `.spec.ts`) | `'refunds'` no `StripeClient`; `refunds.list` e `refunds.create` com a chave `refund-<orderId>`; status aceitos | R9, R22 |
| `src/providers/payment/fake.payment-provider.ts` (+ `.spec.ts`) | reembolsos por pedido e recusa pela `FAKE_REJECTED_REFUND_CHARGE` | R9, R22 |
| `src/providers/shipping/shipping.provider.ts` | `LabelCancellation = 'CANCELED' \| 'NOT_CANCELLABLE'` e `cancelLabel(labelId)` no `ShippingLabelProvider` | R19 |
| `src/providers/shipping/melhor-envio.labels.ts` (+ `melhor-envio.labels.spec.ts`) · `melhor-envio.shipping-provider.ts` (+ `.spec.ts`) | status da etiqueta, `cancellable` e `cancel` | R19 |
| `src/providers/shipping/fake.shipping-provider.ts` (+ `.spec.ts`) | `FAKE_POSTED_LABEL_SUFFIX` e `FAKE_OFFLINE_LABEL_SUFFIX` | R19 |
| `src/providers/mail/templates/order-canceled.mail.ts` (+ `.spec.ts`) | e-mails do cancelamento ao comprador e ao vendedor | R9 |
| `src/domains/admin/audit-logs/audit-logs.validator.ts` (+ `audit-logs.service.spec.ts`) | `ORDER_REFUNDED` e `ORDER_PAYMENT_RELEASED`; `ORDER_REFUNDED` exige motivo | R9, R11 |
| `src/domains/marketplace/orders/payment-release.service.ts` (+ `.spec.ts`) | parâmetro opcional `{ onReleased(tx, released) }` no `release`, chamado depois do `markReleased`, dentro da transação | R11 |
| `src/domains/admin/orders/admin-orders.validator.ts` | `listAdminOrdersQuerySchema` (`tab`, `period`, `q`, paginação com 8), `adminOrderIdParamSchema`, `cancelAdminOrderSchema` (= `warningReasonBodySchema`) | R6, R10, R15 |
| `src/domains/admin/orders/admin-orders.search.ts` (+ `.spec.ts`) | `orderSearchOf(q)` → `{ code?: number; text: string }` | R6, R13 |
| `src/domains/admin/orders/admin-orders.errors.ts` | `OrderAlreadyClosedError` | R12 |
| `src/domains/admin/orders/admin-orders.repository.ts` | `summary`, `list`, `countByTab`, `findDetail`, `findStatus`, `lockForCancel`, `markCanceled` | R3–R7, R9, R15, R17–R20 |
| `src/domains/admin/orders/admin-orders.status-detail.ts` (+ `.spec.ts`) | `late`, `releasePending`, `problemReported`, `statusDetailOf` | R5, R16, R17 |
| `src/domains/admin/orders/admin-order.view.ts` (+ `.spec.ts`) | `toAdminOrderListItem`, `toAdminOrderDetail` (valores, prévia da taxa, categoria, ações) | R4, R7, R8, R11, R12, R18 |
| `src/domains/admin/orders/admin-orders.service.ts` (+ `.spec.ts`) | `summary`, `list` (com `counts`) e `findDetail` | R3–R7, R13, R15–R18 |
| `src/domains/admin/orders/admin-order-cancellation.service.ts` (+ `.spec.ts`) | cancelar e reembolsar, com trava, etiqueta, estoque, auditoria e e-mails | R8–R10, R12, R19, R20, R22 |
| `src/domains/admin/orders/admin-order-release.service.ts` (+ `.spec.ts`) | "Liberar agora" com a auditoria e o mapeamento dos erros | R11, R12, R20–R22 |
| `src/domains/admin/orders/admin-orders.doubles.ts` | repositório em memória e pedidos de exemplo | testes |
| `src/domains/admin/orders/admin-orders.controller.ts` · `admin-orders.routes.ts` | `GET /summary`, `GET /`, `GET /:id`, `POST /:id/cancel`, `POST /:id/release`, com `router.use(authenticate, authorize('ADMIN'))` | R1 |
| `src/domains/admin/orders/admin-orders.swagger.ts` · `admin-orders.module.ts` (`basePath: '/admin/orders'`) | documentação e montagem (`paymentReleaseService`, `paymentProvider`, provider do frete, `ListingPurchaseService`, `auditLogService`, `MailProvider`, `runInTransaction`) | R1 |
| `src/routes.ts` | `adminOrdersModule` em `sharedModules` | R1 |
| `database/seeds/marketplace.seed.ts` (+ `marketplace.seed.spec.ts`) · `database/seeds/data/marketplace.json` | ver **Seed** | R3–R5, R16–R18 |
| `tests/integration/admin-orders.spec.ts` | integração, no padrão do `admin-finance.spec.ts` | R1, R3–R13, R15–R22 |

### Seed

O `marketplace.json` já tem os 6 status, o `PAID` há 3 dias sem etiqueta (`elisa-pago-atrasado-messi`, 74 h), um `DELIVERED`
vencido (`entregue-10d-vinicius`, 10 dias), um pedido criado há mais de 30 dias (`elisa-antigo-pikachu`) e o de R$ 1.750,00 +
R$ 38,40 (`ana-entregue-messi`), mas este é da Helena, com a conta `VERIFYING`, e serve ao CA26. Muda:

- `chargeId` (`ch_seed_<key>`) em todo pagamento `APPROVED` ou `REFUNDED`;
- nos `COMPLETED`, `platformFee` (de `calculatePlatformFee`) e `stripeTransferId` (`tr_seed_<key>`);
- campos novos e opcionais no schema do seed: `releaseFailedHoursAgo` e `problem` (`{ description, reportedHoursAgo }`);
- `entregue-10d-vinicius` (Fabio, `READY`) com `release_failed_at` (CA6, CA21);
- um `DELIVERED` com problema relatado (por exemplo, `entregue-3d-neymar`) (CA22);
- um pedido novo `DELIVERED` de R$ 1.750,00 + R$ 38,40 (Correios SEDEX) de um vendedor `READY` (anúncio novo da Elisa a R$
  1.750,00), entregue há menos de 7 dias (CA3, CA4);
- um `SHIPPED` com a etiqueta terminada em `-postada`, para o provider falso responder "já postada" (CA23).

## Frontend — `apps/cromocard-frontend`

Feature `src/features/admin/orders/`, no modelo das telas de `src/features/admin/` (ADR-040), exportada por `index.ts` e
registrada em `admin.routes.ts`. O que vem do marketplace entra pelo índice dele (`src/features/marketplace/index.ts`).

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `src/features/marketplace/index.ts` | exporta `orderStatusLabels`, `OrderStatusBadge`, `orderCodeOf`, `formatMoney`, `formatOrderDate`, `formatOrderDateTime`, `initialsOf`, `sellerHandleOf`, `OrderTimeline` e os tipos `OrderStatus` e `TimelineStep` | R4, R7, R18 |
| `src/features/admin/audit-logs/audit-logs.types.ts` · `audit-logs.labels.ts` (+ `audit-logs.helpers.spec.ts`) | `ORDER_REFUNDED`, `ORDER_PAYMENT_RELEASED` e `ORDER`; as 8 ações que o backend já tem | R9, R11 |
| `src/routes/paths.ts` | `backoffice.orders: '/backoffice/orders'` | R2 |
| `src/app/layouts/AdminLayout/adminMenu.ts` · `assets/menu-orders.svg` (+ `AdminLayout.spec.tsx`) | "Pedidos e pagamentos" entre Catálogo e Comunidades, com o ícone exportado do frame | R2 |
| `src/features/admin/admin.routes.ts` · `orders/admin-orders.routes.ts` · `orders/index.ts` | rota lazy de `AdminOrdersPage` | R1, R2 |
| `orders/admin-orders.types.ts` | os tipos do contrato | R3–R22 |
| `orders/admin-orders.api.ts` (+ `.spec.ts`) | `summary`, `list({ tab, period, q, page })` (com `pageSize: 8`), `detail`, `cancel(id, reason)`, `release(id)` | R3–R13, R15 |
| `orders/admin-orders.queries.ts` | chaves `adminOrdersKeys`; `useAdminOrdersSummary`, `useAdminOrders`, `useAdminOrder`, `useCancelAdminOrder` e `useReleaseAdminOrder` (gravam o detalhe devolvido e invalidam a lista e os totais) | R9, R11 |
| `orders/admin-orders.labels.ts` | textos da tela, das abas, das colunas, dos selos, do vazio, do aviso de encerrado (L7), dos sucessos (R9, L8), dos diálogos, do motivo (L17) e o texto do `STRIPE_ACCOUNT_NOT_READY` (L10) | R4–R13, R16, R17, R21 |
| `orders/admin-orders.format.ts` (+ `.spec.ts`) | linha de apoio a partir do `statusDetail`, pessoa ("@usuário" ou o nome), "vendido por …", linha da carta, valores | R4, R16, R18 |
| `orders/admin-orders.timeline.ts` (+ `.spec.ts`) | passos do `OrderTimeline`: "Pago", "Etiqueta gerada e enviado" (com o serviço), "Entregue" ("confirmado pelo rastreio"), "Liberação automática" ("Prevista para DD/MM/AAAA (N dias após a entrega)") | R7 |
| `orders/hooks/useAdminOrdersPage.ts` | aba, período, busca, página e o pedido aberto; trocar filtro volta à página 1; "Limpar filtros" volta a `ALL`, 30 dias e sem busca | R6, R13, R15 |
| `orders/pages/AdminOrdersPage/` (+ `.spec.tsx`) | frame `1157-29979`: cabeçalho, totais, filtros, abas, "PEDIDOS" com "<n> de <total> pedidos", tabela, paginação; vazio do `1157-35305`; carregamento e erro | R2–R6, R13–R17 |
| `orders/components/OrdersSummaryCards/` | os 4 totais | R3 |
| `orders/components/OrdersFilters/` | `SearchBar` ("Buscar por pedido, comprador ou vendedor") e o seletor "Período: Últimos 30 dias ▾" (7, 30, 90 dias e "Todos") | R6, R15 |
| `orders/components/OrdersTabs/` | "Todos (n)", as abas de status e "Problema relatado (n)" | R6, R17 |
| `orders/components/AdminOrdersTable/` | linhas com número e data, carta, comprador e "vendido por …", valor, `OrderStatusBadge`, selos e linha de apoio, "Ver" | R4, R5, R16, R17 |
| `orders/components/OrderDetailDrawer/` (+ `.spec.tsx`) | frame `1157-30793` com o `Drawer`: carta e linha da carta, linha do tempo, pagamento, envio, bloco do problema relatado, "Comprador e vendedor" (iniciais, "Comprador • @…", "Vendedor • @… • conta Stripe pronta"), ações por status, aviso de encerrado; sem ações no `AWAITING_PAYMENT` | R7, R8, R11, R12, R14, R17, R18 |
| `orders/components/CancelRefundDialog/` (+ `.spec.tsx`) | frames `1157-31707` e `1157-32634` com o `ConfirmDialog` (`requireReason`, `reasonRequiredMessage: 'O motivo é obrigatório.'`, `reasonMaxLength: 255`, "Voltar"), carregamento e erro da API | R8–R10, R14, R19, R22 |
| `orders/components/ReleaseNowDialog/` (+ `.spec.tsx`) | frame `1157-33562` com o `ConfirmDialog`, "Voltar" e "Liberar agora"; erros da conta e da Stripe | R11, R14, R21, R22 |

- **Aviso de sucesso:** o do frame `1157-34488`, no componente que ele desenha (o `Toast` de `src/components/`, se for o
  mesmo), para o cancelamento (R9) e para o "Liberar agora" (L8).
- **Estados:** `LoadingState` e `ErrorState` com "Tentar de novo" (CA12); `EmptyState` do frame `1157-35305` com "Limpar
  filtros".
- **Componentes reaproveitados:** `KpiCard`, `SearchBar`, `Tabs` (se servir às abas com contagem), `DataTable`, `Badge`,
  `Pagination`, `Drawer`, `ConfirmDialog`, `Button`, `ButtonLink`, `Toast`, `LoadingState`, `ErrorState`, `EmptyState`.
- **Período:** o `PeriodFilter` de `src/components/` é um grupo de botões (Hoje, 7D, 30 Dias, 1 ano, Personalizado), sem 90
  dias nem "Todos", e o frame mostra um seletor. O plano usa um seletor no padrão do `PeriodSelect` da CCD109
  (`sales/components/SalesTabs`), com as quatro opções (ponto em aberto 1).

## Testes

| Critério | O que o teste verifica | Onde |
|---|---|---|
| CA1 | 4 totais; lista dos últimos 30 dias, mais recente primeiro, 8 por página, com os campos; selo "Atrasado" e "Sem etiqueta há 3 dias"; item do menu | `admin-orders.service.spec.ts` · `admin-orders.status-detail.spec.ts` · `admin-orders.spec.ts` · `AdminOrdersPage.spec.tsx` · `AdminLayout.spec.tsx` |
| CA2 | aba "Entregue"; busca por @vendedor, por nome do comprador em minúsculas e pelo número com e sem "#PED-" | `admin-orders.search.spec.ts` · `admin-orders.service.spec.ts` · `admin-orders.spec.ts` · `AdminOrdersPage.spec.tsx` |
| CA3 | detalhe do `DELIVERED` de R$ 1.750,00 + R$ 38,40: datas, previsão com 7 dias, taxa R$ 87,50, líquido R$ 1.662,50, `ch_…`, "Aguardando liberação", envio, linha da carta, "conta Stripe pronta" | `admin-order.view.spec.ts` · `admin-orders.spec.ts` · `OrderDetailDrawer.spec.tsx` · `admin-orders.timeline.spec.ts` |
| CA4 | reembolso de R$ 1.788,40 com a chave; `CANCELED` com motivo; `REFUNDED` com data; 2 e-mails; `ORDER_REFUNDED` com motivo e `refundId`; mensagem de sucesso | `admin-order-cancellation.service.spec.ts` · `stripe.payment-provider.spec.ts` · `order-canceled.mail.spec.ts` · `admin-orders.spec.ts` · `CancelRefundDialog.spec.tsx` |
| CA5 | vazio → "O motivo é obrigatório."; "ab" → "O motivo precisa ter pelo menos 3 caracteres"; a API responde `400` a vazio, 2 e 256 caracteres | `CancelRefundDialog.spec.tsx` · `admin-orders.spec.ts` |
| CA6 | "Liberar agora" no pedido com `release_failed_at`: transferência, `COMPLETED`, e-mail ao vendedor, `ORDER_PAYMENT_RELEASED`, mensagem de sucesso | `admin-order-release.service.spec.ts` · `payment-release.service.spec.ts` (`onReleased`) · `admin-orders.spec.ts` · `ReleaseNowDialog.spec.tsx` |
| CA7 | `PAID` só com "Cancelar e reembolsar"; `DELIVERED` com as duas | `admin-order.view.spec.ts` · `OrderDetailDrawer.spec.tsx` |
| CA8 | `COMPLETED` e `CANCELED` sem ações, com o aviso, e `422 ORDER_ALREADY_CLOSED`; `AWAITING_PAYMENT` sem ações nem aviso e `422 INVALID_ORDER_STATUS` | `admin-order-cancellation.service.spec.ts` · `admin-order-release.service.spec.ts` · `admin-orders.spec.ts` · `OrderDetailDrawer.spec.tsx` |
| CA9 | "PED-99999" mostra o vazio e "Limpar filtros" volta à lista dos 30 dias | `admin-orders.search.spec.ts` · `AdminOrdersPage.spec.tsx` |
| CA10 | `401` sem token e `403` para `CUSTOMER` e `SELLER` nas 5 rotas | `admin-orders.spec.ts` |
| CA11 | Stripe recusando o reembolso: `502`, status anterior, estoque igual, sem `audit_logs` | `admin-order-cancellation.service.spec.ts` · `fake.payment-provider.spec.ts` · `admin-orders.spec.ts` · `CancelRefundDialog.spec.tsx` |
| CA12 | carregamento e erro com "Tentar de novo" na lista e no detalhe | `AdminOrdersPage.spec.tsx` · `OrderDetailDrawer.spec.tsx` |
| CA13–CA19 | print em 1280 px igual aos 7 frames, sem quebra em 375/768/1024 px | navegador (Fases 6 e 7 da `/cromocard-desenvolver`) |
| CA20 | pedido de 40 dias fora em 30 e dentro em 90 e "Todos"; contagens mudam; totais iguais | `admin-orders.service.spec.ts` · `admin-orders.spec.ts` · `AdminOrdersPage.spec.tsx` |
| CA21 | linha de apoio de cada status; "Repasse pendente" e "Falha na Stripe" com `release_failed_at` | `admin-orders.status-detail.spec.ts` · `admin-orders.format.spec.ts` · `AdminOrdersPage.spec.tsx` |
| CA22 | selo, aba "Problema relatado (1)", fora de "A liberar em 7 dias" e de "Repasses pendentes"; bloco no detalhe; depois da ação, fora da aba e com o relato no detalhe | `admin-orders.status-detail.spec.ts` · `admin-orders.service.spec.ts` · `admin-orders.spec.ts` · `OrderDetailDrawer.spec.tsx` |
| CA23 | `SHIPPED` cancelável: etiqueta cancelada antes do reembolso, estoque + 1; já postado: estoque igual; Melhor Envio fora: `502` e nada muda; etiqueta já cancelada numa tentativa anterior conta como cancelada | `admin-order-cancellation.service.spec.ts` · `melhor-envio.labels.spec.ts` · `fake.shipping-provider.spec.ts` · `admin-orders.spec.ts` |
| CA24 | `PAID` cancelado devolve 1 unidade | `admin-order-cancellation.service.spec.ts` · `admin-orders.spec.ts` |
| CA25 | dois cancelamentos simultâneos: um reembolso e `422 ORDER_ALREADY_CLOSED`; cancelamento e liberação simultâneos: só um muda o pedido | `admin-orders.spec.ts` (com `Promise.all` no banco real) · `admin-order-release.service.spec.ts` |
| CA26 | conta não pronta: o botão aparece; `422 STRIPE_ACCOUNT_NOT_READY`; o diálogo mostra "A conta Stripe do vendedor não está pronta"; nada transferido | `admin-order-release.service.spec.ts` · `admin-orders.spec.ts` · `ReleaseNowDialog.spec.tsx` |
| CA27 | Stripe recusando a transferência: `502`, diálogo com o erro, `DELIVERED`, sem `audit_logs` | `admin-order-release.service.spec.ts` · `admin-orders.spec.ts` · `ReleaseNowDialog.spec.tsx` |

## Decisões técnicas

- **`tab` no lugar de `status`:** a aba "Problema relatado" cruza dois status, então um parâmetro só (`tab`) mapeia uma aba
  da tela, como o `tab` da CCD109; `counts` e `meta.total = counts[tab]` seguem a CCD077.
- **`period` como texto (`'7' | '30' | '90' | 'all'`):** o padrão do `period` da CCD109 (`z.enum(['7', '30', '90'])`), com
  `all` para "Todos".
- **Totais num endpoint próprio**, sem os filtros da lista, para a busca não recalcular as somas a cada tecla.
- **Trava própria no cancelamento** (`lockForCancel`), no padrão do `lockForLabel` e do `lockForRelease`, porque o
  cancelamento não passa pelo `PaymentReleaseService`; a liberação usa a trava da CCD110.
- **Auditoria da liberação por um gancho (`onReleased`)** no serviço da CCD110: a linha `ORDER_PAYMENT_RELEASED` entra na
  mesma transação da transferência sem o domínio de pedidos conhecer a auditoria do admin.
- **Status conferido antes da liberação:** o serviço da CCD110 responde `INVALID_ORDER_STATUS` com a mensagem do comprador;
  o admin confere o status antes (mensagens e `ORDER_ALREADY_CLOSED` próprios) e relê depois de um `INVALID_ORDER_STATUS`.
  O ADR-081, item 7, diz que a segunda chamada simultânea recebe `422 INVALID_ORDER_STATUS`; nas rotas do admin ela recebe
  `422 ORDER_ALREADY_CLOSED`, o caso específico do pedido encerrado decidido na L18.
- **Etiqueta já cancelada conta como cancelada:** se a etiqueta foi cancelada e o reembolso falhou, a transação desfaz o
  banco, mas a etiqueta continua cancelada no Melhor Envio; o `cancelLabel` lê o status da etiqueta antes do `cancellable`
  para a nova tentativa devolver o estoque.
- **Reembolso reaproveitado pela cobrança** (`refunds.list({ charge })`), como o `transfers.list` da CCD110, porque a chave de
  idempotência da Stripe dura 24 h.
- **Erro próprio só para o encerrado** (`OrderAlreadyClosedError` em `admin/orders/`); os outros vêm de `orders.errors.ts`
  da CCD110, que já recebe a mensagem por chamada.

## Pontos decididos depois do plano

Os pontos abaixo ficaram em aberto na primeira versão do plano e foram decididos como propostos (Daniel, 29/11/2026; L22 da spec), com o 7 e o 8 fechados assim: o texto compartilhado passa a "O motivo precisa ter pelo menos 3 caracteres." (com ponto, ajustando os testes das outras telas), e o tempo-limite do cancelamento é a soma das chamadas que ele pode fazer: 3 × `STRIPE_TIMEOUT_MS` mais três vezes o tempo-limite do Melhor Envio.

1. **Componente do período:** a decisão cita o `PeriodFilter`, que não tem 90 dias, "Todos" nem o formato de seletor do
   frame. O plano usa um seletor no padrão do `PeriodSelect` da CCD109.
2. **Linha de apoio do Enviado:** o frame mostra o serviço ("Correios PAC") e a pergunta da L4 o listava, mas a lista da
   decisão não o cita. O plano mostra o serviço, como no frame.
3. **"cartão final 4242"** na linha "Pago" do detalhe (frame `1157-30793`): vale a documentação (ADR-066, sem dado de
   cartão; a CCD077 decidiu o mesmo na L3 de lá), e a linha mostra só a data e a hora. Fica registrado aqui porque nenhuma
   decisão da CCD111 o cita.
4. **Contagem das abas com a busca:** a L2 diz que o período vale para as contagens; o plano aplica também a busca (as
   contagens descrevem o resultado da busca).
5. **"A liberar em 7 dias" com repasse falhado:** a regra inclui todo `DELIVERED` sem problema com a liberação até 7 dias
   à frente, inclusive o vencido e o com `release_failed_at` (que também conta em "Repasses pendentes"); o frame
   (9 entregues no total e 9 na aba "Entregue", com 1 repasse pendente) indica isso.
6. **Textos sem frame:** a linha do tempo do Concluído ("Liberação automática" com "Liberado em DD/MM/AAAA às HH:MM") e do
   Cancelado ("Cancelado e reembolsado em …"), a linha "Liberação automática" do pedido com problema relatado (sem data,
   como a CCD110 decidiu para a etapa "Concluído" do comprador, L19 de lá), o título do bloco do problema ("Problema relatado") e os e-mails do
   cancelamento.
7. **Ponto final da mensagem curta:** o `ConfirmDialog` compartilhado (`src/lib/reason.ts`) diz "O motivo precisa ter pelo
   menos 3 caracteres", sem o ponto da L17; mudar o texto compartilhado muda os testes de outras telas.
8. **Tempo-limite do cancelamento:** 3 × `STRIPE_TIMEOUT_MS` (30 s, L15) cobre o reembolso com a nova tentativa do SDK (até
   20 s), mas no pedido Enviado a transação também espera até três chamadas ao Melhor Envio (10 s cada). No pior caso, a
   transação passa de 30 s e desfaz; o admin tenta de novo.
9. **`PAYMENT_CHARGE_MISSING` no cancelamento:** sem `charge_id` não há o que reembolsar; o plano reaproveita o erro da
   CCD110, que nenhuma decisão da CCD111 cita.
10. **Segunda chamada simultânea nas rotas do administrador:** recebe `422 ORDER_ALREADY_CLOSED` (L18); o ADR-081, item 7, foi alinhado.
11. **Seed do CA3:** o pedido de R$ 1.750,00 + R$ 38,40 que já existe é da Helena (conta `VERIFYING`) e serve ao CA26; a T2 cria um pedido novo de mesmo valor com vendedor de conta `READY` para o CA3.
