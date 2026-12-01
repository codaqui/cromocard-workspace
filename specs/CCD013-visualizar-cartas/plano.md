# Plano — CCD013 Visualizar Cartas

- **Spec:** [spec.md](spec.md), aprovada em 2026-12-01 (Daniel Andrade, com as decisões de Lucca Rocha)
- **Repositórios:** backend · frontend (lidos da `origin/develop` dos dois apps em 01/12/2026: backend `c804e4a`,
  frontend `073b2e3`)
- **Data:** 2026-12-01 · **Autor:** Daniel Andrade (refeito sobre o código atual; o plano de 22/11 foi feito com a spec
  em Rascunho)

## Solução

"Abrir álbum" (CCD008) leva a `/albuns/:id`. A página chama `GET /api/v1/collections/me/albums/:albumId` (cabeçalho,
contagens das abas e os álbuns da coleção para o seletor "COLEÇÃO:") e
`GET /api/v1/collections/me/albums/:albumId/cards` (as cartas publicadas do álbum com o status na coleção do cliente,
filtradas pela aba, pelo número, 24 por vez). As cartas aparecem em grade (padrão) ou em lista. "+ Adicionar carta" abre
o `AddCardModal` da CCD021 com o `albumId`. Os controles de outras stories aparecem como no frame, sem ação (L12): o
cartão e a página ficam prontos para a CCD014 (marcadores), a CCD017 e a CCD018 (quantidade e lixeira), a CCD019
(progresso), a CCD020 (compartilhar) e a CCD035/CCD011 (menu "⋯") ligarem as ações.

## Dependências

- **CCD007** (no `develop`): domínio `collection` com `activeAlbumsOf`, o `OWNED_STATUSES` e a regra "sem marcação =
  faltante" do `collection-cards.repository.ts`.
- **CCD106** (no `develop`): `cards.status` e o `visibleCardSql`/`visibleCardWhere` de
  `catalog/card-options/card-options.module.ts`, que filtram rascunhos e excluídas (R3).
- **CCD021** (no `develop`): o `AddCardModal` e o `GET /cards/search?albumId=` (R13).
- **CCD030** (no `develop`): o perfil da carta `/cartas/:id` e o `cardProfilePathFor`, destino do "Ver Detalhes" (L17).
- **CCD008** (`feature/114-listar-album`, ainda fora do `develop`): o botão "Abrir álbum" e a mesma rota
  `paths.albumDetail = '/albuns/:id'` com o `albumDetailPathFor(id)`. Esta story cria a rota com os mesmos nomes; quem
  entrar por último resolve o conflito em `paths.ts`, `collection.routes.ts` e `router.tsx` (o trecho do `router.tsx` é
  igual ao da CCD007).
- **CCD078**: "Comprar Faltantes" abre a rota em construção do marketplace até a CCD078 (L10).

## Dados

| Tabela | Já no `schema.prisma`? | Migration | Observação |
|---|---|---|---|
| `user_albums`, `collections` | sim | — | o álbum está na coleção ativa do cliente (R1, L2) |
| `albums`, `categories` | sim | — | cabeçalho: `title`, `publisher`, `cover_url`, `total_cards` e o nome da categoria do álbum (L9) |
| `cards` | sim (`status` e `variants` já entraram com a CCD105 e a CCD106) | — | `album_id`, `number`, `name`, `description`, `variants`, `front_image_url`, `status`, `deleted_at` (R3, R9) |
| `collection_cards` | sim | — | `status` e `quantity` do cliente; sem linha, `MISSING` com 0 (R5, L4) |
| `price_history` | sim | — | média de `price` com `source = SALE` nos últimos 30 dias (R9, L7) |

Nenhuma migration e nenhuma coluna fora do DBML. Os selos do cabeçalho não têm coluna e saem do Figma (L9).

## Regras

- **Álbum da coleção** (R1, L2): `user_albums` sem `deleted_at`, do álbum sem `deleted_at`, na coleção sem
  `deleted_at` do cliente (`collections.user_id`). Fora disso, `404 COLLECTION_ALBUM_NOT_FOUND`. A leitura não cria a
  coleção.
- **Cartas** (R3): `cards.album_id` = o álbum e `visibleCardSql('c')` (`deleted_at IS NULL` e `status = ACTIVE`).
- **Status** (R5, L4): o da `collection_cards` sem `deleted_at` do cliente; sem linha ou `MISSING`, `MISSING` com
  quantidade 0, sem gravar nada.
- **Campos do cartão** (R9, L7): `number`; `variant` = o primeiro item de `variants` separado por vírgula, sem espaços
  (`NULLIF(btrim(split_part(variants, ',', 1)), '')`); `description` como subtítulo; `averagePrice` = média de
  `price_history` com `source = SALE`, sem `deleted_at`, de `reference_date` nos últimos 30 dias, como string decimal;
  sem preço, `null` (a tela mostra "—").
- **Abas** (R10, L8): `status` = `OWNED` traz `OWNED` e `DUPLICATE` (no Figma, Todas 54 = Possuo 44 + Faltantes 10);
  `DUPLICATE` só `DUPLICATE`; `MISSING` a carta sem marcação ou marcada `MISSING`. Contagens: `all`, `owned`,
  `missing = all − owned` e `duplicateCards` (cartas, não cópias), como o `CardStatusCounts` da CCD007.
- **Ordem** (R10, L8): pela parte numérica do número (`NULLIF(regexp_replace(number, '\D', '', 'g'), '')::numeric`,
  sem estourar com números longos), `NULLS LAST`, depois o texto do número e o `id`, para o "Carregar mais" não repetir
  nem pular cartas. "#2" vem antes de "#10".
- **Paginação** (R10, L8): `page` (padrão 1) e `pageSize` (padrão 24, máximo 96).
- **Seletor "COLEÇÃO:"** (R11, L9): os álbuns ativos da coleção (`activeAlbumsOf`), pelo título.
- **Aba sem cartas** (R10): a grade fica vazia, com "Exibindo 0 de 0 itens"; o vazio do FA 1 (R6) vale só para o
  álbum sem cartas publicadas (`counts.all = 0`).
- **Rótulos** (R5, L3, L14): "NO ÁLBUM"; "<n> REPETIDAS" com `n = quantity − 1` e "1 REPETIDA" no singular; "FALTANDO".

## Contrato da API

Convenções do ADR-011. Acesso: `authenticate` + `authorize('CUSTOMER', 'SELLER')` (R1, L1).

### `GET /api/v1/collections/me/albums/:albumId` — R1, R2, R10, R11

- **Sucesso:** `200`

  ```json
  { "data": { "albumId": "uuid", "title": "Copa do Mundo 2026", "publisher": "Panini", "coverUrl": "https://…",
      "category": { "id": "uuid", "name": "Copa do Mundo" }, "totalCards": 54,
      "counts": { "all": 54, "owned": 44, "missing": 10, "duplicateCards": 7 },
      "collectionAlbums": [ { "albumId": "uuid", "title": "Copa do Mundo 2026" },
                            { "albumId": "uuid", "title": "Destinos Brilhantes" } ] } }
  ```

  `category` é `null` sem categoria ou com a categoria excluída. `collectionAlbums` inclui o próprio álbum.

- **Erros:**

  | Status | `error` | Quando | Requisito |
  |---|---|---|---|
  | 400 | `VALIDATION_ERROR` | `albumId` não é uuid | R1 |
  | 401 | `UNAUTHORIZED` | sem token | R1, CA6 |
  | 403 | `FORBIDDEN` | papel `ADMIN` (L1) | R1 |
  | 404 | `COLLECTION_ALBUM_NOT_FOUND` | álbum fora da coleção, removido dela, excluído ou inexistente (L2) | R1, CA9 |

### `GET /api/v1/collections/me/albums/:albumId/cards` — R1, R3–R5, R9, R10

- **Entrada (query):** `status` (`OWNED` · `MISSING` · `DUPLICATE`, opcional), `page` (padrão 1), `pageSize` (padrão 24,
  máximo 96)
- **Sucesso:** `200`

  ```json
  { "data": [ { "cardId": "uuid", "number": "01", "name": "Thibaut Courtois", "description": "Bélgica • Goleiro (GK)",
      "variant": "BASE FOIL", "frontImageUrl": "https://…", "status": "DUPLICATE", "quantity": 3,
      "averagePrice": "380.00" } ],
    "meta": { "page": 1, "pageSize": 24, "total": 54, "totalPages": 3 } }
  ```

  Álbum sem cartas publicadas: `data: []` e `meta.total = 0` (R6).

- **Erros:** os quatro do endpoint anterior, e `400 VALIDATION_ERROR` para `status`, `page` ou `pageSize` inválidos.

## Backend — `apps/cromocard-backend`

Arquivos `collection-album-detail.*` na raiz de `src/domains/collection/`, no molde de `src/domains/users/` (ADR-004),
com módulo próprio (`collection-album-detail.module.ts`, como o `catalog/public-categories.module.ts`) no `basePath`
`/collections/me/albums`, registrado em `sharedModules` (`src/routes.ts`). Fica fora do `CollectionController` e dos
arquivos `collection-albums.*` que a CCD008 cria. Ficam na raiz, e não numa subpasta, porque o ESLint barra importar
`@/domains/**/*.repository` e `../`, e o repository reaproveita o `activeAlbumsOf` e o `OWNED_STATUSES` do
`./collection.repository`.

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `collection-album-detail.validator.ts` + `.spec.ts` | `albumIdParamSchema`, `listAlbumCardsQuerySchema` (`status`, `page`, `pageSize` 24/96) | R1, R10 |
| `collection.errors.ts` | `CollectionAlbumNotFoundError` (`404 COLLECTION_ALBUM_NOT_FOUND`) | R1 |
| `collection-album-detail.repository.ts` | `findAlbum` (álbum ativo na coleção do cliente, com a categoria), `countByStatus`, `findCollectionAlbums` e `findCardsPage` (SQL com `LEFT JOIN` na `collection_cards`, `visibleCardSql`, preço médio de venda em `LATERAL`, ordem natural, `LIMIT/OFFSET`) | R1, R3–R5, R9–R11 |
| `collection-album-detail.service.ts` + `.spec.ts` | `404` fora da coleção; cabeçalho com contagens e o seletor; página de cartas com o preço em reais e a janela de 30 dias | R1–R6, R9–R11 |
| `collection-album-detail.controller.ts` · `.routes.ts` · `.swagger.ts` · `.module.ts` | as 2 rotas com `authenticate` + `authorize('CUSTOMER', 'SELLER')` e a documentação no `/docs` | R1 |
| `src/routes.ts` | registra `collectionAlbumDetailModule` em `sharedModules` | R1 |
| `database/seeds/catalog.seed.ts` · `data/cards.json` | `description` e `variants` nas cartas do "Copa do Mundo 2026", para a tela do seed mostrar subtítulo e variante (sem mudar os totais da coleção) | R9, CA8 |
| `tests/integration/collection-album-detail.spec.ts` | as rotas de ponta a ponta com PostgreSQL | CA1, CA2, CA4–CA6, CA9–CA12 |
| `collection-album-detail.routes.spec.ts` | `401` e `403` das 2 rotas sem o router da coleção na frente, que já barra o `ADMIN` no mesmo prefixo | R1, CA6 |

## Frontend — `apps/cromocard-frontend`

Subpasta `src/features/collection/album-detail/`, no molde de `card-search/` e de `src/features/users/` (ADR-040), para
não tocar os `collection.*` que a CCD007 e a CCD008 criam.

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `album-detail.types.ts` · `album-detail.api.ts` + `.spec.ts` | contrato das 2 rotas | R3–R5, R9–R11 |
| `album-detail.queries.ts` + `.spec.tsx` | `albumDetailKeys`, `useCollectionAlbum(albumId)` e `useAlbumCards(albumId, status)` com `useInfiniteQuery` (24 por página) | R10 |
| `album-detail.labels.ts` + `.spec.ts` | textos da tela, abas, "Exibindo <n> de <total> itens", rótulos "NO ÁLBUM", "<n> REPETIDAS"/"1 REPETIDA" e "FALTANDO", vazio, não encontrado | R5, R6, R10, R12 |
| `album-detail.format.ts` + `.spec.ts` | número "#01" (número só com 1 dígito ganha o zero do frame), preço médio em reais ou "—", faixa "#01 a #54" pelo total do álbum | R9, R10 |
| `components/AlbumDetailHeader/` | caminho "Início / Álbuns / <álbum>", seletor "COLEÇÃO:", capa, título, "<editora> • <categoria> • <n> cartas catalogadas", "Compartilhar progresso" e "⋯" sem ação (L12) e "+ Adicionar carta"; frame `1160-23696` | R2, R11, R13 |
| `components/AlbumCardsToolbar/` | busca e filtros sem ação (L12, L16), abas com contagem (botões com `aria-pressed`), "Ordenar por: Número (#01 a #54)", grade e lista; frame `1160-23696` | R4, R10 |
| `components/AlbumCardTile/` | cartão da grade: "#01", variante (L15), lixeira sem ação, imagem com o selo de status e o "Preço médio:", nome, subtítulo, marcadores, "Qtd:" e "Ver Detalhes"; frame `1160-23696` | R4, R5, R9 |
| `components/AlbumCardRow/` | a mesma carta em lista (sem frame: L5, no estilo do cartão) | R4, R5, R9 |
| `components/CardStatusMarkers/` · `CardQuantityControl/` | "Possuo", "Falta" e "Repetida" com o status da carta e "Qtd:" com "−" e "+", sem ação até a CCD014, a CCD017 e a CCD018 (L12) | R5 |
| `components/CardStatusBadge/` · `CardDetailsLink/` | o selo "NO ÁLBUM", "<n> REPETIDAS" ou "FALTANDO" e o "Ver Detalhes" para o perfil da carta, usados no cartão e na linha | R5, R9 |
| `components/AlbumCardsSection/` | "Catálogo de Cartas", "Exibindo <n> de <total> itens", o texto dos marcadores (L12), grade ou lista, "Carregar mais" e o vazio no estilo de `1160-29088` | R4, R6, R10 |
| `components/AlbumTipBanner/` | "Dica: marque cada carta do álbum" e "Comprar Faltantes" (rota em construção do marketplace); frame `1160-23696` | R12 |
| `pages/AlbumDetailPage/` + `.spec.tsx` | junta os blocos, o `AddCardModal` com o `albumId`, carregando, erro e o `404` ("Álbum não encontrado") | R1, R2, R4, R6–R8, R13 |
| `collection.routes.ts` · `src/routes/paths.ts` · `app/router.tsx` | `paths.albumDetail = '/albuns/:id'` e `albumDetailPathFor(id)` (os nomes da CCD008); rota `lazy`; `paths.albumBuyMissing = '/albuns/:id/comprar-faltantes'` com `underConstructionRoute` (CCD078, L10); as rotas da coleção vão para o grupo `RequireRole role={['CUSTOMER', 'SELLER']}`, como na CCD007, e o `ADMIN` volta ao BackOffice | R1, R2 |

- **Rotas:** `/albuns/:id` no `CustomerLayout`, com `RequireRole role={['CUSTOMER', 'SELLER']}`.
- **Estados:** carregando, erro e vazio com `LoadingState`, `ErrorState` e `EmptyState`; `404` com o `EmptyState`.
- **Componentes reaproveitados de `src/components/`:** `Button`, `ButtonLink`, `Icon`, `CardThumb`, `EmptyState`,
  `LoadingState`, `ErrorState`; e o `AddCardModal` da feature, pelo `index.ts` dela. As abas são botões com
  `aria-pressed` (filtram a grade, como os filtros do Início da CCD007), e o seletor e os filtros são `select` nativos
  no estilo do frame.
- **Ícones e tokens novos:** `moreHoriz`, `viewList`, `lightbulb`, `shoppingBag` e `share` (o mesmo caminho que a
  CCD007 acrescenta) em `icon-paths.ts`; `--color-warning-strong` e as medidas `--*-album-detail-*` no tema `site`.

## Testes

| Critério | O que o teste verifica | Onde |
|---|---|---|
| CA1 | as cartas do álbum em grade, com o status do cliente | `collection-album-detail.service.spec.ts` · integração · `AlbumDetailPage.spec.tsx` |
| CA2 | carta `DRAFT` e carta excluída fora da lista e das contagens | `collection-album-detail.service.spec.ts` · integração |
| CA3 | o ícone de lista mostra as mesmas cartas em lista | `AlbumDetailPage.spec.tsx` |
| CA4 | repetida para um cliente, sem marcação ("FALTANDO", 0) para outro | integração |
| CA5 | álbum sem cartas: `data: []` e a mensagem do FA 1 | `collection-album-detail.service.spec.ts` · integração · `AlbumDetailPage.spec.tsx` |
| CA6 | `401` sem token nas 2 rotas; `403` para o `ADMIN` | integração · `collection-album-detail.routes.spec.ts` (as rotas montadas sozinhas) |
| CA7 | carregando e erro com a mensagem da API | `AlbumDetailPage.spec.tsx` |
| CA8 | print em 1280 px igual a `1160-23696` (com as diferenças decididas); 320/360/768/1024/1366/1920 px sem quebra | revisão visual com o seed (Playwright) |
| CA9 | álbum do catálogo fora da coleção: `404 COLLECTION_ALBUM_NOT_FOUND` e "Álbum não encontrado" na tela | `collection-album-detail.service.spec.ts` · integração · `AlbumDetailPage.spec.tsx` |
| CA10 | aba "Faltantes" com as cartas sem marcação, "FALTANDO", "Qtd: 0" e a contagem | integração · `AlbumDetailPage.spec.tsx` |
| CA11 | 24 primeiras pelo número natural, "Exibindo 24 de 54 itens" e "Carregar mais" leva a 48 | integração · `AlbumDetailPage.spec.tsx` |
| CA12 | o seletor lista os álbuns da coleção e a troca leva às cartas do outro álbum | integração · `AlbumDetailPage.spec.tsx` |
| CA13 | "+ Adicionar carta" abre o modal e a busca vai com o `albumId` | `AlbumDetailPage.spec.tsx` |

## Decisões técnicas

- **Reaproveitar `GET /albums/:id` e `/albums/:id/cards` (CCD024)?** Não servem: são públicos, não trazem o status da
  coleção, o preço, a descrição nem a variante, e ordenam o número como texto ("10" antes de "2"). Reaproveitam-se o
  `visibleCardSql` da CCD106, o `activeAlbumsOf` e o `OWNED_STATUSES` da CCD007.
- **Módulo próprio** (`collection-album-detail.module.ts`, com `basePath` `/collections/me/albums`): várias rotas já
  dividem o mesmo prefixo (`/listings`, `/me`, `/cards`), e o módulo evita conflito com a CCD008, que muda o
  `CollectionController`. A CCD019 (`/progress`) e a CCD035 (`/reset`) entram nele.
- Uma consulta com `LEFT JOIN` entre `cards` e a `collection_cards` do cliente dá o status de toda carta, inclusive a
  nunca marcada (L4), sem gravar linhas vazias; o preço médio sai num `LATERAL` só para as cartas da página.
- A janela de 30 dias do preço médio usa o `now` injetado na service (testável), como a CCD007.
- A escolha grade/lista fica no estado da página (a grade volta a cada visita, R4); não vai para a API nem para o
  navegador.
- O "Ordenar por:" mostra a única ordem decidida (L8) e não é um seletor.
