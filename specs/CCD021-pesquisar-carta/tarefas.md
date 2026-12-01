# Tarefas — CCD021 Pesquisar Carta

- **Plano:** [plano.md](plano.md) · **User story:** AB#127
- Ordem de execução de cima para baixo. `[P]` = pode ser feita em paralelo com a anterior.
- Revisado em 30/11/2026 com as decisões do PO: as tarefas mantêm os IDs e os `AB#`; a T6 passa para a CCD013 (L10).

## Backend — `apps/cromocard-backend`, branch `feature/127-pesquisar-carta`

- [x] **T1** · Criar validator e repository da busca de cartas — R3, R4, R10 · AB#1072
  - Pronto quando: `searchActive` procura no nome e no número, filtra com `activeCardWhere` e álbum `ACTIVE`, aceita a
    avulsa e põe o álbum aberto primeiro, até o limite.
- [x] **T2** · Criar service da busca de cartas — R3–R5, R10 · CA1, CA2, CA10 · AB#1073
  - Pronto quando: `cards.search.spec.ts` cobre nome, número, lista vazia, o limite de 20 e o mapeamento da linha
    (variante e avulsa).
- [x] **T3** · Criar endpoint GET /cards/search — R1 · CA1–CA3, CA7, CA9, CA10 · AB#1074
  - Pronto quando: a rota aparece no `/docs`, fica antes de `/:id` e `tests/integration/cards-search.spec.ts`
    cobre `200`, rascunho, excluída e álbum `INACTIVE` de fora, a avulsa, a ordem, `400`, `401` e `403` (ADMIN).

## Frontend — `apps/cromocard-frontend`, branch `feature/127-pesquisar-carta`

- [x] **T4** [P] · Criar tipos, api, queries e textos da busca de cartas — R2, R3, R7 · CA10 · AB#1075
  - Pronto quando: o typecheck passa e `card-search.queries.spec.ts` mostra que a query só dispara com 2 caracteres ou mais.
- [x] **T5** · Criar modal Adicionar carta com a busca e os resultados — R2, R5–R9, R11, R12 · CA1, CA4–CA6, CA8, CA9 · AB#1076
  - Pronto quando: `AddCardModal.spec.tsx` e `CardSearchResult.spec.tsx` cobrem resultados, avulsa, sem resultado,
    carregando e fechar; print em 1280 px igual ao frame `1160-28449` e sem quebra em 375/768/1024 px.
- ~~**T6**~~ · Abrir o modal pelo + Adicionar carta do detalhe do álbum · AB#1077 — passou para a CCD013, que cria o
  detalhe do álbum e liga o botão ao `AddCardModal` (L10).

## Fechamento — workspace

- [ ] **T7** · Atualizar os ponteiros `apps/*` e marcar a spec como `Implementada` · AB#1078
  - Pronto quando: os PRs dos apps estão mergeados em `develop` e o índice de `specs/README.md` foi atualizado.

## Cobertura

| Requisito | Tarefas |
|---|---|
| R1 | T3 |
| R2 | T4, T5 |
| R3 | T1, T2, T4 |
| R4 | T1 |
| R5 | T2, T5 |
| R6, R8, R9, R11, R12 | T5 |
| R7 | T4, T5 |
| R10 | T1, T2 |
