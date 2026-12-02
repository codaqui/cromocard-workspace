# Plano — CCD024 Buscar por Nome (agrupa CCD025–CCD029)

- **Spec:** [spec.md](spec.md), Aprovada em 30/11/2026 (L1–L12 decididas)
- **Repositórios:** lidos do `origin/develop` de 30/11/2026: backend `48fa8bd`, frontend `6ec2bf3`
- **Data:** 2026-11-22 · **Autor:** Daniel Andrade · **Revisão:** 2026-11-30, Felipe Consulim (refeito junto com o
  [plano da CCD002](../CCD002-buscar-global/plano.md), que monta a página)

## Solução

A aba "Cartas" da página Pesquisar (CCD002) lista as cartas do catálogo com um campo de nome ou número e os filtros de
coleção, categoria, raridade e idioma, combinados (L1, L6). A aba chama `GET /api/v1/search/cards`, pública (L2), 8 por vez
com "Carregar mais" (L8). As opções dos filtros vêm de `GET /api/v1/albums` (coleção = álbum do catálogo, L4),
`GET /api/v1/categories/default` (já na develop, na ordem da CCD104), `GET /api/v1/rarities` e `GET /api/v1/languages`.
Selecionar uma carta abre o perfil dela (CCD030).

## Dependências

- **CCD002:** a página Pesquisar, as abas, o domínio `search` e o módulo `catalog/public-albums` (planejados juntos).
- **Já na develop:** `activeCardWhere`, `categoryRootsService.subtreeOf` (categoria com subcategorias), `GET /categories/default`,
  o `catalog-references.repository.ts` (raridades e idiomas do admin) e o perfil da carta (`/cartas/:id`).
- **CCD023:** o link "Solicitar cadastro da carta →" do vazio, que leva à rota em construção da CCD023 (criada na CCD021).
- **Frame do painel de filtros:** não existe (L1); até o Gabriel desenhar, os filtros seguem o estilo do Explorar (`1112-3281`).

## Dados

Nenhuma tabela nova: `cards`, `albums`, `categories`, `rarities` e `languages` já estão no `schema.prisma`.

## Regras

- **Termo** (R3, R4, L6, L7): opcional; com valor, 2 a 100 caracteres e `contains` com `mode: 'insensitive'` em `name` ou em
  `number` (como a CCD021).
- **Coleção** (R5, L4): `albumId` = `cards.album_id`, só álbum `ACTIVE`.
- **Categoria** (R6, L5): `categoryId` com a subárvore (`categoryRootsService.subtreeOf`), por `cards.category_id`.
- **Raridade e idioma** (R7, R8, L11): `rarityId`, `languageId`; opções por `rarities.sort_order` e por `languages.name`.
- **Combinação** (L6): todos os filtros com E.
- **Só ativas** (R12): `activeCardWhere` e, com álbum, `album.status = ACTIVE`.
- **Ordem e página** (L8): por `name` e `id`, 8 por vez.

## Contrato da API

Convenções do ADR-011. Todas as rotas são públicas (L2).

### `GET /api/v1/search/cards` — R3–R9, R12, R13

- **Entrada (query):** `q` (opcional, 2 a 100), `albumId`, `categoryId`, `rarityId`, `languageId` (uuid, opcionais), `page`,
  `pageSize` (padrão 8, máximo 100).
- **Sucesso:** `200`

  ```json
  { "data": [{ "id": "uuid", "name": "Lionel Messi", "number": "10", "frontImageUrl": "https://…",
      "album": { "id": "uuid", "title": "Copa do Mundo 2026" }, "rarity": { "id": "uuid", "name": "Lendária" } }],
    "meta": { "page": 1, "pageSize": 8, "total": 2, "totalPages": 1 } }
  ```

  `number`, `frontImageUrl`, `album` e `rarity` podem vir `null`.

- **Erros:** `400 VALIDATION_ERROR` — `q` com 1 caractere ou mais de 100, filtro que não é uuid, paginação inválida (R13).

### `GET /api/v1/albums` — R5

- **Entrada:** `page`, `pageSize` (padrão 100).
- **Sucesso:** `200` `{ "data": [{ "id", "title" }], "meta": {…} }`, só `ACTIVE` e não excluídos, por `title`.

### `GET /api/v1/rarities` · `GET /api/v1/languages` — R7, R8

- **Sucesso:** `200` `{ "data": [{ "id", "name" }] }`, raridades por `sort_order` e idiomas por `name`, só não excluídos.

## Backend — `apps/cromocard-backend`

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `src/domains/catalog/cards/cards.validator.ts` | `searchCatalogQuerySchema` (`q`, filtros, paginação) | R13 |
| `src/domains/catalog/cards/cards.repository.ts` | `searchCatalog(filters)` e `countCatalog(filters)`, com a subárvore da categoria | R3–R9, R12 |
| `src/domains/catalog/cards/cards.service.ts` + `cards.catalog-search.spec.ts` | `searchCatalog` com a subárvore e o mapeamento; exportada pelo `cards.module.ts` para o domínio `search` | R3–R9, R12 |
| `src/domains/search/search.{controller,routes,swagger}.ts` (CCD002) | `GET /search/cards` | R13 |
| `src/domains/catalog/public-albums/` (CCD002) | `GET /albums` (lista para o filtro) | R5 |
| `src/domains/catalog/public-references/public-references.{repository,service,controller,routes,swagger,module}.ts` | `GET /rarities` e `GET /languages` públicos (`basePath` próprios, como o `card-options`) | R7, R8 |
| `src/routes.ts` | registra os módulos de raridades e idiomas | R7, R8 |
| `tests/integration/search-cards.spec.ts` | CA1–CA8, CA10 sem token | R3–R13 |

## Frontend — `apps/cromocard-frontend`

Na feature `src/features/search/` da CCD002.

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `catalog-cards/catalog-cards.{types,api,queries,labels,search-params}.ts` | `useCatalogCardSearch(filtros)` infinita, `useAlbumOptions`, `useCategoryOptions`, `useRarityOptions`, `useLanguageOptions`; filtros na URL (`colecao`, `categoria`, `raridade`, `idioma`) | R3–R8, R13 |
| `catalog-cards/components/CatalogCardFilters/` | campo "Buscar carta pelo nome ou número" e os quatro `Select`, no estilo dos filtros do Explorar | R2–R8, R14 |
| `catalog-cards/components/CatalogCardResult/` | imagem, nome, "Nº <número>", coleção e raridade, link para o perfil da carta | R9, R10 |
| `catalog-cards/components/CatalogCardsTab/` | lista com "Carregar mais", vazio "Nenhuma carta encontrada com os termos informados" com "Solicitar cadastro da carta →", `LoadingState` e `ErrorState` | R9–R11 |
| `pages/SearchPage/` (CCD002) | a aba "Cartas" mostra a `CatalogCardsTab` | R2 |

## Testes

| Critério | O que o teste verifica | Onde |
|---|---|---|
| CA1, CA2 | "lionel" acha as duas; "10" acha a Nº 10 | `cards.catalog-search.spec.ts` · `tests/integration/search-cards.spec.ts` · `CatalogCardsTab.spec.tsx` |
| CA3 | coleção escolhida: só cartas do álbum | integração · `CatalogCardFilters.spec.tsx` |
| CA4 | categorias na ordem da CCD104; a raiz traz as subcategorias | integração · `CatalogCardFilters.spec.tsx` |
| CA5, CA6 | raridade e idioma filtram | integração |
| CA7 | a carta abre o perfil | `CatalogCardResult.spec.tsx` |
| CA8 | sem correspondência: a mensagem e o link de solicitar | `CatalogCardsTab.spec.tsx` |
| CA10 | rascunho e excluída não aparecem | integração |
| CA11–CA14 | print da aba em 1280 px igual ao frame quando existir (até lá, no estilo do Explorar); matriz de responsividade | validação no navegador do `/cromocard-desenvolver` |

## Decisões técnicas

- A pesquisa pública do catálogo é `GET /search/cards` (domínio `search`), e não `GET /cards`, que é o picker autenticado do
  anúncio (CCD084), nem `GET /cards/search`, que é a busca só de cliente do modal (CCD021).
- A regra da consulta fica no módulo `catalog/cards`, dono das cartas; o domínio `search` só a expõe.

## Desvios na implementação

- O frontend não tem a pasta `catalog-cards/`: a aba "Cartas" fica na feature `search` da CCD002, com os componentes
  `CatalogCardFilters/`, `CatalogCardResult/` e `CatalogCardsTab/` em `src/features/search/components/` e a api, as queries
  e os parâmetros da URL nos arquivos `search.*` da feature.
