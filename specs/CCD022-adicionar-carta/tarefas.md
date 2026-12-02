# Tarefas — CCD022 Adicionar Carta

- **Plano:** [plano.md](plano.md) · **User story:** AB#128
- Ordem de execução de cima para baixo. `[P]` = pode ser feita em paralelo com a anterior.
- Tasks no Azure criadas em 22/11/2026; os títulos foram ajustados ao plano refeito em 01/12/2026, com os mesmos `AB#`.
- As branches dos apps saem da `feature/120-marcar-carta-como-possuo` (CCD014, em revisão) e os PRs são empilhados nela.

## Backend — `apps/cromocard-backend`, branch `feature/128-adicionar-carta`

- [x] **T1** · Criar validator, erro e repository de adicionar carta à coleção — R3, R5–R7, R10 · AB#1079
  - Pronto quando: `findableCardWhere` é a regra da busca e de adicionar, o `409 CARD_ALREADY_IN_COLLECTION` existe e o
    repository acha a carta válida, cria ou restaura o álbum na coleção e lê as cartas possuídas de uma lista.
- [x] **T2** · Criar service de adicionar carta à coleção — R3–R7, R9, R10, R12 · CA1, CA3, CA4, CA10, CA11 · AB#1080
  - Pronto quando: `collection-card-adding.service.spec.ts` cobre a carta nova, a restaurada, a faltante, a já na
    coleção (`409`), a avulsa, a inválida (`404`), o álbum fora da coleção e o recálculo.
- [x] **T3** · Criar endpoint POST /collections/me/cards — R1, R7 · CA1, CA3–CA6, CA10, CA11 · AB#1081
  - Pronto quando: a rota aparece no `/docs`, `collection-card-adding.routes.spec.ts` cobre o `401` e o `403` e
    `tests/integration/collection-card-adding.spec.ts` cobre `201`, `400`, `401`, `403`, `404`, `409` e o álbum
    removido pela CCD011 que volta só com a carta adicionada.
- [x] **T4** · Acrescentar o estado na coleção à busca e ao perfil da carta — R5, R12 · CA3, CA12 · AB#1082
  - Pronto quando: `GET /cards/search` traz `inCollection` e `GET /collections/me/cards/:cardId` diz o estado da carta,
    cobertos em integração.
  - Feito com um desvio: a rota `GET /collections/me/cards/:cardId` entrou no commit da T3, junto do controller do
    `POST`; o `inCollection` da busca ficou em `tests/integration/collection-card-adding.spec.ts`, que tem clientes de
    verdade.

## Frontend — `apps/cromocard-frontend`, branch `feature/128-adicionar-carta`

- [x] **T5** [P] · Criar tipos, api, mutação e textos de adicionar carta — R3–R5, R11, R12 · AB#1083
  - Pronto quando: o typecheck passa e `collection-cards.queries.spec.tsx` mostra a mutação gravando a carta na busca,
    no perfil e no detalhe do álbum.
- [x] **T6** · Ligar o Adicionar dos resultados do modal à coleção — R2, R4, R5, R8, R11 · CA1, CA3, CA7, CA9 · AB#1084
  - Pronto quando: `AddCardAction.spec.tsx` e `AddCardToCollectionModal.spec.tsx` cobrem adicionar, o selo e o aviso;
    print em 1280 px igual aos frames `1160-28449` e `1160-23696` e sem quebra em 320/360/768/1024/1366/1920 px.
  - Feito com um desvio: o selo é um `span` com o verde escuro do frame (token `--color-positive-badge`), e não o
    `Badge` de `src/components/`, que não tem esse tom.
- [x] **T7** · Criar botão Adicionar à coleção do perfil da carta — R2, R8, R11, R12 · CA2, CA8, CA12 · AB#1085
  - Pronto quando: `AddToCollectionButton.spec.tsx` cobre o visitante, o cliente que adiciona, a carta já na coleção e
    o `ADMIN`; print em 1280 px igual ao frame `1112-4615` e sem quebra em 320/360/768/1024/1366/1920 px.

## Fechamento — workspace

- [ ] **T8** · Atualizar os ponteiros `apps/*` e marcar a spec como `Implementada` · AB#1086
  - Pronto quando: os PRs dos apps estão mergeados em `develop` e o índice de `specs/README.md` foi atualizado.

## Cobertura

| Requisito | Tarefas |
|---|---|
| R1 | T3 |
| R2 | T6, T7 |
| R3 | T1, T2, T5 |
| R4 | T2, T5, T6 |
| R5 | T1, T2, T4, T5, T6 |
| R6 | T1, T2 |
| R7 | T1, T2, T3 |
| R8 | T6, T7 |
| R9 | T2 |
| R10 | T1, T2 |
| R11 | T5, T6, T7 |
| R12 | T2, T4, T5, T7 |
