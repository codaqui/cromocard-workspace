# Tarefas — CCD076 Visualizar Anúncios Ativos

- **Plano:** [plano.md](plano.md) · **User story:** AB#1384
- **Fase MVP** desde 22/11/2026 (ADR-069).
- Ordem de execução de cima para baixo. `[P]` = pode ser feita em paralelo com a anterior.
- Depende da CCD084 (implementada) e da Visão geral do vendedor (CCD108). Os botões de ação das linhas são da CCD085.
- Revisado em 29/11/2026 com as decisões do PO: as tarefas T1 a T5 mantêm os IDs e os `AB#`; T6 e T7 são novas e ainda
  não têm Task no Azure.

## Backend — `apps/cromocard-backend`, branch `feature/1384-visualizar-anuncios-ativos`

- [x] **T1** · Criar consulta e service dos anúncios do vendedor — R3, R4, R7–R10 · CA1, CA8 · AB#1385
  - Pronto quando: `listSellerListingsQuerySchema`, `findPageBySeller` e `countBySeller` existem em `seller-listings.*`, e
    `seller-listings.list.spec.ts` cobre cada aba (ativo com estoque, pausado, esgotado e todos), `soldOut`, as
    contagens com `activeThisWeek` e a ordenação.
- [x] **T2** · Criar endpoint GET /me/listings — R1, R3, R4, R7–R10 · CA1–CA4, CA8–CA10 · AB#1386
  - Pronto quando: a rota aparece no `/docs`, e `tests/integration/marketplace/seller-listings-list.spec.ts` cobre `200` com as
    abas, a busca pelo nome da carta e pelo título do álbum, a ordenação, as contagens, o isolamento entre vendedores,
    `400`, `401` e `403`.

## Frontend — `apps/cromocard-frontend`, branch `feature/1384-visualizar-anuncios-ativos`

- [x] **T3** [P] · Criar tipos, rótulos, api e query dos anúncios do vendedor — R3, R4, R5, R8, R10 · AB#1387
  - Pronto quando: `SellerListing`, os rótulos das abas, dos status e da ordenação, `listingsApi.listMine` e
    `useSellerListings` existem; o typecheck passa e `listings.api.spec.ts` cobre a chamada com `status`, `q`, `sort` e
    `page`.
- [x] **T4** · Criar cartões e tabela de Meus Anúncios — R4, R5, R7 · CA3, CA5 · AB#1388
  - Pronto quando: `SellerListingsSummary` e `SellerListingsTable` existem, e os `.spec.tsx` cobrem os três cartões com
    "+N esta semana", as linhas com carta, coleção, condição, preço, estoque e status e a lista vazia; o carregando e o
    erro ficam na página (T6).
- [x] **T6** · Criar página Meus Anúncios com rota e menu — R2, R4, R6, R8–R10 · CA6, CA8–CA11 · sem Task no Azure
  - Pronto quando: `/vendedor/anuncios` abre `MyListingsPage` só para `SELLER`, com o item "Meus anúncios" destacado no
    menu; `MyListingsPage.spec.tsx` cobre as abas com totais, a busca, a ordenação e a paginação pela URL; o print em
    1280 px fica igual a `675-1452`, fora as diferenças aceitas, e não quebra em 375, 768 e 1024 px.
- [x] **T7** · Criar indicador Anúncios Ativos na Visão geral — R2, R11 · CA7, CA11 · sem Task no Azure
  - Pronto quando: `ActiveListingsIndicator` aparece na Visão geral com "N cartas" e "N pausados • N esgotados", leva a
    `/vendedor/anuncios?aba=ativos`, e o `.spec.tsx` cobre os números e o link; o print fica igual ao indicador de
    `492-2007` e não quebra em 375, 768 e 1024 px.

## Fechamento — workspace

- [x] **T5** · Atualizar os ponteiros `apps/*` e marcar a spec como `Implementada` · AB#1389
  - Pronto quando: os PRs dos apps estão mergeados em `develop` e o índice de `specs/README.md` foi atualizado.

## Cobertura

| Requisito | Tarefas |
|---|---|
| R1 | T2 |
| R2 | T6, T7 |
| R3 | T1, T2, T3 |
| R4 | T1, T2, T3, T4, T6 |
| R5 | T3, T4 |
| R6 | T6 |
| R7 | T1, T2, T4 |
| R8 | T1, T2, T3, T6 |
| R9, R10 | T1, T2, T6 |
| R11 | T7 |
