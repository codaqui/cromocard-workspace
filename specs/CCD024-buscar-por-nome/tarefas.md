# Tarefas — CCD024 Buscar por Nome (agrupa CCD025–CCD029)

- **Plano:** [plano.md](plano.md) · **User story:** AB#157 (com AB#158, AB#159, AB#160, AB#161, AB#162)
- Ordem de execução de cima para baixo. `[P]` = pode ser feita em paralelo com a anterior.
- Revisado em 30/11/2026 com a spec aprovada: as tarefas mantêm os IDs e os `AB#`. Feita junto com a
  [CCD002](../CCD002-buscar-global/tarefas.md), nas mesmas branches: o backend daqui vem depois da T5 de lá, e o frontend
  depois da T11 de lá.

## Backend — `apps/cromocard-backend`, branch `feature/107-buscar-global`

- [x] **T1** · Criar validator da pesquisa de cartas do catálogo — R13 · AB#1097
  - Pronto quando: o `.spec.ts` cobre `q` opcional (1, 2 e 101 caracteres), filtros uuid e a paginação padrão 8.
- [x] **T2** · Criar repository e service da pesquisa de cartas do catálogo — R3–R9, R12 · CA1–CA6, CA10 · AB#1098
  - Pronto quando: `cards.catalog-search.spec.ts` cobre nome, número, cada filtro, a subárvore da categoria, a combinação e o
    mapeamento.
- [x] **T3** · Criar endpoints públicos GET /search/cards, /albums, /rarities e /languages — R5, R7, R8, R13 · AB#1099
  - Pronto quando: as rotas aparecem no `/docs`, sem token, e as opções vêm na ordem da L11.
- [x] **T4** · Cobrir a pesquisa de cartas nos testes de integração — R3–R13 · CA1–CA8, CA10 · AB#1100
  - Pronto quando: `tests/integration/search-cards.spec.ts` passa com o PostgreSQL de teste, sem token.

## Frontend — `apps/cromocard-frontend`, branch `feature/107-buscar-global`

- [x] **T5** [P] · Criar api e queries da pesquisa de cartas e das opções dos filtros — R3–R8, R13 · AB#1101
  - Pronto quando: o typecheck passa e `catalog-cards.search-params.spec.ts` lê e grava os filtros na URL.
- [x] **T6** · Criar filtros de coleção, categoria, raridade e idioma — R2–R8, R14 · CA3–CA6 · AB#1102
  - Pronto quando: `CatalogCardFilters.spec.tsx` cobre o campo, as opções na ordem e a combinação.
- [x] **T7** · Criar resultado da carta do catálogo — R9, R10 · CA7 · AB#1103
  - Pronto quando: `CatalogCardResult.spec.tsx` cobre imagem, nome, Nº, coleção, raridade e o link do perfil.
- [x] **T8** · Ligar a aba Cartas da Pesquisar aos filtros e ao vazio — R2, R3, R4, R9, R11, R14 · CA1, CA2, CA8, CA11–CA14 · AB#1104
  - Pronto quando: `CatalogCardsTab.spec.tsx` cobre lista, "Carregar mais", vazio com o link, carregando e erro; matriz de
    responsividade aprovada.

## Fechamento — workspace

- [x] **T9** · Atualizar os ponteiros `apps/*` e marcar a spec como `Implementada` · AB#1105
  - Pronto quando: os PRs dos apps estão mergeados em `develop` e o índice de `specs/README.md` foi atualizado.

## Cobertura

| Requisito | Tarefas |
|---|---|
| ~~R1~~ | removido (L2) |
| R2 | T6, T8 |
| R3, R4 | T2, T5, T6, T8 |
| R5–R8 | T2, T3, T5, T6 |
| R9 | T2, T7, T8 |
| R10 | T7 |
| R11 | T8 |
| R12 | T2, T4 |
| R13 | T1, T3, T5 |
| R14 | T6, T8 |
