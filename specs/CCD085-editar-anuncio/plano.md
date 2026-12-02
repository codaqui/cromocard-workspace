# Plano — CCD085 Editar Anúncio (agrupa CCD086 Excluir, CCD087 Pausar e CCD088 Reativar)

- **Spec:** [spec.md](spec.md), aprovada em 2026-11-29
- **Repositórios:** backend · frontend (lidos da branch `feature/1384-visualizar-anuncios-ativos` dos dois apps, a CCD076,
  que é a base desta story)
- **Data:** 2026-11-29 · **Autor:** Felipe Consulim (revisão do plano do Daniel, de 22/11/2026, com as decisões do PO)

## Solução

A tela "Meus Anúncios" (`/vendedor/anuncios`) e o `GET /api/v1/me/listings` vêm da CCD076. Esta story acrescenta a coluna
"Ações" em cada linha: "Editar" (e "Repor estoque" no esgotado) abre o modal de edição, que lê `GET /me/listings/:id` e
grava com `PATCH /me/listings/:id`; "Excluir" abre a caixa de exclusão (`DELETE`, soft delete); "Pausar" abre a caixa de
confirmação (`POST /:id/pause`); "Reativar" chama `POST /:id/reactivate` direto. Pausar e excluir conferem os pedidos do
anúncio; reativar confere a conta Stripe. As listagens públicas já mostram só `ACTIVE` com estoque e não excluídos, então
o anúncio pausado ou excluído some delas na hora.

## Dependências

- **CCD076** (PRs abertos: backend#63, frontend#48): `GET /me/listings`, a página "Meus Anúncios", `SellerListingsTable`,
  `ListingTag`, as abas e o `listingsKeys.mine()`. Esta story parte da branch dela ou do `develop` depois do merge.
- **CCD084** (implementada): `seller-listings.*`, `platform-fee.ts`, `listing-photos.ts` (fotos só do próprio vendedor),
  `ListingPhotosField`, `ListingFeeSummary`, `CardCatalogPicker` e o schema do formulário de anúncio.
- **CCD108**: `connectedAccountsService.isReady` (conta Stripe `READY`), já usado na criação.
- **Pedidos** (`orders`): só leitura de `listing_id` e `status`.

## Dados

| Tabela | Já no `schema.prisma`? | Migration | Observação |
|---|---|---|---|
| `listings` | sim | — | `status`, `price`, `available_quantity`, `description`, `condition_id`, `updated_at`, `deleted_at` (R3–R15) |
| `listing_photos` | sim | — | as fotos substituídas ganham `deleted_at`; as novas entram na ordem do corpo (R18) |
| `orders` | sim | — | só leitura de `listing_id` e `status` (R8, R12) |

Sem coluna nova: "Esgotado" é calculado, "Última edição" vem de `updated_at`, e os motivos de pausa e de exclusão não são
gravados (spec, L2–L5).

## Regras

- **Dono** (R1): toda rota filtra `seller_id` = usuário do token e `deleted_at` nulo; anúncio de outro vendedor ou excluído
  responde `404 LISTING_NOT_FOUND`.
- **Transições** (R15): editar e excluir só `ACTIVE` ou `PAUSED`; pausar só `ACTIVE`; reativar só `PAUSED`; fora disso
  `422 INVALID_LISTING_STATUS`.
- **Pausa bloqueada** (R12): pedido `AWAITING_PAYMENT` do anúncio → `422 LISTING_HAS_PENDING_ORDER`. `PAID` não bloqueia.
- **Exclusão bloqueada** (R8): pedido `AWAITING_PAYMENT`, `PAID`, `SHIPPED` ou `DELIVERED` → `422 LISTING_HAS_OPEN_ORDERS`.
  A exclusão grava `deleted_at` no anúncio e nas fotos, numa transação (ADR-015).
- **Reativação** (R13, R14): conta Stripe fora de `READY` → `422 ACCOUNT_RESTRICTED` (L18). Com estoque 0, reativa e o
  anúncio aparece como "Esgotado".
- **Edição** (R3–R5, R18): a carta não muda (o corpo não tem `cardId`); condição, preço (> 0) e quantidade (1 a 99)
  obrigatórios, descrição e fotos (até 4, só do próprio vendedor) opcionais, com o mesmo schema da criação, exceto a descrição: texto vazio grava `null` (L18); as fotos
  enviadas substituem as atuais na ordem do corpo; os pedidos já criados guardam o valor em `items_amount` (R4).

## Contrato da API

Convenções do ADR-011: `/api/v1`, `{ data }`, JSON camelCase, dinheiro como string decimal, erros `{ error, message,
details? }`. Todas as rotas ficam no router `/me/listings` (`authenticate` + `authorize('SELLER')`): `401 UNAUTHORIZED` sem
token e `403 FORBIDDEN` para outro papel (R1).

```ts
SellerListingDetail = SellerListing /* da CCD076 */ & {
  description: string | null; platformFee: string; netAmount: string;
  updatedAt: string; photos: { url: string; sortOrder: number }[];
}
```

### `GET /api/v1/me/listings/:id` — R1, R3

- **Sucesso:** `200 { data: SellerListingDetail }`
- **Erros:** `404 LISTING_NOT_FOUND` (R1)

### `PATCH /api/v1/me/listings/:id` — R3–R6, R15, R18

- **Entrada:** `{ conditionId, price, availableQuantity, description?, photoUrls? }` (as regras do `createListingSchema`,
  sem `cardId`). Campo opcional ausente não muda; `description: ""` apaga a descrição (grava `null`) e `photoUrls` enviado
  substitui as fotos na ordem do corpo
- **Sucesso:** `200 { data: SellerListingDetail }`
- **Erros:** `400 VALIDATION_ERROR` (campo vazio, preço ≤ 0 com "Por favor, insira um valor válido maior que zero",
  quantidade fora de 1 a 99, mais de 4 fotos ou foto de outro vendedor) (R5, R18) · `404 LISTING_NOT_FOUND` (R1) ·
  `404 CARD_CONDITION_NOT_FOUND` · `422 INVALID_LISTING_STATUS` (R15)

### `DELETE /api/v1/me/listings/:id` — R7–R9, R15

- **Sucesso:** `204`
- **Erros:** `404 LISTING_NOT_FOUND` · `422 INVALID_LISTING_STATUS` · `422 LISTING_HAS_OPEN_ORDERS` (R8)

### `POST /api/v1/me/listings/:id/pause` — R10–R12, R15

- **Sucesso:** `200 { data: SellerListing }`
- **Erros:** `404 LISTING_NOT_FOUND` · `422 INVALID_LISTING_STATUS` · `422 LISTING_HAS_PENDING_ORDER` (R12)

### `POST /api/v1/me/listings/:id/reactivate` — R13–R15

- **Sucesso:** `200 { data: SellerListing }`
- **Erros:** `404 LISTING_NOT_FOUND` · `422 INVALID_LISTING_STATUS` · `422 ACCOUNT_RESTRICTED` (R14, L18)

## Backend — `apps/cromocard-backend`

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `database/seeds/data/marketplace.json` | anúncio esgotado da Elisa (o ativo com pedido `AWAITING_PAYMENT`, `elisa-pikachu`, já existia) | R12, R17 |
| `src/domains/marketplace/listings/seller-listings.validator.ts` | `updateListingSchema` (o `createListingSchema` sem `cardId`, com a descrição vazia virando `null`) e `listingIdParamsSchema` | R5, R18 |
| `seller-listings.errors.ts` | `InvalidListingStatusError`, `ListingHasPendingOrderError`, `ListingHasOpenOrdersError` e `ReactivationAccountRestrictedError` (`ACCOUNT_RESTRICTED`, L18); o `ListingNotFoundError` é o do `listing-detail.errors.ts` | R1, R8, R12, R14, R15 |
| `seller-listing-actions.repository.ts` | `findOwned`, `lockOwned` (`FOR UPDATE`), `update` com troca de fotos, `softDelete` (anúncio e fotos), `setStatus`, `countOrders(listingId, statuses)` | R3, R4, R8, R10, R12, R13 |
| `seller-listings.status.ts` (+ `.spec.ts`) | regras puras das transições (pode editar, excluir, pausar, reativar) | R15 |
| `seller-listing-actions.service.ts` · `seller-listings.manage.spec.ts` | `getDetail`, `update`, `remove`, `pause`, `reactivate`, num service próprio para não inchar o da criação e da lista | R1, R3–R5, R8, R10, R12–R15, R18 |
| `seller-listing-actions.controller.ts` · `seller-listing-actions.swagger.ts` · `seller-listings.routes.ts` · `.module.ts` | as cinco rotas novas, no mesmo router `/me/listings` | R1, R3–R15 |
| `tests/integration/marketplace/seller-listings-manage.spec.ts` | integração das ações, com o anúncio sumindo da listagem pública `GET /cards/:id/listings` | CA2–CA11, CA19, CA22, CA23 |

## Frontend — `apps/cromocard-frontend`

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `src/features/marketplace/listings/listings.{types,api,queries,labels}.ts` | `SellerListingDetail`, `getMine`, `update`, `remove`, `pause`, `reactivate`, as mutações (que invalidam `listingsKeys.mine()`) os 4 avisos de sucesso da L11 (os textos de erro chegam no `message` da API) e o formato "hoje às"/"ontem às" da última edição | R3–R14 |
| `listings.schemas.ts` | `updateListingSchema`, espelho do validator (a descrição apagada vai vazia) | R4, R5 |
| `hooks/useEditListingForm.ts` · `hooks/useConditionOptions.ts` | formulário do editar (valores atuais, erros da API, foco na quantidade) e as opções de condição, compartilhadas com a criação | R3, R5, R17 |
| `components/SellerListingActions/` | coluna "Ações" da `SellerListingsTable`: Editar, Pausar ou Reativar, Repor estoque no esgotado, Excluir | R2, R10, R13, R17 |
| `components/EditListingModal/` | modal do frame `675-4218`: carta só para leitura, condição, preço com `ListingFeeSummary`, quantidade, descrição, `ListingPhotosField` com "Clique para trocar a foto" e "✓ Foto atual mantida", "Última edição", "Descartar" e "Salvar Alterações"; foco na quantidade quando vem de "Repor estoque" | R3–R6, R17, R18 |
| `components/DeleteListingDialog/` | caixa do frame `675-2112`, com "Entendo que esta ação não pode ser desfeita" habilitando "Excluir definitivamente"; sem o motivo | R7–R9 |
| `components/PauseListingDialog/` | caixa do frame `675-2808` sem o motivo, com "Cancelar" e "Pausar anúncio" | R10, R12, R19 |
| `hooks/useSellerListingActions.ts` · `components/SellerListingDialogs/` · `components/ListingActionDialog/` | abre os modais, chama as mutações e mostra o `Toast` de sucesso ou de erro (reativação direta); o diálogo base traz o cartão do anúncio para Excluir e Pausar | R4, R8, R10, R12–R14 |
| `components/SellerListingsTable/` | recebe a coluna de ações | R2 |

- **Componentes reaproveitados:** `Modal`, `ConfirmDialog`, `Checkbox`, `Toast`, `Button` e, da CCD084, `ListingPhotosField`,
  `ListingFeeSummary` e `ConditionChips`.
- **Diferenças aceitas** (spec, Telas): sem os motivos de pausa e de exclusão, sem visitas no rodapé, reativação sem caixa.

## Testes

| Critério | O que o teste verifica | Onde |
|---|---|---|
| CA1 | ações certas por status (ativo: Editar, Pausar, Excluir; pausado: Editar, Reativar, Excluir) | `SellerListingActions.spec.tsx` |
| CA2, CA22 | editar o preço mostra taxa e líquido, grava, e o pedido aberto mantém `items_amount` | `seller-listings.manage.spec.ts` · integração · `EditListingModal.spec.tsx` |
| CA3 | campo vazio, preço 0 e `400` | `EditListingModal.spec.tsx` · integração |
| CA4, CA5, CA18, CA19 | exclusão com a caixa, cancelar, `deleted_at` e o bloqueio com pedido aberto | `seller-listings.manage.spec.ts` · integração · `DeleteListingDialog.spec.tsx` |
| CA6, CA7, CA24 | pausar some da listagem pública; pedido aguardando pagamento bloqueia com `422`; cancelar mantém | integração · `PauseListingDialog.spec.tsx` |
| CA8, CA9, CA23 | reativar volta às buscas; conta não pronta recusa; sem estoque vira Esgotado | `seller-listings.manage.spec.ts` · integração · `useSellerListingActions.spec.tsx` |
| CA10 | transições inválidas respondem `422` | `seller-listings.status.spec.ts` · integração |
| CA11 | `401`, `403` e `404` de outro vendedor | integração |
| CA12 | vazio, carregamento e erro da lista | já cobertos pela CCD076 (`MyListingsPage.spec.tsx`) |
| CA20 | "Repor estoque" abre o editar com o foco na quantidade | `SellerListingActions.spec.tsx` · `EditListingModal.spec.tsx` |
| CA21 | troca de foto, "✓ Foto atual mantida", "Descartar" e carta só para leitura | `EditListingModal.spec.tsx` |
| CA13–CA17 | print em 1280 px igual aos frames, sem quebra em 375/768/1024 px | validação no navegador (`/cromocard-desenvolver`, fases 6 e 7) |

## Decisões técnicas

- As quatro user stories usam o domínio `seller-listings` da CCD084, com as ações como `POST /:id/<acao>` (ADR-011).
- As regras de transição ficam num arquivo puro (`seller-listings.status.ts`), testado sem banco.
- A troca de fotos no `PATCH` marca as antigas com `deleted_at` e grava as novas, para o histórico seguir o soft delete
  (ADR-015).

Nenhuma decisão de arquitetura nova: não há ADR a propor.
