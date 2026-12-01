# Tarefas — CCD017 Adicionar Quantidade

- **Plano:** [plano.md](plano.md) · **User story:** AB#123
- Ordem de execução de cima para baixo. `[P]` = pode ser feita em paralelo com a anterior.
- Tasks no Azure criadas em 22/11/2026 (Sprint 08), atribuídas a quem o plano final indica.
- As branches dos apps saem da `feature/120-marcar-carta-como-possuo` (CCD014, em revisão) e os PRs são empilhados nela.

## Backend — `apps/cromocard-backend`, branch `feature/123-adicionar-quantidade`

- [x] **T1** · Acrescentar a quantidade à regra de estado e ao service da marcação — R1, R3, R8 · CA1, CA3, CA6, CA7 · AB#1038
  - Pronto quando: `collection-card-state.spec.ts` e `collection-card-marking.service.spec.ts` cobrem 1 → `OWNED`, 2 →
    `DUPLICATE`, a carta faltante (`422 CARD_NOT_OWNED`) e a carta fora da coleção (`404`).
- [x] **T2** · Aceitar a quantidade no PATCH /collections/me/cards/:cardId — R1, R5 · CA1–CA3, CA6, CA7 · AB#1039
  - Pronto quando: o `/docs` mostra o `quantity`, o `.spec` do validator cobre os limites (0, 1, 999, 1000, decimal, texto,
    os dois campos juntos e nenhum) e `tests/integration/collection-card-quantity.spec.ts` cobre CA1, CA2 (`400`), CA3,
    CA6 e CA7.

## Frontend — `apps/cromocard-frontend`, branch `feature/123-adicionar-quantidade`

- [x] **T3** [P] · Criar api, mutation e schema do valor manual da quantidade — R3–R6 · CA2 · AB#1040
  - Pronto quando: `album-detail.schemas.spec.ts` cobre negativo, zero, decimal, texto, vazio e 1000, e a mutation grava a
    resposta na carta e nas contagens.
- [x] **T4** · Criar controle de quantidade com o mais e o valor manual nas cartas — R2, R4–R8 · CA1, CA2, CA4–CA7 · AB#1041
  - Pronto quando: `CardQuantityControl.spec.tsx` cobre CA2 e CA7, `AlbumDetailPage.spec.tsx` cobre CA1, CA4 e CA6, e o
    print em 1280 px bate com o frame `1160-23696`, sem quebra em 320/360/768/1024/1366/1920 px.

## Fechamento — workspace

- [ ] **T5** · Atualizar os ponteiros `apps/*` e marcar a spec como `Implementada` · AB#1042
  - Pronto quando: os PRs dos apps estão mergeados em `develop` e o índice de `specs/README.md` foi atualizado.

## Cobertura

| Requisito | Tarefas |
|---|---|
| R1 | T1, T2 |
| R2 | T4 |
| R3 | T1, T3 |
| R4, R6 | T3, T4 |
| R5 | T2, T3, T4 |
| R7 | T4 |
| R8 | T1, T4 |
