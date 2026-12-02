# Plano — CCD014 Marcar Carta como Possuo (agrupa CCD015 e CCD016)

- **Spec:** [spec.md](spec.md), aprovada em 2026-12-01 (Daniel Andrade, com as decisões de Lucca Rocha)
- **Repositórios:** backend · frontend (lidos da `feature/119-visualizar-cartas` dos dois apps em 01/12/2026, a CCD013
  em revisão: backend `fa11e3e`, frontend `44f9540`; o `develop` está em backend `c804e4a` e frontend `073b2e3`)
- **Data:** 2026-12-01 · **Autor:** Daniel Andrade (refeito sobre o código atual; o plano de 22/11 foi feito com a spec
  em Rascunho e previa um `PUT`, que o ADR-011 não usa)

## Solução

Os marcadores "Possuo", "Falta" e "Repetida" que a CCD013 deixou sem ação (L12 da CCD013) passam a chamar
`PATCH /api/v1/collections/me/cards/:cardId` com o `status`. A carta e as contagens das abas mudam na hora (otimista,
L9, L13); a API trava o álbum da coleção, aplica a regra de estado (`collection-card-state.ts`), grava a linha de
`collection_cards` (restaurando a excluída), recalcula `user_albums.progress_percentage` na mesma transação e devolve a
carta, o progresso e as contagens. Se a chamada falha, a tela volta ao que era e mostra o aviso da L9.

O `PATCH` é o recurso "carta na coleção" do cliente: a CCD017 acrescenta `quantity` ao mesmo corpo, e a CCD018 reaproveita
a regra de estado, a trava e o recálculo nas ações de diminuir e remover. O `POST /collections/me/cards` (adicionar, CCD022
e CCD036) fica no mesmo recurso.

## Dependências

- **CCD013** (`feature/119-visualizar-cartas`, em revisão; esta story empilha sobre ela): a página `/albuns/:id`, o
  `AlbumCardTile`, o `AlbumCardRow`, o `CardStatusMarkers` e o `CardStatusBadge`, as queries `albumDetailKeys`,
  `useCollectionAlbum` e `useAlbumCards` e, no backend, o `countByStatus` das abas (`collection-album-detail.repository.ts`).
- **CCD007** (no `develop`): o domínio `collection`, o `OWNED_STATUSES`, a regra "sem marcação = faltante" e a trava
  "carta usada em coleções" do catálogo (`catalog.module.ts` recebe o `collectionService` como `CardUsage`; backend #48).
- **CCD106** (no `develop`): `cards.status` e o `visibleCardSql` (só marca carta `ACTIVE` e não excluída).
- **CCD061** (no `develop`): o `DELETE /admin/catalog/cards/:id` com o `422 CARD_IN_USE` (R12).
- **CCD019**: a barra de progresso do detalhe (L13; L13 da CCD013).

## Dados

| Tabela | Já no `schema.prisma`? | Migration | Observação |
|---|---|---|---|
| `collection_cards` | sim | — | `upsert` em (`collection_id`, `card_id`) com `deleted_at = null` (R3, ADR-015, item 7) |
| `user_albums` | sim | — | trava a linha (`FOR UPDATE`) e grava `progress_percentage` (R9) |
| `albums`, `cards`, `collections` | sim | — | só leitura: `total_cards`, `album_id`, `status`, `deleted_at`, `user_id` |

Nenhuma migration e nenhuma coluna nova: as repetidas são `quantity − 1` (L4).

## Regras

**Estado atual da carta** (L3, L4): a linha ativa de `collection_cards`; sem linha, com a linha excluída ou com
`MISSING`, a carta é `MISSING` com 0, como na leitura da CCD013 (o seed grava `MISSING` com `quantity = 1`, por isso o
estado vem do status, e não da quantidade).

**Marcação** (`collection-card-state.ts`, R3–R8, L4–L7):

| Pedido | De `MISSING` (0) | De `OWNED` (1) | De `DUPLICATE` (n ≥ 2) |
|---|---|---|---|
| `OWNED` | `OWNED`, 1 | `422 CARD_STATUS_UNCHANGED` (R14) | `OWNED`, 1 (L6) |
| `MISSING` | `422 CARD_STATUS_UNCHANGED` (R5) | `MISSING`, 0 | `MISSING`, 0, sem confirmação (L7) |
| `DUPLICATE` | passa por `OWNED` e fica `DUPLICATE`, 2 (R8) | `DUPLICATE`, 2 (R7, L5) | `422 CARD_STATUS_UNCHANGED` (R15) |

- **Carta válida** (R1, L11): carta `ACTIVE` e não excluída, de um álbum não excluído que está (sem `deleted_at`) na
  coleção ativa do cliente; senão `404 COLLECTION_CARD_NOT_FOUND`, inclusive carta avulsa (`album_id` nulo) e carta de
  álbum fora da coleção. A marcação não cria a coleção.
- **Concorrência**: a transação começa com `SELECT … FOR UPDATE` na linha de `user_albums` do álbum da carta, para duas
  marcações no mesmo álbum não recalcularem o progresso sem ver uma à outra (a carta nunca marcada não tem linha para
  travar).
- **Progresso** (R9, L8): cartas visíveis do álbum com `OWNED` ou `DUPLICATE` (a mesma contagem `owned` das abas da
  CCD013) ÷ `albums.total_cards` × 100, com 2 casas e no máximo 100; `total_cards = 0` grava 0 (a CCD019 mostra
  "Progresso indisponível").
- **Carta usada em coleções** (R12): a regra da CCD007 (qualquer linha ativa de `collection_cards` com o `card_id`).
- **Só no detalhe** (R16, L10): o Início (CCD007) só mostra o status.
- **Na tela** (R10, R11, L9, L13, L15): o marcador do status atual fica selecionado e desabilitado (R5, R14, R15); o clique
  muda a carta e as contagens das abas na hora; com a resposta, as listas das abas do álbum são recarregadas (a carta
  sai da aba filtrada que não a contém mais, L15); no erro, a carta e as contagens voltam ao que eram e o aviso mostra
  "Não foi possível salvar. Verifique a conexão e tente novamente.". As marcações do mesmo álbum vão para a API uma de
  cada vez, na ordem dos cliques.

## Contrato da API

Convenções do ADR-011 (`PATCH` para atualização parcial; o `PUT` não é usado).

### `PATCH /api/v1/collections/me/cards/:cardId` — R1–R9

- **Acesso:** `authenticate` + `authorize('CUSTOMER', 'SELLER')` (L1)
- **Entrada:**

  ```json
  { "status": "OWNED" }
  ```

- **Sucesso:** `200`

  ```json
  { "data": { "card": { "cardId": "uuid", "status": "OWNED", "quantity": 1 },
      "album": { "albumId": "uuid", "progressPercentage": 81.48,
        "counts": { "all": 54, "owned": 44, "missing": 10, "duplicateCards": 7 } } } }
  ```

  `counts` é o mesmo `AlbumCardCounts` do `GET /collections/me/albums/:albumId` (CCD013), para o frontend gravar direto
  no cabeçalho.

- **Erros:**

  | Status | `error` | Quando | Requisito |
  |---|---|---|---|
  | 400 | `VALIDATION_ERROR` | `status` fora do enum ou `cardId` não é uuid | R3 |
  | 401 | `UNAUTHORIZED` | sem token | R1, CA8 |
  | 403 | `FORBIDDEN` | papel `ADMIN` (L1) | R1 |
  | 404 | `COLLECTION_CARD_NOT_FOUND` | carta inexistente, excluída, em rascunho, avulsa ou de álbum fora da coleção (L11) | R1, CA13 |
  | 422 | `CARD_STATUS_UNCHANGED` | a carta já está no status pedido (R5, R14, R15) | R5, R6, R14, R15 |

### `DELETE /api/v1/admin/catalog/cards/:id` (CCD061) — R12

- Sem mudança de contrato: responde o `422 CARD_IN_USE` da CCD061 quando a carta foi marcada numa coleção.

## Backend — `apps/cromocard-backend`

Arquivos `collection-card-marking.*` na raiz de `src/domains/collection/`, com módulo próprio no `basePath`
`/collections/me/cards`, como o `collection-album-detail.module.ts` da CCD013: fica fora do `CollectionController` e
dos `collection.*` que a CCD008 muda, e o ESLint barra `../` e importar `*.repository` de outra pasta.

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `collection-card-state.ts` + `.spec.ts` | `holdingOf` (estado atual a partir da linha) e `markAs` (a tabela de marcação, com o `CardStatusUnchangedError`), funções puras que a CCD017 e a CCD018 estendem | R3–R8, R14, R15 |
| `collection-progress.ts` + `.spec.ts` | `albumProgress(owned, totalCards)`: 2 casas, teto de 100 e 0 sem total | R9 |
| `collection.errors.ts` | `CollectionCardNotFoundError` (`404 COLLECTION_CARD_NOT_FOUND`) e `CardStatusUnchangedError` (`422 CARD_STATUS_UNCHANGED`) | R1, R5, R14, R15 |
| `collection-card-marking.validator.ts` + `.spec.ts` | `cardIdParamSchema` e `markCardBodySchema` (`status` do enum) | R1, R3 |
| `collection-album-detail.repository.ts` (CCD013) | a contagem das abas vira a função `countAlbumCards(client, scope)`, usada pelo `countByStatus` e, dentro da transação, pela marcação | R9 |
| `collection-card-marking.repository.ts` | `lockScope` (carta válida + trava do `user_albums`), `findMarking`, `saveMarking` (`upsert` restaurando `deleted_at`), `countAlbumCards` e `saveProgress`, todos com a transação | R1, R3, R9 |
| `collection-card-marking.service.ts` + `.spec.ts` | `mark(userId, cardId, status)` na transação: trava, lê, aplica a regra, grava, recalcula e devolve | R1–R9 |
| `collection-card-marking.controller.ts` · `.routes.ts` · `.swagger.ts` · `.module.ts` | a rota `PATCH /:cardId` com `authenticate` + `authorize('CUSTOMER', 'SELLER')` e o `/docs` | R1 |
| `collection-card-marking.routes.spec.ts` | `401` e `403` da rota montada sozinha (sem o router da coleção na frente, que já barra o `ADMIN` no mesmo prefixo) | R1, CA8 |
| `src/routes.ts` | registra `collectionCardMarkingModule` em `sharedModules` | R1 |
| `tests/integration/collection-card-marking.spec.ts` | a rota de ponta a ponta com PostgreSQL e a exclusão bloqueada no catálogo | CA1–CA3, CA5, CA6, CA8, CA9, CA11–CA13 |

## Frontend — `apps/cromocard-frontend`

Na subpasta `src/features/collection/album-detail/` da CCD013.

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `album-detail.types.ts` | `CardMarking` (a resposta do `PATCH`) e `AlbumCardActions` (o que a carta faz, passado da seção ao cartão e à linha; a CCD017 e a CCD018 acrescentam as ações delas) | R2, R10 |
| `album-detail.api.ts` + `.spec.ts` | `markCard(cardId, status)` | R3 |
| `album-detail.marking.ts` + `.spec.ts` | a mesma tabela do backend para prever a carta (`markedCard`) e as contagens das abas (`countsAfterMarking`), só para a atualização otimista: a resposta da API sempre prevalece | R5, R7, R10 |
| `album-detail.keys.ts` | a fábrica de query keys (`albumDetailKeys`) sai das queries para o cache usá-la sem import circular, com `cardLists` (as listas de todas as abas) e `marking` (a fila); as queries a reexportam | R10 |
| `album-detail.cache.ts` + `.spec.ts` | troca a carta em todas as listas de abas do álbum em cache e as contagens do cabeçalho, guarda e devolve o que estava (desfazer) | R10, R11 |
| `album-detail.queries.ts` + `.spec.tsx` | `useMarkCard(albumId)`: `onMutate` otimista, `onError` desfaz, `onSuccess` grava a resposta e recarrega as listas das abas (L15), com `scope` por álbum (uma marcação de cada vez, na ordem dos cliques); o `.spec.tsx` cobre a fila (só a última marcação grava a resposta e recarrega as listas), e a página cobre o resto | R10, R11 |
| `album-detail.labels.ts` | o aviso "Não foi possível salvar. Verifique a conexão e tente novamente." | R11 |
| `hooks/useCardMarking.ts` | junta a mutation ao aviso da tela; testado pela página (`AlbumDetailPage.spec.tsx`) | R10, R11 |
| `components/CardStatusMarkers/` | os botões ganham ação; o do status atual fica selecionado e desabilitado; frame `1160-23696` | R2, R5, R13–R15 |
| `components/AlbumCardTile/` · `AlbumCardRow/` · `AlbumCardsSection/` (CCD013) | recebem as `AlbumCardActions` e passam aos marcadores; a seção mostra o aviso com o `Toast` | R2, R10, R11 |

- **Componentes reaproveitados:** `Toast` e o `CardStatusBadge` da CCD013.

## Testes

| Critério | O que o teste verifica | Onde |
|---|---|---|
| CA1 | "Possuo" na #09 de 54 com 43: `OWNED`, progresso 81,48, contagens; a carta e as contagens mudam na tela | `collection-card-marking.service.spec.ts` · integração · `AlbumDetailPage.spec.tsx` |
| CA2 | a linha excluída é restaurada com `OWNED`, sem linha nova | `collection-card-marking.service.spec.ts` · integração |
| CA3 | "Falta": `MISSING` com 0 e o progresso cai | `collection-card-state.spec.ts` · integração · `AlbumDetailPage.spec.tsx` |
| CA4 | "Falta" desabilitado na carta faltante | `CardStatusMarkers.spec.tsx` |
| CA5 | "Repetida" na possuída: `DUPLICATE` com 2 e o selo de repetida (L14) | `collection-card-state.spec.ts` · integração · `AlbumDetailPage.spec.tsx` |
| CA6 | "Repetida" na faltante: `DUPLICATE` com 2 e o progresso sobe | `collection-card-state.spec.ts` · integração |
| CA7 | erro de rede: o aviso e a carta de volta ao status anterior | `AlbumDetailPage.spec.tsx` · `album-detail.cache.spec.ts` |
| CA8 | `401` sem token; marcar não muda a coleção de outro cliente | integração · `collection-card-marking.routes.spec.ts` |
| CA9 | a carta marcada pelo `PATCH` bloqueia o `DELETE` do catálogo com `422 CARD_IN_USE` | integração |
| CA10 | print em 1280 px igual a `1160-23696` nos marcadores e selos; 320/360/768/1024/1366/1920 px sem quebra | revisão visual com o seed (Playwright) |
| CA11 | "Possuo" na repetida de 3: `OWNED` com 1, "NO ÁLBUM" e "Possuo" desabilitado | `collection-card-state.spec.ts` · integração · `CardStatusMarkers.spec.tsx` |
| CA12 | "Repetida" na possuída: 2 unidades e "Repetida" selecionado e desabilitado | `collection-card-state.spec.ts` · `CardStatusMarkers.spec.tsx` |
| CA13 | carta de álbum fora da coleção: `404` e nada gravado | `collection-card-marking.service.spec.ts` · integração |

## Decisões técnicas

- **`PATCH /collections/me/cards/:cardId`, e não `PUT …/status`:** o ADR-011 não usa `PUT`, e o status e a quantidade
  (CCD017) são campos do mesmo recurso. Diminuir e remover (CCD018) mudam de estado com regra própria e viram ações
  `POST` (ADR-011).
- **Módulo próprio** (`collection-card-marking.module.ts`, `basePath` `/collections/me/cards`), pelo mesmo motivo do módulo
  da CCD013: a CCD008 reescreve o `CollectionController`.
- **Transação com a trava do álbum:** status, quantidade e progresso são gravados juntos, e o `FOR UPDATE` no
  `user_albums` serializa as marcações do mesmo álbum.
- A regra de estado é uma função pura, testada sozinha e estendida pela CCD017 e pela CCD018; o frontend tem uma cópia só
  para a previsão otimista.
- **Fila no frontend:** as marcações do álbum usam o mesmo `scope` do TanStack Query, então vão para a API uma de cada
  vez, na ordem dos cliques; só a última resposta grava o cache, para uma resposta antiga não desfazer a previsão de um
  clique mais novo.
- A `CardUsage` entrou na CCD007 (backend #48), pela `collectionService` exportada no `collection.module.ts`; esta story
  só prova, de ponta a ponta, que a marcação a aciona (CA9).
