# Tarefas — CCD014 Marcar Carta como Possuo (agrupa CCD015 e CCD016)

- **Plano:** [plano.md](plano.md) · **User story:** AB#120 (e AB#121, AB#122)
- Ordem de execução de cima para baixo. `[P]` = pode ser feita em paralelo com a anterior.
- Tasks no Azure criadas em 22/11/2026 (Sprint 08), atribuídas a quem o plano final indica.
- As branches dos apps saem da `feature/119-visualizar-cartas` (CCD013, em revisão) e os PRs são empilhados nela.

## Backend — `apps/cromocard-backend`, branch `feature/120-marcar-carta-como-possuo`

- [x] **T1** · Criar regra de estado da carta na coleção — R3–R8, R14, R15 · CA3, CA5, CA6, CA11, CA12 · AB#1029
  - Pronto quando: `collection-card-state.spec.ts` cobre as 9 células da tabela de marcação do plano e o estado atual
    (sem linha, linha excluída e `MISSING` com quantidade gravada contam como `MISSING` com 0).
- [x] **T2** · Criar recálculo do progresso do álbum — R9 · CA1, CA3, CA6 · AB#1030
  - Pronto quando: `collection-progress.spec.ts` cobre 44 de 54 = 81,48, 43 de 54 = 79,63, `total_cards = 0` e o teto
    de 100.
- [x] **T3** · Criar service da marcação com restauração da linha — R1–R9 · CA1–CA3, CA5, CA6, CA13 · AB#1031
  - Pronto quando: os erros, o validator com o `.spec.ts`, o repository com a trava do `user_albums` e o
    `collection-card-marking.service.spec.ts` cobrem CA1, CA2, CA13 (o `404`) e o `422 CARD_STATUS_UNCHANGED`.
- [x] **T4** · Criar endpoint PATCH /collections/me/cards/:cardId — R1 · CA1–CA3, CA5, CA6, CA8, CA11–CA13 · AB#1032
  - Pronto quando: a rota aparece no `/docs`, `collection-card-marking.routes.spec.ts` cobre o `401` e o `403`, e
    `tests/integration/collection-card-marking.spec.ts` cobre CA1–CA3, CA5, CA6, CA8, CA11 e CA13.
- [x] **T5** · Ligar a carta usada em coleções na exclusão do catálogo — R12 · CA9 · AB#1033
  - A trava já chega ligada pela CCD007 (backend #48): o `catalog.module.ts` recebe o `collectionService` como
    `CardUsage`. Fica só a verificação de ponta a ponta com a rota de marcação.
  - Pronto quando: `tests/integration/collection-card-marking.spec.ts` marca a carta pelo `PATCH` e o `DELETE` da CCD061
    responde `422 CARD_IN_USE` (CA9).

## Frontend — `apps/cromocard-frontend`, branch `feature/120-marcar-carta-como-possuo`

- [x] **T6** [P] · Criar api, mutation otimista e previsão de estado da marcação — R10, R11 · CA7 · AB#1034
  - Pronto quando: os `.spec` de `album-detail.marking` e `album-detail.cache` cobrem a tabela de marcação, as contagens
    das abas, a troca da carta em todas as listas e o desfazer no erro, o `album-detail.queries.spec.tsx` cobre a fila
    (só a última marcação grava a resposta e recarrega as listas), e o `AlbumDetailPage.spec.tsx` cobre a mutation na
    tela (otimista, desfazer, ordem dos cliques e a lista da aba recarregada, L15).
- [x] **T7** · Criar marcadores Possuo, Falta e Repetida nas cartas do álbum — R2, R5, R7, R10, R13–R15 · CA1, CA3–CA6, CA10–CA12 · AB#1035
  - Pronto quando: `CardStatusMarkers.spec.tsx` cobre CA4, CA11 e CA12, `AlbumDetailPage.spec.tsx` cobre CA1, CA3 e CA5,
    e o print em 1280 px bate com o frame `1160-23696`, sem quebra em 320/360/768/1024/1366/1920 px.
- [x] **T8** · Mostrar o aviso de erro ao salvar a marcação — R11 · CA7 · AB#1036
  - Pronto quando: `AlbumDetailPage.spec.tsx` cobre CA7 (o aviso e a carta de volta ao status anterior), no estilo do
    aviso padrão (`Toast`).

## Fechamento — workspace

- [ ] **T9** · Atualizar os ponteiros `apps/*` e marcar a spec como `Implementada` · AB#1037
  - Pronto quando: os PRs dos apps estão mergeados em `develop`, o índice de `specs/README.md` foi atualizado e a
    pendência da `CardUsage` no `plano.md` da CCD061 aponta para a CCD007, que a ligou.

## Cobertura

| Requisito | Tarefas |
|---|---|
| R1 | T3, T4 |
| R2 | T7 |
| R3, R4, R6, R8 | T1, T3 |
| R5, R7 | T1, T3, T7 |
| R9 | T2, T3 |
| R10 | T6, T7 |
| R11 | T6, T8 |
| R12 | T5 |
| R13 | T7 |
| R14, R15 | T1, T7 |
| R16 | T7 (a marcação só existe no detalhe; o Início da CCD007 não muda) |
