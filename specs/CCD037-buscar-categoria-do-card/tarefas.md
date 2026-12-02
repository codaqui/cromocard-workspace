# Tarefas — CCD037 Buscar Categoria do Card

- **Plano:** [plano.md](plano.md) · **User story:** AB#140
- **Fase MVP** desde 22/11/2026 (ADR-069).
- Ordem de execução de cima para baixo. `[P]` = pode ser feita em paralelo com a anterior.
- Empilhada sobre a CCD034: só entra depois da CCD013 (backend #92, frontend #68), da CCD007 (frontend #64) e da CCD034
  (backend #115 e #117, frontend #90).

## Backend — `apps/cromocard-backend`, branch `feature/140-buscar-categoria-do-card` (sobre `feature/137-filtro-selecao-detalhe-album`)

- [ ] **T1** · Acrescentar validação dos filtros de elementos — R2, R3 · CA4 · AB#1147
  - Pronto quando: o validator aceita `q`, `number`, `rarityId` e `languageId` e recusa uuid malformado com `400`.
- [ ] **T2** · Aplicar os filtros de elementos na lista de cartas do álbum — R3, R4 · CA1, CA8 · AB#1148
  - Pronto quando: a service repassa os elementos e o repository os combina com a aba e a seleção.
- [ ] **T3** · Testar os filtros da rota GET /collections/me/albums/:albumId/cards — R1 · CA1, CA4, CA5, CA8 · AB#1149
  - Pronto quando: os parâmetros aparecem no `/docs` e `tests/integration/collection-card-elements.spec.ts` cobre `200`, `400`, `401` e `403`.

## Frontend — `apps/cromocard-frontend`, branch `feature/140-buscar-categoria-do-card` (sobre `feature/137-buscar-categoria-do-album`)

- [ ] **T4** [P] · Criar api, queries e textos dos filtros de elementos — R2, R5 · AB#1150
  - Pronto quando: o typecheck passa e as opções de raridade e idioma têm teste.
- [ ] **T5** · Ligar os filtros de elementos do detalhe do álbum — R2, R4, R6 · CA1, CA6, CA8 · AB#1151
  - Pronto quando: `AlbumDetailPage.spec.tsx` cobre busca, Nº, idioma e raridade; print em 1280 px igual ao frame `1160-23696` e sem quebra de 320 a 1920 px.
- [ ] **T6** · Criar estado sem resultado com limpar filtros — R5 · CA3 · AB#1152
  - Pronto quando: o teste cobre a mensagem e a limpeza, no estilo do vazio da CCD034.

## Fechamento — workspace

- [ ] **T7** · Atualizar os ponteiros `apps/*` e marcar a spec como `Implementada` · AB#1153
  - Pronto quando: os PRs dos apps estão mergeados em `develop` e o índice de `specs/README.md` foi atualizado.

## Cobertura

| Requisito | Tarefas |
|---|---|
| R1 | T3 |
| R2 | T1, T4, T5 |
| R3 | T1, T2 |
| R4 | T2, T5 |
| R5 | T4, T6 |
| R6 | T5 |
