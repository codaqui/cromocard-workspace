# Plano — CCD076 Visualizar Anúncios Ativos

- **Spec:** [spec.md](spec.md), aprovada em 2026-11-29
- **Repositórios:** backend (lido de `origin/develop`, `cd4f870`) · frontend (lido de `origin/develop`, `eae0d71`)
- **Data:** 2026-11-29 · **Autor:** Felipe Consulim (revisão do plano do Daniel, de 22/11/2026, com as decisões do PO)

## Solução

O vendedor abre "Meus Anúncios" (`/vendedor/anuncios`) pelo menu ou pelo indicador "Anúncios Ativos" da Visão geral. A
tela chama `GET /api/v1/me/listings` com a aba (`status`), a busca (`q`), a ordenação (`sort`) e a página, e mostra os
cartões e as abas com os totais de `meta.counts`. O backend lê `listings` do próprio vendedor, calcula "Esgotado" como
`ACTIVE` com `available_quantity = 0` e não muda o banco. A aba "Ativos" é a desta story; as outras abas usam o mesmo
endpoint, e os botões de ação de cada linha entram com a CCD085.

## Dependências

- **CCD084** (implementada): `listings`, `listing_photos`, `card_conditions` e o domínio `seller-listings`, com o router
  `/me/listings` já protegido por `authenticate` + `authorize('SELLER')`.
- **CCD108** (em implementação): a Visão geral do vendedor (`SellerOverviewPage`), onde entra o indicador "Anúncios
  Ativos".
- **CCD085**: reaproveita este endpoint e esta tela. O contrato abaixo é o do plano da CCD085, só com os campos que a
  CCD076 usa; a CCD085 acrescenta `coverUrl` e `updatedAt` quando precisar.

## Dados

| Tabela | Já no `schema.prisma`? | Migration | Observação |
|---|---|---|---|
| `listings` | sim | — | `seller_id`, `status`, `available_quantity`, `price`, `created_at`, `deleted_at` (R3, R7, R8, R10) |
| `cards` · `albums` · `card_conditions` | sim | — | `cards.name`, `front_image_url`; `albums.title` (coleção, nula na carta avulsa); `card_conditions.name` (R4, R9) |

Nenhuma migration. O único índice de `listings` é `(card_id, status, price)`; a consulta por vendedor usa a FK
`seller_id`, e o volume do MVP não pede índice novo.

## Regras

- **Dono** (R3): sempre `seller_id` = usuário do token e `deleted_at` nulo; anúncio de outro vendedor nunca aparece.
- **Abas** (R8):

  | `status` | Filtro |
  |---|---|
  | `ACTIVE` | `status = ACTIVE` e `available_quantity > 0` |
  | `PAUSED` | `status = PAUSED` |
  | `SOLD_OUT` | `status = ACTIVE` e `available_quantity = 0` |
  | sem `status` (Todos) | `status` em `ACTIVE` ou `PAUSED` |

  `CLOSED` não aparece em nenhuma aba.
- **Contagens** (R7, R8): `meta.counts` traz `active`, `paused`, `soldOut` e `activeThisWeek` (ativos com `created_at`
  nos últimos 7 dias), sempre do vendedor inteiro, sem a busca. "Todos" = `active + paused + soldOut`.
- **Busca** (R9): `q` (até 100 caracteres) filtra por `cards.name` ou `albums.title`, sem diferenciar maiúsculas
  (`contains`, `mode: 'insensitive'`).
- **Ordenação** (R10): `-createdAt` (padrão, "Mais recentes"), `price` ("Menor preço"), `-price` ("Maior preço"); o
  desempate é sempre `id`.
- **Paginação** (R4): 20 por página (ADR-011), com `paginationQuerySchema`.

## Contrato da API

### `GET /api/v1/me/listings` — R1, R3, R4, R7–R10

- **Acesso:** `authenticate` + `authorize('SELLER')` (router existente)
- **Entrada (query):** `status` (`ACTIVE` | `PAUSED` | `SOLD_OUT`, opcional), `q` (opcional), `sort` (`-createdAt` |
  `price` | `-price`, padrão `-createdAt`), `page`, `pageSize`
- **Sucesso:** `200`

  ```json
  {
    "data": [{
      "id": "uuid",
      "card": { "id": "uuid", "name": "Charizard VMAX Shiny", "frontImageUrl": "https://…", "album": { "title": "Destinos Brilhantes" } },
      "condition": { "id": "uuid", "name": "Mint" },
      "price": "1850.00",
      "availableQuantity": 1,
      "status": "ACTIVE",
      "soldOut": false,
      "createdAt": "2026-11-29T12:00:00.000Z"
    }],
    "meta": {
      "page": 1, "pageSize": 20, "total": 86, "totalPages": 5,
      "counts": { "active": 86, "paused": 14, "soldOut": 3, "activeThisWeek": 6 }
    }
  }
  ```

  `card.album` é `null` na carta avulsa.
- **Erros:** `400 VALIDATION_ERROR` (`status`, `sort` ou paginação inválidos) · `401 UNAUTHORIZED` sem token · `403 FORBIDDEN`
  para quem não é `SELLER` — R1

## Backend — `apps/cromocard-backend`

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `src/domains/marketplace/listings/seller-listings.validator.ts` | `listSellerListingsQuerySchema` (`status`, `q`, `sort` + `paginationQuerySchema`) | R4, R8–R10 |
| `seller-listings.repository.ts` | `sellerListingSelect` (carta com `frontImageUrl` e `album.title`, condição, `createdAt`); `findPageBySeller(sellerId, filter, query)` e `countBySeller(sellerId, since)` no `SellerListingsRepository` | R3, R4, R7–R10 |
| `seller-listings.tabs.ts` · `seller-listings.service.ts` + `seller-listings.list.spec.ts` | `filterForTab` e `isSoldOut`; `list(sellerId, query)`: filtro por aba, `soldOut` calculado, `meta` com `counts` | R3, R4, R7, R8 |
| `seller-listings.controller.ts` | `list` com `okWithMeta` | R1, R4 |
| `seller-listings.routes.ts` | `router.get('/', controller.list)` | R1 |
| `seller-listings.swagger.ts` | `GET /me/listings` com a query, a resposta e os erros | R1, R4 |
| `tests/integration/marketplace/seller-listings-list.spec.ts` | casos do `GET` | CA1–CA4, CA8–CA10 |

## Frontend — `apps/cromocard-frontend`

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `src/routes/paths.ts` | `paths.seller.listings: '/vendedor/anuncios'` | R2 |
| `src/features/marketplace/listings/listings.types.ts` | `SellerListing`, `SellerListingsParams`, `SellerListingsMeta` (`counts`) | R4, R7, R8 |
| `listings.labels.ts` | rótulos das abas, dos status ("Ativo", "Pausado", "Esgotado"), da ordenação e o vazio "Não existem anúncios ativos no momento." | R5, R8, R10 |
| `listings.api.ts` · `listings.queries.ts` | `listMine(params)` e `listingsKeys.mine(params)` / `useSellerListings` | R3, R4 |
| `components/SellerListingsSummary/` | os três cartões (`KpiCard`) com "+N esta semana", "Fora do marketplace" e "Sem estoque" | R7 |
| `components/SellerListingsTable/` | `DataTable` com Carta (imagem, nome e coleção), Condição, Preço (`formatReais`), Estoque e Status (`Badge`); `LoadingState`, `ErrorState` e `EmptyState` | R4, R5 |
| `pages/MyListingsPage/` | cabeçalho (selo "VENDEDOR • N ativos • N pausados", título, descrição, `CreateListingTrigger` da CCD084), cartões, `Tabs` com totais, `SearchBar`, `Select` de ordenação, tabela, "Mostrando N de T anúncios" e `Pagination`; aba "Ativos" ao abrir pelo indicador | R2, R4, R6–R10 |
| `listings.routes.ts` (novo) · `marketplace.routes.ts` | rota lazy `paths.seller.listings` em `sellerRoutes` | R2 |
| `src/app/layouts/SiteShell/siteMenu.ts` | item "Meus anúncios" (ícone do frame) no grupo Vendedor | R2 |
| `components/ActiveListingsIndicator/` + `SellerOverviewPage` | indicador "Anúncios Ativos" ("N cartas", "N pausados • N esgotados"), com `useSellerListings({ status: 'ACTIVE', pageSize: 1 })`, levando a `/vendedor/anuncios?aba=ativos` | R2, R11 |

- **Rotas:** `/vendedor/anuncios` entra em `sellerRoutes`, que já ficam atrás do guard do papel `SELLER`. A aba fica na URL (`?aba=ativos`), para o indicador abrir direto na aba "Ativos"; a busca, a ordenação e a página
  ficam no estado da página, como na lista de usuários.
- **Componentes reaproveitados:** `KpiCard`, `Tabs`, `SearchBar`, `Select`, `DataTable`, `Badge`, `Pagination`,
  `EmptyState`, `LoadingState`, `ErrorState` e o `CreateListingTrigger` da CCD084.
- **Diferenças aceitas** (spec, Telas): sem "Visitas", sem "Exportar CSV" e sem a coluna "Ações", que entra com a CCD085.

## Testes

| Critério | O que o teste verifica | Onde |
|---|---|---|
| CA1 | 3 ativos com estoque; ficam fora o esgotado, o pausado e o excluído | `seller-listings.list.spec.ts` · integração |
| CA2 | anúncios de outro vendedor não aparecem nem entram nas contagens | integração |
| CA3 | aba "Ativos" vazia mostra "Não existem anúncios ativos no momento." | `SellerListingsTable.spec.tsx` |
| CA4 | `401` sem token e `403` com `CUSTOMER` | integração |
| CA5 | carregando e erro não mostram o vazio | `SellerListingsTable.spec.tsx` |
| CA6, CA7 | print em 1280 px igual a `675-1452` e ao indicador de `492-2007`; 375, 768 e 1024 px sem quebra | validação no navegador (`/cromocard-desenvolver`, fases 6 e 7) |
| CA8 | cartões 2 (+1 esta semana), 1, 1 e abas "Todos (4)", "Ativos (2)", "Pausados (1)", "Esgotados (1)" | `seller-listings.list.spec.ts` · integração · `MyListingsPage.spec.tsx` |
| CA9 | busca "chari" deixa só o Charizard, também pelo título do álbum | integração · `MyListingsPage.spec.tsx` (parâmetro `q`) |
| CA10 | "Menor preço" ordena do menor para o maior | integração · `MyListingsPage.spec.tsx` (parâmetro `sort`) |
| CA11 | indicador e item do menu abrem "Meus Anúncios", com o item destacado | `ActiveListingsIndicator.spec.tsx` · `SiteShell.spec.tsx` |

## Decisões técnicas

- As contagens vêm em `meta.counts` do mesmo `GET`, sem endpoint de resumo: a tela e o indicador fazem uma chamada só, e
  o formato segue o plano da CCD085.
- "Esgotado" é calculado (`soldOut`) e filtrado como `ACTIVE` + `available_quantity = 0`, sem enum novo (spec, L5).
- Só a aba fica na URL, para o indicador da Visão geral abrir em "Ativos"; a busca, a ordenação e a página ficam no estado da página, como em `useUsersListFilters`.

Nenhuma decisão de arquitetura nova: não há ADR a propor.
