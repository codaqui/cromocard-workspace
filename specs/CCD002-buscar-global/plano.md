# Plano — CCD002 Buscar Global (com a CCD024 na aba "Cartas")

- **Spec:** [spec.md](spec.md), Aprovada em 30/11/2026 (L1–L20 decididas)
- **Repositórios:** lidos do `origin/develop` de 30/11/2026: backend `48fa8bd`, frontend `6ec2bf3`
- **Data:** 2026-11-22 · **Autor:** Daniel Andrade · **Revisão:** 2026-11-30, Felipe Consulim (refeito sobre a spec aprovada e
  o código atual; feito junto com o [plano da CCD024](../CCD024-buscar-por-nome/plano.md))

## Solução

A barra do topo valida o termo (2 a 100 caracteres) e abre `/pesquisar?q=<termo>&tipo=<aba>`. A página "BUSCA" chama
`GET /api/v1/search`, que devolve as contagens das quatro abas e os itens da aba "Tudo": 4 anúncios, 2 usuários, 2 grupos e
2 álbuns. As abas "Usuários", "Grupos" e "Álbuns" chamam `GET /api/v1/search/<grupo>`, 8 por vez com "Carregar mais". A aba
"Cartas" é a pesquisa do catálogo com filtros da CCD024 (`GET /api/v1/search/cards`). "Ver álbum" abre
`/catalogo/albuns/:id`, que chama `GET /api/v1/albums/:id` e `GET /api/v1/albums/:id/cards`. Para o visitante, "Entrar no
grupo", "Solicitar entrada", "Adicionar à minha coleção" e "Favoritar" abrem o `LoginRequiredDialog` com o texto da ação.

## Dependências

- **Já na develop:** `GET /listings?q=` público (anúncios ativos com estoque, `imageUrl` da foto ou da carta e categoria raiz,
  CCD001/CCD078), o `ListingCard`, o `LoginRequiredDialog` (CCD030), `categoryRootsService`, `activeCardWhere`, `profiles`,
  `groups`, `group_members` e `orders`.
- **CCD024:** a aba "Cartas" com os filtros, planejada junto.
- **CCD030 / CCD080 / CCD039:** destinos de "Ver carta", "Ver perfil" (`/usuarios/:id`, em construção) e "Entrar no grupo"
  para o cliente logado (`/comunidades`, em construção).
- **CCD008:** "Adicionar à minha coleção" do álbum para o cliente logado: até essa story ligar a ação, o botão do cliente
  logado usa `underConstructionRoute` da story.
- **CCD055:** o `FavoriteButton` genérico de `@/features/notifications` (L22 da spec). O `CatalogAlbumPage` monta o
  botão, com o alvo álbum e o id do álbum, no lugar do "Favoritar" e não grava nada por conta própria; o botão já abre o
  "Entre para continuar" para o visitante.

## Dados

Nenhuma tabela nova e nenhuma migration: `cards`, `albums`, `categories`, `listings`, `listing_photos`, `card_conditions`,
`users`, `profiles`, `orders`, `groups` e `group_members` já estão no `schema.prisma`.

## Regras

- **Termo** (R4, L1): `trim`, de 2 a 100 caracteres.
- **Comparação** (L2): `contains` com `mode: 'insensitive'` (o acento conta, índices `pg_trgm` do ADR-082): anúncios pelo
  `q` do `GET /listings` (nome da carta ou título do álbum); cartas do catálogo por nome e número (CCD024); usuários por
  `username`; grupos por `name`; álbuns por `title`.
- **Usuários** (R9, L3, L4): `CUSTOMER` e `SELLER`, `status = ACTIVE`, sem `deleted_at`; `salesCount` = pedidos `COMPLETED`
  como vendedor, só para `SELLER` (`null` para o `CUSTOMER`); avatar de `profiles.avatar_url`.
- **Grupos** (R10, L5): `ACTIVE` e `WARNED`, sem `deleted_at`; `membersCount` pelos membros ativos.
- **Álbuns** (R11, L8): `ACTIVE`, sem `deleted_at`; categoria raiz pelo `categoryRootsService`; `totalCards` = cartas
  `ACTIVE` do álbum.
- **Contagens** (R5, R6, L17): `cards` conta as cartas do catálogo (a lista da aba "Cartas", CCD024); "Tudo" é a soma das quatro.
- **Aba "Tudo"** (R6, L11, L12, L16): 4 anúncios (`GET /listings` com `q`, `pageSize` 4), 2 usuários, 2 grupos e 2 álbuns; grupo
  vazio não aparece; grupos e álbuns numa seção "Grupos e álbuns".
- **Abas de um grupo** (L10): 8 por vez, "Carregar mais".
- **Página do álbum** (R12, L9, L20): cartas `ACTIVE` do álbum por `number`, 8 por vez, com busca por nome ou número.

## Contrato da API

Convenções do ADR-011: `/api/v1`, `{ data }` / `{ data, meta }`, JSON camelCase, erros `{ error, message, details? }`.
Todas as rotas são públicas (R1).

### `GET /api/v1/search` — R1, R4–R11, R15, R16

- **Entrada (query):** `q` (2 a 100 caracteres, com `trim`).
- **Sucesso:** `200`

  ```json
  { "data": {
      "listings": [{ "...": "PublicListing, o mesmo item do GET /listings" }],
      "users": [{ "id": "uuid", "username": "charizard_king", "avatarUrl": null, "salesCount": 312 }],
      "groups": [{ "id": "uuid", "name": "Clube do Charizard", "membersCount": 1120, "accessType": "OPEN" }],
      "albums": [{ "id": "uuid", "title": "Destinos Brilhantes", "category": { "id": "uuid", "name": "Pokémon" }, "totalCards": 198 }],
      "counts": { "cards": 842, "users": 36, "groups": 12, "albums": 5 } } }
  ```

  `salesCount` é `null` para o `CUSTOMER`; `avatarUrl` e `category` podem vir `null`.

- **Erros:** `400 VALIDATION_ERROR` — `q` ausente, só com espaços ou fora de 2 a 100 caracteres (R4).

### `GET /api/v1/search/users` · `/search/groups` · `/search/albums` — R6, R9–R11

- **Entrada:** `q` (como acima), `page` (padrão 1), `pageSize` (padrão 8, máximo 100).
- **Sucesso:** `200` `{ "data": [<item do grupo, como no /search>], "meta": { page, pageSize, total, totalPages } }`
- **Erros:** `400 VALIDATION_ERROR` (R4).

### `GET /api/v1/search/cards` — CCD024

Contrato no [plano da CCD024](../CCD024-buscar-por-nome/plano.md).

### `GET /api/v1/albums/:id` — R12

- **Sucesso:** `200` `{ "data": { "id", "title", "description", "coverUrl", "totalCards", "year", "category": { "id", "name" } | null } }`
- **Erros:** `400 VALIDATION_ERROR` (`id` não é uuid); `404 ALBUM_NOT_FOUND` (inexistente, excluído ou `INACTIVE`) — R12.

### `GET /api/v1/albums/:id/cards` — R12, R13

- **Entrada:** `q` (opcional, 2 a 100 caracteres: nome ou número), `page`, `pageSize` (padrão 8).
- **Sucesso:** `200` `{ "data": [{ "id", "number", "name", "frontImageUrl" }], "meta": { page, pageSize, total, totalPages } }`,
  por `number`.
- **Erros:** `400 VALIDATION_ERROR`; `404 ALBUM_NOT_FOUND` — R12.

## Backend — `apps/cromocard-backend`

Domínio novo `src/domains/search/` (componente "Acesso Público" do C4) que só lê pelas services exportadas pelos módulos
dos outros domínios (ADR-004).

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `src/domains/search/search.validator.ts` + `.spec.ts` | `searchQuerySchema` (`q`) e `searchPageQuerySchema` (`q`, `page`, `pageSize` 8) | R4 |
| `src/domains/users/users.repository.ts` · `users.service.ts` · `users.module.ts` | `searchPublic({ q, skip, take })` e `countPublic(q)` com `salesCount` e `avatarUrl`; exporta `usersSearchReader` | R9 |
| `src/domains/community/groups/groups-search.{repository,service}.ts` · `groups-search.module.ts` | `searchPublic` e `countPublic` com `membersCount` | R10 |
| `src/domains/catalog/public-albums/public-albums.{validator,repository,service,view,controller,routes,swagger,module}.ts` | `searchPublic`/`countPublic` (para a busca), `GET /albums/:id` e `GET /albums/:id/cards`; `basePath: '/albums'` | R11–R13 |
| `src/domains/catalog/catalog.errors.ts` | `AlbumNotFoundError` (`404 ALBUM_NOT_FOUND`) | R12 |
| `src/domains/marketplace/listings/public-listings.module.ts` | exporta a service para a busca ler os 4 anúncios | R7 |
| `src/domains/search/search.service.ts` + `.spec.ts` | junta os grupos, os limites da aba "Tudo" e as contagens (as cartas pela service da CCD024) | R5–R11, R15, R16 |
| `src/domains/search/search.{controller,routes,swagger,module}.ts` | `GET /search`, `/search/users`, `/search/groups`, `/search/albums` (e `/search/cards` da CCD024) | R1 |
| `src/routes.ts` | registra `searchModule` e `publicAlbumsModule` | R1 |
| `tests/integration/search.spec.ts` · `public-albums.spec.ts` | CA1, CA5, CA7–CA11 sem token | R1–R16 |

## Frontend — `apps/cromocard-frontend`

Feature nova `src/features/search/` (ADR-040); a página do álbum fica em `src/features/catalog/public-album/`.

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `src/components/SearchBar/` · `app/layouts/SiteShell/SiteShell.tsx` · `siteMenu.ts` | tira os escopos do campo (o Figma não tem), valida 2 a 100 caracteres e avisa "Digite pelo menos 2 caracteres" no estilo do campo | R2–R4 |
| `src/routes/paths.ts` | `searchPathFor(term, tab)` com as abas `tudo`, `cartas`, `usuarios`, `grupos`, `albuns`; `catalogAlbum: '/catalogo/albuns/:id'` e `catalogAlbumPathFor(id)` | R3, R11 |
| `search.types.ts` · `search.api.ts` · `search.queries.ts` · `search.labels.ts` · `search.search-params.ts` | contrato, `useSearchSummary(q)`, `useSearchTab(tab, q)` infinita, textos (resumo, selos, botões, vazio) e a aba na URL | R5, R6, R10, R15 |
| `components/SearchHeader/` | "BUSCA", "Resultados para “<termo>”" e o resumo "<n> cartas, <n> usuários, <n> grupos e <n> álbuns" | R5 |
| `components/SearchTabs/` | `Tabs` (`pills`) com "Tudo (<n>)" … "Álbuns (<n>)" | R6 |
| `components/SearchSection/` | título e "Ver todas →"/"Ver todos →", que troca a aba | R6, R7, R9 |
| `components/UserResultCard/` · `GroupResultCard/` · `AlbumResultCard/` | usuário ("<n> vendas" só do vendedor, "Ver perfil"), grupo ("PÚBLICO"/"REQUER APROVAÇÃO" e o botão), álbum ("ÁLBUM OFICIAL", "Ver álbum") | R9–R11 |
| `pages/SearchPage/` | aba "Tudo" com `ListingCard` (4), usuários, "Grupos e álbuns"; abas de um grupo com "Carregar mais"; aba "Cartas" da CCD024; vazio "0 resultados", "Nenhum resultado encontrado para o termo pesquisado" e "Confira a grafia ou busque pelo nome da coleção."; sem termo, a página vazia com o campo do topo em foco | R5–R11, R15, R17 |
| `search.routes.ts` · `index.ts` · `src/features/catalog/catalog.routes.ts` · `app/router.tsx` | troca o `underConstructionRoute` de `/pesquisar` pela `SearchPage` no `PublicLayout` | R1, R3 |
| `src/features/catalog/public-album/` (`types`, `api`, `queries`, `pages/CatalogAlbumPage/`, `components/AlbumCardGrid/`) | trilha "Início / Busca / Álbum <título>", "ÁLBUM OFICIAL • <categoria>", capa, dados, os dois botões, "Buscar carta no álbum", "Cartas do álbum (<n>)" com Nº, imagem, nome e "Ver carta", "Carregar mais cartas" | R12, R13 |
| uso do `LoginRequiredDialog` (feature `auth`) | `message` com o texto da ação: grupo, adicionar o álbum, favoritar o álbum | R14 |

- **Rotas:** `/pesquisar` e `/catalogo/albuns/:id`, públicas (`/albuns` continua a Minha Coleção do cliente, CCD008).
- **Estados:** `LoadingState` e `ErrorState` (L15); vazio com `EmptyState`.
- **Componentes reaproveitados:** `ListingCard`, `CardThumb`, `Tabs`, `Badge`, `Button`, `ButtonLink`, `EmptyState`,
  `LoadingState`, `ErrorState`, `UserIdentity`, `LoginRequiredDialog`.

## Testes

| Critério | O que o teste verifica | Onde |
|---|---|---|
| CA1 | "charizard" traz as contagens e os quatro grupos com os limites da aba "Tudo" | `search.service.spec.ts` · `tests/integration/search.spec.ts` · `SearchPage.spec.tsx` |
| CA2 | aba "Usuários" e "Ver todos →" mostram só usuários, 8 por vez | `SearchPage.spec.tsx` · integração |
| CA3, CA4 | o anúncio da aba "Tudo" abre o detalhe do anúncio e a carta da aba "Cartas" abre o perfil (L21); "Ver perfil" abre `/usuarios/:id` | `SearchPage.spec.tsx` · `UserResultCard.spec.tsx` |
| CA5 | "Ver álbum" abre a página com capa, dados e cartas; "Ver carta" abre a carta; busca no álbum e "Carregar mais cartas" | `public-albums.spec.ts` · `CatalogAlbumPage.spec.tsx` |
| CA6 | visitante em "Favoritar" e "Adicionar à minha coleção" vê o modal com o texto da ação, e nada é gravado | `CatalogAlbumPage.spec.tsx` |
| CA7 | termo sem resultado: "0 resultados", a mensagem e o texto de apoio | integração · `SearchPage.spec.tsx` |
| CA8 | sem token `200`; logado, menu do cliente com "Pesquisar" destacado | integração · `SiteShell.spec.tsx` |
| CA9 | 1 caractere não é enviado e a API responde `400` | `search.validator.spec.ts` · `SearchBar.spec.tsx` |
| CA10 | anúncio pausado, carta em rascunho, usuário suspenso, grupo suspenso e álbum `INACTIVE` não aparecem | integração |
| CA11 | grupo fechado com "REQUER APROVAÇÃO" e "Solicitar entrada"; aberto com "PÚBLICO" e "Entrar no grupo" | `GroupResultCard.spec.tsx` |
| CA12–CA16 | print em 1280 px igual aos frames `1112-3970`, `1112-4356`, `1160-2457` e `1160-1845`; matriz de responsividade | validação no navegador do `/cromocard-desenvolver` (ADR-060) |
| CA17 | a aba "Cartas" mostra o catálogo com os filtros da CCD024 | `SearchPage.spec.tsx` (detalhes na CCD024) |

## Decisões técnicas

- A busca fica no domínio próprio `src/domains/search/`, que só lê pelas services dos outros domínios (ADR-001, ADR-004),
  com rotas em `/search/<grupo>`. Assim a pesquisa pública de cartas não colide com o `GET /cards` do anúncio (autenticado) nem
  com o `GET /cards/search` da CCD021 (só cliente). Escopo de commit: `search`, acrescentado à `.claude/rules/git.md`.
- Sem `unaccent` (L2): as antigas T1 e T2 (ADR e migration da extensão) foram canceladas.
- Um pedido só devolve as contagens e a aba "Tudo", para as abas mostrarem os números sem quatro chamadas.
- A página do álbum fica em `/catalogo/albuns/:id`, porque `/albuns` é a Minha Coleção, atrás do login.
- O anúncio da aba "Tudo" abre o detalhe do anúncio, pelo próprio `ListingCard` (L21).

## Desvios na implementação

- O cabeçalho e as abas usam direto o `PageIntro` e o `Tabs` (`pills`) dentro da `SearchPage`, sem os componentes
  `SearchHeader/` e `SearchTabs/`, que só os embrulhariam.
- A aba "Cartas" da CCD024 ficou na própria feature `search` (`components/CatalogCard*`, com `search.api.ts` e
  `search.queries.ts`), e não numa pasta `catalog-cards/` (ver o desvio no plano da CCD024).
