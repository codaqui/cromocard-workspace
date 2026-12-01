# Tarefas — CCD036 Adicionar Carta ao Portfólio

- **Plano:** [plano.md](plano.md) · **User story:** AB#139
- Ordem de execução de cima para baixo. `[P]` = pode ser feita em paralelo com a anterior.
- Tasks no Azure criadas em 22/11/2026; os títulos foram ajustados ao plano refeito em 01/12/2026, com os mesmos `AB#`.
- As branches dos apps saem da `feature/128-adicionar-carta` (CCD022, em revisão) e os PRs são empilhados nela. O
  "Atualizar quantidade" usa o `PATCH` da CCD017 (`feature/123-adicionar-quantidade`, backend #103).

## Backend — `apps/cromocard-backend`, branch `feature/139-adicionar-carta-ao-portfolio`

- [x] **T1** · Acrescentar a quantidade ao validator de adicionar carta — R5 · CA5 · AB#1139
  - Pronto quando: `addCardBodySchema` aceita `quantity` de 1 a 999 (padrão 1) e recusa o resto com "Informe um número
    inteiro de 1 a 999.", coberto no `.spec.ts`.
- [x] **T2** · Aplicar a quantidade informada no service de adicionar carta — R6, R10, R12 · CA1, CA4, CA9 · AB#1140
  - Pronto quando: `collection-card-adding.service.spec.ts` cobre 1 (`OWNED`), 2 e 3 (`DUPLICATE`) e a linha excluída
    restaurada com a quantidade nova.
- [x] **T3** · Aceitar a quantidade em POST /collections/me/cards — R1, R5, R8 · CA1, CA4–CA6, CA9 · AB#1141
  - Pronto quando: o `/docs` mostra a quantidade e `tests/integration/collection-card-adding.spec.ts` cobre `201` com 2
    e 3, a restauração e o `400` de 0 e de 1000. O `PATCH` de "Atualizar quantidade" é o da CCD017 (#103).
  - Feito com dois desvios: o controller entrou no commit da T2, junto da service que passou a exigir a quantidade; e a
    regra 1 = `OWNED`, 2 ou mais = `DUPLICATE` ficou numa função local da service de adicionar (`statusFor`), porque o
    `withQuantity` da CCD017 (#103) ainda não está na base desta story. Quando as duas entrarem no `develop`, a service
    de adicionar passa a usar o `withQuantity`.

## Frontend — `apps/cromocard-frontend`, branch `feature/139-adicionar-carta-ao-portfolio`

- [x] **T4** [P] · Criar mutações, schema e textos da quantidade — R5–R8 · AB#1142
  - Pronto quando: o typecheck passa, `collection-cards.schemas.spec.ts` recusa 0, negativos, decimais e 1000, e
    `useUpdateCardQuantity` grava a carta como a mutação de adicionar.
  - Feito com um desvio: o hook `useCardAdding`, o `AddToCollectionButton` e os testes do perfil da carta entraram no
    commit da T4, porque a api de adicionar passou a receber `{ cardId, quantity }`.
- [x] **T5** · Criar campo de quantidade ao adicionar carta — R5, R7, R11 · CA1, CA5, CA8, CA9 · AB#1143
  - Pronto quando: `CardQuantityField.spec.tsx` e `AddCardAction.spec.tsx` cobrem confirmar e recusar; print em 1280 px
    igual ao frame `1160-28449` e sem quebra em 320/360/768/1024/1366/1920 px.
- [x] **T6** · Criar aviso de carta já no portfólio com atualizar quantidade — R8, R11 · CA2, CA8, CA10 · AB#1144
  - Pronto quando: `AddCardAction.spec.tsx` e `AddCardToCollectionModal.spec.tsx` cobrem abrir, salvar, cancelar e o
    aviso "Quantidade atualizada para <n>".
- [x] **T7** · Ligar o modal ao detalhe do álbum com a oferta de solicitar cadastro — R2–R4, R7, R9, R11 · CA1, CA3, CA7 · AB#1145
  - O "+ Adicionar carta" já abre o modal (CCD013, L11) e o link já está no rodapé e no vazio (CCD021, L11).
  - Pronto quando: `AddCardToCollectionModal.spec.tsx` cobre o link sem resultado; print em 1280 px igual ao frame
    `1160-23696` e sem quebra em 320/360/768/1024/1366/1920 px.

## Fechamento — workspace

- [ ] **T8** · Atualizar os ponteiros `apps/*` e marcar a spec como `Implementada` · AB#1146
  - Pronto quando: os PRs dos apps estão mergeados em `develop` e o índice de `specs/README.md` foi atualizado.

## Cobertura

| Requisito | Tarefas |
|---|---|
| R1 | T3 |
| R2, R3, R4, R9 | T7 |
| R5 | T1, T3, T4, T5 |
| R6 | T2, T4 |
| R7 | T5, T7 |
| R8 | T3, T4, T6 |
| R10, R12 | T2 |
| R11 | T5, T6, T7 |
