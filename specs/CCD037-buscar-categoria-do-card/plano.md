# Plano — CCD037 Buscar Categoria do Card

> **Fase MVP** desde 22/11/2026 (ADR-069).

- **Spec:** [spec.md](spec.md), aprovada em 02/12/2026 (decisões L1–L7)
- **Repositórios:** backend · frontend (lidos das branches `feature/137-filtro-selecao-detalhe-album` e `feature/137-buscar-categoria-do-album`, da CCD034)
- **Data:** 2026-12-02 · **Autor:** Felipe Consulim (replanejado sobre o plano de 22/11/2026 do Daniel Andrade)

## Solução

A lista das cartas do detalhe do álbum da coleção (`GET /collections/me/albums/:albumId/cards`, da CCD013, já com o
`categoryId` da CCD034) ganha os filtros de elementos: `q` (parte do nome ou do número), `number` (número exato),
`languageId` e `rarityId`. No frontend, os campos "Buscar carta pelo nome ou número", "Nº (#01 a #54)", "Todos os
idiomas" e "Raridades", que a CCD013 deixou sem ação, passam a filtrar a lista junto com a aba e a seleção. Sem
resultado, aparece "Nenhum card encontrado com estes elementos" com "Limpar filtros".

## Dependências

- **CCD013** (backend #92, frontend #68): a rota e a tela do detalhe do álbum.
- **CCD034** (backend #115 e #117, frontend #90): o `categoryId` e o filtro "Seleção"; esta story empilha sobre as
  branches dela e combina os filtros.
- **CCD024**: as rotas públicas `GET /rarities` e `GET /languages`, que dão as opções dos selects.

## Dados

Nenhuma tabela ou coluna nova. Usa `cards.name`, `cards.number`, `cards.rarity_id` e `cards.language_id`, que já estão no
`schema.prisma`.

## Regras

- **E entre filtros** (R4): a carta atende a todos os elementos informados, à aba e à seleção.
- **`q`** (R2): `ILIKE` no nome ou no número, de 1 a 60 caracteres, com `%` e `_` escapados.
- **`number`** (R2): número exato, sem diferenciar zeros à esquerda nem `#` (`"#07"`, `"07"` e `"7"` acham a carta `7`),
  de 1 a 20 caracteres.
- **`rarityId` / `languageId`** (R3, L7): uuid; malformado → `400 VALIDATION_ERROR`; uuid que não existe só não acha
  cartas.
- **Status** (R4, L3): as cartas do álbum com qualquer status, como a lista da CCD013.
- **Quem pesquisa** (R1, L6): `CUSTOMER` e `SELLER`; `ADMIN` recebe `403` (rota da CCD013, sem mudança).

## Contrato da API

### `GET /api/v1/collections/me/albums/:albumId/cards` (CCD013) — R1–R4

- **Entrada nova (query):** `q`, `number`, `rarityId`, `languageId`, além de `status`, `categoryId`, `page` e `pageSize`.
- **Sucesso:** `200` `{ data: AlbumCard[], meta }`, como na CCD013; lista vazia sem resultado (R5).
- **Erros:**

  | Status | `error` | Quando | Requisito |
  |---|---|---|---|
  | 400 | `VALIDATION_ERROR` | `rarityId`/`languageId` que não é uuid; `q` ou `number` vazio ou longo demais | R3 |
  | 401 | `UNAUTHORIZED` | sem token | R1 |
  | 403 | `FORBIDDEN` | `ADMIN` | R1 |
  | 404 | `COLLECTION_ALBUM_NOT_FOUND` | álbum fora da coleção (CCD013) | R1 |

## Backend — `apps/cromocard-backend`

Domínio `src/domains/collection/`.

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `collection-album-detail.validator.ts` + `.spec.ts` | `q`, `number`, `rarityId` e `languageId` | R2, R3 |
| `collection-album-detail.repository.ts` | `AlbumCardsFilter` com os elementos; condições no `cardsWhere` | R4 |
| `collection-album-detail.service.ts` + `.spec.ts` | repassa os elementos ao repository | R4 |
| `tests/integration/collection-card-elements.spec.ts` | CAs com o banco: nome, número, idioma, raridade, combinação, `400`, `401` e `403` | R1–R4 |

O Swagger da rota usa o schema do validator: os parâmetros novos aparecem sozinhos no `/docs`.

## Frontend — `apps/cromocard-frontend`

Feature `src/features/collection/album-detail/`.

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `album-detail.types.ts` · `album-detail.api.ts` | `AlbumCardsFilter` com `q`, `number`, `languageId`, `rarityId` | R2 |
| `card-elements/card-elements.{api,queries,labels}.ts` | opções de raridade e idioma (`/rarities`, `/languages`); "Nenhum card encontrado com estes elementos", "Limpar filtros" | R2, R5 |
| `components/AlbumCardsToolbar/` | os quatro campos passam a ter ação (com `useDebounce` no texto) | R2, R6 |
| `components/AlbumCardsSection/` | o vazio com "Limpar filtros" quando há elemento informado | R5 |
| `pages/AlbumDetailPage/` | estado dos filtros e "Limpar filtros" (zera também a seleção) | R2, R4, R5 |

## Testes

| Critério | O que o teste verifica | Onde |
|---|---|---|
| CA1 | raridade + parte do nome | integração · `AlbumDetailPage.spec.tsx` |
| CA3 | sem resultado: mensagem e "Limpar filtros" volta todas | `AlbumDetailPage.spec.tsx` |
| CA4 | raridade malformada `400`; uuid inexistente, lista vazia | integração · `collection-album-detail.validator.spec.ts` |
| CA5 | sem token `401`; `ADMIN` `403` | integração |
| CA8 | "Nº" exato e idioma | integração · `AlbumDetailPage.spec.tsx` |
| CA6 | print em 1280 px igual ao frame `1160-23696`; sem quebra de 320 a 1920 px | navegador (`/cromocard-desenvolver`) |

## Decisões técnicas

- Os filtros entram na rota do detalhe que já existe (como o `categoryId` da CCD034, L6 dela), para a aba, a seleção e
  os elementos se combinarem numa consulta só.
- Id inexistente não é conferido (L7): os ids vêm das listas do próprio filtro, e a consulta extra não protege nada.
