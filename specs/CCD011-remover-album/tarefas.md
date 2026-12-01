# Tarefas — CCD011 Remover Álbum

- **Plano:** [plano.md](plano.md) · **User story:** AB#117
- Ordem de execução de cima para baixo. `[P]` = pode ser feita em paralelo com a anterior.
- Tasks no Azure criadas em 22/11/2026 (Sprint 08), atribuídas a quem o plano final indica.
- Em 01/12/2026 (Daniel Andrade): plano revisto sobre o código da CCD008 e da CCD009; o backend vai empilhado sobre a
  `feature/114-listar-album` e o frontend sobre a `feature/115-buscar-album`. O "⋯" do detalhe fica para a CCD013 e o
  readicionar, para a CCD022.

## Backend — `apps/cromocard-backend`, branch `feature/117-remover-album`

- [x] **T1** · Criar remoção do álbum da coleção com as marcações — R1, R4, R9 · CA2, CA3, CA5 · AB#1008
  - Pronto quando: `collection-albums.service.spec.ts` cobre CA2 e o `404` do CA5, e o repository faz as duas
    exclusões lógicas na mesma transação, com o `404` tirado da contagem do update.
- [x] **T2** · Criar endpoint DELETE /collections/me/albums/:albumId — R1, R4, R9, R11 · CA2, CA3, CA5, CA9, CA11 · AB#1009
  - Pronto quando: a rota aparece no `/docs` e `tests/integration/collection-remove-album.spec.ts` cobre CA2, CA3, CA5,
    a parte do CA9 (restaurar o vínculo não traz as marcações) e CA11.

## Frontend — `apps/cromocard-frontend`, branch `feature/117-remover-album`

- [x] **T3** [P] · Criar api e mutation da remoção do álbum — R4, R5, R11 · AB#1010
  - Pronto quando: `collection.api.spec.ts` cobre `removeAlbum` e `collection.queries.spec.tsx` mostra que a mutation
    chama o `onRemoved` e invalida a lista, o resumo e as cartas.
- [x] **T4** · Criar menu de opções e modal de remoção do álbum — R2, R3, R6, R7, R8 · CA1, CA4, CA6–CA8 · AB#1011
  - Pronto quando: `RemoveAlbumDialog.spec.tsx` e `AlbumOptionsMenu.spec.tsx` cobrem CA1, CA4 e CA6, e o print em
    1280 px fica igual aos frames `1160-26090` (menu) e `1160-27915` (modal), sem quebra em 320/360/768/1024/1366/1920 px.
- [x] **T5** · Ligar a remoção em Meus álbuns e no detalhe do álbum — R2, R5, R10 · CA2, CA10 · AB#1012
  - Pronto quando: `MyAlbumsPage.spec.tsx` cobre CA2 (lista sem o álbum e o aviso, inclusive ao remover o último) e
    `useAlbumRemovedNotice.spec.tsx` cobre o aviso; a página em construção `/albuns/:id/remover` sai. O "⋯" do detalhe
    entra com a CCD013, reaproveitando o mesmo menu.

## Fechamento — workspace

- [ ] **T6** · Atualizar os ponteiros `apps/*` e marcar a spec como `Implementada` · AB#1013
  - Pronto quando: os PRs dos apps estão mergeados em `develop` e o índice de `specs/README.md` foi atualizado.

## Cobertura

| Requisito | Tarefas |
|---|---|
| R1 | T1, T2 |
| R2 | T4, T5 |
| R3 | T4 |
| R4 | T1, T2, T3 |
| R5 | T3, T5 |
| R6, R7, R8 | T4 |
| R9 | T1, T2 (o readicionar é da CCD022) |
| R10 | T5 |
| R11 | T2, T3 |
