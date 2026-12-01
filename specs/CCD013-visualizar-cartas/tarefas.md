# Tarefas — CCD013 Visualizar Cartas

- **Plano:** [plano.md](plano.md) · **User story:** AB#119
- Ordem de execução de cima para baixo. `[P]` = pode ser feita em paralelo com a anterior.
- Tasks no Azure criadas em 22/11/2026 (Sprint 08), atribuídas a quem o plano final indica. Tarefa nova, sem Task no
  Azure, leva o `AB#119` da user story no commit.

## Backend — `apps/cromocard-backend`, branch `feature/119-visualizar-cartas`

- [x] **T1** · Criar consulta das cartas do álbum com o status da coleção — R3–R5, R9–R11 · CA1, CA2, CA4 · AB#1022
  - Pronto quando: `collection-album-detail.repository.ts` traz só cartas `ACTIVE` e não excluídas, a carta sem marcação vem
    `MISSING` com 0, o preço médio só conta vendas (`SALE`) dos últimos 30 dias, a ordem é a natural do número e o
    validator e o erro `COLLECTION_ALBUM_NOT_FOUND` existem com o `.spec.ts` do validator.
- [x] **T2** · Criar service do detalhe do álbum da coleção — R1–R6, R9–R11 · CA1, CA2, CA5, CA9 · AB#1023
  - Pronto quando: `collection-album-detail.service.spec.ts` cobre CA1, CA2, CA5, CA9 (o `404` fora da coleção), as contagens, o
    seletor e o preço em reais.
- [x] **T3** · Criar endpoints GET /collections/me/albums/:albumId e /:albumId/cards — R1, R9 · CA1, CA2, CA4–CA6, CA9–CA12 · AB#1024
  - Pronto quando: as rotas aparecem no `/docs`, o seed mostra subtítulo e variante nas cartas do "Copa do Mundo 2026"
    e `tests/integration/collection-album-detail.spec.ts` cobre CA1, CA2, CA4, CA5, CA6, CA9, CA10, CA11 e CA12.

## Frontend — `apps/cromocard-frontend`, branch `feature/119-visualizar-cartas`

- [x] **T4** [P] · Criar types, api, queries e labels do detalhe do álbum — R3–R5, R9, R10 · AB#1025
  - Pronto quando: o typecheck passa e os `.spec` de `album-detail.api`, `.queries`, `.labels` e `.format` cobrem as
    duas chamadas, a paginação, os rótulos (com "1 REPETIDA") e o número "#01".
- [x] **T5** · Criar cabeçalho, barra de abas, cartão em grade e linha em lista das cartas — R2, R4, R5, R8, R9, R11 · CA1, CA3, CA8 · AB#1026
  - Pronto quando: os `.spec.tsx` do `AlbumCardTile`, do `AlbumCardRow` e do `AlbumDetailHeader` cobrem os campos, os
    selos e os controles sem ação (L12), e o print em 1280 px bate com o frame `1160-23696`.
- [x] **T6** · Criar página do detalhe do álbum com vazio, carregando e erro — R1, R2, R4, R6–R8, R10–R12 · CA1, CA3, CA5, CA7–CA12 · AB#1027
  - Pronto quando: `/albuns/:id` abre só para cliente e vendedor, `AlbumDetailPage.spec.tsx` cobre CA1, CA3, CA5, CA7,
    CA9, CA10, CA11 e CA12, e o print em 1280 px bate com o frame `1160-23696` e não quebra em 320/360/768/1024/1366/1920 px.
- [x] **T8** · Ligar o "+ Adicionar carta" ao modal Adicionar carta — R13 · CA13 · AB#119
  - Pronto quando: `AlbumDetailPage.spec.tsx` cobre CA13 (o modal abre e a busca vai com o `albumId`).

## Fechamento — workspace

- [ ] **T7** · Atualizar os ponteiros `apps/*` e marcar a spec como `Implementada` · AB#1028
  - Pronto quando: os PRs dos apps estão mergeados em `develop` e o índice de `specs/README.md` foi atualizado.

## Cobertura

| Requisito | Tarefas |
|---|---|
| R1 | T2, T3, T6 |
| R2 | T2, T5, T6 |
| R3 | T1, T2, T4 |
| R4 | T4, T5, T6 |
| R5 | T1, T2, T4, T5 |
| R6 | T2, T6 |
| R7 | T6 |
| R8 | T5, T6 |
| R9 | T1, T2, T3, T4, T5 |
| R10 | T1, T2, T4, T6 |
| R11 | T1, T2, T5, T6 |
| R12 | T6 |
| R13 | T8 |
