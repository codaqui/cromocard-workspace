# Tarefas — CCD019 Visualizar Progresso

- **Plano:** [plano.md](plano.md) · **User story:** AB#125
- Ordem de execução de cima para baixo. `[P]` = pode ser feita em paralelo com a anterior.
- Refeitas em 01/12/2026 sobre o código atual; os IDs e os `AB#` das Tasks de 22/11/2026 continuam.
- Os PRs dos apps ficam empilhados sobre a `feature/120-marcar-carta-como-possuo` (CCD014).

## Backend — `apps/cromocard-backend`, branch `feature/125-visualizar-progresso`

- [x] **T1** · Criar função de cálculo do progresso do álbum — R2, R3, R6, R7 · CA1, CA4, CA5 · AB#1050
  - A fórmula de 2 casas já veio da CCD014 (`albumProgress` em `collection-progress.ts`, backend #97) e o progresso é
    calculado na hora (CCD014 L12); o percentual inteiro da tela (L3) fica no frontend (T6).
  - Pronto quando: o backend não ganha outra fórmula e o detalhe devolve `totalCards` e `counts.owned`, de onde a tela
    calcula (integração do CA1).
- [x] **T2** · Criar validator, erro e repository do progresso — R1, R2, R10 · AB#1051
  - O validator (`albumIdParamSchema`) e o erro (`404 COLLECTION_ALBUM_NOT_FOUND`) já vêm da CCD013.
  - Pronto quando: `countAlbumCards` devolve `extraCopies` (Σ `quantity − 1` das `DUPLICATE`) e `findOwnedCardIds` lista
    as possuídas visíveis do álbum, sem as excluídas.
- [x] **T3** · Criar service de leitura e recálculo do progresso — R1, R2, R10 · CA1 · AB#1052
  - Sem recálculo gravado (CCD014 L12): a service do detalhe passa a devolver o valor estimado (L10).
  - Pronto quando: `collection-album-detail.service.spec.ts` cobre o `estimatedValue` com e sem venda e o `404`.
- [x] **T4** · Criar endpoint GET /collections/me/albums/:albumId/progress — R1 · CA1, CA4–CA7 · AB#1053
  - Sem rota nova: o progresso sai do `GET /collections/me/albums/:albumId` (plano, Decisões técnicas).
  - Pronto quando: o `/docs` mostra `extraCopies` e `estimatedValue` e `tests/integration/collection-progress.spec.ts`
    cobre 44 de 54, o total 0, o `PATCH` com as contagens novas, o `401` e o `404`.
- [x] **T5** · Acrescentar o progresso à lista de álbuns e ao álbum em destaque — R4, R5 · CA2, CA3 · AB#1054
  - Entregue pela CCD008 (`GET /collections/me/albums`, backend #89) e pela CCD007 (resumo, no `develop`). A lista da
    CCD008 ainda lê `user_albums.progress_percentage`: pendência registrada no PR (plano, Decisões técnicas).

## Frontend — `apps/cromocard-frontend`, branch `feature/125-visualizar-progresso`

- [x] **T6** [P] · Criar tipos, api, queries e textos do progresso — R2, R3, R6, R7, R10 · CA1, CA5 · AB#1055
  - Pronto quando: `album-detail.progress.spec.ts` cobre 44/54 = 81%, 0/54, 999/1000 = 99%, o total 0 e as cópias extras
    na previsão; `album-detail.labels.spec.ts` cobre os textos com singular.
- [x] **T7** · Criar componente AlbumProgress com as três variantes — R3, R6, R7, R9, R10 · CA1, CA4, CA5 · AB#1056
  - Só a variante do cabeçalho do detalhe é desta pilha (`AlbumProgressPanel` e `AlbumStats`); a do cartão e a do
    destaque já existem na CCD008 e na CCD007 (`CollectionAlbumCard`, `FeaturedAlbum`).
  - Pronto quando: `AlbumProgressPanel.spec.tsx` e `AlbumStats.spec.tsx` cobrem 44/54, 0/54 e o indisponível.
- [x] **T8** · Mostrar o progresso no cabeçalho do detalhe do álbum — R3, R8, R9, R10 · CA1, CA6, CA8 · AB#1057
  - Pronto quando: `AlbumDetailPage.spec.tsx` mostra 44 → 45 de 54 depois de marcar, sem recarregar; print em 1280 px igual
    ao frame `1160-23696` e sem quebra em 320, 360, 768, 1024, 1366 e 1920 px.
- [x] **T9** · Mostrar o progresso nos cartões de Meus álbuns — R4, R9, R11, R12 · CA2, CA9, CA11, CA12 · AB#1058
  - Entregue pela CCD008 (frontend #66): "<x> de <total> cartas", "<n>% concluído", barra, "Quase completo!", "Apenas <y>
    cartas!" e "<n> a mais". O indisponível ficou para a T13.
- [x] **T10** · Mostrar o progresso no álbum em destaque do Início — R5, R9 · CA3, CA10 · AB#1059
  - Entregue pela CCD007 (frontend #64): "Álbum em destaque: <título>", barra e "<x> de <total> cartas • <n>% completo",
    com o percentual arredondado para baixo. O indisponível ficou para a T13.
- [x] **T11** · Invalidar o progresso nas mutações de marcação — R8 · CA6 · AB#1060
  - O cabeçalho lê o cache do detalhe, que a marcação já move; falta mover `extraCopies` na previsão otimista.
  - Pronto quando: o teste da marcação mostra "REPETIDAS" e o percentual mudando antes da resposta. A invalidação de
    `collectionKeys.all` ("Meus álbuns" e Início) fica para quando as pilhas se juntarem (L11).
  - Feito: a previsão move `extraCopies`; o "VALOR ESTIMADO" só muda na próxima leitura do detalhe (registrado no PR).
- [ ] **T13** · Mostrar "Progresso indisponível" em Meus álbuns e no Início — R6 · CA4
  - Pendente (L11): é código da pilha da CCD008 (`CollectionAlbumCard` e `FeaturedAlbum`), fora dos PRs desta story.
  - Pronto quando: com `totalCards` = 0, o cartão e o destaque mostram "Progresso indisponível" no lugar da barra e do
    percentual.

## Fechamento — workspace

- [ ] **T12** · Atualizar os ponteiros `apps/*` e marcar a spec como `Implementada` · AB#1061
  - Pronto quando: os PRs dos apps estão mergeados em `develop` e o índice de `specs/README.md` foi atualizado.

## Cobertura

| Requisito | Tarefas |
|---|---|
| R1 | T2, T3, T4 |
| R2 | T1, T2, T3, T6 |
| R3 | T1, T6, T7, T8 |
| R4 | T5, T9 |
| R5 | T5, T10 |
| R6 | T1, T6, T7, T13 |
| R7 | T1, T6, T7 |
| R8 | T8, T11 |
| R9 | T7, T8, T9, T10 |
| R10 | T2, T3, T6, T7, T8 |
| R11, R12 | T9 |
