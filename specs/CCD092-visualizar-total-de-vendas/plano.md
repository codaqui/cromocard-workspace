# Plano — CCD092 Visualizar Total de Vendas

- **Spec:** [spec.md](spec.md), aprovada em 2026-12-01
- **Repositórios:** backend · frontend (lidos do `origin/develop` dos dois apps, em 01/12/2026)
- **Data:** 2026-12-01 · **Autor:** Felipe Consulim (revisão do plano do Daniel, de 22/11/2026, com as decisões do PO)

## Solução

A Visão geral do vendedor (`/vendedor`, `SellerOverviewPage`) ganha o seletor de período (R8) e, abaixo dele, os cartões
"Total de Vendas" (com a variação), "Liberado no mês" e "Anúncios Ativos", o gráfico "Vendas e faturamento por dia" com a
faixa de destaques, e o ranking da CCD093, que passa a receber o período escolhido. Os números vêm de
`GET /api/v1/me/sales-summary`, no domínio `marketplace/seller-metrics` que a CCD093 criou, com o mesmo período (padrão
"Este Mês", pela data `paid_at`) e a mesma regra de venda (pedidos `PAID`, `SHIPPED`, `DELIVERED` e `COMPLETED`).

## Dependências

- **CCD093** (no `develop`): `seller-metrics.period.ts`, `seller-metrics.validator.ts`, `SOLD_ORDER_STATUSES` e o bloco
  `TopCardsTable`, que já aceita a prop `period`.
- **CCD076** (no `develop`): `ActiveListingsIndicator` e os totais de `GET /me/listings` (ativos, pausados, esgotados).
- **CCD108** (no `develop`): `SellerOverviewPage` e os avisos da conta Stripe, que mostram o vazio de quem não tem conta pronta.

## Dados

| Tabela | Já no `schema.prisma`? | Migration | Observação |
|---|---|---|---|
| `orders` | sim | — | `seller_id`, `status`, `quantity`, `items_amount`, `paid_at`, `released_at` (R3, R9, R11) |

Nenhuma tabela nem coluna nova.

## Regras

- **Vendas** (R3, L1): pedidos do vendedor com `status` em `SOLD_ORDER_STATUSES`, sem `deleted_at`, com `paid_at` no
  período. Total = soma de `items_amount`; vendas concluídas = número de pedidos; unidades = soma de `quantity`.
- **Variação** (R11): total do período contra o do período anterior de mesma duração; `null` sem venda no anterior.
- **Liberado** (R9): pedidos `COMPLETED` com `released_at` no período; **a liberar**: pedidos `PAID`, `SHIPPED` ou
  `DELIVERED` (pagos e ainda sem `released_at`), sem filtro de período.
- **Gráfico** (R5): um ponto por dia do período (fuso de Brasília), com faturamento e unidades; dias sem venda valem 0.
- **Destaques** (R11): melhor dia = o dia de maior faturamento no período (`null` sem venda); hoje = unidades e
  faturamento do dia corrente.
- **Vazio** (R6): `hasSalesEver` (o mesmo da CCD093) separa "nunca vendeu" de "sem venda no período"; o incentivo da
  conta pronta aparece quando não há venda no período.

## Contrato da API

Convenções do ADR-011: `/api/v1`, `{ data }`, JSON camelCase, dinheiro como string decimal, datas ISO.

### `GET /api/v1/me/sales-summary` — R1, R3, R5, R8, R9, R11

- **Acesso:** `authenticate` + `authorize('SELLER')`
- **Entrada (query):** `period` (`today` \| `7d` \| `month` \| `1y`, padrão `month`) ou `from` e `to` (ISO 8601).
- **Sucesso:** `200`

  ```json
  { "data": {
      "range": { "from": "2026-11-01T03:00:00.000Z", "to": "2026-12-01T15:00:00.000Z" },
      "sales": { "revenue": "600.00", "count": 3, "units": 4, "variationPercent": 20 },
      "payouts": { "released": "300.00", "pending": "200.00" },
      "daily": [{ "date": "2026-11-01", "revenue": "0.00", "units": 0 }],
      "highlights": { "bestDay": { "date": "2026-11-28", "revenue": "300.00", "units": 2 },
                      "today": { "revenue": "100.00", "units": 1 } },
      "hasSalesEver": true } }
  ```

- **Erros:** `400 VALIDATION_ERROR` (período ou intervalo inválidos) — R8; `401 UNAUTHORIZED`, `403 FORBIDDEN` — R1.

## Backend — `apps/cromocard-backend`

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `database/seeds/data/marketplace.json` | um pedido da Elisa liberado no mês e um pago ainda não liberado | R9 |
| `src/domains/marketplace/seller-metrics/seller-metrics.validator.ts` | `salesSummaryQuerySchema` (o período, sem `sort`) | R8 |
| `seller-metrics.repository.ts` | vendas por dia (`$queryRaw` agrupando `paid_at` no fuso de Brasília), soma do período anterior, liberado e a liberar | R3, R5, R9, R11 |
| `seller-sales.service.ts` (+ `.spec.ts`) | monta o resumo: total, variação, liberado, série diária com os dias vazios, melhor dia e hoje | R3–R6, R9, R11 |
| `seller-metrics.controller.ts` · `.routes.ts` · `.swagger.ts` · `seller-sales.module.ts` | rota `/me/sales-summary` | R1 |
| `src/routes.ts` | registra o `sellerSalesModule` | R1 |
| `tests/integration/marketplace/seller-sales-summary.spec.ts` | integração do resumo | CA1, CA2, CA5, CA11–CA13 |

## Frontend — `apps/cromocard-frontend`

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `src/components/PeriodFilter/` | prop `options` com as opções de cada tela e o rótulo do intervalo; o admin continua com as dele | R8 |
| `src/features/marketplace/seller-metrics/seller-metrics.{types,api,queries,labels}.ts` | resumo de vendas, opções do período ("Hoje", "Últimos 7 dias", "Este Mês", "1 Ano", "Personalizado") e o texto do incentivo | R3–R6, R8, R9, R11 |
| `components/SalesSummaryCards/` | cartões "Total de Vendas" (com a variação e "<n> vendas concluídas"), "Liberado no mês" ("A liberar: …") e o "Anúncios Ativos" do `ActiveListingsIndicator` no formato de cartão | R4, R9, R10 |
| `components/SalesChart/` | "Vendas e faturamento por dia", alternador "Faturamento (R$)" / "Unidades Vendidas", destaques "Melhor Dia do Mês" e "Vendas Realizadas Hoje", balão "Melhor dia" e o vazio com "Criar Novo Anúncio" | R5, R6, R11 |
| `components/SellerDashboard/` | seletor de período, cartões, gráfico e `TopCardsTable` com o mesmo período | R2, R8 |
| `seller-account/pages/SellerOverviewPage/` | troca o `ActiveListingsIndicator` e o `TopCardsTable` soltos pelo `SellerDashboard` | R2 |

- **Componentes reaproveitados:** `PeriodFilter`, `KpiCard`, `LoadingState`, `ErrorState`, `ActiveListingsIndicator`,
  `TopCardsTable` e o gráfico de área já usado no dashboard do admin (CCD096).

## Testes

| Critério | O que o teste verifica | Onde |
|---|---|---|
| CA1 | 3 vendas de R$ 100, R$ 200 e R$ 300 somam R$ 600 e "3 vendas concluídas"; outro vendedor fica fora | `seller-sales.service.spec.ts` · integração · `SalesSummaryCards.spec.tsx` |
| CA2 | `CANCELED` e `AWAITING_PAYMENT` ficam fora | integração |
| CA3, CA14 | vazio: sem conta pronta, os avisos da CCD108; com a conta pronta, o incentivo e "Criar Novo Anúncio" | `SalesChart.spec.tsx` |
| CA4 | o alternador troca faturamento e unidades | `SalesChart.spec.tsx` |
| CA5 | `401` sem token; `403` para `CUSTOMER` e `ADMIN` | integração |
| CA6 | carregamento e erro com "Tentar de novo" | `SellerDashboard.spec.tsx` |
| CA11 | trocar o período muda cartões, gráfico e ranking; "Este Mês" é o padrão | `SellerDashboard.spec.tsx` · integração |
| CA12 | liberado R$ 300 e a liberar R$ 200 | `seller-sales.service.spec.ts` · integração |
| CA13 | variação +20%, melhor dia e vendas de hoje | `seller-sales.service.spec.ts` · `SalesChart.spec.tsx` |
| CA7–CA10 | print em 1280 px igual aos frames `492-2007`, `1112-9866` e `1112-10347`, sem quebra em 375/768/1024 px | validação no navegador (`/cromocard-desenvolver`, fases 6 e 7) |

## Decisões técnicas

- O resumo fica num service próprio (`seller-sales.service.ts`), no mesmo domínio e com o mesmo período e a mesma regra de
  venda da CCD093, para o ranking e os cartões mostrarem o mesmo recorte.
- O `PeriodFilter` ganha a prop `options` em vez de um componente novo, para o admin e o vendedor usarem o mesmo controle.

Nenhuma decisão de arquitetura nova: não há ADR a propor.
