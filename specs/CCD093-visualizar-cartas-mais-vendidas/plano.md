# Plano — CCD093 Visualizar Cartas Mais Vendidas

- **Spec:** [spec.md](spec.md), aprovada em 2026-11-30
- **Repositórios:** backend · frontend (lidos do `origin/develop` dos dois apps, em 30/11/2026)
- **Data:** 2026-11-30 · **Autor:** Felipe Consulim (revisão do plano do Daniel, de 22/11/2026, com as decisões do PO)

## Solução

O bloco "Cartas mais vendidas" entra no fim da Visão geral do vendedor (`SellerOverviewPage`, L1). Ele chama
`GET /api/v1/me/top-cards`, que agrupa por carta as vendas do vendedor no período, ordena pelo faturamento (padrão) ou
pelas unidades ("Ordenar por:", L2) e devolve as 5 primeiras (L5), com a condição mais vendida, o preço médio e o
faturamento (L4). A API já recebe o período; como o seletor de período é da CCD092, a tela pede "Este Mês" até lá (L7).

## Dependências

- **CCD108** (implementada): a página `SellerOverviewPage` em `/vendedor`.
- **Pedidos e anúncios** (CCD072, CCD084, já no `develop`): `orders`, `listings`, `card_conditions`, só leitura.
- **CCD092** (Rascunho): vai reaproveitar o domínio `seller-metrics` e o período criados aqui, e pôr o seletor de período
  na página, passando o período ao bloco. A CCD093 não espera por ela.

## Dados

| Tabela | Já no `schema.prisma`? | Migration | Observação |
|---|---|---|---|
| `orders` | sim | — | `seller_id`, `listing_id`, `status`, `quantity`, `items_amount`, `paid_at` (R3, R5) |
| `listings` · `card_conditions` | sim | — | `card_id`, `condition_id`; `name`, `sort_order` (R4) |
| `cards` · `albums` | sim | — | `name`, `number`, `front_image_url`; `title` (R4) |

Nenhuma tabela nem coluna nova.

## Regras

- **Vendas que contam** (R3, L6): pedidos do vendedor do token com `status` em `PAID`, `SHIPPED`, `DELIVERED` ou
  `COMPLETED`, sem `deleted_at`, com `paid_at` dentro do período (R5).
- **Período** (R5, L7): `period` = `today`, `7d`, `month` (padrão, do dia 1 do mês até agora) ou `1y`, ou `from` e `to`
  (intervalo personalizado), no fuso de Brasília (`shared/utils/time-zone`).
- **Agrupamento** (R3, R4, L4): por `listings.card_id`; `unitsSold` = soma de `quantity`; `revenue` = soma de
  `items_amount`; `averagePrice` = `revenue / unitsSold`, em centavos; o selo é a condição com mais unidades (empate: a de
  maior `sort_order`).
- **Ordem** (R3, R8, L2): `sort=revenue` (padrão) ou `sort=units`; empate pelo nome da carta.
- **Limite** (R4, L5): 5 cartas.
- **Vazio** (R6, L3): `meta.hasSalesEver` diz se o vendedor já teve alguma venda que conta; sem nenhuma, "Nenhuma carta
  vendida ainda."; com vendas fora do período, "Não há dados suficientes para formar o ranking no período escolhido".

## Contrato da API

Convenções do ADR-011: `/api/v1`, `{ data, meta }`, JSON camelCase, dinheiro como string decimal, erros `{ error, message,
details? }`.

### `GET /api/v1/me/top-cards` — R1, R3–R6, R8

- **Acesso:** `authenticate` + `authorize('SELLER')`
- **Entrada (query):** `period` (`today` \| `7d` \| `month` \| `1y`, padrão `month`) ou `from` e `to` (ISO 8601, juntos);
  `sort` (`revenue` \| `units`, padrão `revenue`).
- **Sucesso:** `200`

  ```json
  { "data": [{ "position": 1, "unitsSold": 8, "averagePrice": "800.00", "revenue": "6400.00",
    "card": { "id": "uuid", "name": "Charizard VMAX Shiny", "number": "SV107", "frontImageUrl": "https://…",
      "album": { "title": "Destinos Brilhantes" } },
    "condition": { "name": "Mint" } }],
    "meta": { "limit": 5, "sort": "revenue", "hasSalesEver": true } }
  ```

- **Erros:** `400 VALIDATION_ERROR` (período, intervalo ou ordenação inválidos) — R5, R8; `401 UNAUTHORIZED`,
  `403 FORBIDDEN` — R1.

## Backend — `apps/cromocard-backend`

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `database/seeds/marketplace.seed.ts` · `data/marketplace.json` | `quantity` no pedido do seed; vendas da Elisa no mês (3 cartas com valores diferentes) e uma só no mês passado | R3, R5 |
| `src/domains/marketplace/seller-metrics/seller-metrics.validator.ts` | `topCardsQuerySchema` (período e `sort`) | R5, R8 |
| `seller-metrics.period.ts` (+ `.spec.ts`) | `resolveSellerPeriod`: presets e intervalo, padrão `month` | R5 |
| `seller-metrics.repository.ts` | vendas por carta e condição no período (`groupBy`), dados das cartas e `hasSalesEver` | R3, R4, R6 |
| `seller-metrics.service.ts` (+ `.spec.ts`) | condição do selo, preço médio, ordem, posição e limite | R3, R4, R6, R8 |
| `seller-metrics.controller.ts` · `.routes.ts` · `.swagger.ts` · `.module.ts` | rota `/me/top-cards` | R1 |
| `src/routes.ts` | registra o `sellerMetricsModule` | R1 |
| `tests/integration/marketplace/seller-top-cards.spec.ts` | integração do ranking | CA1–CA5, CA9, CA10 |

## Frontend — `apps/cromocard-frontend`

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `src/features/marketplace/seller-metrics/seller-metrics.{types,api,queries,labels}.ts` | ranking, ordenação e os dois textos do vazio | R3–R6, R8 |
| `components/TopCardsTable/` | bloco do frame `492-2007`: troféu, "Cartas mais vendidas", "As cartas que mais venderam no período.", "Ordenar por:" com "Volume Total (R$)" e "Unidades vendidas", colunas "CLASSIFICAÇÃO & CARTA", "CONDIÇÃO", "VENDAS REALIZADAS", "PREÇO MÉDIO" e "FATURAMENTO TOTAL"; vazio do frame `1112-9866`; carregando e erro | R2, R4, R6–R8 |
| `seller-account/pages/SellerOverviewPage/` | bloco no fim da página, com o período `month` (a CCD092 passa o período escolhido) | R2, R5 |
| `src/features/marketplace/index.ts` | exporta o `TopCardsTable` para a página da `seller-account` | R2 |

- **Componentes reaproveitados:** `DataTable`, `Select`, `LoadingState`, `ErrorState`, `ListingTag` (selo da condição).

## Testes

| Critério | O que o teste verifica | Onde |
|---|---|---|
| CA1 | Charizard, Messi e Suicune nessa ordem pelo faturamento, com "8 vendidas", R$ 800,00 e R$ 6.400,00 | `seller-metrics.service.spec.ts` · integração · `TopCardsTable.spec.tsx` |
| CA2 | outro vendedor, `CANCELED` e `AWAITING_PAYMENT` ficam fora | integração |
| CA3 | venda só no mês passado some com `month` e aparece com `1y` | `seller-metrics.period.spec.ts` · integração |
| CA4 | os dois textos do vazio pelo `hasSalesEver` | `TopCardsTable.spec.tsx` · integração |
| CA5 | `401` sem token; `403` para `CUSTOMER` e `ADMIN` | integração |
| CA6 | carregamento e erro com "Tentar de novo" | `TopCardsTable.spec.tsx` |
| CA9 | "Unidades vendidas" muda a ordem | `seller-metrics.service.spec.ts` · `TopCardsTable.spec.tsx` |
| CA10 | só 5 linhas; selo com a condição mais vendida | `seller-metrics.service.spec.ts` · integração |
| CA7, CA8 | print em 1280 px igual aos frames `492-2007` e `1112-9866`, sem quebra em 375/768/1024 px | validação no navegador (`/cromocard-desenvolver`, fases 6 e 7) |

## Decisões técnicas

- O ranking fica num domínio novo, `marketplace/seller-metrics`, que a CCD092 vai reaproveitar para o total de vendas e o
  gráfico, com o mesmo período.
- O período do vendedor tem preset `month` ("Este Mês", do dia 1 até agora), que o dashboard do admin não tem; por isso
  ele fica em `seller-metrics.period.ts`, reaproveitando só o `shared/utils/time-zone`, sem importar o domínio `admin`.

Nenhuma decisão de arquitetura nova: não há ADR a propor.

## Desvios na implementação

- O repository agrupa as vendas com `$queryRaw` (SQL parametrizado), e não com `groupBy`: o agrupamento por carta e por
  condição numa consulta só não cabe no `groupBy` do Prisma.
- O selo da condição é um estilo próprio do `TopCardsTable` (`.condition`), e não o `ListingTag`: o frame `492-2007`
  desenha o selo da tabela diferente do selo do anúncio.
