# Tarefas — CCD034 Buscar Categoria do Álbum

- **Plano:** [plano.md](plano.md) · **User story:** AB#137
- Ordem de execução de cima para baixo. `[P]` = pode ser feita em paralelo com a anterior.
- T5, T7 e T8 se apoiam nas branches da CCD007 e da CCD013, ainda em PR: só entram depois delas.

## Backend — `apps/cromocard-backend`, branch `feature/137-buscar-categoria-do-album`

- [x] **T0** · Aceitar subcategoria da franquia do álbum na carta do catálogo — ADR-095
  - Pronto quando: `catalog.service.spec.ts` e `catalog-import.service.spec.ts` cobrem a subcategoria aceita, a categoria fora da árvore com `422` e a troca de franquia do álbum levando a árvore antiga.
- [x] **T1** · Criar repository da hierarquia de categorias da coleção — R2–R4, R7 · AB#1126
  - Pronto quando: traz os descendentes de uma categoria e as opções de um álbum com `ownedCount`, coberto em integração.
- [x] **T2** · Filtrar a lista de cartas da coleção pela categoria da carta e subcategorias — R3, R4 · CA1, CA2 · AB#1127
  - Pronto quando: o service e a integração cobrem seleção, franquia com subcategorias e carta sem categoria (usa a do álbum).
- [x] **T3** · Criar endpoint GET /collections/me/categories — R1, R2, R7 · CA4 · AB#1128
  - Pronto quando: a rota aparece no `/docs` e `tests/integration/collection-categories.spec.ts` cobre `200`, `400`, `401`, `403` e `404`; o seed tem seleções com cartas.

- [x] **T8** · Filtrar as cartas do detalhe do álbum por categoria — R3, R4, R7 · CA1, CA3 (L6)
  - Branch `feature/137-filtro-selecao-detalhe-album`, empilhada sobre a CCD013 (`feature/119-visualizar-cartas`) e a T0–T3.
  - Pronto quando: `GET /collections/me/albums/:albumId/cards?categoryId=` traz a seleção com as subcategorias, coberto no service e na integração.

## Frontend — `apps/cromocard-frontend`, branch `feature/137-buscar-categoria-do-album`

Empilhada sobre a CCD007 (`feature/113-visualizar-resumo-da-colecao`) e a CCD013 (`feature/119-visualizar-cartas`).

- [x] **T4** [P] · Criar api, queries e textos do filtro por seleção — R2, R5, R7 · AB#1129
  - Pronto quando: o typecheck passa e `album-filter.api.spec.ts` cobre a chamada.
- [x] **T5** · Criar filtro de categoria raiz na grade do Início — R2, R4, R6 · CA2, CA6 · AB#1130
  - Feito pela CCD007: o `CategoryFilter` do Início já manda o `categoryId`, e a API traz as subcategorias (T2); validado no navegador (CA2).
  - Pronto quando: a grade do Início (CCD007) existe; `CategoryFilter.spec.tsx` cobre a categoria com subcategorias; print em 1280 px igual ao frame `1122-17812` e sem quebra de 320 a 1920 px.
  - Desvio: o `CategoryFilter.spec.tsx` cobre a escolha da categoria; as subcategorias estão cobertas no backend (T2). Veja os desvios no `plano.md`.
- [x] **T7** · Criar filtro Seleção no detalhe do álbum — R2–R7 · CA1, CA3, CA5, CA7 · AB#1131
  - Pronto quando: o detalhe do álbum (CCD013) existe; `SelectionFilter.spec.tsx` cobre a lista com as quantidades, o filtro aplicado e o vazio; print em 1280 px igual aos frames `1160-23696`, `1226-2361`, `1226-3003` e `1226-3625` e sem quebra de 320 a 1920 px.
  - Desvio: esses testes ficaram no `AlbumDetailPage.spec.tsx` (CCD034 R2, R7, CA1 e CA3), e não num `SelectionFilter.spec.tsx`. Veja os desvios no `plano.md`.

## Fechamento — workspace

- [ ] **T6** · Atualizar os ponteiros `apps/*` e marcar a spec como `Implementada` · AB#1132
  - Pronto quando: os PRs dos apps estão mergeados em `develop` e o índice de `specs/README.md` foi atualizado.

## Cobertura

| Requisito | Tarefas |
|---|---|
| R1 | T3 |
| R2 | T1, T3, T4, T5, T7 |
| R3 | T0, T1, T2, T7, T8 |
| R4 | T1, T2, T5, T7, T8 |
| R5 | T4, T7 |
| R6 | T5, T7 |
| R7 | T1, T3, T4, T7, T8 |
