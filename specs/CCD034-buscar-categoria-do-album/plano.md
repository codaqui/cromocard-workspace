# Plano — CCD034 Buscar Categoria do Álbum

- **Spec:** [spec.md](spec.md), aprovada em 01/12/2026 (decisões L1–L5)
- **Repositórios:** backend · frontend (lidos do `origin/develop` dos dois apps, em 01/12/2026)
- **Data:** 2026-11-22, revisto em 2026-12-01 · **Autor:** Daniel Andrade; revisão Felipe Consulim

## Solução

A lista das cartas da coleção (`GET /api/v1/collections/me/cards`, que já existe no `develop` com o filtro `categoryId`)
passa a filtrar pela **categoria da carta** (`cards.category_id`, ou a do álbum quando a carta não tem) e pelas
**subcategorias** dela, em vez de comparar só a categoria do álbum (R3, ADR-095). Uma rota nova,
`GET /api/v1/collections/me/categories`, devolve as opções do seletor "Seleção" de um álbum, cada uma com quantas
figurinhas o cliente tem (R7).

No catálogo (CCD061), a carta com álbum passa a aceitar uma subcategoria da franquia do álbum (ADR-095). Sem isso, nenhuma
carta teria seleção para o filtro encontrar.

No frontend, o seletor "Seleção" entra na linha de filtros do detalhe do álbum (`1160-23696`, `1226-2361`) e restringe a
mesma lista do detalhe (L4), atualizando "Exibindo N de M itens" (`1226-3003`) e mostrando o vazio (`1226-3625`). O filtro
de categoria raiz do Início (`1122-17812`) usa o mesmo `categoryId`.

## Dependências

- **CCD007 (Em implementação):** `GET /collections/me/cards` com `categoryId` já está no `develop`; a grade do Início
  ainda não existe no frontend.
- **CCD013 (Rascunho):** a tela do detalhe do álbum da coleção, onde entra o seletor, ainda não existe no frontend (a rota
  `paths.albums` é `underConstructionRoute` da CCD008). **As tarefas T5 e T7 do frontend esperam essa tela.** O backend
  (T0–T3) e a T4 não dependem dela.
- **CCD061:** `ensureSameCategoryAsAlbum` em `catalog.service.ts` e a checagem da importação em `catalog-import.rows.ts`.
- **CCD104:** `categories.display_order` e `is_pinned` para a ordem das opções.

## Dados

| Tabela | Já no `schema.prisma`? | Migration | Observação |
|---|---|---|---|
| `categories` | sim | — | hierarquia por `parent_category_id`; ordem por `is_pinned`, `display_order`, `name` |
| `cards` · `albums` | sim | — | `cards.category_id`; sem ela, `albums.category_id` (R3) |
| `collection_cards` | sim | — | `OWNED`/`DUPLICATE` para a contagem de cada opção (R7) |

Nenhuma coluna nova.

## Regras

- **Categoria e descendentes** (R3, R4): o filtro pega o `categoryId` e todos os descendentes não excluídos (CTE recursiva)
  e compara com `COALESCE(c.category_id, a.category_id)`. Para uma franquia raiz, o resultado inclui as cartas das
  seleções e dos times dela, então o filtro do Início continua funcionando.
- **Status** (L4): o filtro não muda a regra de status da lista; combina com `status`, `q` e com o álbum do detalhe.
- **Opções** (R7): só as categorias com pelo menos uma carta no álbum, com `ownedCount` = cartas `OWNED`/`DUPLICATE`
  daquela categoria (e descendentes) na coleção.
- **Quem filtra** (R1, L5): `CUSTOMER` e `SELLER`; `ADMIN` recebe `403`.
- **Catálogo** (ADR-095): a carta com álbum aceita a franquia do álbum ou uma descendente dela; fora disso,
  `422 CARD_CATEGORY_MISMATCH` no cadastro, na edição e na importação CSV. Trocar a franquia do álbum leva as cartas da
  árvore antiga para a nova franquia.

## Contrato da API

Convenções do ADR-011: `/api/v1`, `{ data }` / `{ data, meta }`, erros `{ error, message, details? }`.

### `GET /api/v1/collections/me/cards` (existente) — R1, R3, R4, R7

- **Mudança:** `categoryId` passa a valer pela categoria da carta e inclui as subcategorias.
- **Entrada (query):** `status`, `q`, `categoryId` (uuid), `page`, `pageSize`, como hoje, e o novo `albumId` (uuid, opcional), que restringe a lista a um álbum da coleção (decisão do PO em 01/12/2026: a CCD034 acrescenta, a CCD013 reaproveita).
- **Sucesso:** `200` `{ data, meta }`; lista vazia quando a categoria não tem cartas (R5).
- **Erros:** `400 VALIDATION_ERROR` (uuid inválido), `401`, `403` para `ADMIN` — R1.

### `GET /api/v1/collections/me/albums/:albumId/cards` (da CCD013) — R3, R4, R7 (L6)

- **Entrada (query):** a da CCD013 (`status`, `page`, `pageSize`) e o novo `categoryId` (uuid, opcional), com a mesma regra
  de `/me/cards`: a categoria da carta (ou a do álbum) e as subcategorias dela.
- **Resposta:** a da CCD013, sem mudança; `meta.total` vira o "Exibindo N de M itens" do filtro.
- **Erros:** os da CCD013 e `400 VALIDATION_ERROR` para `categoryId` inválido.

### `GET /api/v1/collections/me/categories?albumId=<uuid>` (nova) — R1, R2, R7

- **Acesso:** `authenticate` + `authorize('CUSTOMER', 'SELLER')`.
- **Sucesso:** `200`

  ```json
  { "data": [{ "id": "uuid", "name": "Brasil", "parentCategoryId": "uuid", "ownedCount": 12 }] }
  ```

- **Erros:** `400 VALIDATION_ERROR` (`albumId` ausente ou inválido), `401 UNAUTHORIZED`, `403 FORBIDDEN`,
  `404 ALBUM_NOT_FOUND`.

### Catálogo (existente) — ADR-095

- `POST`/`PATCH` das cartas e importação CSV: subcategoria da franquia do álbum deixa de responder `422`.

## Backend — `apps/cromocard-backend`

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `src/domains/catalog/catalog.service.ts` · `catalog.repository.ts` + `.spec.ts` | `ensureSameCategoryAsAlbum` aceita descendente; troca de franquia do álbum leva a árvore antiga | ADR-095 |
| `src/domains/catalog/catalog-import.rows.ts` + `.spec.ts` | mesma regra na importação | ADR-095 |
| `src/domains/collection/collection-cards.repository.ts` | `categoryId` com CTE recursiva e `COALESCE(c.category_id, a.category_id)`; filtro `albumId` | R3, R4, R7 |
| `src/domains/collection/collection-categories.repository.ts` | opções do álbum com `ownedCount` | R2, R7 |
| `src/domains/collection/collection.service.ts` + `.spec.ts` · `collection.validator.ts` | `listCategories(userId, albumId)`, schema de `albumId` | R2, R7 |
| `collection.controller.ts` · `collection.routes.ts` · `collection.swagger.ts` | rota nova, `authorize('CUSTOMER', 'SELLER')` nas duas rotas | R1 |
| `database/seeds/` | seleções como subcategorias da franquia de um álbum do seed, com cartas nelas | CA1–CA3 |
| `tests/integration/collection-categories.spec.ts` | CAs com o banco | R1–R5, R7 |
| `collection-album-detail.*` da CCD013 (branch `feature/137-filtro-selecao-detalhe-album`, empilhada sobre a CCD013 e a T0–T3) | `categoryId` na lista das cartas do álbum, com o filtro da hierarquia | R3, R4, R7 (L6) |

## Frontend — `apps/cromocard-frontend`

Feature `src/features/collection/`.

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `album-detail/album-filter/album-filter.{types,api,queries,labels}.ts` | `useCollectionCategories(albumId)`, "Todas as seleções", "Nenhuma figurinha encontrada para esta categoria" | R2, R5, R7 |
| `album-detail/components/SelectionFilter/` (lista com `useDismiss` e `useMenuKeyboard`) | seletor "Seleção" com "Todas as seleções" e o `ownedCount` de cada opção (`1160-23696`, `1226-2361`) | R2, R6, R7 |
| detalhe do álbum da coleção (CCD013) | passa `categoryId` para `/me/albums/:id/cards`, atualiza "Exibindo N de M itens" e mostra o vazio com a orientação (`1226-3003`, `1226-3625`) | R4–R7 |
| grade do Início (CCD007) | os botões da categoria raiz (`1122-17812`) já vêm do `CategoryFilter` da CCD007 com o `categoryId`; a CCD034 só acrescenta o teste das subcategorias | R2, R4, R6 |

- **Componentes reaproveitados:** `Select`/`Dropdown`, `EmptyState`, `LoadingState`, `ErrorState`.

## Testes

| Critério | O que o teste verifica | Onde |
|---|---|---|
| CA1 | "Argentina": só as cartas da Argentina | `collection.service.spec.ts` · `tests/integration/collection-categories.spec.ts` · `SelectionFilter.spec.tsx` |
| CA2 | "Futebol": cartas de Futebol e das subcategorias | integração |
| CA3 | time sem cartas: lista vazia e a mensagem | integração · detalhe do álbum |
| CA4 | `401` sem token; `403` para `ADMIN` | integração |
| ADR-095 | subcategoria da franquia aceita; categoria fora da árvore `422`; troca de franquia leva a árvore | `catalog.service.spec.ts` · `catalog-import.service.spec.ts` · integração do catálogo |
| CA5–CA7 | prints em 1280 px iguais aos frames, sem quebra de 320 a 1920 px | navegador (`/cromocard-desenvolver`) |

## Decisões técnicas

- Os descendentes saem de uma CTE recursiva em `$queryRaw`, porque o Prisma não percorre a hierarquia.
- As opções vêm de uma rota da coleção filtrada pelo álbum, para não oferecer seleção sem carta.
- O filtro existente muda de semântica sem quebrar o Início: a franquia raiz continua trazendo as cartas do álbum dela.

## Desvios na implementação

- O frontend (codaqui/cromocard-frontend#90) não criou o `SelectionFilter.spec.tsx`: os testes do filtro "Seleção"
  (CCD034 R2, R7, CA1 e CA3) ficaram no `AlbumDetailPage.spec.tsx`, que renderiza o filtro dentro do detalhe do álbum.
- O `CategoryFilter.spec.tsx` cobre a escolha da categoria raiz e a volta para "Todas". A inclusão das subcategorias vem da
  API e está coberta no backend (T2, `tests/integration/collection-categories.spec.ts`), sem teste próprio no frontend.
