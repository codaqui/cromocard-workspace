# Plano — CCD077 Visualizar Pedidos

- **Spec:** [spec.md](spec.md), Aprovada em 29/11/2026 (decisões L1–L14)
- **Repositórios:** backend · frontend, nas branches `feature/1390-visualizar-pedidos`, empilhadas na
  `feature/1352-comprar` da CCD072 (backend #57, frontend #43), que cria `orders.code`, o `GET /orders/:id` e as rotas
  `/pedidos/:id`
- **Data:** 2026-11-29 · **Autor:** Daniel Andrade (refeito depois das decisões; o plano de 22/11 foi feito com a spec
  em Rascunho)

## Solução

"Meus pedidos" (`/pedidos`) lista as compras do usuário pelo `GET /api/v1/orders`, com a aba "Todos" e uma aba por
status, cada uma com a contagem que vem em `meta.counts`. "Ver pedido" abre `/pedidos/:id`, que hoje é "Em construção"
(CCD072) e passa a ser o detalhe. O detalhe usa o `GET /api/v1/orders/:id` da CCD072, estendido com a linha do tempo, o
rastreio, o endereço, a carta, o vendedor, os valores, a liberação e o cancelamento. O corpo continua com os campos que a
tela de resultado do pagamento da CCD072 lê (`cardName`, `listingId`).

## Dependências

- **CCD072** (branch base): `orders` e `payments` no banco, `orders.code` (ADR-076), `formatOrderCode`, o
  `GET /orders/:id` (`OrderResult`), `seller-location.ts`, `paths.orderDetail` e o seed do marketplace.
- **CCD109 / CCD110 / CCD111** preenchem `shipped_at`, `tracking_*`, `delivered_at`, `released_at` e o reembolso.
  Nesta story o seed preenche esses campos para mostrar todos os status. A CCD110 cria o diálogo do "Confirmar
  recebimento" (`1112-9136`) e acrescenta "sem transferência" ao `canConfirmReceipt` (L13).

## Dados

Nenhuma migration: todas as colunas já estão no `schema.prisma` da CCD072.

| Tabela | Colunas lidas | Requisitos |
|---|---|---|
| `orders` | `code`, `status`, `created_at`, valores, `shipping_method`, `tracking_code`, `tracking_url`, `cancel_reason`, `paid_at`, `shipped_at`, `delivered_at`, `released_at` | R3, R6–R9, R11, R13–R15 |
| `payments` | `status`, `refunded_at` | R11 |
| `listings` · `cards` · `albums` · `card_conditions` | carta, número, imagem, álbum e condição | R3, R8 |
| `users` · `addresses` | vendedor (`username`, `name`, cidade do endereço principal), comprador (`name`) e o endereço de entrega, mesmo se excluído depois | R3, R8 |

**Seed** (`database/seeds/data/marketplace.json` e `marketplace.seed.ts`):
- Ana (`ana@cromocard.dev`) passa a ter pedidos nos seis status: um `CANCELED` por expiração (`REJECTED`, "pagamento não concluído") e outro cancelado pelo administrador com reembolso (`REFUNDED`).
- Cada pedido ganha as datas das etapas que o status dele já passou.
- `SHIPPED` e os seguintes ganham `tracking_code` e `tracking_url`.
- O `shipping_method` vem do JSON ("Correios SEDEX", "Jadlog .Package").

## Regras

- **Escopo** (R1): sempre `buyer_id = usuário do token` e `deleted_at` nulo. O pedido de outra pessoa responde
  `404 ORDER_NOT_FOUND`. Acesso: `authenticate` + `authorize('CUSTOMER', 'SELLER')`, como no comprar (L13).
- **Lista** (R3, R4, R14): `created_at desc`, 20 por página (`paginationQuerySchema`). As contagens vêm num `groupBy`
  por status, e `ALL` é a soma delas. O filtro `status` é opcional; sem ele, a lista traz todos.
- **Linha do tempo** (R6): Pago `paid_at`, Enviado `shipped_at`, Entregue `delivered_at`, Concluído `released_at`. A
  etapa sem data fica pendente. Em `CANCELED`, a linha do tempo não aparece.
- **Liberação** (R9, L13): só em `DELIVERED`: `releaseAt = delivered_at + PAYMENT_RELEASE_DAYS` (padrão 7; 0 em
  homologação, em `src/config/env.ts`), e `canConfirmReceipt = true`. Nos outros status, `releaseAt = null` e
  `canConfirmReceipt = false`.
- **Cancelado** (R11): `cancelReason`; `refunded = payments.status = REFUNDED`, com `refundedAt`.
- **No frontend:**
  - transportadora pela primeira palavra do `shippingMethod` ("Correios" → "nos Correios", "Jadlog" → "na Jadlog");
  - número com `#PED-` + 5 dígitos;
  - subtítulo por status (R13);
  - datas no fuso de São Paulo, no formato `DD/MM/AAAA às HH:mm`.

## Contrato da API

```ts
OrderListItem = {
  id: string; code: number; status: OrderStatus; createdAt: string; totalAmount: string;
  card: { name: string; frontImageUrl: string | null };
  seller: { username: string | null; name: string };
}
OrderDetail = OrderResult /* da CCD072: id, code, status, cardName, totalAmount, cancelReason, listingId */ & {
  createdAt: string; itemsAmount: string; shippingAmount: string; shippingMethod: string;
  trackingCode: string | null; trackingUrl: string | null;
  card: { name: string; number: string | null; frontImageUrl: string | null; albumName: string | null; condition: string | null };
  seller: { username: string | null; name: string; city: string | null; state: string | null };
  buyerName: string;
  shippingAddress: { street; number; complement: string | null; neighborhood; city; state; zipCode };
  timeline: { paidAt: string | null; shippedAt: string | null; deliveredAt: string | null; releasedAt: string | null };
  releaseAt: string | null; canConfirmReceipt: boolean;
  refunded: boolean; refundedAt: string | null;
}
```

| Método e caminho | Acesso | Entrada | Sucesso | Erros | Requisitos |
|---|---|---|---|---|---|
| `GET /api/v1/orders` | `authenticate` + `authorize('CUSTOMER','SELLER')` | query `status?` (`order_status`), `page`, `pageSize` | `200` `{ data: OrderListItem[], meta: { page, pageSize, total, totalPages, counts: { ALL, AWAITING_PAYMENT, PAID, SHIPPED, DELIVERED, COMPLETED, CANCELED } } }` | `400 VALIDATION_ERROR`, `401`, `403` | R1, R3, R4, R14 |
| `GET /api/v1/orders/:id` (CCD072, estendido) | `authenticate` (como na CCD072) | `id` UUID | `200` `{ data: OrderDetail }` | `400 VALIDATION_ERROR`, `401`, `404 ORDER_NOT_FOUND` | R1, R5–R9, R11, R13, R15, R16 |

## Backend — `apps/cromocard-backend`

| Arquivo (`src/domains/marketplace/orders/`) | O que muda | Requisitos |
|---|---|---|
| `orders.validator.ts` | `listOrdersQuerySchema` (status + paginação) | R4, R14 |
| `buyer-orders.repository.ts` (novo) | `listByBuyer`, `countByStatus`, `findDetailForBuyer`, com os `select` da lista e do detalhe | R1, R3, R4, R8 |
| `order-release.ts` + `.spec.ts` (novo) | `releaseOf(order, days)` → `releaseAt` e `canConfirmReceipt` | R9 |
| `buyer-order.view.ts` (novo) | `toOrderListItem`, `toOrderDetail` e as contagens com `ALL` | R3, R6–R8, R11 |
| `buyer-orders.service.ts` + `.spec.ts` (novo) | lista paginada com contagens; detalhe com liberação e reembolso; `404` | R1, R3–R11 |
| `buyer-orders.doubles.ts` (novo) | repositório em memória dos testes | — |
| `orders.controller.ts` · `orders.routes.ts` · `orders.module.ts` · `orders.swagger.ts` | `GET /orders` e o detalhe pelo `BuyerOrdersService` | R1 |
| `src/config/env.ts` · `.env.example` | `PAYMENT_RELEASE_DAYS` (padrão 7) | R9 |
| `database/seeds/` | pedidos da Ana em todos os status, com as datas, o rastreio e o frete | R3, R4, R11 |
| `tests/integration/marketplace/buyer-orders.spec.ts` (novo) | lista, abas, detalhe, `400`, `401`, `404` do pedido de outro | CA1–CA3, CA7, CA8, CA12 |

## Frontend — `apps/cromocard-frontend`

Feature `src/features/marketplace/orders/` (da CCD072).

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `orders.types.ts` · `orders.api.ts` · `orders.queries.ts` | contrato da lista e do detalhe | R3–R11 |
| `orders.labels.ts` · `orders.format.ts` | textos, rótulos e cores dos status, subtítulos, número, datas, moeda e transportadora | R3, R7, R13, R16 |
| `pages/MyOrdersPage/` | "COMPRAS", "Meus pedidos", as abas em pílula com contagem e a tabela Pedido · Carta · Vendedor · Data · Total · Status · "Ver pedido" (frame `1112-8445`). No celular, cada pedido vira um cartão. Também: `Pagination`, `EmptyState` "Você ainda não possui pedidos.", `LoadingState` e `ErrorState` | R2–R5, R10, R12, R14 |
| `pages/OrderDetailPage/` | breadcrumb, cabeçalho, subtítulo e selo do status, "Acompanhamento", "Endereço de entrega" e "Resumo" (frame `1112-8820`); cancelado e aguardando pagamento no estilo da tela | R5–R9, R11–R13, R15, R16 |
| `components/OrderTimeline/` · `OrderSummaryCard/` · `OrderStatusBadge/` | blocos do detalhe e o selo, usado na lista e no detalhe | R6–R9, R11 |
| `src/app/layouts/SiteShell/siteMenu.ts` | item "Meus pedidos" entre "Mensagens" e "Sugestões", oculto para o ADMIN | R2 |
| `orders.routes.ts` · `marketplace.routes.ts` · `src/routes/paths.ts` | `paths.myOrders = '/pedidos'`; `/pedidos` e `/pedidos/:id` no lugar do "Em construção" | R1, R2, R5 |

- **Componentes reaproveitados:** `Badge`, `Pagination`, `ButtonLink`, `EmptyState`, `LoadingState`, `ErrorState`,
  `NotFoundPage` (para o `404`).

## Testes

| Critério | O que o teste verifica | Onde |
|---|---|---|
| CA1 | pedidos com número, carta, vendedor, data, total e status | `buyer-orders.service.spec.ts` · integração · `MyOrdersPage.spec.tsx` |
| CA2 | a aba "Enviado" filtra e as contagens batem | service · integração · `MyOrdersPage.spec.tsx` |
| CA3 | detalhe `DELIVERED` com linha do tempo, rastreio, endereço, vendedor e valores | integração · `OrderDetailPage.spec.tsx` |
| CA4 | entregue em 20/11 → liberação em 27/11 e o botão; `COMPLETED` sem botão e com a data | `order-release.spec.ts` · `OrderDetailPage.spec.tsx` |
| CA5, CA14 | o link de rastreio aponta para o `trackingUrl`, com "nos Correios" ou "na Jadlog" | `orders.format.spec.ts` · `OrderDetailPage.spec.tsx` |
| CA6 | lista vazia | `MyOrdersPage.spec.tsx` |
| CA7 | cancelado por expiração sem reembolso; cancelado pelo admin com reembolso | service · `OrderDetailPage.spec.tsx` |
| CA8 | `401`; pedido de outro → `404` | integração |
| CA9 | carregando e erro sem a mensagem de vazio | `MyOrdersPage.spec.tsx` |
| CA12 | 25 pedidos → 20 na página 1 e 5 na 2, mais recentes primeiro | service · integração · `MyOrdersPage.spec.tsx` |
| CA13 | aguardando pagamento sem ação e os subtítulos de cada status | `orders.format.spec.ts` · `OrderDetailPage.spec.tsx` |
| CA15 | "Falar com o suporte" abre a Central de ajuda | `OrderDetailPage.spec.tsx` |
| CA16 | coleção • número, condição e cidade do vendedor; "Pago" sem final do cartão | integração · `OrderDetailPage.spec.tsx` |
| CA10, CA11 | print em 1280 px igual aos frames `1112-8445` e `1112-8820`; sem quebra em 320 a 1920 px | validação no navegador do `/cromocard-desenvolver` (ADR-060, item 5) |

## Decisões técnicas

- As contagens das abas vêm no `meta` da lista, numa consulta `groupBy`, para a tela não fazer uma chamada por aba.
- A lista e o detalhe do comprador ficam num `BuyerOrdersService` próprio, separado do `OrdersService` da compra,
  porque o motivo de mudança é outro (SRP). O `GET /orders/:id` continua no mesmo controller e passa a responder com o
  detalhe, que contém todos os campos do `OrderResult`.
- A data de liberação sai de `order-release.ts`, o mesmo lugar que a CCD110 vai usar para liberar (L13).

## Desvios durante o código

- **Swagger da lista em arquivo próprio** (`buyer-orders.swagger.ts`), importado pelo `orders.swagger.ts`, para o
  arquivo da compra não crescer.
- **Rastreio do seed:** `tracking_url` = `https://www.melhorrastreio.com.br/rastreio/<código>`. O pedido enviado da Ana
  usa "Jadlog .Package", e o entregue usa "Correios SEDEX".
- **Resumo compartilhado:** a carta, o vendedor e os valores do `OrderSummary` do checkout (CCD072) viraram
  `components/SummaryParts/`. O checkout e o detalhe do pedido usam as mesmas partes, sem mudar a tela do checkout.
- **Mais três componentes do detalhe:** `OrderTracking` (o bloco "Acompanhamento", a linha do tempo ou o cancelamento,
  e o link de rastreio), `OrderDetailSummary` (o "Resumo" com o botão e o suporte) e `orders.timeline.ts` (as etapas e
  os textos, em função pura).
- **"Confirmar recebimento"** leva a `/pedidos/:id/confirmar-recebimento`, "Em construção" da CCD110, até o diálogo
  `1112-9136` existir.
- **Abas em pílula:** grupo de botões com `aria-pressed`, como os filtros da central de notificações, no lugar do
  `Tabs`. O `Tabs` desenha abas sublinhadas, diferentes do frame.
- **A tabela vira cartões pela largura do próprio bloco** (`@container`, 64rem), não pela da tela. A 1025 px, com o menu
  lateral, a tabela não cabia.
