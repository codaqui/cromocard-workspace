# Plano — CCD018 Remover Carta

- **Spec:** [spec.md](spec.md), aprovada em 2026-12-01 (Daniel Andrade, com as decisões de Lucca Rocha)
- **Repositórios:** backend · frontend (lidos da `feature/123-adicionar-quantidade` dos dois apps em 01/12/2026, a CCD017,
  que empilha sobre a CCD014 e a CCD013, todas em revisão)
- **Data:** 2026-12-01 · **Autor:** Daniel Andrade (refeito sobre o código atual; o plano de 22/11 foi feito com a spec
  em Rascunho)

## Solução

O "−" do controle "Qtd:" chama `POST /api/v1/collections/me/cards/:cardId/decrement`, que tira uma unidade. A lixeira do
cartão ("Remover da coleção", L2) abre o modal "Remover <carta> da sua coleção?" (L4, L8) e, ao confirmar, chama
`POST /api/v1/collections/me/cards/:cardId/remove`, que zera a quantidade (L3). Os dois usam a trava do álbum, a regra
de estado e o recálculo do progresso da CCD014 e devolvem o mesmo corpo da marcação; ao chegar a zero, a carta vira
`MISSING`, sem `deleted_at` (ADR-086, L6). Com zero, o "−" e a lixeira ficam desabilitados e a API responde `422`.

## Dependências

- **CCD014** (`feature/120-marcar-carta-como-possuo`, em revisão): a regra de estado, a trava, o recálculo, a resposta
  `CardMarking` e, no frontend, as `AlbumCardActions`, o `writeMarking` e a fila das ações do álbum.
- **CCD017** (`feature/123-adicionar-quantidade`, em revisão; esta story empilha sobre ela): o `CardQuantityControl` com o
  "+" e o valor manual, a ação de quantidade sem previsão otimista e o aviso com a mensagem da API.
- **CCD013** (`feature/119-visualizar-cartas`, em revisão): o `AlbumCardTile` e o `AlbumCardRow`, com a lixeira sem ação.
- **CCD011**: o modal de remover o álbum ainda não existe no código; o modal da carta usa o `ConfirmDialog` de
  `src/components/` no estilo de `1160-27915`.
- **ADR-086** (Proposto): remover a carta grava `MISSING` com 0, sem exclusão lógica.

## Dados

| Tabela | Já no `schema.prisma`? | Migration | Observação |
|---|---|---|---|
| `collection_cards` | sim | — | `quantity − 1` ou `0`; zero grava `MISSING` e mantém a linha (R3, R4, ADR-086) |
| `user_albums` | sim | — | trava e `progress_percentage` recalculado (R5) |
| `albums` | sim | — | `total_cards`, denominador do progresso |

Nenhuma migration e nenhuma coluna nova.

## Regras

`collection-card-state.ts` (CCD014) ganha duas funções:

| Ação | De `MISSING` (0) | De `OWNED` (1) | De `DUPLICATE` (n ≥ 2) |
|---|---|---|---|
| `decrement` | `422 QUANTITY_ALREADY_ZERO` (R6) | `MISSING`, 0 (R4) | n − 1; com 1, volta a `OWNED` (R10, L7) |
| `removeAll` | `422 QUANTITY_ALREADY_ZERO` (R6) | `MISSING`, 0 | `MISSING`, 0 (L3) |

- Carta sem linha, com a linha excluída ou marcada `MISSING` conta como `MISSING` com 0 (CCD014, L3): as duas ações
  respondem `422`.
- **Sem `deleted_at`** (ADR-086, L6): a carta continua no álbum como faltante.
- **Só da coleção do cliente** (R1): a carta válida e a trava da CCD014 (`404 COLLECTION_CARD_NOT_FOUND`).
- **Na tela** (R5, R7): sem previsão otimista, como a quantidade da CCD017; enquanto a resposta não chega, o controle e a
  lixeira da carta ficam desabilitados; com a resposta, a carta e as contagens mudam e as listas das abas são
  recarregadas; no erro, o aviso mostra a mensagem da API e a quantidade continua a de antes. "Cancelar" no modal não
  chama a API (R9).

## Contrato da API

Convenções do ADR-011 (ação com `POST /:id/<acao>`). Acesso: `authenticate` + `authorize('CUSTOMER', 'SELLER')` (L1). Os
dois endpoints devolvem `200` com o mesmo corpo do `PATCH /collections/me/cards/:cardId` da CCD014.

### `POST /api/v1/collections/me/cards/:cardId/decrement` — R1, R3–R6, R10

- **Entrada:** sem corpo
- **Sucesso:** `200`

  ```json
  { "data": { "card": { "cardId": "uuid", "status": "MISSING", "quantity": 0 },
      "album": { "albumId": "uuid", "progressPercentage": 79.63,
        "counts": { "all": 54, "owned": 43, "missing": 11, "duplicateCards": 7 } } } }
  ```

- **Erros:**

  | Status | `error` | Quando | Requisito |
  |---|---|---|---|
  | 400 | `VALIDATION_ERROR` | `cardId` não é uuid | R1 |
  | 401 | `UNAUTHORIZED` | sem token | R1, CA5 |
  | 403 | `FORBIDDEN` | papel `ADMIN` (L1) | R1 |
  | 404 | `COLLECTION_CARD_NOT_FOUND` | carta fora da coleção do cliente | R1, CA5 |
  | 422 | `QUANTITY_ALREADY_ZERO` | quantidade já em zero | R6, CA4 |

### `POST /api/v1/collections/me/cards/:cardId/remove` — R1–R6 (L2, L3)

- **Entrada:** sem corpo
- **Sucesso:** `200`, o mesmo corpo, com `quantity: 0` e `status: "MISSING"`
- **Erros:** os mesmos do `decrement`.

## Backend — `apps/cromocard-backend`

Domínio `src/domains/collection/`, nos arquivos `collection-card-marking.*` da CCD014.

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `collection-card-state.ts` + `.spec.ts` | `decrement` e `removeAll`, com o `QuantityAlreadyZeroError` | R3, R4, R6, R10 |
| `collection.errors.ts` | `QuantityAlreadyZeroError` (`422 QUANTITY_ALREADY_ZERO`) | R6 |
| `collection-card-marking.service.ts` + `.spec.ts` | `decrement(key)` e `remove(key)` na transação com o recálculo | R1, R3–R5, R10 |
| `collection-card-marking.controller.ts` · `.routes.ts` · `.swagger.ts` | as rotas `POST /:cardId/decrement` e `POST /:cardId/remove` | R1 |
| `collection-card-marking.routes.spec.ts` | `401` e `403` das rotas novas | R1, CA5 |
| `tests/integration/collection-card-remove.spec.ts` | as rotas de ponta a ponta | CA1–CA5, CA9 |

## Frontend — `apps/cromocard-frontend`

Na subpasta `src/features/collection/album-detail/`.

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `album-detail.api.ts` + `.spec.ts` | `decrement(cardId)` e `remove(cardId)` | R3 |
| `album-detail.queries.ts` | as mutations de diminuir e remover, como a da quantidade (CCD017): gravam a resposta e recarregam as listas | R3–R5, R7 |
| `album-detail.types.ts` · `hooks/useCardMarking.ts` | `AlbumCardActions` ganha `decrement` e `remove` | R2, R5, R7 |
| `album-detail.labels.ts` | os textos do modal (L4, L8) | R9 |
| `components/CardQuantityControl/` | o "−" chama `decrement`; desabilitado com 0 e enquanto salva; frame `1160-23696` | R2, R6, R8 |
| `components/RemoveCardButton/` | a lixeira com o texto de ajuda e o nome acessível "Remover da coleção", desabilitada com 0 e enquanto salva; abre o modal; frame `1160-23696` | R2, R6, R8 |
| `components/RemoveCardDialog/` | "Remover <carta> da sua coleção?", o texto da L8, "Cancelar" e "Remover carta", com o `ConfirmDialog` no estilo de `1160-27915` | R9 |
| `components/AlbumCardTile/` · `AlbumCardRow/` | a lixeira com ação no canto do cartão e na linha | R2 |

- **Componentes reaproveitados:** `ConfirmDialog`, `Icon` e `Toast`.

## Testes

| Critério | O que o teste verifica | Onde |
|---|---|---|
| CA1 | "−" em "Qtd: 3" grava 2 e mostra "Qtd: 2" | `collection-card-state.spec.ts` · integração · `AlbumDetailPage.spec.tsx` |
| CA2 | "−" em "Qtd: 1": 0, `MISSING`, progresso 79,63 | `collection-card-marking.service.spec.ts` · integração |
| CA3 | "Remover" confirmado em "Qtd: 3": 0, `MISSING` | `collection-card-state.spec.ts` · integração · `AlbumDetailPage.spec.tsx` |
| CA4 | "−" e lixeira desabilitados em "Qtd: 0"; a API responde `422 QUANTITY_ALREADY_ZERO` | `CardQuantityControl.spec.tsx` · `RemoveCardButton.spec.tsx` · integração |
| CA5 | `401` sem token; carta fora da coleção não muda nada | integração · `collection-card-marking.routes.spec.ts` |
| CA6 | API fora do ar: a mensagem de erro e a quantidade anterior | `AlbumDetailPage.spec.tsx` |
| CA7 | print em 1280 px igual a `1160-23696` no "−" (normal e desabilitado) e na lixeira; 320/360/768/1024/1366/1920 px sem quebra | revisão visual com o seed (Playwright) |
| CA8 | "Cancelar" mantém 3 unidades; "Remover carta" deixa "FALTANDO" com 0 | `RemoveCardDialog.spec.tsx` · `AlbumDetailPage.spec.tsx` |
| CA9 | "−" na repetida de 2: "Qtd: 1" e "NO ÁLBUM" | `collection-card-state.spec.ts` · integração · `AlbumDetailPage.spec.tsx` |

## Decisões técnicas

- **Ações próprias** (`decrement`, `remove`) em vez do `PATCH` com `quantity` da CCD017: chegar a zero muda o status para
  faltante, o que o `quantity` de 1 a 999 não aceita, e dois cliques rápidos no "−" tiram duas unidades em vez de gravar o
  mesmo valor duas vezes (ADR-011, ação via `POST`).
- Remover a carta não preenche `deleted_at` (ADR-086, Proposto): a carta continua no álbum como faltante.
- O modal usa o `ConfirmDialog` de `src/components/`, no estilo do modal de remover o álbum (`1160-27915`), que a CCD011
  ainda não implementou.

## Desvios na implementação

- As `AlbumCardActions` ganharam `decrement` e `askRemove` (no lugar de `remove`): a lixeira só abre o modal, e a carta
  escolhida fica num estado do `useCardMarking` até "Remover carta" (que chama o `useRemoveCard`) ou "Cancelar".
- As três ações sem previsão otimista (quantidade, "−" e lixeira) usam uma função comum e privada nas queries; o
  `useSetCardQuantity` (CCD017), o `useDecrementCard` e o `useRemoveCard` são os hooks exportados.
- A lixeira virou o componente `RemoveCardButton`, com `className` para o canto do cartão e para a linha da lista, onde
  ganhou a área de toque de 40 px até 64rem.
- O modal da lixeira usa o `Modal` com a variante `confirm` (500 px, borda azul, título de 20 px), em vez do
  `ConfirmDialog`: é o visual do `1160-27915`. A variante vem com as mesmas linhas do PR da CCD011
  (codaqui/cromocard-frontend#72), que a criou para esse frame, mais o token `--size-dialog-confirm`. Com as linhas
  iguais, os dois PRs não devem conflitar enquanto o da CCD011 não mudar essas linhas. O modal abre só com a carta
  escolhida e devolve ela no "Remover carta".
- A lixeira usa o ícone vazado do frame (contorno com duas barras), `deleteOutline`, novo no `Icon`.
- O progresso do álbum segue a CCD014 (L10): a transação ainda grava `user_albums.progress_percentage`, e a L12 da CCD014
  (decisão do PO de 01/12/2026, progresso calculado na hora) chega a esta story por merge quando a CCD014 for ajustada.
