# Plano — CCD109 Gerar Etiqueta de Envio

- **Spec:** [spec.md](spec.md), Aprovada em 2026-11-29 (L1–L21 decididas; L22 a L28 depois, na spec)
- **Repositórios:** backend · frontend, empilhados na CCD077 (`feature/1390-visualizar-pedidos`), que está sobre a CCD072
- **Data:** 2026-11-22, refeito em 2026-11-29 · **Autor:** Daniel Andrade

## Solução

"Pedidos e envios" (`/vendedor/pedidos`) mostra os cartões e a lista das vendas por aba e período (`GET /api/v1/sales`).
"Gerar etiqueta" abre o modal com `GET /api/v1/sales/:id`. No pedido da Jadlog, o modal lista as agências
(`GET /api/v1/sales/:id/agencies`). Confirmar chama `POST /api/v1/sales/:id/shipping-label`, que trava o pedido
(ADR-080), compra a etiqueta no `ShippingProvider`, grava `SHIPPED`, a etiqueta, o rastreio e `shipped_at` e, depois do
commit, manda o e-mail ao comprador. "Imprimir etiqueta" pede o link na hora (`GET /api/v1/sales/:id/shipping-label`). O
webhook `order.posted` (`POST /api/v1/shipping/webhook`) grava a data real da postagem e o código da transportadora.

## Dependências

- **CCD072:** `orders` (com `code`, ADR-076), `payments`, o `ShippingProvider` (`quote`, fábrica, `MelhorEnvioShippingProvider`
  com token fixo do ADR-072, `FakeShippingProvider`), `SINGLE_CARD_PACKAGE` (`orders.package.ts`), `SHIPPING_DEADLINE_DAYS`,
  `formatOrderCode`, `ShippingProviderError` e o padrão `localPaymentFor` do simulador local.
- **CCD077:** `PAYMENT_RELEASE_DAYS` no `env.ts`, o seed com `shippingMethod`, `shippedHoursAgo`, `trackingCode` e o padrão
  `buyer-orders.*` (repository com `select`, view pura, service com contagem por `groupBy`).
- **CCD108:** o grupo "Vendedor" do menu (`siteMenu.ts`) e `paths.seller`.
- **CCD110:** acrescenta o `order.delivered` ao webhook criado aqui. **CCD111:** usa `isShipmentLate` (R10).
- **ADR-059:** `MailProvider` e os modelos em `src/providers/mail/templates/`.

## Dados

| Tabela | Já no `schema.prisma`? | Migration | Observação |
|---|---|---|---|
| `orders` | sim (CCD072) | — | lê `code`, `paid_at`, `shipping_method`, `shipping_service`, valores; grava `shipping_label_id`, `tracking_code`, `tracking_url`, `shipped_at`, `PAID` → `SHIPPED` |
| `addresses` · `users` · `seller_verifications` | sim | — | destino, endereço principal do vendedor, CPF e telefone (L11) |
| `listings` · `cards` · `card_conditions` | sim | — | carta, número, miniatura e condição |

Nenhuma coluna nova: o prazo do frete não é guardado (L5), o link de impressão é pedido na hora (L12) e a agência só vai
para o Melhor Envio na compra. Variável nova: `MELHOR_ENVIO_WEBHOOK_SECRET` (o segredo do app no Melhor Envio, que
assina o webhook), opcional no `env.ts` e exigida pela fábrica só com `SHIPPING_DRIVER=melhor-envio`.

## Regras

- **Prazo e atraso** (R3, R10, R18): `shipByOf(paidAt) = paidAt + SHIPPING_DEADLINE_DAYS × 24 h`;
  `hoursLeftOf(shipBy, now)` arredonda para baixo e não fica negativo; `isShipmentLate(order, now)` = `PAID`, sem
  `shipping_label_id` e `now > shipBy`. Funções puras em `order-deadlines.ts`; a CCD072 passa a usar `shipByOf`.
- **Abas** (R2): `PAID`, `SHIPPED`, `DELIVERED` (`DELIVERED` + `COMPLETED`) e `CANCELED`; `AWAITING_PAYMENT` nunca entra.
  Lista do mais recente para o mais antigo, 20 por página, filtrada pela aba e por `created_at >= now − period` (7, 30 ou
  90 dias). As contagens das abas seguem o período.
- **Cartões** (R14): `awaitingShipment` = `PAID`; `inTransit` = `SHIPPED` e as transportadoras distintas (primeira
  palavra de `shipping_method`, como a CCD077); `deliveredThisMonth` = `delivered_at` no mês atual (fuso de São Paulo) e
  `deliveredThisWeek` = últimos 7 dias; `retainedAmount` = soma de `items_amount − platformFeeOf(items_amount)` dos `PAID`,
  `SHIPPED` e `DELIVERED`. Não seguem o período.
- **Comprador** (R23): `buyerDisplayNameOf('Ana Beatriz Lima')` = "Ana Beatriz L."; um nome só fica como está. O nome
  completo vai só em `shippingAddress.recipientName`.
- **Remetente** (R5, R20): CPF = `responsible_cpf` do credenciamento, senão `users.cpf`; telefone = `users.phone`, senão
  `responsible_phone`; endereço = o principal (`is_primary`, não excluído). `senderMissing` lista `cpf`, `phone` e
  `address` que faltam; com algum, a compra responde `422 SENDER_DATA_REQUIRED` (`details.missing`).
- **Agência** (R19): `requiresAgency` = transportadora Jadlog. A lista vem de `provider.agencies({ carrier, city, state })`
  pelo endereço principal. Na compra, `agencyId` é obrigatório quando `requiresAgency` (`400 VALIDATION_ERROR`) e
  ignorado nos Correios.
- **Compra** (R5, R6, R11, R25; ADR-080): numa transação, `SELECT … FOR UPDATE` do pedido do vendedor; não `PAID` ou já
  com etiqueta já gerada → `422 INVALID_ORDER_STATUS`; Pago com etiqueta paga e não gerada → retomada (R27); chama `provider.purchaseLabel` com o serviço `shipping_service`, a agência, o
  remetente, o destinatário (nome, CPF, telefone e endereço do pedido), o pacote `SINGLE_CARD_PACKAGE`, o valor declarado
  `items_amount` e a carta como item da declaração; grava `SHIPPED`, `shipping_label_id`, `tracking_code`, `tracking_url` e
  `shipped_at = now`.
- **Recusa** (R9): `ShippingLabelRejectedError(reason)` → `422 SHIPPING_LABEL_REJECTED` com `details.reason`; a transação
  desfaz e nenhum e-mail sai. Rede, tempo esgotado ou resposta inesperada → `502 SHIPPING_PROVIDER_ERROR`, com a mensagem
  da etiqueta ("Não foi possível gerar a etiqueta agora…"): `ShippingProviderError` passa a receber a mensagem.
- **E-mail** (R7): depois do commit, `order-shipped.mail.ts` ao comprador com o número, a carta, o código e o link.
- **Postagem** (R21): `POST /api/v1/shipping/webhook` com o corpo cru e `X-ME-Signature` = HMAC-SHA256 em base64 do
  corpo com `MELHOR_ENVIO_WEBHOOK_SECRET` (comparação em tempo constante); inválida → `400 INVALID_SIGNATURE`. Só
  `order.posted`: `updateMany` condicionado a `shipping_label_id = data.id` e `status = SHIPPED` (ADR-077, item 3), com
  `shipped_at = data.posted_at` e, se vier, `tracking_code` e `tracking_url` da transportadora. Outros eventos e etiquetas
  desconhecidas respondem `200` sem mudar nada.
- **Simulação local** (R12): com `SHIPPING_DRIVER=fake` e `NODE_ENV=development`, `localPostingFor` chama a postagem 5 s
  depois da compra, como o `localPaymentFor` da CCD072.

## Contrato da API

Convenções do ADR-011: `/api/v1`, `{ data }` / `{ data, meta }`, camelCase, dinheiro como string decimal, datas ISO,
erros `{ error, message, details? }`. Rotas de `/sales`: `authenticate` + `authorize('SELLER')` (`401 UNAUTHORIZED`,
`403 FORBIDDEN`); pedido de outro vendedor, inexistente ou `AWAITING_PAYMENT` → `404 ORDER_NOT_FOUND`.

| Método e caminho | Entrada | Sucesso | Erros | Requisitos |
|---|---|---|---|---|
| `GET /api/v1/sales` | `tab` (`PAID` \| `SHIPPED` \| `DELIVERED` \| `CANCELED`, padrão `PAID`), `period` (`7` \| `30` \| `90`, padrão `30`), `page`, `pageSize` (padrão 20) | `200` `{ data: SaleListItem[], meta: { page, pageSize, total, totalPages, counts: { PAID, SHIPPED, DELIVERED, CANCELED }, summary: SalesSummary } }` | `400 VALIDATION_ERROR` | R2, R3, R14, R15, R23 |
| `GET /api/v1/sales/:id` | — | `200` `{ data: SaleDetail }` | `404 ORDER_NOT_FOUND` | R1, R4, R16, R17, R19, R20 |
| `GET /api/v1/sales/:id/agencies` | — | `200` `{ data: Agency[] }` (vazio fora da Jadlog ou sem agência na cidade) | `404 ORDER_NOT_FOUND`, `422 SENDER_DATA_REQUIRED` (sem endereço principal), `502 SHIPPING_PROVIDER_ERROR` | R19 |
| `POST /api/v1/sales/:id/shipping-label` | `{ agencyId?: string }` | `200` `{ data: { trackingCode, trackingUrl, shippingMethod, shippedAt, postBy } }` | `400 VALIDATION_ERROR` (agência da Jadlog), `404 ORDER_NOT_FOUND`, `422 INVALID_ORDER_STATUS`, `422 SENDER_DATA_REQUIRED` (`details.missing`), `422 BUYER_DATA_REQUIRED` (R26), `422 SHIPPING_LABEL_REJECTED` (`details.reason`), `502 SHIPPING_PROVIDER_ERROR` | R5–R9, R11, R18, R19, R20, R25 |
| `GET /api/v1/sales/:id/shipping-label` | — | `200` `{ data: { url } }` | `404 ORDER_NOT_FOUND` (também sem etiqueta), `502 SHIPPING_PROVIDER_ERROR` | R8 |
| `POST /api/v1/shipping/webhook` | corpo do Melhor Envio, cabeçalho `X-ME-Signature` | `200` `{ received: true }` | `400 INVALID_SIGNATURE` | R21 |

```ts
SaleListItem = { id, code, createdAt, status, card: { name, number, frontImageUrl, conditionName },
  buyer: { displayName, city, state }, itemsAmount, shipBy: string | null, trackingCode: string | null,
  trackingUrl: string | null }
SalesSummary = { awaitingShipment, inTransit, inTransitCarriers: string[], deliveredThisMonth, deliveredThisWeek,
  retainedAmount }
SaleDetail = SaleListItem & { shippingMethod, shippingAmount, shippingAddress: { recipientName, street, number,
  complement, neighborhood, city, state, zipCode }, package: { lengthCm, widthCm, heightCm, weightKg, declaredValue },
  sender: { street, number, city, state } | null, senderMissing: ('cpf' | 'phone' | 'address')[], requiresAgency,
  platformFee, netAmount, releaseDays }
Agency = { id, name, address }
```

`code` é o número cru (o front formata `#PED-00001`); `status` é o do banco (`COMPLETED` mostra "Entregue" com "Pagamento
liberado"); `shipBy` só existe com `paidAt`.

## Backend — `apps/cromocard-backend`

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `src/providers/shipping/shipping.provider.ts` | `purchaseLabel(input)` → `{ labelId, trackingCode, trackingUrl }`, `labelPrintUrl(labelId)`, `agencies({ carrier, city, state })`, `parsePosting(rawBody, signature)` → `{ labelId, postedAt, trackingCode? } \| null` | R5, R8, R12, R19, R21 |
| `src/providers/shipping/shipping.errors.ts` | `ShippingLabelRejectedError(reason)`; `ShippingProviderError(message?)`; `InvalidShippingSignatureError` reaproveitando `INVALID_SIGNATURE` | R9, R21 |
| `src/providers/shipping/melhor-envio.shipping-provider.ts` (+ `.spec.ts`) | carrinho (`/api/v2/me/cart`), compra (`/me/shipment/checkout`), geração (`/me/shipment/generate`), consulta do pedido para o rastreio, impressão (`/me/shipment/print`), agências (`/me/shipment/agencies`) e a verificação do HMAC; declaração de conteúdo (`non_commercial: true`, `products`) | R5, R8, R9, R19, R21 |
| `src/providers/shipping/fake.shipping-provider.ts` (+ `.spec.ts`) | etiqueta `fake-label-<n>`, código `FK<n>BR`, recusa por CEP de teste, agências de exemplo, HMAC com segredo de teste | R9, R12 |
| `src/providers/shipping/shipping.factory.ts` | `MELHOR_ENVIO_WEBHOOK_SECRET` | R21 |
| `src/config/env.ts` (+ `.env.example`, `env.spec.ts`) | `MELHOR_ENVIO_WEBHOOK_SECRET` opcional | R21 |
| `src/domains/marketplace/orders/order-deadlines.ts` (+ `.spec.ts`) | `shipByOf`, `hoursLeftOf`, `isShipmentLate`; `order-payments.service.ts` passa a usar `shipByOf` | R3, R10, R18 |
| `src/domains/marketplace/sales/` | `sales.validator.ts` (aba, período, paginação, `agencyId`), `sales.repository.ts` (lista, contagens, resumo, detalhe, remetente, trava `FOR UPDATE`, gravação do envio, postagem condicionada), `sale.view.ts` (itens, detalhe, nome do comprador, remetente), `sales.service.ts` (lista e detalhe), `shipping-label.service.ts` (agências, compra, impressão), `shipping-posting.service.ts` (webhook), `local-posting-simulator.ts`, `sales.controller.ts`, `sales.routes.ts`, `shipping-webhook.{controller,routes}.ts`, `sales.swagger.ts`, `sales.errors.ts` (`SenderDataRequiredError`), `sales.module.ts` (`basePath: '/sales'`) e `shipping-webhook.module.ts` (`basePath: '/shipping'`) | R1–R11, R14–R21, R23, R25 |
| `src/providers/mail/templates/order-shipped.mail.ts` (+ `.spec.ts`) | e-mail do envio ao comprador | R7 |
| `src/app.ts` · `src/routes.ts` | corpo cru no caminho do webhook; registra os módulos | R1, R21 |
| `database/seeds/data/marketplace.json` · `marketplace.seed.ts` | vendas da Elisa em todos os status: o `PAID` de 30 h que já existe, um `PAID` há 74 h (atrasado), um `PAID` da Jadlog, um `SHIPPED` da Jadlog, um `COMPLETED`, um `CANCELED` e um de 40 dias | R2, R3, R10, R14, R15 |

## Frontend — `apps/cromocard-frontend`

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `src/routes/paths.ts` · `src/app/layouts/SiteShell/siteMenu.ts` | `paths.seller.sales = '/vendedor/pedidos'` e o item "Pedidos e envios" (só `SELLER`) | R24 |
| `src/features/marketplace/sales/sales.{types,api,queries,labels,format}.ts` | tipos do contrato, chamadas, TanStack Query (lista com `keepPreviousData`, detalhe, agências, compra, impressão), textos (L9) e formatação (prazo em horas, "poste até", número, transportadoras) | R2–R9, R14–R23 |
| `pages/SalesPage/` + `hooks/useSalesPage.ts` | frame `675-7139`: selo, cartões (`KpiCard`), abas em pílula, filtro de período (`Select`), tabela que vira cartões no celular, ações, paginação, vazio, carregando e erro | R2, R3, R14–R16, R22, R23 |
| `components/SalesSummaryCards/` · `SalesTable/` · `SaleStatusCell/` | partes da página | R2, R3, R14 |
| `components/GenerateLabelModal/` + `hooks/useGenerateLabel.ts` | frame `675-7788`: cabeçalho, carta e comprador, selo, endereço, frete, pacote, remetente, aviso do líquido, agência da Jadlog, aviso do remetente, recusa com o motivo, botão em carregamento e travado; modo só de leitura (Ver detalhes) | R4, R5, R9, R16, R17, R19, R20 |
| `components/LabelGeneratedView/` | frame `1112-9466`: código e serviço, "poste até", "Fechar" e "Imprimir etiqueta" (abre o link numa nova aba) | R6, R8, R18 |
| `src/features/marketplace/marketplace.routes.ts` | rota `/vendedor/pedidos` na área do vendedor | R24 |

## Testes

| Critério | O que o teste verifica | Onde |
|---|---|---|
| CA1, CA14 | contagens das abas, cartões e "Envie em até 47h" | `sales.service.spec.ts` · `order-deadlines.spec.ts` · `SalesPage.spec.tsx` · integração |
| CA2, CA17, CA22 | detalhe com pacote, remetente, líquido, dias e nome do comprador | `sales.service.spec.ts` · `sale.view.spec.ts` · `GenerateLabelModal.spec.tsx` |
| CA3, CA18 | compra no falso, pedido `SHIPPED` com os 4 campos, e-mail depois do commit, "Etiqueta gerada" com "poste até" | `shipping-label.service.spec.ts` · integração · `GenerateLabelModal.spec.tsx` · `LabelGeneratedView.spec.tsx` |
| CA4 | "Imprimir etiqueta" abre o link | `LabelGeneratedView.spec.tsx` · integração |
| CA5 | recusa com o motivo, pedido `PAID`, sem e-mail | `shipping-label.service.spec.ts` · integração · `GenerateLabelModal.spec.tsx` |
| CA6 | `PAID` há 3 dias sem etiqueta é atrasado | `order-deadlines.spec.ts` |
| CA7 | `SHIPPED` responde `422` sem nova compra | `shipping-label.service.spec.ts` · integração |
| CA8 | `401`, `403` para `CUSTOMER`, `404` para outro vendedor | integração |
| CA9 | vazio, carregando e erro | `SalesPage.spec.tsx` |
| CA10 | duas compras simultâneas compram uma etiqueta só; botão travado | integração · `GenerateLabelModal.spec.tsx` |
| CA15 | período de 30 e de 90 dias | integração · `SalesPage.spec.tsx` |
| CA16 | "Acompanhar" e "Ver detalhes" | `SalesPage.spec.tsx` · `GenerateLabelModal.spec.tsx` |
| CA19 | agência obrigatória na Jadlog e cidade sem agência | `shipping-label.service.spec.ts` · integração · `GenerateLabelModal.spec.tsx` |
| CA20 | remetente sem telefone: aviso e `422` sem chamar o provider | `shipping-label.service.spec.ts` · `GenerateLabelModal.spec.tsx` |
| CA21 | postagem assinada, repetida, desconhecida e assinatura inválida | `shipping-posting.service.spec.ts` · `melhor-envio.shipping-provider.spec.ts` · integração |
| CA23 | item do menu só para `SELLER` | `SiteShell.spec.tsx` |
| CA11–CA13 | print em 1280 px igual aos frames e matriz de responsividade | navegador (Fases 6 e 7) |

## Decisões técnicas

- **Domínio `marketplace/sales`**, separado de `orders` (compras), porque o ator, as rotas e as regras são outros; os dois
  leem a mesma tabela por repositories próprios (ADR-005).
- **Trava do pedido** na compra (ADR-080); a postagem usa o update condicional do ADR-077.
- **Webhook com corpo cru**, como o da Stripe, porque a assinatura é calculada sobre os bytes recebidos.
- O link de impressão do Melhor Envio é temporário, por isso é pedido a cada "Imprimir etiqueta".

## Desvios durante o código

- **Formato de `details`:** os erros do projeto levam `details` como lista de `{ field, message }` (`AppError`). Por isso
  `SHIPPING_LABEL_REJECTED` traz `[{ field: 'reason', message: <motivo> }]` e `SENDER_DATA_REQUIRED` traz um item por
  campo que falta (`cpf`, `phone`, `address`), no lugar de `details.reason` e `details.missing`.
- **Assinatura inválida do webhook:** `400 INVALID_SIGNATURE`, igual ao webhook da Stripe (R21 e CA21 já corrigidos na
  spec antes do código).
- **Página de exemplo da etiqueta falsa:** com `SHIPPING_DRIVER=fake`, a API serve `GET /api/v1/shipping/fake-labels/:id`,
  para "Imprimir etiqueta" abrir algo no PC de cada pessoa; com o Melhor Envio a rota não existe.
- **`MELHOR_ENVIO_WEBHOOK_SECRET` obrigatório com `SHIPPING_DRIVER=melhor-envio`** (revisão do #64, 01/12/2026): a API
  não sobe sem ele, como o token. Homologação já tem o segredo; produção precisa dele antes do primeiro deploy.
- **Interface do frete separada** em `ShippingQuoteProvider` (cotação, usada pelo checkout) e `ShippingLabelProvider`
  (etiqueta, agências e webhook), com `ShippingProvider` = as duas (ISP). O cliente HTTP do Melhor Envio saiu do provider
  para `melhor-envio.client.ts`, e a cotação para `melhor-envio.quote.ts`.
- **`runInTransaction` aceita `{ timeout }`**, e o tempo-limite da compra da etiqueta vem do pior caso do Melhor Envio
  (`/cart`, `/checkout` e `/generate` mais as consultas do rastreio, com as pausas), calculado no provider e passado
  pelo módulo, no lugar dos 60 s fixos (ADR-080, item 4; revisão do #64).
- **Retomada da etiqueta paga** (R27, L23, ADR-093): `ShippingLabelProvider.resumeLabel(labelId)` gera e rastreia uma
  etiqueta já paga. O provider lança `LabelPaidError` com o id quando um passo depois do pagamento falha, e o service
  grava o id com o pedido ainda Pago. A recusa da geração apaga o id e registra a etiqueta em log.
- **Serviços da cotação do checkout** (L25): `services=1,2,3,4,17` na cotação da CCD072, em commit próprio.
- **Comprador sem CPF ou telefone** (R26): `422 BUYER_DATA_REQUIRED`, como o `SENDER_DATA_REQUIRED`.
- **Rastreio nulo** (R28): sem `tracking` nem `self_tracking`, o código e o link ficam nulos até o `order.posted`.
- **E-mail "Você vendeu" da CCD072:** o link passou de `/pedidos/:id` (detalhe do comprador, que responde 404 ao vendedor)
  para `/vendedor/pedidos`, em commit próprio.
- **Seed:** os pedidos ganharam `shippingService` (pelo nome do frete, com os ids do frete falso) e, nos enviados,
  `shippingLabelId`, para a impressão e o webhook funcionarem com os dados de exemplo.
- **Frontend: impressão no modal.** O botão "Imprimir etiqueta" fica no rodapé do `GenerateLabelModal`, que também serve
  ao "Ver detalhes"; por isso o CA4 é testado em `GenerateLabelModal.spec.tsx`, e o `LabelGeneratedView` mostra só o
  quadro do rastreio (CA18).
- **Frontend: peças do modal.** O resumo do pedido (carta, endereço, frete, pacote e aviso) saiu para `LabelSummary` e
  os campos de agência e remetente para `LabelFields`, para respeitar o limite de 25 linhas por função.
- **Frontend: tamanho e cores do modal.** O `OverlayDialog` ganhou o tamanho `label` (37,5rem, a largura do frame
  `675-7788`) e os tokens `--color-notice-teal-*`, `--color-tracking-background` e `--color-tracking-border`, medidos no
  Figma; o ícone do cabeçalho é a seta `arrowUpward`, nova no `Icon`.
- **Frontend: motivo do "Criar anúncio" desabilitado.** No estado vazio, sem a conta de recebimento pronta, o botão
  mostra embaixo o mesmo motivo da Visão geral ("Conecte sua conta de recebimento para publicar anúncios"), para o
  `aria-describedby` apontar para um texto que existe.
- **Frontend: tipografia e alturas medidas no Figma.** Na abertura dos PRs, as medidas foram lidas camada por camada nos
  frames `675-7139`, `675-7788` e `1112-9466` (textos de 10 a 13 px, linha de 83 px, cabeçalho da tabela de 44 px, abas
  num grupo com 4 px de respiro, botões do modal de 12 px e ícone de 40 px), e a tela foi ajustada até as alturas
  baterem com o frame.
- **Frontend: pedido vencido no modal.** O subtítulo diz "Pedido #PED-… • prazo de envio vencido", como a lista, no
  lugar de "prazo para envio: 0h".
