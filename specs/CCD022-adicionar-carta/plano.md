# Plano — CCD022 Adicionar Carta

- **Spec:** [spec.md](spec.md), aprovada em 2026-12-01 (Daniel Andrade, com as decisões de Lucca Rocha)
- **Repositórios:** backend · frontend (lidos da `feature/120-marcar-carta-como-possuo` dos dois apps em 01/12/2026, a
  CCD014 em revisão sobre a CCD013: backend `64b08a7`, frontend `71e1bcc`; o `develop` está em backend `0b20de1` e
  frontend `073b2e3`)
- **Data:** 2026-12-01 · **Autor:** Daniel Andrade (refeito sobre o código atual; o plano de 22/11 foi feito com a spec
  em Rascunho e previa somar 1 à carta que já estava na coleção, regra que a L2 tirou)

## Solução

O "Adicionar" de cada resultado do modal "Adicionar carta" (CCD021, aberto pelo "+ Adicionar carta" do detalhe do álbum)
e o "Adicionar à coleção" do perfil da carta (CCD030) chamam `POST /api/v1/collections/me/cards` com o `cardId`. A API
garante a coleção (CCD007), confere que a carta está publicada, põe (ou restaura) o álbum dela em `user_albums`, trava a
linha do álbum, grava a carta como `OWNED` com 1 unidade (restaurando a linha excluída) e recalcula o progresso, tudo na
mesma transação. A resposta tem a mesma forma do `PATCH` da CCD014 (carta e álbum), com o álbum nulo para a carta
avulsa, e a tela reaproveita o cache da CCD014 para mudar a carta e as contagens das abas. A carta já possuída ou
repetida não é somada (L2): a busca diz quais resultados já estão na coleção (`inCollection`) e o modal mostra o selo
"JÁ ESTÁ NA COLEÇÃO" no lugar de "Adicionar"; no perfil, uma rota de leitura diz se a carta está na coleção, para o
botão virar "Na coleção" (L7).

## Dependências

- **CCD014** (`feature/120-marcar-carta-como-possuo`, em revisão; esta story empilha sobre ela): a regra de estado
  (`holdingOf` em `collection-card-state.ts`), o cálculo do progresso (`albumProgress`), o repository da marcação
  (`lockScope`, `findMarking`, `saveMarking` com a restauração da linha, `countAlbumCards`, `saveProgress`) e, no
  frontend, o `writeMarking` de `album-detail.cache.ts` e o `CardMarking`.
- **CCD013** (`feature/119-visualizar-cartas`, base da CCD014): a página `/albuns/:id`, o "+ Adicionar carta" ligado ao
  `AddCardModal` com o `albumId` (L11 da CCD013), as abas com as contagens e o seletor de álbuns da coleção.
- **CCD021** (no `develop`): o `AddCardModal` com o `renderAction`, o `CardSearchResult` e o `GET /cards/search`.
- **CCD030** (no `develop`): o perfil da carta (`/cartas/:id`), o `CardMarketStats` com "Adicionar à coleção" e o
  modal de login do visitante.
- **CCD007** (no `develop`): o domínio `collection`, o `findOrCreateByUserId` (L2 da CCD007) e o `OWNED_STATUSES`.
- **CCD011** (`feature/117-remover-album`, em revisão): o álbum removido tem `user_albums` e as `collection_cards`
  excluídos; esta story restaura a linha do álbum e só a linha da carta adicionada (CCD011, R9 e L5).
- **CCD019**: a barra de progresso do detalhe do álbum (L10); **CCD036**: o campo de quantidade e a ação de
  "Atualizar quantidade"; **CCD008**: a página "Meus álbuns" (CA11).

## Dados

| Tabela | Já no `schema.prisma`? | Migration | Observação |
|---|---|---|---|
| `collection_cards` | sim | — | `upsert` em (`collection_id`, `card_id`) com `OWNED`, quantidade 1 e `deleted_at = null` (R3, R6, R9) |
| `user_albums` | sim | — | criada ou restaurada (`deleted_at = null`, `progress_percentage = 0` antes do recálculo) para o álbum da carta; travada com `FOR UPDATE` e com o progresso recalculado (R4, R10) |
| `collections` | sim | — | criada na primeira escrita, como na leitura da CCD007 (L2 da CCD007) |
| `cards`, `albums` | sim | — | só leitura: `status`, `deleted_at`, `album_id`; `albums.status`, `deleted_at`, `total_cards` |

Nenhuma migration e nenhuma coluna nova.

## Regras

- **Quem adiciona** (R1, L8): `CUSTOMER` e `SELLER`; o `ADMIN` recebe `403`; sem token, `401`.
- **Carta válida** (R7, L9): publicada (`ACTIVE`), não excluída, com categoria não excluída e, se tiver álbum, álbum
  `ACTIVE` e não excluído — a mesma regra da busca (CCD021, R4). Fora disso, `404 CARD_NOT_FOUND`.
- **Estado atual** (`holdingOf`, da CCD014): sem linha, com a linha excluída ou `MISSING`, a carta não está na coleção.
- **Adicionar** (R3, R6, R9): carta fora da coleção entra como `OWNED` com 1 unidade, pela mesma linha (restaurada se
  excluída). Carta `OWNED` ou `DUPLICATE` ativa: `409 CARD_ALREADY_IN_COLLECTION`, sem mudar nada (R5, L2).
- **Álbum da carta** (R10, L5): a linha de `user_albums` é criada ou restaurada (a restaurada volta com 0%, CCD011 R9),
  travada e o progresso recalculado com as marcações ativas, como na CCD014. As marcações excluídas das outras cartas
  continuam excluídas (CCD011, L5). Carta avulsa: sem álbum e sem progresso.
- **Busca** (R5): cada resultado de `GET /cards/search` traz `inCollection` com o status e a quantidade da carta na
  coleção de quem busca, ou `null` quando ela não está na coleção (inclusive `MISSING`, que conta como nova, R9).

## Contrato da API

Convenções do ADR-011: `/api/v1`, `{ data }`, JSON camelCase, erros `{ error, message, details? }`.

### `POST /api/v1/collections/me/cards` — R1, R3–R7, R9, R10

- **Acesso:** `authenticate` + `authorize('CUSTOMER', 'SELLER')` (L8)
- **Entrada:** `{ "cardId": "uuid" }`
- **Sucesso:** `201`

  ```json
  { "data": {
      "card": { "cardId": "uuid", "status": "OWNED", "quantity": 1 },
      "album": { "albumId": "uuid", "progressPercentage": 81.48,
                 "counts": { "all": 54, "owned": 44, "missing": 10, "duplicateCards": 6 } } } }
  ```

  A mesma forma do `PATCH /collections/me/cards/:cardId` da CCD014; `album` é `null` para a carta avulsa.
- **Erros:**

  | Status | `error` | Quando | Requisito |
  |---|---|---|---|
  | 400 | `VALIDATION_ERROR` | `cardId` ausente ou que não é uuid | R3 |
  | 401 | `UNAUTHORIZED` | sem token | R1 |
  | 403 | `FORBIDDEN` | papel `ADMIN` | R1 |
  | 404 | `CARD_NOT_FOUND` | carta inexistente, excluída, em rascunho ou de álbum inativo ou excluído | R7 (L9) |
  | 409 | `CARD_ALREADY_IN_COLLECTION` | a carta já está na coleção como possuída ou repetida | R5 (L2) |

### `GET /api/v1/collections/me/cards/:cardId` — R12

- **Acesso:** `authenticate` + `authorize('CUSTOMER', 'SELLER')` (L8)
- **Sucesso:** `200` `{ "data": { "cardId": "uuid", "status": "OWNED", "quantity": 1 } }`; a carta fora da coleção
  (sem linha, excluída ou faltante) vem como `MISSING` com 0, a regra do `holdingOf` da CCD014.
- **Erros:** `400 VALIDATION_ERROR` (`cardId` não é uuid), `401`, `403`.

### `GET /api/v1/cards/search` (CCD021) — R5

Cada resultado ganha `inCollection: { "status": "OWNED" | "DUPLICATE", "quantity": 1 } | null`, lido da coleção de
quem pesquisa.

## Backend — `apps/cromocard-backend`

Domínio `src/domains/collection/`, em arquivos próprios (`collection-card-adding.*`) montados no mesmo recurso
`/collections/me/cards` da CCD014, no modelo de `src/domains/users/` (ADR-004).

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `src/domains/catalog/card-options/active-card.ts` | `findableCardWhere`: a carta que o cliente encontra (publicada, de álbum ativo ou avulsa), exportada pelo `card-options.module.ts`; a busca da CCD021 passa a usá-la | R7 |
| `collection.errors.ts` | `CardAlreadyInCollectionError` (`409 CARD_ALREADY_IN_COLLECTION`) | R5 |
| `collection-card-adding.validator.ts` + `.spec.ts` | `addCardBodySchema` (`cardId` uuid) | R3 |
| `collection-card-adding.repository.ts` | estende o repository da marcação: `findAddableCard`, `restoreUserAlbum` (cria ou restaura com 0%), `findHeldCards` (as possuídas e repetidas de uma lista, na coleção ativa do cliente) | R3, R5–R7, R10 |
| `collection-card-adding.service.ts` + `.spec.ts` | `add` (as Regras numa transação, com a trava e o recálculo), `holding` e `heldCards` | R3–R7, R9, R10, R12 |
| `collection-card-adding.controller.ts` · `.routes.ts` (+ `.spec.ts`) · `.swagger.ts` · `.module.ts` | `POST /` e `GET /:cardId` em `/collections/me/cards`; o módulo exporta a service para o catálogo | R1, R12 |
| `src/routes.ts` | registra o `collectionCardAddingModule` | R1 |
| `src/domains/catalog/cards/cards.service.ts` · `cards.view.ts` · `cards.controller.ts` · `cards.module.ts` · `cards.swagger.ts` | `inCollection` em cada resultado da busca, pela service exportada da coleção (os leitores do `CardsService` passam a ir num objeto, pelo limite de 3 parâmetros) | R5 |
| `tests/integration/collection-card-adding.spec.ts` | os CAs da API e o `inCollection` da busca, com clientes de verdade (a busca da CCD021 usa tokens sem usuário no banco) | CA1, CA3–CA6, CA10–CA12 |

## Frontend — `apps/cromocard-frontend`

Feature `src/features/collection/`, numa pasta nova `collection-cards/` (a carta na coleção do cliente), no modelo de
`src/features/users/` (ADR-040).

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `card-search/card-search.types.ts` | `inCollection` no resultado | R5 |
| `collection-cards/collection-cards.types.ts` · `.api.ts` · `.queries.ts` · `.labels.ts` (+ `.spec`) | `add` e `holding`; `useAddCardToCollection` (grava a carta nas buscas em cache, no estado do perfil e, com o álbum, no detalhe pelo `writeMarking` da CCD014, e recarrega os detalhes de álbum) e `useCollectionCardHolding`; os textos | R3–R5, R11, R12 |
| `collection-cards/components/AddCardAction/` | a ação do resultado: "Adicionar" ou o selo "JÁ ESTÁ NA COLEÇÃO" com "Atualizar quantidade" (sem ação até a CCD036) — frame `1160-28449` | R2, R5, R8 |
| `collection-cards/components/AddCardToCollectionModal/` | o `AddCardModal` com a ação acima e o aviso (`Toast`) de sucesso ou de erro | R2, R4, R11 |
| `album-detail/pages/AlbumDetailPage/AlbumDetailPage.tsx` | usa o `AddCardToCollectionModal` no lugar do `AddCardModal` — frame `1160-23696` | R2, R4 |
| `collection-cards/components/AddToCollectionButton/` | "Adicionar à coleção" do perfil: o visitante abre o login (CCD030), o cliente adiciona e vê "Na coleção", desabilitado; o `ADMIN` não vê o botão (L11) — frame `1112-4615` | R2, R8, R11, R12 |
| `collection/index.ts` | exporta o `AddToCollectionButton` | R2 |
| `catalog/components/CardMarketStats/` · `catalog/pages/CardProfilePage/` · `catalog/hooks/useCardProfileActions.ts` | o botão vira um encaixe (`collectionAction`, como o `favoriteAction`) preenchido pelo `AddToCollectionButton`; o "Disponível em breve" e o login do botão saem da página | R2, R12 |

- **Estados:** o "Adicionar" fica desabilitado enquanto grava; sucesso com `Toast` `success` ("Carta adicionada à sua
  coleção", L6); erro com `Toast` `danger` (L12).
- **Componentes reaproveitados de `src/components/`:** `Button`, `Badge`, `Toast`; da feature: `AddCardModal`,
  `writeMarking`; do `auth`: `LoginRequiredDialog`.

## Testes

| Critério | O que o teste verifica | Onde |
|---|---|---|
| CA1 | carta fora da coleção: `OWNED` com 1, progresso e contagens sobem; na tela, a carta e as abas mudam e o aviso aparece | `collection-card-adding.service.spec.ts` · `tests/integration/collection-card-adding.spec.ts` · `AddCardToCollectionModal.spec.tsx` |
| CA2 | pelo perfil: gravada com 1 e o botão vira "Na coleção", desabilitado | `AddToCollectionButton.spec.tsx` · integração |
| CA3 | já na coleção: o selo e "Atualizar quantidade", sem "Adicionar"; a API responde `409` sem mudar a quantidade | `AddCardAction.spec.tsx` · service · integração |
| CA4 | linha excluída: restaurada com 1, sem outra linha | service · integração |
| CA5 | rascunho: `404 CARD_NOT_FOUND` | integração |
| CA6 | sem token `401`; `ADMIN` `403` | `collection-card-adding.routes.spec.ts` · integração |
| CA7–CA9 | print em 1280 px igual aos frames `1160-28449`, `1112-4615` e `1160-23696`; sem quebra em 375/768/1024 px | validação no navegador do `/cromocard-desenvolver` (ADR-060, item 5) |
| CA10 | faltante: passa a `OWNED` com 1 | service · integração |
| CA11 | carta da Copa do Mundo 2022, fora da coleção: o álbum entra (e o removido volta com só essa carta) | service · integração |
| CA12 | perfil de carta já na coleção: "Na coleção", desabilitado | `AddToCollectionButton.spec.tsx` · integração (`GET /collections/me/cards/:cardId`) |

## Decisões técnicas

- **Arquivos próprios no mesmo recurso.** O `POST` precisa de um escopo que a trava da CCD014 não cobre (álbum ainda
  fora da coleção, carta avulsa), então o fluxo de adicionar fica em `collection-card-adding.*`, montado em
  `/collections/me/cards`, e reaproveita por composição a regra de estado, o cálculo do progresso e o repository da
  marcação. Assim as outras stories que mexem na marcação (CCD017, CCD018) não disputam os mesmos arquivos.
- **Carta já na coleção responde `409`**, sem somar: a L2 tirou o incremento, e a tela nem oferece "Adicionar" para ela
  (`inCollection`); o `409` protege contra dois cliques ou duas abas.
- **O perfil lê o estado por uma rota da coleção** (`GET /collections/me/cards/:cardId`), como o "Favoritar" da mesma
  página (`GET /me/favorites/cards/:id`): o `GET /cards/:id` continua público e sem dado do usuário, e não precisa de
  um middleware de autenticação opcional.
- **A busca recebe a coleção por uma interface do catálogo** (`CardCollectionReader`), implementada pela service
  exportada do `collection-card-adding.module.ts`: o catálogo não lê o repository da coleção (ADR-004).
