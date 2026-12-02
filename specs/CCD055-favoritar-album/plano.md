# Plano — CCD055 Favoritar Álbum

- **Spec:** [spec.md](spec.md), aprovada em 29/11/2026 (decisões L1–L14) e validada pelo PO (Felipe Consulim, 01/12/2026)
  na revisão de codaqui/cromocard-workspace#90
- **Repositórios:** backend, branch `feature/1315-favoritar-album` sobre a `feature/1325-favoritar-carta` · frontend, branch
  `feature/1315-favoritar-album` sobre a `feature/1308-limpar-central-de-notificacoes` (que já contém a 1325 e traz o
  `Toast` com ação). Código lido de `origin/feature/1325-favoritar-carta` nos dois apps e, no frontend, também de
  `origin/feature/1308-limpar-central-de-notificacoes`.
- **Data:** 2026-11-29 (refeito depois das decisões; o plano de 22/11 criava a base de favoritos, que a CCD056 já criou) ·
  **Autor:** Daniel Andrade

## Solução

A base de favoritos já existe (CCD056, ADR-078): a tabela `favorites` com os índices parciais e o `CHECK`, o módulo
`/me/favorites` genérico por `:type`, com um Strategy por alvo em `favorite-targets.ts`, o `FavoriteButton` e a página
Meus Favoritos. A CCD055 acrescenta o alvo `albums`. No backend, o alvo entra em `favorite-targets.ts`, o repository ganha
a disponibilidade do álbum, a página de álbuns com o progresso e a contagem de álbuns ativos no resumo, e a service
despacha a lista por tipo. No frontend, o `FavoriteButton` passa a genérico (alvo + id), e `/favoritos/albuns` troca o
"Em construção" pela aba Álbuns (`675-10770`), com o cartão, o "Desfazer", a busca, o "Carregar mais" e o vazio. A página
pública do álbum (`1160-1845`) é da CCD002, que monta o botão quando existir (L10).

## Dependências

- **CCD056** (backend e frontend, `feature/1325-favoritar-carta`): a base de favoritos, já com as rotas em `/me/favorites`
  (L8) e o "Carregar mais" das cartas (L12), que a CCD056 recebe no mesmo trabalho.
- **CCD054** (frontend, `feature/1308-limpar-central-de-notificacoes`): o `Toast` com `action`, o "Desfazer" do frame
  `675-11716`.
- **CCD002** (Felipe): a página pública do álbum (`CatalogAlbumPage`, `/catalogo/albuns/:id`), que monta o
  `FavoriteButton` (L10; L22 da CCD002) e é o destino de "Abrir álbum" (L11). Até ela entrar, `underConstructionRoute`.
- **CCD013 / CCD008**: o álbum na coleção (`/albuns/:albumId`), destino de "Faltantes" (L5). Até a CCD013 entrar,
  `underConstructionRoute`.
- **CCD007**: `collections`, `user_albums` e a regra das cartas possuídas (`OWNED_STATUSES` em
  `src/domains/collection/collection.repository.ts`), para o progresso (R10).
- Os planos da CCD002 e da CCD008 também criam `catalogAlbum` e `albumDetail` em `paths.ts`: quem entrar primeiro cria, e
  o outro só reaproveita (conflito de merge esperado nessa linha).

## Dados

| Tabela | Já no `schema.prisma`? | Migration | Observação |
|---|---|---|---|
| `favorites` | sim (CCD056) | — | o alvo `ALBUM` já está no enum, na FK `album_id`, no índice parcial `(user_id, album_id)` e no `CHECK` (ADR-078, item 5) |
| `albums` | sim | — | leitura: `status` e `deleted_at` (R7, R8, R12); `title`, `publisher`, `total_cards` e `cover_url` (R10) |
| `collections`, `user_albums`, `collection_cards`, `cards` | sim (CCD007) | — | leitura do progresso (R10) |

Nada muda no DER (L1): `user_albums.is_favorite` não é lido nem gravado.

## Regras

- **Alvo álbum** (R3, R7; L9): inexistente, excluído ou `status = INACTIVE` → `404 ALBUM_NOT_FOUND`
  (`AlbumNotFoundError` de `src/domains/catalog/catalog.errors.ts`), nada gravado.
- **Favoritar e remover** (R3, R5, R6, R11): os mesmos da CCD056. Favoritar grava com `INSERT … ON CONFLICT DO NOTHING`
  no índice parcial `(user_id, album_id)` e responde `{ favorited: true }` também quando já existia; remover preenche o
  `deleted_at` do favorito ativo. O "Desfazer" é um novo `PUT` do mesmo álbum, que grava outra linha (ADR-078, item 2),
  por isso o álbum volta ao topo.
- **Lista de álbuns** (R8, R10, R13, R15): favoritos ativos de álbuns `ACTIVE` e não excluídos, dos mais recentes para os
  mais antigos (`favorites.created_at DESC, id DESC`, como as cartas), 20 por página; `q` filtra pelo título sem
  diferenciar maiúsculas e acentos, com a mesma normalização (`translate(lower(…))`) e o curinga escapado da lista de
  cartas.
- **Progresso** (R10): com o álbum ativo na coleção do usuário (`user_albums` não excluído, da `collections` dele),
  `ownedCards` = cartas do álbum marcadas `OWNED` ou `DUPLICATE` (a regra da coleção), `totalCards` = `albums.total_cards`
  e `percentage` = possuídas ÷ total × 100, calculado na hora (CCD014 R9; L13 da spec: a coluna `user_albums.progress_percentage` só era gravada pelo seed e sai de uso). Sem o álbum na coleção, ou sem
  coleção, `progress: null`.
- **Resumo** (R12): `albums` passa a contar só os favoritos ativos de álbuns `ACTIVE` e não excluídos, como `cards` já faz
  com as cartas; `total` soma os três.
- **Vazio e busca sem resultado** (R13, R14): `data: []` com `meta.total = 0`; a tela diferencia os dois pelo `q`.

## Contrato da API

Rotas da CCD056 em `/api/v1/me/favorites`, com o `PUT` de favoritar como exceção registrada ao ADR-011 (ADR-078, item 6;
L8). `:type` aceita `cards` e `albums`; `groups` continua `400 VALIDATION_ERROR` até a CCD057.

```ts
FavoriteState = { favorited: boolean }
FavoriteAlbumItem = {
  id: string; favoritedAt: string;
  album: { id: string; title: string; publisher: string | null; totalCards: number; coverUrl: string | null };
  progress: { ownedCards: number; totalCards: number; percentage: number } | null; // null fora da coleção
}
FavoritesSummary = { cards: number; albums: number; groups: number; total: number } // albums: só ACTIVE e não excluídos
```

| Método e caminho | Sucesso | Erros | Requisitos |
|---|---|---|---|
| `GET /api/v1/me/favorites/albums/:id` | `200` `{ data: FavoriteState }` | `400 VALIDATION_ERROR`, `401`, `403 FORBIDDEN` (administrador, L14) | R2, R4 |
| `PUT /api/v1/me/favorites/albums/:id` | `200` `{ data: FavoriteState }` (`favorited: true`, também quando já existia) | `400 VALIDATION_ERROR`, `401`, `403 FORBIDDEN` (administrador, L14), `404 ALBUM_NOT_FOUND` | R1, R2, R3, R6, R7, R11 |
| `DELETE /api/v1/me/favorites/albums/:id` | `204` | `400 VALIDATION_ERROR`, `401`, `403 FORBIDDEN` (administrador, L14) | R2, R5, R11 |
| `GET /api/v1/me/favorites/albums?q=&page=&pageSize=` | `200` `{ data: FavoriteAlbumItem[], meta }` | `400 VALIDATION_ERROR`, `401`, `403 FORBIDDEN` (administrador, L14) | R2, R8, R10, R13–R15 |
| `GET /api/v1/me/favorites/summary` | `200` `{ data: FavoritesSummary }` | `401`, `403 FORBIDDEN` (administrador, L14) | R2, R12 |

## Backend — `apps/cromocard-backend`

Domínio `src/domains/notifications/favorites/` (CCD056), no modelo de `src/domains/users/` (ADR-004). O módulo já está
registrado em `src/routes.ts`.

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `favorite-targets.ts` | `FAVORITE_TARGET_KEYS = ['cards', 'albums']`; o alvo `albums` com `FavoriteType.ALBUM`, a coluna `album_id`, o campo `albumId` e `notFound` → `AlbumNotFoundError`; os tipos `column` e `field` deixam de aceitar só os de carta | R3, R7 |
| `favorites.validator.ts` | nada além do enum, que já vem de `FAVORITE_TARGET_KEYS` (`albums` deixa de ser `400`) | R3 |
| `favorites.types.ts` | `FavoriteAlbumItem` do contrato | R8, R10 |
| `favorites.repository.ts` | `albums` no mapa `availability` (`album.count` com `status: ACTIVE` e `notDeleted`); `findAlbumsPage(userId, { q, skip, take })`, com o álbum ativo, a busca pelo título e o progresso; `summary` cruza o `ALBUM` com `albums` ativos e não excluídos | R7, R8, R10, R12, R13, R15 |
| `favorites.service.ts` · `favorites.service.spec.ts` | a lista despacha por tipo: `cards` segue como hoje (com o menor preço da service de anúncios) e `albums` usa `findAlbumsPage`; `add` recusa o álbum indisponível com o `404` do alvo | R3, R6–R8, R10, R12–R15 |
| `favorites.controller.ts` | `list` passa o `type` validado para a service | R8 |
| `favorites.swagger.ts` | `albums` no `:type`, o item `FavoriteAlbumItem` e o `404 ALBUM_NOT_FOUND` | R7, R8 |
| `database/seeds/data/favorites.json` · `database/seeds/favorites.seed.ts` · `favorites.seed.spec.ts` | álbuns favoritos de exemplo: um que esteja na coleção do dono dos favoritos (com progresso) e um fora dela | R8, R10 |
| `tests/integration/favorites.spec.ts` | o caso de tipo inválido, que usava `albums`, passa a usar um tipo que ainda não existe (`groups`); um `describe` da CCD055 | CA1–CA6, CA10–CA14 |

## Frontend — `apps/cromocard-frontend`

Feature `src/features/notifications/favorites/` (desvio da CCD056: a feature fica dentro de `notifications`), no modelo de
`src/features/users/` (ADR-040).

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `favorites.types.ts` | o alvo (`cards` ou `albums`), `FavoriteAlbum` e a página de álbuns do contrato | R8, R10 |
| `favorites.api.ts` · `favorites.api.spec.ts` | chamadas por alvo em `/me/favorites/:type`: estado, favoritar, remover e a lista com `page` de 20 em 20; o resumo | R3–R8, R15 |
| `favorites.queries.ts` | chaves e hooks por alvo (estado de um item e lista com `useInfiniteQuery`); favoritar ou remover atualiza o estado e invalida a lista do alvo e o resumo | R4–R6, R11, R12, R15 |
| `favorites.labels.ts` | textos por alvo ("♥ Favoritada" e "♥ Favoritado", adicionada e adicionado, removida e removido, o indisponível de cada um) e os da aba Álbuns: "<editora> • <total> cartas", "<possuídas> / <total> cartas", "Abrir álbum", "Faltantes", "Álbum “<título>” removido dos favoritos", "Desfazer", "Carregar mais", o vazio, "Buscar álbuns" e o sem resultado | R4, R5, R7, R10, R11, R13–R15 |
| `hooks/useFavoriteToggle.ts` | recebe o alvo e o id; o `404` mostra o indisponível do alvo | R1, R4, R5, R7 |
| `components/FavoriteButton/` · `FavoriteButton.spec.tsx` | genérico (alvo + id), exportado pelo índice `@/features/notifications`; texto e avisos do alvo; visitante → `LoginRequiredDialog` | R1, R2, R4, R5, R7, R9 |
| `src/features/catalog/pages/CardProfilePage/CardProfilePage.tsx` · `src/features/marketplace/listings/components/ListingPurchasePanel/ListingPurchasePanel.tsx` | passam o alvo `cards` e o id da carta ao botão genérico, sem mudar o comportamento da CCD056 | R2 |
| `components/FavoritesToolbar/` | recebe a aba ativa (`cards` ou `albums`): o `aria-current` e o estilo da aba ativa saem do prop | R12 |
| `components/FavoriteAlbumsList/` · `components/FavoriteAlbumItem/` · `FavoriteAlbumsList.spec.tsx` | grade de cartões (capa, título, editora • total de cartas, ♥ e "Abrir álbum"; com `progress`, a barra, "<possuídas> / <total> cartas", o percentual e "Faltantes"), "Carregar mais", o vazio com "Buscar álbuns" e o sem resultado; frame `675-10770` | R8–R10, R13–R15 |
| `hooks/useFavoriteAlbumsPage.ts` | busca com o mesmo atraso da aba Cartas, lista paginada, remover pelo ♥ e o aviso com "Desfazer", que favorita o álbum de novo | R11, R13, R15 |
| `src/features/notifications/pages/FavoritesPage/` · `FavoritesPage.spec.tsx` | a aba ativa vem da rota (Cartas em `/favoritos`, Álbuns em `/favoritos/albuns`); o aviso da remoção usa o `Toast` com `action` | R8, R11, R12 |
| `notifications.routes.ts` · `notifications.routes.spec.ts` | `/favoritos/albuns` deixa o `underConstructionRoute` e abre a `FavoritesPage` na aba Álbuns; `/favoritos/grupos` continua em construção (CCD057) | R12 |
| `src/routes/paths.ts` · `paths.spec.ts` | `catalogAlbum: '/catalogo/albuns/:id'` com `catalogAlbumPathFor(id)` (nome do plano da CCD002) e `albumDetail: '/albuns/:albumId'` com `albumDetailPathFor(id)` (nome do plano da CCD008), se ainda não existirem | R8, R10 |
| `src/features/catalog/catalog.routes.ts` · `src/features/collection/collection.routes.ts` | `underConstructionRoute` em `/catalogo/albuns/:id` (CCD002) e `/albuns/:albumId` (CCD013) até elas entrarem | R8, R10 |

- **Rotas:** `/favoritos/albuns`, no mesmo layout autenticado de `/favoritos`.
- **Estados:** carregando e erro como na aba Cartas (`LoadingState`, `ErrorState`); vazio e sem resultado com `EmptyState`.
- **Componentes reaproveitados de `src/components/`:** `Button`, `ButtonLink`, `Toast` (com `action`), `EmptyState`,
  `ErrorState`, `LoadingState`; `LoginRequiredDialog` de `@/features/auth`.

## Testes

| Critério | O que o teste verifica | Onde |
|---|---|---|
| CA1 | grava `ALBUM` com só o `album_id`; o botão passa a "♥ Favoritado" e aparece "Álbum adicionado aos favoritos." | `favorites.service.spec.ts` · `tests/integration/favorites.spec.ts` · `FavoriteButton.spec.tsx` |
| CA2 | remover preenche o `deleted_at`; o botão volta a "Favoritar" com "Álbum removido dos favoritos."; o álbum sai da lista | integração · `FavoriteButton.spec.tsx` · `FavoritesPage.spec.tsx` |
| CA3 | duas chamadas simultâneas deixam um favorito ativo; favoritar de novo cria outra linha | integração (`Promise.all`) |
| CA4 | `INACTIVE`, excluído e inexistente → `404 ALBUM_NOT_FOUND`, nada gravado; o aviso de indisponível na tela | service · integração · `FavoriteButton.spec.tsx` |
| CA5 | `401` sem token nas rotas de álbum; visitante → "Entre para continuar", sem chamada de escrita | integração · `FavoriteButton.spec.tsx` |
| CA6 | ordem, campos e `progress` só para o álbum da coleção; "Abrir álbum" e "Faltantes" com os caminhos certos | service · integração · `FavoriteAlbumsList.spec.tsx` |
| CA7 | carregando e erro | `FavoritesPage.spec.tsx` |
| CA10 | o ♥ remove e mostra o aviso com "Desfazer"; "Desfazer" chama o `PUT` e o álbum volta ao topo; outra linha no banco | integração · `FavoritesPage.spec.tsx` |
| CA11 | o resumo conta só álbuns `ACTIVE`; "Álbuns (2)" e "5 Itens Salvos"; o `INACTIVE` fora da lista; a aba abre a lista e não o "Em construção" | integração · `FavoritesPage.spec.tsx` · `notifications.routes.spec.ts` |
| CA12 | "classico" acha "Clássico"; o sem resultado | integração · `FavoritesPage.spec.tsx` |
| CA13 | o vazio com "Buscar álbuns" levando a Pesquisar | `FavoriteAlbumsList.spec.tsx` |
| CA14 | 25 álbuns: a primeira página traz 20 e `meta.totalPages` 2; "Carregar mais" soma os 25 e some | integração · `FavoritesPage.spec.tsx` |
| CA8, CA9 | o botão igual ao de `1160-1845` e a aba igual a `675-10770` em 1280 px (fora as diferenças decididas); sem quebra em 375/768/1024 px | validação no navegador (ADR-060, item 5) |

Os testes da CCD056 (`CardProfilePage.spec.tsx`, `ListingDetailPage.spec.tsx`, `FavoriteButton.spec.tsx` e a aba Cartas)
continuam passando com o botão genérico.

## Decisões técnicas

- ADR-078: índice parcial, `CHECK`, idempotência e as rotas em `/me/favorites` com o `PUT` como exceção ao ADR-011.
- A lista despacha por tipo na service: cada alvo tem a sua consulta (a de cartas pede o menor preço à service de anúncios;
  a de álbuns traz o progresso da coleção), e o Strategy de `favorite-targets.ts` guarda o que é comum (tipo, coluna,
  campo e erro).
- A aba ativa de Meus Favoritos vem da rota: `/favoritos` (Cartas) e `/favoritos/albuns` (Álbuns) abrem a mesma
  `FavoritesPage`.
- O "Desfazer" não restaura a linha removida: é um novo `PUT`, como qualquer favoritar (ADR-078, item 2).
