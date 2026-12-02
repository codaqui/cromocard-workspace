# Plano — CCD078 Mostrar Todas as Cartas

- **Spec:** [spec.md](spec.md), aprovada em 2026-11-30 (lacunas L1–L12 decididas)
- **Repositórios:** backend · frontend, a partir das branches da CCD001 (`feature/88-visualizar-destaques`), que já têm
  `GET /listings`, o cartão do anúncio, o menu do visitante e o link `/marketplace?ordem=recentes`
- **Data:** 2026-11-22 · **Autor:** Daniel Andrade · refeito em 2026-11-30 por Lucas Oliveira Lima

## Solução

A página pública "Explorar marketplace" (`/marketplace`) chama o `GET /api/v1/listings` da CCD001, agora com busca,
filtros de categoria, condição e faixa de preço e as três ordenações. As opções vêm de `GET /api/v1/categories/default`
(novo, público) e de `GET /api/v1/card-conditions` (da CCD084, que passa a ser público). Os filtros ficam na URL em pt-BR,
viram etiquetas com "✕" e o link "Limpar filtros"; "Carregar mais cartas" acumula páginas de 8.

## Dados

Nenhuma tabela ou coluna nova: `listings`, `listing_photos` e `card_conditions` já existem (CCD097/CCD084). O seed do
marketplace (`data/marketplace.json`) passa de 10 para 20 anúncios ativos, em categorias, condições e preços variados,
mantendo o pausado e o encerrado (CA1, CA2, CA10).

## Regras

- **Entra na lista** (R4, L8): as da CCD001: `ACTIVE`, sem `deleted_at`, `available_quantity > 0`, vendedor e carta `ACTIVE`.
- **Categoria** (R7, L6): `categoryId` é uma categoria raiz; o filtro casa a categoria da carta ou, sem ela, a do álbum,
  contra a raiz e todas as subcategorias não excluídas.
- **Busca** (R16, L1): `q` (2 a 100 caracteres) por trecho de `cards.name` ou `albums.title`, sem diferenciar maiúsculas.
- **Preço** (R9, L3): `minPrice` e `maxPrice` opcionais e inclusivos; `minPrice > maxPrice` é `400`.
- **Ordenação** (R10, L12): `-createdAt` (padrão), `price`, `-price`; `id` desempata entre páginas.
- **Imagem** (L7): como na CCD001.

## Contrato da API

### `GET /api/v1/listings` — público (estende a CCD001)

- **Query:** `q`, `categoryId` (uuid), `conditionId` (uuid), `minPrice`, `maxPrice` (número ≥ 0), `sort`
  (`-createdAt` · `price` · `-price`), `page` (1), `pageSize` (8, máx. 100).
- **200:** igual à CCD001: `{ data: PublicListing[], meta: { page, pageSize, total, totalPages } }`.
- **400 `VALIDATION_ERROR`:** uuid inválido, preço negativo, `minPrice > maxPrice`, `sort` fora da lista, `q` fora do tamanho.

### `GET /api/v1/categories/default` — público (novo)

- **200:** `{ data: [{ "id", "name", "slug" }] }`, fixada primeiro, depois `displayOrder` e `name` (CCD104, L4).

### `GET /api/v1/card-conditions` — passa a público

- **200:** `{ data: [{ "id", "name" }] }` por `sort_order` (sem mudança de formato).

## Backend — `apps/cromocard-backend`

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `database/seeds/data/marketplace.json` | +10 anúncios ativos | R5 |
| `catalog/card-options/card-options.routes.ts` · `.swagger.ts` | `/card-conditions` sem `authenticate` | R8 |
| `catalog/public-categories.{controller,routes,swagger,module}.ts` | `GET /categories/default` pelo `defaultCategoriesService.listDefaultsUncounted` | R7 |
| `catalog/category-roots.{repository,service}.ts` | `subtreeOf(rootId)`: a raiz e as subcategorias (CTE recursiva) | R7 |
| `marketplace/listings/public-listings.validator.ts` | `q`, `categoryId`, `conditionId`, `minPrice`, `maxPrice`, `sort` com as três ordens | R7–R10, R16 |
| `marketplace/listings/public-listings.repository.ts` | `findPage(filters)` com os filtros e as ordens | R4–R11, R16 |
| `marketplace/listings/public-listings.service.ts` | resolve a subárvore da categoria e chama `findPage` | R7, R11 |
| `marketplace/listings/public-listings.swagger.ts` | documenta a query nova | R1 |
| `src/routes.ts` | registra `publicCategoriesModule` | R7 |

## Frontend — `apps/cromocard-frontend`

Pasta nova `src/features/public/explore/`, na área pública ao lado da Home (a `features/marketplace/listings/` é do vendedor).

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `explore.types.ts` · `explore.api.ts` · `explore.queries.ts` · `explore.labels.ts` | contrato, `useInfiniteQuery` de 8 em 8, `useDefaultCategories`, `useCardConditions`, textos | R4–R8, R14 |
| `explore.search-params.ts` | lê e grava `busca`, `categoria`, `condicao`, `precoMin`, `precoMax`, `ordem` | R11, R12, L9 |
| `explore.filters.ts` | etiquetas a partir dos filtros ("Pokémon", "R$ 100 – R$ 2.000") | R12 |
| `features/public/home/components/{ListingCard,CardThumb}` → `src/components/` · `src/types/public-listing.ts` | o cartão da CCD001 vira compartilhado (Home e Explorar) | R4, R13 |
| `components/ExploreFilters/` · `components/PriceRangeFilter/` | busca, Categoria, Condição, Preço (painel De/Até), Ordenar | R7–R10, R16 |
| `components/FilterChips/` | etiquetas com "✕" e o link "Limpar filtros" | R12, R17 |
| `components/ExplorePanel/` · `components/ListingResults/` · `hooks/useExploreFilters.ts` | painel com total e Ordenar; grade, carregar mais e vazio; filtros ligados à URL | R5, R6, R10–R12, R14 |
| `pages/ExploreMarketplacePage/` | cabeçalho, filtros, total, grade, "Carregar mais cartas", vazio, carregando e erro | R1–R6, R11, R14 |
| `features/public/public.routes.ts` · `app/layouts/SiteShell/siteMenu.ts` | `/marketplace` deixa de ser `underConstructionRoute`; "Marketplace" também no menu do cliente (CA9) | R1, R2 |

## Testes

| Critério | Onde |
|---|---|
| CA1, CA2, CA6, CA16 | `public-listings.service.spec.ts` · `tests/integration/marketplace/public-listings.spec.ts` · `ExploreMarketplacePage.spec.tsx` |
| CA3, CA15 | integração (subcategorias) · `ExploreMarketplacePage.spec.tsx` · `FilterChips.spec.tsx` |
| CA4, CA5, CA14 | `public-listings.validator.spec.ts` · integração · `ExploreFilters.spec.tsx` · `PriceRangeFilter.spec.tsx` |
| CA7 | `ListingCard.spec.tsx` |
| CA8 | `ExploreMarketplacePage.spec.tsx` |
| CA9 | integração (sem token, também `/categories/default` e `/card-conditions`) · `SiteShell.spec.tsx` |
| CA10, CA17 | integração |
| CA11, CA12 | navegador, frames `1112-3281` e `1112-3674` |

## Decisões técnicas

- Um só `GET /listings` público para Home e Explorar (a CCD001 já criou o módulo `public-listings`).
- `subtreeOf` mora no `CategoryRootsService`, que já concentra a hierarquia de categorias para o marketplace.
- O cartão do anúncio vira componente de `src/components/`, porque passa a ser usado por duas features (ADR-040).
