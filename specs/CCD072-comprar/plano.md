# Plano — CCD072 Comprar

- **Spec:** [spec.md](spec.md), Aprovada em 28/11/2026 (L1–L21 decididas)
- **Repositórios:** backend · frontend (lidos da `develop` de 28/11/2026)
- **Data:** 2026-11-22, refeito em 2026-11-28 · **Autor:** Daniel Andrade

## Solução

O detalhe do anúncio (`/anuncios/:id`) passa a existir com o que o frame `1112-5772` mostra: os dados vêm de
`GET /listings/:id`, e os outros anúncios, do `GET /cards/:id/listings?excludeListingId=` da CCD030. "Comprar" abre o
checkout (`/anuncios/:id/checkout`), que carrega o anúncio, os endereços (`/me/addresses`) e se falta o CPF, e cota o
frete no Melhor Envio para o endereço escolhido. "Ir para o pagamento" chama `POST /orders`: numa transação, o backend
cota de novo, baixa uma unidade (reserva, ADR-077), grava o pedido `AWAITING_PAYMENT` com o `code` sequencial (ADR-076)
e o pagamento `PENDING`, cria a sessão do Stripe Checkout e devolve a URL. O webhook da Stripe fecha o ciclo:
`completed` deixa o pedido `PAID` e manda o e-mail ao vendedor; `expired` cancela, rejeita o pagamento e devolve a
unidade. Na volta, `/pedidos/:id/pagamento` mostra "Confirmando o pagamento…", "Pagamento confirmado" ou "Pagamento não
concluído". Stripe e Melhor Envio já estão atrás do `PaymentProvider` e do `ShippingProvider` (T3 e T4, PR #43).

## Dependências

- **Já na `develop`:** `listings`, `orders`, `payments`, `addresses` e `card_conditions` no `schema.prisma`, com seed
  (`marketplace.seed.ts`); `PaymentProvider`, `ShippingProvider` e o webhook (`payments-webhook.*`, CCD108); validador
  de CPF (`src/shared/validators/cpf.ts`); `GET /cards/:id/listings` (CCD030); `LoginRequiredDialog` e o
  `loginRedirect` (CCD030); `MailProvider` (ADR-059).
- **Criado aqui no lugar de outras stories:** o detalhe do anúncio, mínimo (L16, CCD079); listar e cadastrar endereços
  (L17, CCD048).
- **PRs abertos de outras pessoas que mexem perto:** criação de anúncio (backend #55, frontend #40). Para não conflitar,
  o código desta story fica em arquivos novos (`listing-detail.*`, `checkout.*`, `orders.*`, `addresses.*`) e só soma
  linhas nos arquivos compartilhados (`routes.ts`, `seed-id.ts`, `marketplace.routes.ts`).
- **CCD073 (frontend #39):** quando entrar, "Entrar em contato" passa a usar o botão dela (R30).

## Dados

| Tabela | Migration | Observação |
|---|---|---|
| `orders` | `add_code_to_orders`: coluna `code serial` única (ADR-076) | as linhas do seed ganham número na própria migration |
| `orders`, `payments`, `listings` | — | passam a ser gravadas: pedido, pagamento, reserva (R10–R12, R19) |
| `addresses` | — | `GET` e `POST /me/addresses` (R26); endereço principal do vendedor = CEP de origem e cidade exibida |
| `users` | — | `cpf` gravado na transação do pedido (R7); `status`/`deleted_at` do vendedor escondem o anúncio (R2) |

## Regras

- **Quem compra** (R1): `authenticate` + `authorize('CUSTOMER', 'SELLER')`. Conta suspensa ou bloqueada →
  `403 ACCOUNT_INACTIVE` (o `authenticate` já recusa; conferir no teste).
- **Anúncio** (R2): uma função `findPurchasable(listingId)` no repositório: inexistente, excluído ou de vendedor não
  `ACTIVE`/excluído → `404 LISTING_NOT_FOUND`; `PAUSED`, `CLOSED` ou `available_quantity = 0` →
  `422 LISTING_UNAVAILABLE`; `seller_id` = comprador → `422 OWN_LISTING`. O detalhe (`GET /listings/:id`) usa a mesma
  leitura, mas devolve o pausado e o esgotado com `availability`, para a tela mostrar "Indisponível" (R16).
- **Endereços** (R26): `GET /me/addresses` lista os não excluídos, o principal primeiro; `POST /me/addresses` valida
  rótulo (até 60), CEP (8 dígitos, com ou sem hífen, gravado `00000-000`), rua, número, bairro, cidade, UF (2 letras),
  complemento opcional; o primeiro endereço do usuário nasce `is_primary`.
- **CPF** (R7): `cpfRequired = users.cpf == null`. No `POST /orders`, CPF ausente com `cpfRequired` ou com dígitos
  errados → `400 VALIDATION_ERROR` no campo `cpf`; já usado por outra conta → `409 CPF_TAKEN`, o mesmo código do cadastro. Gravado na transação do
  pedido. O CPF não entra nos logs (o redact do pino já cobre `cpf`; conferir).
- **Cotação** (R8, R18, R24, R28): origem = CEP do endereço principal do vendedor (sem ele →
  `422 SELLER_WITHOUT_ADDRESS`); pacote 16 × 11 × 2 cm, 0,1 kg; valor declarado = preço em centavos. Lista vazia →
  `422 NO_SHIPPING_AVAILABLE`; erro do provider → `502 SHIPPING_PROVIDER_ERROR`. `price` em string decimal convertida
  de centavos sem ponto flutuante.
- **Criar o pedido** (R5, R10, R17): numa transação: `findPurchasable`; cota de novo e acha o `shippingServiceId`
  (não achou → `422 NO_SHIPPING_AVAILABLE`); grava o CPF se veio; `updateMany` de reserva (zero linhas →
  `422 LISTING_UNAVAILABLE`); cria o pedido (`shipping_method` = `"<carrier> <service>"`, `shipping_service` =
  `serviceId`) e o pagamento `PENDING`; cria a sessão (`expiresAt` = agora + 30 min, duas linhas, `success_url` e
  `cancel_url` = `<WEB_URL>/pedidos/:id/pagamento` com `?retorno=sucesso|cancelado`) e grava `gateway_reference`. Se a
  Stripe falha, a transação desfaz tudo → `502 PAYMENT_PROVIDER_ERROR`.
- **Webhook** (R12, R13, R19, ADR-077): `completed` → `updateMany` do pedido `AWAITING_PAYMENT` → `PAID` (`paid_at`) e
  pagamento → `APPROVED` (`charge_id`, `paid_at`); só com 1 linha afetada, o e-mail ao vendedor sai depois do commit
  (`afterCommit`). `expired` → `updateMany` `AWAITING_PAYMENT` → `CANCELED` (`cancel_reason = 'pagamento não
  concluído'`), pagamento `REJECTED` e `available_quantity + 1`, tudo só com 1 linha afetada. Evento sem pedido → log e
  `200`.
- **Volta pelo `cancel_url`** (R19, L4): `POST /orders/:id/cancel-checkout` expira a sessão na Stripe e aplica o mesmo
  cancelamento do `expired` (idempotente); pedido que não está `AWAITING_PAYMENT` devolve o estado atual sem erro.
- **E-mail** (R29): `order-paid-seller.mail.ts`, assunto "Você vendeu <carta> — envie até <DD/MM>" (paid_at + 2 dias,
  fuso de São Paulo), corpo com `#PED-00001`, carta, valor e o link `<WEB_URL>/pedidos/:id` (a tela é da CCD077).
- **Resultado** (R14, R20, R27): `GET /orders/:id` só para o comprador (`404 ORDER_NOT_FOUND` para os outros).

## Contrato da API

Convenções do ADR-011; dinheiro como string decimal (`"1750.00"`).

```ts
ListingDetail = { id, price, availableQuantity, availability: 'AVAILABLE' | 'UNAVAILABLE',
  card: { id, name, number, frontImageUrl, album: { title } | null, category: { name } | null,
          rarity: { name } | null, language: { name } | null },
  condition: { name } | null, seller: { id, username, location: { city, state } | null } }
Address = { id, label, zipCode, street, number, complement, neighborhood, city, state, isPrimary }
Checkout = { listing: { id, price, card: { id, name, number, frontImageUrl, albumTitle }, condition: { name } | null,
  seller: { id, username, location } }, addresses: Address[], defaultAddressId: string | null, cpfRequired: boolean }
ShippingOption = { serviceId, carrier: 'Correios' | 'Jadlog', service, price, deliveryDays }
OrderResult = { id, code, status, cardName, totalAmount, cancelReason, listingId }
```

| Método e caminho | Acesso | Entrada | Sucesso | Erros | Requisitos |
|---|---|---|---|---|---|
| `GET /api/v1/listings/:id` | público | — | `200` `{ data: ListingDetail }` | `404 LISTING_NOT_FOUND` | R16, R25 |
| `GET /api/v1/cards/:id/listings` (CCD030) | público | `excludeListingId` | `200`, agora com `seller.location` | — | R25 |
| `GET /api/v1/me/addresses` | `authenticate` + `authorize('CUSTOMER', 'SELLER')` | — | `200` `{ data: Address[] }` | `401`, `403` | R6, R26 |
| `POST /api/v1/me/addresses` | `authenticate` + `authorize('CUSTOMER', 'SELLER')` | `{ label, zipCode, street, number, complement?, neighborhood, city, state }` | `201` `{ data: Address }` | `400 VALIDATION_ERROR`, `401`, `403` | R6, R26 |
| `GET /api/v1/listings/:id/checkout` | `authenticate` + `authorize('CUSTOMER', 'SELLER')` | — | `200` `{ data: Checkout }` | `401`, `403`, `404 LISTING_NOT_FOUND`, `422 LISTING_UNAVAILABLE`, `422 OWN_LISTING` | R1–R4, R6, R7 |
| `POST /api/v1/listings/:id/shipping-quotes` | igual | `{ addressId }` | `200` `{ data: ShippingOption[] }` | `400`, `404 LISTING_NOT_FOUND`, `404 ADDRESS_NOT_FOUND`, `422 LISTING_UNAVAILABLE`, `422 OWN_LISTING`, `422 NO_SHIPPING_AVAILABLE`, `422 SELLER_WITHOUT_ADDRESS`, `502 SHIPPING_PROVIDER_ERROR` | R8, R18, R24, R28 |
| `POST /api/v1/orders` | igual | `{ listingId, addressId, shippingServiceId, cpf? }` | `201` `{ data: { order: OrderResult, checkoutUrl } }` | `400 VALIDATION_ERROR`, `401`, `403`, `404`, `409 CPF_TAKEN`, `422 LISTING_UNAVAILABLE`, `422 OWN_LISTING`, `422 NO_SHIPPING_AVAILABLE`, `422 SELLER_WITHOUT_ADDRESS`, `502 SHIPPING_PROVIDER_ERROR`, `502 PAYMENT_PROVIDER_ERROR` | R1, R2, R5, R7, R9–R11, R17 |
| `GET /api/v1/orders/:id` | `authenticate` (só o comprador) | — | `200` `{ data: OrderResult }` | `401`, `404 ORDER_NOT_FOUND` | R14, R20, R27 |
| `POST /api/v1/orders/:id/cancel-checkout` | igual | — | `200` `{ data: OrderResult }` | `401`, `404 ORDER_NOT_FOUND` | R19, R20 |
| `POST /api/v1/payments/webhook` (CCD108) | público, `Stripe-Signature` | corpo cru | `200` `{ received: true }` | `400 INVALID_SIGNATURE` | R12, R13, R19 |

## Backend — `apps/cromocard-backend`

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `database/migrations/<data>_add_code_to_orders/` + `schema.prisma` | `code Int @unique @default(autoincrement())` | R10, R14 |
| `database/seeds/` (`marketplace.json`, `marketplace.seed.ts`) | endereço principal de todo vendedor com anúncio, um cliente sem CPF, anúncios compráveis, pausado e esgotado | R4, R7, R8, R16 |
| `src/domains/marketplace/listings/listing-detail.{repository,service,controller,routes,swagger}.ts` + spec | `GET /listings/:id` e o `findPurchasable` | R2, R16, R25 |
| `src/domains/marketplace/listings/listings.repository.ts` | `seller.location` (cidade e UF do endereço principal) no resumo | R25 |
| `src/domains/users/addresses/addresses.{validator,repository,service,controller,routes,swagger}.ts` + spec | `/me/addresses` | R6, R26 |
| `src/domains/marketplace/orders/checkout.{service,controller,routes,swagger,validator}.ts` + spec | checkout e cotação | R1–R4, R6–R8, R18, R24, R28 |
| `src/domains/marketplace/orders/orders.{errors,repository,service,controller,routes,swagger,validator}.ts`, `orders.package.ts`, `orders.module.ts` + spec | criar pedido, ler o resultado, cancelar a sessão | R5, R7, R9–R11, R14, R17, R19, R20 |
| `src/domains/marketplace/payments/payments-webhook.service.ts` + `order-payments.service.ts` + spec | `completed` e `expired` | R12, R13, R19, R21 |
| `src/providers/mail/templates/order-paid-seller.mail.ts` | e-mail ao vendedor | R29 |
| `src/routes.ts` | registra os módulos novos | R1 |
| `tests/integration/marketplace/{listing-detail,addresses,checkout,orders,orders-webhook}.spec.ts` | fluxo com o banco | todos |

## Frontend — `apps/cromocard-frontend`

Feature `src/features/marketplace/`, no modelo de `src/features/users/` (ADR-040).

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `listings/listing-detail.{types,api,queries}.ts` | `GET /listings/:id` | R25 |
| `listings/pages/ListingDetailPage/` + `components/ListingPurchasePanel/`, `ListingSellerCard/`, `ListingCardFacts/`, `OtherListingsTable/` | frames `1112-5772` e `1112-6152`; "Comprar", "Indisponível", visitante com o `LoginRequiredDialog`, dono sem "Comprar", ações das outras stories em "Em construção" | R3, R15, R16, R25, R30 |
| `orders/checkout.{types,api,queries,schemas,labels,format}.ts` | contrato, chamadas, CPF e textos | R4–R11, R17, R18, R24, R28 |
| `orders/pages/CheckoutPage/` + `components/AddressSelector/`, `AddressFormModal/`, `BuyerCpfField/`, `ShippingOptions/`, `OrderSummary/` | frames `1112-7309` e `1112-7631`; cotação carregando; avisos de sem frete, erro e vendedor sem endereço | R4–R9, R17, R18, R24, R26, R28 |
| `orders/pages/PaymentResultPage/` + `usePaymentResult` | frames `1112-7935` e `1112-8190`; espera de até 30 s; `cancel-checkout` na volta pelo `cancel_url` | R14, R19, R20, R27 |
| `marketplace.routes.ts` · `src/routes/paths.ts` | `/anuncios/:id` (real), `/anuncios/:id/checkout` e `/pedidos/:id/pagamento` com `RequireAuth`; `/pedidos/:id` em construção (CCD077) | R1, R3 |

## Testes

| Critério | O que o teste verifica | Onde |
|---|---|---|
| CA1, CA15 | checkout com carta, condição, vendedor, endereços e opções; resumo; cotação carregando | `checkout.service.spec.ts` · integração · `CheckoutPage.spec.tsx` |
| CA2, CA5, CA9, CA27 | pedido gravado com os valores, `code`, reserva, CPF, corrida da última unidade (`Promise.all`), CPF inválido e em uso | `orders.service.spec.ts` · `orders.spec.ts` (integração) · `BuyerCpfField.spec.tsx` |
| CA3, CA4, CA11, CA12, CA28 | `completed`, `expired`, evento repetido, assinatura inválida, e-mail único, evento ignorado | `order-payments.service.spec.ts` · `orders-webhook.spec.ts` |
| CA6, CA7, CA29 | visitante, indisponível, dono, blocos do frame e ações em construção | `ListingDetailPage.spec.tsx` · `ListingPurchasePanel.spec.tsx` |
| CA8, CA13 | `404`, `422`, `401`, `403`, `SELLER` compra | integração |
| CA10, CA23, CA26 | sem frete, erro do provider, vendedor sem endereço | `checkout.service.spec.ts` · `ShippingOptions.spec.tsx` |
| CA14 | testes com `PAYMENT_DRIVER=fake` e `SHIPPING_DRIVER=fake` | factories (T3, T4) |
| CA24 | espera, confirmação e tempo esgotado | `PaymentResultPage.spec.tsx` (timers falsos) |
| CA25 | endereço novo escolhido e cotado; erros do formulário | `addresses.service.spec.ts` · `AddressFormModal.spec.tsx` |
| CA16–CA22 | print em 1280 px igual aos frames e sem quebra em 375/768/1024 px | validação no navegador (ADR-060, item 5) |

## Decisões técnicas

- Reserva e webhook por update condicional (ADR-077); número do pedido sequencial (ADR-076).
- O frete é cotado de novo no `POST /orders`: o total gravado nunca depende de um valor vindo do navegador.
- A transação do pedido tem `timeout` de 3 × o tempo da Stripe (`STRIPE_TIMEOUT_MS`), porque a chamada e a nova tentativa
  do cliente da Stripe passam dos 5 s padrão do Prisma (revisão do backend #57).
- O nome do álbum sai como `album: { title }` e `albumTitle`, como a coluna `albums.title`, e `/me/addresses` aceita só
  `CUSTOMER` e `SELLER` (o ADMIN não compra): decisão do PO na revisão de codaqui/cromocard-backend#57 (30/11/2026).
- A sessão da Stripe é criada dentro da transação do pedido, depois das escritas e antes do commit; se ela falha, nada fica
  gravado. Se o commit falha depois da sessão criada, a sessão expira sozinha e o webhook não acha o pedido (log).
- O token do Melhor Envio é fixo no sandbox (ADR-072).

## Desvios na implementação

- O detalhe do anúncio não devolve `isOwner`: o frontend compara o id do usuário logado com `seller.id`, e o endpoint fica
  público sem `optionalAuth`.
- A cidade do vendedor vem como `seller.location: { city, state } | null`, e não como `seller.city`, para a tela montar
  "São Paulo - SP" sem quebrar texto.
- O CPF em uso responde `409 CPF_TAKEN`, o mesmo código do cadastro e do BackOffice (decisão do PO na revisão de codaqui/cromocard-workspace#77; o código
  tinha saído `CPF_IN_USE`).
- O provedor de pagamento falso gera um id único por sessão (`cs_fake_<uuid>`): o contador recomeçava a cada processo, e o
  webhook achava um pedido antigo com a mesma sessão.
- O checkout manda um aviso no `state` da navegação quando a carta esgota (`LISTING_UNAVAILABLE`). O detalhe do anúncio
  mostra esse aviso num Toast (R17, CA9).
- Revisão do frontend (codaqui/cromocard-frontend#43):
  - o `409 CPF_TAKEN` traz a mensagem do cadastro; o checkout mostra "Este CPF já está em uso em outra conta." pelo código
    (L9);
  - a consulta do pedido para aos 30 s, e, na volta pelo `cancel_url`, se a Stripe não expirou a sessão (o
    `cancel-checkout` devolve o pedido ainda `AWAITING_PAYMENT`), a tela acompanha o pedido até o webhook decidir (R19, R27);
  - o checkout trata `404`, `LISTING_UNAVAILABLE` e `OWN_LISTING` como "Esta carta não está mais disponível." e os outros
    erros como erro de carga;
  - o modal de endereço recebe a mutação por props (`onSubmit`, `isSubmitting`, `apiError`), como manda o ADR-042, e o
    bloco do vendedor (avatar, nome e cidade) virou o componente `UserIdentity`; os tipos e a cidade do vendedor ficam em
    `marketplace/seller.*`, sem ciclo entre `listings` e `orders`.
