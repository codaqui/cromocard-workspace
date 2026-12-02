# Plano — CCD008 Listar Álbum

- **Spec:** [spec.md](spec.md), Aprovada (L1–L11 validadas pelo PO no #102; L12–L19 aprovadas por Daniel Andrade em
  01/12/2026, sem a validação do PO)
- **Repositórios:** backend e frontend, os dois na branch `feature/114-listar-album` empilhada sobre a
  `feature/113-visualizar-resumo-da-colecao` da CCD007 (codaqui/cromocard-backend#86 e codaqui/cromocard-frontend#64,
  ainda não mergeados), relidos em 01/12/2026
- **Data:** 2026-11-30 (revisado em 2026-12-01) · **Autor:** Lucca Rocha (revisão do plano de 22/11/2026 de Daniel
  Andrade) · **Revisão:** Daniel Andrade, em 01/12/2026, sobre o código de Lucca Rocha

## Solução

O item "Álbuns" do menu abre "Meus álbuns" (`/albuns`), que troca a página "em construção" de hoje. A página chama
`GET /api/v1/collections/me/albums?sort=…` (todos os álbuns ativos da coleção, sem paginação, já com contadores e valor
estimado) e, para os indicadores do topo, o `GET /api/v1/collections/me/summary` da CCD007, que ganha o campo
`ownedLast7Days`. As abas por categoria filtram a lista no navegador (L13). Cada cartão leva ao detalhe do álbum (CCD013)
e tem o menu "⋮" (R13). Os botões de outras stories levam a páginas em construção (L12, L14).

## Dependências

- **CCD007**: domínio `collection` (backend no `develop`, #48), a correção do preço só das vendas (L17 desta story,
  que virou a T13 da CCD007, codaqui/cromocard-backend#86) e a feature `collection` do frontend (codaqui/cromocard-frontend#64).
  Os dois apps desta story saem das branches da CCD007 e só entram no `develop` depois delas.
- **CCD013**: a rota `/albuns/:id` já existe em construção (`albumDetailPathFor`, CCD007).
- **CCD010, CCD011, CCD012, CCD035**: destinos de "Solicitar álbum", "Remover da minha coleção", "Compartilhar coleção"
  e "Resetar progresso", todos em construção até essas stories entrarem (L12, L14).
- **CCD019**: regras do selo "QUASE COMPLETO!" e do aviso "Apenas <n> cartas!" (L15), e o percentual arredondado para
  baixo (CCD019, L3), já no `formatPercent` da CCD007.

## Dados

| Tabela | Já no `schema.prisma`? | Migration | Observação |
|---|---|---|---|
| `collections`, `user_albums`, `collection_cards`, `price_history` | da CCD007 | — | só leitura |
| `albums`, `categories` | sim | — | só leitura: `title`, `cover_url`, `publisher`, `year`, `description`, `total_cards`, `category.name` |

Nenhuma coluna nova. Os selos e a série do rodapé do cartão não têm coluna e saem do Figma (L6).

## Regras

- **O que entra** (R3): `user_albums` sem `deleted_at`, de `albums` sem `deleted_at`; o álbum `INACTIVE` continua
  (`activeAlbumsOf` da CCD007). Sem paginação (L7).
- **Contadores do cartão** (R11): possuídas = cartas com `OWNED` ou `DUPLICATE` (cada carta uma vez); faltantes =
  `total_cards` − possuídas (mínimo 0); repetidas ("a mais") = soma de `quantity − 1` das `DUPLICATE`. São os mesmos de
  `countMarksByAlbum` da CCD007.
- **Valor estimado do álbum** (R5): soma, por carta possuída do álbum, da média de `price_history.price` com
  `source = SALE` nos últimos 30 dias; carta sem preço vale zero (CCD007, L5; L17). Só entram as cartas visíveis do
  catálogo (`visibleCardSql`: sem `deleted_at` e fora de rascunho, CCD106), como na contagem do cartão.
- **Preço só de vendas** (L17): `averagePrices` e `averagePriceJoin` da CCD007 passam a filtrar `source = 'SALE'`, como o
  perfil da carta (CCD030) já faz. A correção entra no PR do backend da CCD007 (T13 de lá), e esta story só a herda.
- **Ordem** (R12): `recent` (`user_albums.created_at` desc, padrão), `progress` (`progress_percentage` desc, empate
  pelo nome), `name` (título sem diferenciar maiúsculas e acentos, `localeCompare` `pt-BR` com `sensitivity: 'base'`),
  feita no service sobre a lista inteira.
- **"+<n> esta semana"** (R10, L5, L19): cartas com `OWNED` ou `DUPLICATE`, de álbuns ativos da coleção, com
  `collection_cards.updated_at` nos últimos 7 dias corridos.
- **Selo e aviso** (R16): "QUASE COMPLETO!" com o percentual inteiro de 90 a 99; "Apenas <n> cartas!" com faltantes de
  1 a 5. Calculados no frontend com os campos da lista.

## Contrato da API

Convenções do ADR-011. Acesso: `authenticate` + `authorize('CUSTOMER', 'SELLER')`, já no router da coleção (L1).

### `GET /api/v1/collections/me/albums` — R1, R3–R5, R11, R12

- **Entrada (query):** `sort` (`recent` · `progress` · `name`, padrão `recent`)
- **Sucesso:** `200`

  ```json
  { "data": [ { "albumId": "uuid", "title": "Copa do Mundo 2026", "coverUrl": "https://…",
      "publisher": "Panini", "description": "Edição Oficial FIFA", "year": 2026,
      "category": { "id": "uuid", "name": "Futebol / Esportes" },
      "totalCards": 54, "ownedCards": 44, "missingCards": 10, "extraCopies": 6,
      "progressPercentage": 81.48, "estimatedValue": "12785.00" } ] }
  ```

  `category`, `publisher`, `description`, `year` e `coverUrl` podem vir `null`. Sem álbuns: `{ "data": [] }` (R7).

- **Erros:**

  | Status | `error` | Quando | Requisito |
  |---|---|---|---|
  | 400 | `VALIDATION_ERROR` | `sort` fora da lista | R12 |
  | 401 | `UNAUTHORIZED` | sem token | R1 |
  | 403 | `FORBIDDEN` | papel `ADMIN` | R1 |

### `GET /api/v1/collections/me/summary` (CCD007) — acrescenta `ownedLast7Days`

- **Sucesso:** `200`, `data` ganha `"ownedLast7Days": 18` (R10). "Álbuns" = `activeAlbums`; "Cartas que possuo" =
  `cards.owned` de `cards.total`; "Cartas faltantes" = `cards.missing`; "Repetidas" = `cards.extraCopies`.

## Backend — `apps/cromocard-backend`, branch `feature/114-listar-album`

Domínio `src/domains/collection/` (CCD007).

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `collection-prices.repository.ts` | `averagePricesByAlbum(collectionId, range)`: o valor por álbum numa consulta agrupada, só com vendas e cartas visíveis (o `source = 'SALE'` das consultas da CCD007 vem do codaqui/cromocard-backend#86) | R5 (L17) |
| `collection-prices.ts` | a interface ganha `averagePricesByAlbum`, e a janela de 30 dias (`recentPriceWindow`) passa para cá, usada pelo resumo e pela lista | R5 |
| `collection-albums.repository.ts` (coberto pela integração) | álbuns ativos da coleção com categoria, editora, descrição, ano e progresso | R1, R3, R11 |
| `collection.repository.ts` | `countOwnedSince(collectionId, since)` | R10 |
| `collection-albums.service.ts` + `.spec.ts` | lista com contadores, valor estimado e as três ordens | R3–R5, R11, R12 |
| `collection.service.ts` + `.spec.ts` | `ownedLast7Days` no resumo | R10 |
| `collection.validator.ts` · `collection.controller.ts` · `collection.routes.ts` · `collection.swagger.ts` · `collection.module.ts` | query `sort` e a rota `GET /me/albums` | R1, R12 |
| `database/seeds/data/albums.json` | descrição nos três álbuns da cliente do seed que não tinham (os preços do seed já são `SALE`) | R11 |
| `tests/integration/collection-albums.spec.ts` | rota de ponta a ponta, com a carta em rascunho fora do valor | CA1–CA3, CA6, CA10, CA11, CA15 |

## Frontend — `apps/cromocard-frontend`, branch `feature/114-listar-album` (a partir da `feature/113-…`)

Feature `src/features/collection/` (CCD007).

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `collection.types.ts` · `collection.api.ts` · `collection.queries.ts` · `collection.labels.ts` | `CollectionAlbum`, `AlbumsSort`, `listMyAlbums(sort)`, `useMyAlbums(sort)` (mantém a lista anterior enquanto a nova ordem carrega), `ownedLast7Days`, rótulos das ordens e dos textos da página | R3–R5, R10–R12 |
| `collection.albums.ts` + `.spec.ts` | funções puras: abas por categoria com contagem, filtro, selo de quase completo e aviso de faltantes | R15, R16 |
| `components/AlbumsIndicators/` | os quatro indicadores com o `KpiCard`, que ganha o ícone, a unidade ao lado do valor, o tom de alerta do valor e o tom de destaque da dica | R10 |
| `components/CollectionAlbumCard/` | capa com o selo e o rodapé (ano e valor), categoria, título, subtítulo, "<n> de <total> cartas", barra, "<n>% concluído", faltantes, repetidas "a mais", "Abrir álbum" e o menu | R4–R6, R11, R16 |
| `components/AlbumOptionsMenu/` | menu "⋮" com "Resetar progresso" e "Remover da minha coleção" (links em construção) | R13 |
| `components/AlbumsPrompt/` | o bloco com ícone, título, mensagem e botões, usado no "Não encontrou a coleção que você coleciona?" e no vazio com "Ver catálogo" e "Solicitar álbum" | R7, R14 |
| `pages/MyAlbumsPage/` | cabeçalho com "Compartilhar coleção" e "Solicitar álbum", indicadores, abas, "Ordenar por", grade, bloco final, `LoadingState` e `ErrorState` | R2, R7–R9, R12, R14, R15 |
| `collection.routes.ts` · `src/routes/paths.ts` | `/albuns` vira a `MyAlbumsPage` (lazy); `albumRequest` (`/albuns/solicitar`), `albumReset` (`/albuns/:id/resetar`) e `albumRemove` (`/albuns/:id/remover`) em construção (CCD010, CCD035, CCD011), com `albumActionPathFor` | R2, R7, R13, R14 |
| `components/Icon/icon-paths.ts` | ícones do Figma que faltavam (`share`, `hourglass`, `checklist`, `libraryBooks`) | R11, R14 |

- **Rotas:** `/albuns` dentro do `RequireRole` de `CUSTOMER` e `SELLER` (CCD007); o item "Álbuns" do menu já aponta
  para ele (L11).
- **Componentes reaproveitados:** `KpiCard` (`inset`), `FilterPills` (`rounded`), `Select`, `ButtonLink`, `Badge`,
  `EmptyState`, `LoadingState`, `ErrorState`, `Icon`.

## Testes

| Critério | O que o teste verifica | Onde |
|---|---|---|
| CA1 | 4 álbuns com capa, título e progresso | `collection-albums.service.spec.ts` · integração · `MyAlbumsPage.spec.tsx` |
| CA2 | álbum removido não aparece | `collection-albums.service.spec.ts` · integração |
| CA3, CA15 | valor estimado de R$ 150,00; só preços `SALE` | `collection-albums.service.spec.ts` · integração |
| CA4 | "Abrir álbum" leva a `/albuns/:id` | `CollectionAlbumCard.spec.tsx` |
| CA5 | vazio com "Ver catálogo" e "Solicitar álbum" | `MyAlbumsPage.spec.tsx` |
| CA6 | `401`, `403` e isolamento entre clientes | integração |
| CA7 | carregando e erro | `MyAlbumsPage.spec.tsx` |
| CA10 | "+3 esta semana" com marcações de 3 e de 10 dias atrás | `collection.service.spec.ts` · `AlbumsIndicators.spec.tsx` |
| CA11 | ordem padrão e "Maior progresso" com empate pelo nome | `collection-albums.service.spec.ts` · integração · `MyAlbumsPage.spec.tsx` |
| CA12 | o "⋮" mostra as duas ações com os links em construção | `AlbumOptionsMenu.spec.tsx` |
| CA13 | aba de categoria filtra e "Todos" volta | `collection.albums.spec.ts` · `MyAlbumsPage.spec.tsx` |
| CA14 | selo e aviso em 90%; sem selo em 81% | `collection.albums.spec.ts` · `CollectionAlbumCard.spec.tsx` |
| CA16 | botões do topo e o bloco final levam às páginas em construção | `MyAlbumsPage.spec.tsx` |
| CA8, CA9 | prints em 1280 px iguais a `1160-23080` e `1160-29088`; matriz de responsividade | revisão visual com o seed |

## Decisões técnicas

- A lista não pagina (L7) e já traz os contadores e o valor de cada álbum; a ordem é feita no service sobre a lista
  inteira, e as abas por categoria e a busca da CCD009 filtram essa lista no navegador.
- O valor por álbum sai de uma consulta agrupada por álbum (`averagePricesByAlbum`), sem trazer as cartas.
- Os indicadores do topo reaproveitam o resumo da CCD007, com `ownedLast7Days` a mais.
