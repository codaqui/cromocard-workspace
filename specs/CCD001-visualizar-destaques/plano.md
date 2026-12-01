# Plano — CCD001 Visualizar Destaques

> Plano revisado em 29/11/2026, com a spec Aprovada e as lacunas L1–L11 decididas.

- **Spec:** [spec.md](spec.md), Aprovada em 29/11/2026 e validada pelo PO (L1–L11 decididas)
- **Repositórios:** backend · frontend (backend lido de `develop`; frontend lido da branch `feature/599-notificar-pendencia-cadastral`)
- **Data:** 2026-11-22 · **Autor:** Daniel Andrade

## Solução

A URL base passa a abrir a Home pública (`HomePage`), sem login. Ela faz três chamadas públicas: `GET
/api/v1/listings/most-wanted` (as 4 cartas mais vendidas nos últimos 30 dias, com "A partir de", L2 e L3),
`GET /api/v1/listings?sort=-createdAt&pageSize=8` (CCD078, "Cartas recém-anunciadas", L10) e
`GET /api/v1/categories/default` (CCD078, o filtro "Todas" + categorias padrão na ordem da CCD104). Escolher uma categoria
abre o Explorar filtrado (`/marketplace?categoria=<id>`, L5). O `SiteShell` ganha o
menu do visitante (Início, Marketplace, Pesquisar | Como funciona, Central de ajuda), o rodapé das telas públicas e o topo
com "Entrar" e "Criar conta grátis".

## Dependências

- **Fatia da demo (L12–L14, 30/11/2026):** `GET /listings` mínimo é criado aqui (só `sort=-createdAt`, `page`, `pageSize`, mesmo contrato da CCD078); `GET /categories/default` e `/marketplace` continuam com a CCD078, então os chips ficam escondidos e os links do marketplace abrem a rota em construção. O frontend sai da branch do PR #42 (CCD005).

- **CCD078:** `GET /listings`, `GET /categories/default`, o `ListingCard` e a rota `/marketplace`. Entra antes desta (ou no
  mesmo ciclo); sem ela, "Cartas recém-anunciadas" não tem dados.
- **CCD097:** `orders` (`create_orders_table`). O `develop` do backend já tem `Listing`, `ListingPhoto`, `CardCondition`,
  `Order` e `OrderStatus` (conferido em 29/11/2026); esta story só acrescenta o seed de vendas para "Mais procuradas" (R4, R5).
- **CCD106:** `cards.status` (R4, só cartas `ACTIVE`).
- **CCD002:** comportamento da barra de busca (R15); aqui só o lugar dela no topo.
- **CCD003, CCD004, CCD005, CCD030, CCD079:** destinos de "Criar conta grátis", "Entrar", Como funciona / Central de ajuda,
  perfil da carta e detalhe do anúncio. Os que ainda não existirem ficam com o `underConstructionRoute`.

## Dados

| Tabela | Já no `schema.prisma`? | Migration | Observação |
|---|---|---|---|
| `orders` | sim | `create_orders_table` (da CCD097) | só leitura: `listing_id`, `quantity`, `status`, `released_at` (R4, R5) |
| `listings`, `listing_photos`, `card_conditions` | sim | da CCD078/CCD084/CCD097 | R6 |
| `cards`, `albums`, `categories`, `users` | sim | — | `cards.status` da CCD106 |

Seed (`database/seeds/marketplace.seed.ts`): pedidos `COMPLETED` com `released_at` nos últimos 30 dias para 5 cartas e uma
carta com 10 vendas há 40 dias (CA1, CA3). Nenhuma coluna nova.

## Regras

- **Venda concluída** (R5, L3): pedido `COMPLETED`, `released_at` nos últimos 30 dias (contados do momento da
  consulta), somando `quantity` por carta (`listings.card_id`); só cartas `ACTIVE` e não excluídas. A venda conta mesmo
  que o anúncio tenha sido excluído depois, porque a L3 define a venda pelo pedido.
- **Mais procuradas** (R4): as 4 de maior soma, decrescente; empate pelo nome da carta. Sem nenhuma, `data: []` e a seção
  some (R11).
- **"A partir de"** (R18, L2): o menor `price` entre os anúncios ativos da carta; sem anúncio, `fromPrice: null` e o
  cartão não mostra preço.
- **Categoria do cartão** (L7): a raiz da categoria da carta ou do álbum (a carta com álbum tem a franquia do álbum, ADR-064), com as subcategorias, como na CCD078.
- **Imagem do anúncio** (L8): a primeira foto (`listing_photos.sort_order`); sem foto, `cards.front_image_url`.
- **Recém-anunciadas** (R6, L10): as regras da CCD078 (ativo, `available_quantity > 0`, vendedor ativo), 8 por
  `-createdAt`.

## Contrato da API

Convenções do ADR-011: `/api/v1`, `{ data }` / `{ data, meta }`, JSON camelCase, dinheiro como string decimal, erros
`{ error, message, details? }`.

### `GET /api/v1/listings/most-wanted` — R1, R4, R5, R11

- **Acesso:** público.
- **Entrada:** nenhuma (30 dias e 4 cartas fixos pelo `01`, FP 2).
- **Sucesso:** `200`

  ```json
  { "data": [{ "card": { "id": "uuid", "name": "Charizard", "imageUrl": "https://…" },
      "category": { "id": "uuid", "name": "Pokémon" }, "salesCount": 32, "fromPrice": "120.00" }] }
  ```

- **Erros:** nenhum de negócio (só `500` do handler).

### Reaproveitados da CCD078

| Método e caminho | Uso na Home | Requisitos |
|---|---|---|
| `GET /api/v1/listings?sort=-createdAt&pageSize=8` | "Cartas recém-anunciadas" | R1, R6, R12 |
| `GET /api/v1/categories/default` | filtro "Todas" + categorias padrão | R1, R7 |

## Backend — `apps/cromocard-backend`

Domínio `src/domains/marketplace/listings/`, num módulo público próprio (`public-listings.*`), registrado antes do
`listingDetailModule` para `/listings/:id` não capturar `/listings/most-wanted`. A categoria raiz vem do catálogo, pelo
contrato `CategoryRootsReader` exportado no `catalog.module.ts` (o marketplace não lê `categories`).

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `database/seeds/marketplace.seed.ts` · `data/marketplace.json` | vendas `COMPLETED` recentes (com `quantity`) e uma de 40 dias | R4, R5 |
| `public-listings.repository.ts` | `findRecent` (CCD078 mínimo, L12) e `findMostWanted`: soma de `orders.quantity` por carta, `COMPLETED`, `released_at >= now() - 30 dias`, carta ativa, álbum não excluído | R4–R6 |
| `catalog/category-roots.repository.ts` · `category-roots.service.ts` | `CategoryRootsReader.rootsOf(ids)`: a categoria raiz não excluída de cada id (L7) | R4, R6 |
| `public-listings.service.ts` + `.service.spec.ts` | `listRecent` e `listMostWanted`: top 4, `fromPrice` (`CardPricesReader`), categoria raiz | R4–R6, R11, R18 |
| `public-listings.{controller,routes,swagger,validator,view,module}.ts` | `GET /listings` e `GET /listings/most-wanted`, públicos | R1, R6 |
| `tests/integration/marketplace/public-listings.spec.ts` | CA2, CA3, o filtro de R6 e a raiz excluída (L7) | R1, R4–R6, R11 |

## Frontend — `apps/cromocard-frontend`

Feature nova `src/features/public/` (Área Pública: Home, Central de ajuda e Como funciona), no modelo de
`src/features/users/` (ADR-040).

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `src/routes/paths.ts` | `marketplace`, `marketplacePathFor({ sort })`, `terms: '/termos'`; sai `highlights` | R3, R13, R14 |
| `app/layouts/SiteShell/siteMenu.ts` | `visitorMainMenu` (Início, Marketplace, Pesquisar) e `visitorSecondaryMenu` (Como funciona, Central de ajuda); sai `siteLinks` | R13 |
| `app/layouts/SiteShell/SiteShell.tsx` · `SiteShell.module.css` | menu do visitante ou do cliente pelo `useAuth`; topo com a barra e "Entrar" / "Criar conta grátis"; `SiteFooter` só para o visitante, frame `1112-2169` | R13–R15 |
| `app/layouts/SiteShell/SiteFooter/` | "© 2026 CromoCard", "Como funciona", "Central de ajuda", "Termos de Uso e Privacidade", frame `1112-2169` | R14 |
| `public/home/home.{types,api,queries,labels}.ts` | `useMostWanted`; textos do destaque e do vazio (texto: L6) | R2, R4, R12 |
| `public/home/components/HomeHero/` | rótulo, título, texto e os dois atalhos, frame `1112-2169` | R2, R3 |
| `public/home/components/HomeSteps/` | "1 Encontre a carta / 2 Pague com proteção / 3 Receba e confirme", estático (L1), frame `1112-2169` | R16, R17 |
| `public/home/components/MostWantedSection/` | 4 cartões com imagem, "<n> vendas • <categoria>", nome e "A partir de" (L2); link "Ver no marketplace →" (L4); some sem dados; frame `1112-2169` | R4, R8, R11, R18, R19 |
| `public/home/components/RecentListingsSection/` · `ListingCard/` · `CardThumb/` · `SectionHeader/` | 8 `ListingCard` (criado aqui pela fatia L12; a CCD078 o move para um lugar compartilhado; chips ⏳ CCD078, L13), "Ver todas →" (L4) e o vazio "Ainda não há anúncios" (L6), frame `1112-2169` | R6, R7, R9, R10, R12, R19 |
| `public/home/pages/HomePage/` | monta as seções; carregando e erro por seção (L11) | R1–R12, R16–R19 |
| `public/home/pages/HomeIndex/` | a URL base: Home para visitante, cliente e vendedor (L9); o `ADMIN` vai ao BackOffice | R1 |
| `public/public.routes.ts` · `public/index.ts` · `app/router.tsx` | a rota índice do `PublicLayout` vira a `HomePage` (no lugar do `RoleHomeRedirect` para `CUSTOMER` e `SELLER`, L9; o `ADMIN` continua indo para o BackOffice); `/como-funciona` e `/termos` em construção até a CCD005 e a CCD003 | R1, R13, R14 |
| `src/features/catalog/catalog.routes.ts` | sai a rota em construção de `/destaques` | R13 |

- **Rotas:** `/` (Home), pública.
- **Estados:** carregando e erro com `LoadingState` e `ErrorState` por seção (L11); vazio de anúncios com
  `EmptyState` (L6).
- **Componentes reaproveitados de `src/components/`:** `Button`, `Badge`, `SearchBar`, `NavItem`, `EmptyState`,
  `LoadingState`, `ErrorState`, `ButtonLink`.

## Testes

| Critério | O que o teste verifica | Onde |
|---|---|---|
| CA1 | destaque com os atalhos, 4 mais procuradas em ordem e recém-anunciadas do mais novo ao mais antigo | `public-listings.service.spec.ts` · integração · `HomePage.spec.tsx` |
| CA2 | `GET /listings` e `GET /listings/most-wanted` sem token respondem `200` | `tests/integration/marketplace/public-listings.spec.ts` · `home.api.spec.ts` |
| CA3 | a venda de 40 dias não entra | integração |
| CA4, CA5 | ⏳ CCD078 (L13) | — |
| CA6, CA7 | carta abre `/cartas/:id`; anúncio abre `/anuncios/:id` | `HomePage.spec.tsx` |
| CA8 | os atalhos abrem `/cadastro` e `/marketplace` | `HomePage.spec.tsx` |
| CA9 | sem vendas, a lista sai vazia e a seção não aparece (a integração roda sobre o seed, que tem vendas) | `public-listings.service.spec.ts` · `HomePage.spec.tsx` |
| CA10 | sem anúncios, o aviso da L6 | `HomePage.spec.tsx` |
| CA11 | visitante com "Início" destacado e rodapé; cliente com o menu da Área do Cliente | `SiteShell.spec.tsx` · `HomeIndex.spec.tsx` |
| CA12 | termo na barra abre `/pesquisar?q=` | `SiteShell.spec.tsx` |
| CA13 | print em 1280 px igual ao frame `1112-2169` (menos L13 e L15); sem quebra em 375/768/1024 px | validação no navegador (ADR-060, item 5) |
| CA14 | os três passos abaixo do destaque | `HomePage.spec.tsx` |
| CA15 | `fromPrice` é o menor preço ativo e `null` sem anúncio ativo | `public-listings.service.spec.ts` · integração · `HomePage.spec.tsx` |
| CA16 | "Ver no marketplace →" e "Ver todas →" abrem o Explorar; "Ver todas →" na ordem "Mais recentes" | `HomePage.spec.tsx` |

## Dependências e riscos

- **CCD078 em Rascunho:** pela fatia da demo (L12–L14), esta story entrega o `GET /listings` mínimo e um `ListingCard` em
  `features/public/home`; a CCD078 acrescenta os filtros, `GET /categories/default`, a rota `/marketplace` e move o
  `ListingCard` para um lugar compartilhado.
- **"Mais procuradas" vazia na prática:** `released_at` só é preenchido pelo fluxo da CCD110; até lá só o seed alimenta a seção
  e, sem dados, ela some (R11).
- **L7:** a regra de subcategorias é a mesma da CCD078 (L6), da CCD024 e da CCD027; se uma delas decidir diferente, alinhar.

## Decisões técnicas

- As vendas ficam numa consulta só (agregação em SQL), porque o Prisma não agrupa por coluna de tabela relacionada
  (`listings.card_id`) com a soma de `orders.quantity`.
- A rota `most-wanted` fica no módulo de anúncios (marketplace), dona de `orders` e `listings`, e não no catálogo.
- A Home, a Central de ajuda e o Como funciona ficam numa feature `public`, porque não pertencem a um domínio do backend.
- **`GET /categories/default` é da CCD078** (decisão do PO em 29/11/2026, na revisão de codaqui/cromocard-workspace#80): o plano da CCD078 já o cria no módulo público `catalog/public/`, que serve a Home, a CCD024 e a CCD027. Esta story só o consome; o router `catalog.routes.ts` é só de ADMIN.
- **Decisões da spec aplicadas:** L1, L2 e L4 (itens do Figma entram: R17–R19), L3 (`COMPLETED` por `released_at`), L5 e L9 (documentação), L6, L8, L10 (8 anúncios, `available_quantity > 0`, vendedor `ACTIVE`) e L11.
