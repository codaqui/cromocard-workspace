# Plano — CCD067 Buscar por Vendedor

> Plano feito com a spec em Rascunho (22/11/2026) e revisto em 28/11/2026, com a spec aprovada: as decisões da L2, da L6 e da L7 já estavam previstas aqui (vendedor `ACTIVE` e endpoints públicos).

> **Fase MVP** desde 22/11/2026: o filtro "Vendedor" foi desenhado no Figma (ADR-069).

- **Spec:** [spec.md](spec.md), Aprovada em 28/11/2026 (L1–L7 decididas)
- **Repositórios:** backend · frontend (lidos da branch `feature/336-remove-tipo-categoria` dos dois apps)
- **Data:** 2026-11-22 · **Autor:** Daniel Andrade

## Solução

Dois endpoints públicos: `GET /api/v1/sellers?q=` busca os vendedores (`SELLER`, `ACTIVE`, com pelo menos um anúncio ativo com estoque, por trecho do nome de usuário)
e `GET /api/v1/listings?sellerId=` (filtro novo na listagem da CCD078) traz os anúncios ativos do vendedor escolhido. No
Explorar, a linha de filtros ganha o seletor "Vendedor" (L4, frame `1112-3281`). Ao abrir, ele mostra o campo do nome e a
lista de vendedores com cidade e número de anúncios ativos (`1226-1280`), ou "Nenhum vendedor encontrado." (`1226-1576`).
Escolhido um vendedor, a grade mostra só os anúncios ativos dele, com o chip "Vendedor: <nome> ✕" nos filtros ativos
(`1226-1862`), ou "Este vendedor não possui anúncios ativos." (`1226-2142`).

## Dependências

- **CCD078:** `GET /listings`, `ListingCard` e o Explorar (`/marketplace`).
- **CCD068:** chips de filtros ativos e o seletor "Ordenar" do Explorar (o chip do vendedor entra ao lado deles).
- **CCD033:** removida em 22/11/2026 (L1, ADR-069).

## Dados

| Tabela | Já no `schema.prisma`? | Migration | Observação |
|---|---|---|---|
| `users` | sim | — | só leitura: `username`, `role`, `status`, `deleted_at` (R3, R7) |
| `listings` | não | da CCD097/CCD078 | só leitura: `seller_id`, `status` (R4) |

## Regras

- **Vendedor** (R7, L6): `role = SELLER`, `status = ACTIVE`, `deleted_at` nulo e pelo menos um anúncio `ACTIVE`, sem `deleted_at` e com `available_quantity > 0` (CA11, CA13).
- **Termo** (R3, L5 decidida): trecho de `username`, sem diferenciar maiúsculas; o nome completo nunca é pesquisado nem
  devolvido (EA-080-01).
- **Anúncios** (R4): os da listagem pública da CCD078 (ativos, não excluídos) com `seller_id` igual.
- **Escolha do vendedor** (depende da L6): o cliente escolhe na lista, mesmo com um resultado só.

## Contrato da API

Convenções do ADR-011: `/api/v1`, `{ data }` / `{ data, meta }`, JSON camelCase, erros `{ error, message, details? }`.

### `GET /api/v1/sellers` — R3, R5, R7

- **Acesso:** público (o `67` não exige login).
- **Entrada:** `q` (2 a 100 caracteres), `page`, `pageSize` (padrão 8).
- **Sucesso:** `200`

  ```json
  { "data": [{ "id": "uuid", "username": "tiago_trocas", "avatarUrl": null,
    "location": { "city": "São Paulo", "state": "SP" }, "activeListingsCount": 12 }],
    "meta": { "page": 1, "pageSize": 8, "total": 1, "totalPages": 1 } }
  ```

- **Erros:**

  | Status | `error` | Quando | Requisito |
  |---|---|---|---|
  | 400 | `VALIDATION_ERROR` | `q` ausente ou fora do tamanho | R3 |

### `GET /api/v1/listings` (CCD078) — R4, R6

- **Entrada:** acrescenta `sellerId` (uuid).
- **Sucesso:** `200`, o formato da CCD078; vendedor sem anúncio ativo devolve `data: []` e `total: 0`.
- **Erros:** `400 VALIDATION_ERROR` se `sellerId` não for uuid (R4).

## Backend — `apps/cromocard-backend`

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `src/domains/marketplace/listings/public-sellers.{validator,repository,service,controller,routes,swagger,module}.ts` + `.service.spec.ts` | busca pública de vendedores, com a cidade do endereço principal (`seller-location.ts`) e a contagem dos anúncios que a listagem pública mostra | R3, R5, R7 |
| `src/domains/marketplace/listings/public-listings.validator.ts` · `public-listings.repository.ts` · `public-listings.swagger.ts` | filtro `sellerId` | R4, R6 |
| `src/routes.ts` | registra `publicSellersModule` | R3 |
| `tests/integration/marketplace/seller-search.spec.ts` | CA1–CA4, CA11–CA13 | R3–R7, R9 |

## Frontend — `apps/cromocard-frontend`

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `src/features/public/explore/explore.{types,api,queries}.ts` | busca de vendedores (`exploreApi.sellers`, `useSellerSearch`) e `sellerId` na listagem, sem mandar o nome à API | R3, R4, R7 |
| `src/features/public/explore/explore.{search-params,chips,labels}.ts` | `vendedorId` e `vendedor` na URL e o chip "Vendedor: <nome> ✕" que desfaz o filtro (`1226-1862`) | R4, R8 |
| `src/features/public/explore/components/SellerFilter/` | seletor "Vendedor: Todos" na linha de filtros do Explorar (`1112-3281`, `1112-3674`); ao abrir, o campo do nome e a lista de vendedores com avatar, nome de usuário (sem "@", como no frame), cidade e "<n> anúncios ativos" (`1226-1280`) ou "Nenhum vendedor encontrado." (`1226-1576`) | R1–R3, R5, R7, R8 |
| `src/features/public/explore/components/ExploreFilters/` | quinta coluna da linha de filtros | R1, R2, R8 |
| `src/features/public/explore/components/ListingResults/` · `pages/ExploreMarketplacePage/` | vazio "Este vendedor não possui anúncios ativos." com a dica do frame (`1226-2142`) | R4, R6, R8 |

- **Rotas:** nenhuma nova; o vendedor escolhido vai na query do Explorar (`/marketplace?vendedorId=<uuid>&vendedor=<username>`): o id para a API e o nome para o botão e o chip.
- **Estados:** `LoadingState` e `ErrorState`, como no Explorar.

## Testes

| Critério | O que o teste verifica | Onde |
|---|---|---|
| CA1 | "tiago" acha "tiago_trocas"; o Explorar mostra só o anúncio ativo dele | `public-sellers.service.spec.ts` · integração · `SellerFilter.spec.tsx` · `ExploreMarketplacePage.spec.tsx` |
| CA2 | "zzz" mostra “Nenhum vendedor encontrado.” | integração · `SellerFilter.spec.tsx` |
| CA3 | vendedor só com pausados mostra “Este vendedor não possui anúncios ativos.” | integração · `ExploreMarketplacePage.spec.tsx` |
| CA4 | `CUSTOMER` "tiago" não aparece | integração |
| CA5, CA6, CA9 | print em 1280 px igual aos frames `1112-3281`, `1112-3674`, `1226-1280`, `1226-1576`, `1226-1862` e `1226-2142`; sem quebra em 375/768/1024 px | validação no navegador do `/cromocard-desenvolver` (ADR-060, item 5) |

## Dependências e riscos

- Nenhum: a L6 (vendedor `ACTIVE` com anúncio ativo) e a L2 (user story #1335) estão decididas.

## Decisões técnicas

- A busca de vendedores fica em `marketplace/listings` (revisto em 30/11/2026): a regra "tem anúncio ativo com estoque" é a
  mesma da listagem pública (anúncio ativo, com estoque, vendedor ativo, carta visível), e assim fica num lugar só, sem um
  domínio repetir a regra do outro. A resposta ganhou `location` (cidade e UF do endereço principal), que o frame `1226-1280`
  mostra e o contrato antigo não trazia.
- Os anúncios do vendedor são um filtro da listagem pública, para o perfil público e o Explorar usarem o mesmo cartão e a
  mesma regra de "ativo".
