# CCD097 — Visualizar Indicadores Financeiros

- **Status:** Implementada (backend #41 e frontend #32, em 24/11/2026)
- **Fase:** Escopo Adicional
- **User story:** #601 `CCD097-Visualizar Indicadores Financeiros` · responsável Lucca Rocha · Sprint 06
- **Caso de uso:** [97-visualizar-indicadores-financeiros.md](../../docs/Casos-De-Uso/97-visualizar-indicadores-financeiros.md) · índice: [escopo-adicional.md](../../docs/Casos-De-Uso/escopo-adicional.md)
- **Atores:** Administrador · **Pré-condições:** autenticado com papel `ADMIN`
- **Data:** 2026-10-22 · **Autor:** Daniel Andrade
- **Aprovação:** 2026-10-22, Daniel Andrade (PO); reaprovada em 2026-11-12, depois da revisão do Figma do painel admin; reaprovada em 2026-11-24, Felipe Consulim (PO), sem `reviews` e sem a reputação (ADR-069)
- **Revisão:** 2026-11-29, a CCD110 altera R2, R3 e R7 com a liberação real do pagamento (L8) e faz a mudança no código; avisar o Lucca Rocha, dono do Dashboard

## Objetivo

> Como Administrador eu quero ver no Dashboard o valor em custódia, o valor liquidado no dia e o valor retido em garantia para acompanhar o dinheiro que passa pelo marketplace.

## Requisitos

| ID | Requisito | Tipo | Origem |
|---|---|---|---|
| R1 | Só `ADMIN`; `401` sem token, `403` para outro papel | Permissão | `97`, Pré-condições; ADR-005, item 4; ADR-011 |
| R2 | Valor em custódia: soma dos pagamentos `APPROVED` de pedidos `PAID`, `SHIPPED` ou `DELIVERED` ainda não liberados (revisto em 29/11/2026 pela CCD110, L8; antes, só `PAID` e `SHIPPED`) | Campo | `97`, FP 2; DBML `payments`, `orders`; spec CCD110, R24 |
| R3 | Valor liquidado no período e quantidade de pedidos liberados (`COMPLETED` com `released_at` no período; revisto em 29/11/2026 pela CCD110, L8; antes, `DELIVERED` no período); no filtro Hoje, "liquidado hoje" | Campo | `97`, FP 3 (L6); spec CCD110, R24 |
| R4 | Valor retido em garantia, sempre junto da custódia e do liquidado | Campo | `97`, FP 3 (L6) |
| R5 | Volume anunciado de cada vendedor na lista de vendedores (a reputação saiu em 22/11/2026 junto com `reviews`, ADR-069) | Campo | `97`, FP 4; DBML `listings` |
| R6 | Filtro de período (Hoje, 7 dias, 30 dias, 1 ano) | Campo | `97`, FP 5–6 |
| R7 | "Ver Livro Razão de Hoje": lista dos pagamentos recebidos e das liberações do dia (pedidos `COMPLETED`, na hora de `released_at`; revisto em 29/11/2026 pela CCD110, L8), com hora, pedido, comprador, vendedor, tipo (pagamento ou liberação) e valor, e os totais recebido, liberado e retido | Tela | `97`, FP 7–8 (L7); spec CCD110, R24 |
| R8 | Sem movimentação: indicadores em zero e a mensagem | Estado | `97`, FA 1–2 |
| R9 | População e preço médio de referência de cada carta na Gestão de Catálogo | Campo | EA-061-05; DBML `collection_cards`, `price_history` |
| R10 | Volume negociado e negociações ativas de cada grupo na Gestão de Comunidade | Campo | EA-062-03 (cálculo em L5) |
| R11 | Relatório "Volume Transacionado & Custódia" em Exportar Relatórios | Ação | EA-063-03 |

## Critérios de aceite

- **CA1** (R2) — **Dado** dois pagamentos aprovados de pedidos pagos, de R$ 100 e R$ 50, **quando** o admin abre o Dashboard, **então** a custódia mostra R$ 150,00.
- **CA2** (R3) — **Dado** um pedido concluído (pagamento liberado) hoje de R$ 80 e outro liberado há 10 dias de R$ 20, **quando** o admin seleciona Hoje, **então** "liquidado hoje" mostra R$ 80,00 e 1 pedido; no filtro de 30 dias, "liquidado no período" mostra R$ 100,00 e 2 pedidos.
- **CA3** (R7) — **Dado** um pagamento recebido e uma liberação hoje, **quando** o admin abre o livro razão, **então** vê as duas linhas com hora, pedido, comprador, vendedor, tipo e valor, e os totais do dia.
- **CA4** (R8) — **Dado** nenhuma movimentação no período, **quando** o admin filtra, **então** os indicadores mostram zero e a mensagem.
- **CA5** (R5) — **Dado** um vendedor com anúncios ativos, **quando** o admin vê a lista de vendedores, **então** vê o volume anunciado, sem coluna de reputação.
- **CA6** (R9) — **Dado** uma carta em 3 coleções e preços nos últimos 30 dias, **quando** o admin vê o catálogo, **então** vê a população 3 e o preço médio.
- **CA7** (R11) — **Dado** movimentação no período, **quando** o admin exporta o relatório de volume, **então** o CSV traz custódia e liquidado por dia.
- **CA8** (R1) — **Dado** um token de `CUSTOMER`, **quando** chama uma das rotas, **então** recebe `403`.

## Dados

| Tabela | Colunas usadas | Observação |
|---|---|---|
| `orders`, `payments` | status e valores | tabelas do DER, criadas nesta story (L2) |
| `listings` | preço, status | tabelas do DER, criadas nesta story (L2) |
| `price_history` | preço e data | tabela do DER, criada nesta story (L2) |
| `collection_cards` | quantidade | se ainda não existir, conta zero (L4) |

## Telas (Figma)

Conferidas em 11/11/2026, depois do ajuste do Figma à documentação. Links: `https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=<frame>`.

| Tela | Frame | Requisitos | Veredito |
|---|---|---|---|
| Dashboard geral (30 dias) | `208-1240` | R2–R5 | ✅ Bate |
| Dashboard - filtro de 7 dias | `247-2499` | R2–R4, R6 | ✅ Bate |
| Dashboard - filtro Hoje | `247-3539` | R2–R4, R6 | ✅ Bate |
| Dashboard - Livro Razão de Hoje | `795-2761` | R7 | ✅ Bate |
| Dashboard - filtro sem dados | `795-1704` | R8 | ✅ Bate |
| Validar Cadastro | `246-1201` | R5 | ⚠️ Divergente (ainda não revisado no Figma) |
| Catálogo | `208-2895` | R9 | ✅ Bate (revisado em 12/11/2026: população em unidades e preço médio de 30 dias, sem graduação PSA/BGS nem variação) |
| Exportar Relatórios, card "Volume Transacionado & Custódia" | `228-1236` | R11 | ✅ Bate (revisado em 12/11/2026) |
| Comunidade | `220-3524` | R10 | ✅ Bate (revisado em 12/11/2026: volume e "N negociações ativas" em todos os grupos) |

## Fora do escopo

- Compra, pedidos e pagamentos em si — fase Futuro Marketplace (CCD072 e seguintes).
- Leilões e chargebacks.
- "Smart Contract", "Auditoria automática 100% validada" e "Tempo real": efeito visual, retirados do Figma em 11/11/2026.

## Lacunas e decisões

| ID | Pergunta | Decisão | Onde foi registrada |
|---|---|---|---|
| L1 | Valor retido em garantia (proposta: pagamentos de pedidos `DELIVERED` há menos de 7 dias, o prazo de reclamação) | Pagamentos de pedidos `DELIVERED` há menos de 7 dias, o prazo de reclamação | `97`, FP 3 |
| L2 | As tabelas do marketplace não existem no banco (proposta: esta story cria `listings`, `orders`, `payments` e `price_history` copiadas do DBML, com dados do seed, só para leitura) | Esta story cria `listings`, `orders`, `payments` e `price_history` copiadas do DBML, com dados do seed, só para leitura; `reviews` saiu do DER em 22/11/2026 | ADR-054; ADR-069 |
| L3 | Reputação (proposta: média das notas recebidas em `reviews`, de 0 a 5) | Removida em 22/11/2026: sem tela de avaliação, `reviews` saiu do DER e a lista de vendedores fica sem reputação. Se o frame do BackOffice mostra a coluna, ela fica de fora (o BackOffice do Figma não é editado) | ADR-069; `97`, FP 4 |
| L4 | População e preço médio (proposta: população = soma das quantidades em coleções `OWNED` e `DUPLICATE`; preço médio = média de `price_history` nos últimos 30 dias) | População = soma das quantidades em coleções `OWNED` e `DUPLICATE`; preço médio = média de `price_history` com `source = SALE` nos últimos 30 dias, a base da CCD075 (revista em 23/11/2026 pela L2 da CCD030; antes, todo o `price_history`) | `escopo-adicional.md`, EA-061-05; spec da CCD030, L2 |
| L5 | Volume por grupo (proposta: soma dos anúncios ativos compartilhados no grupo, mensagens `LISTING`) | Soma dos anúncios ativos compartilhados no grupo, mensagens `LISTING` | `escopo-adicional.md`, EA-062-03 |
| L6 | O card mostra custódia, liquidado e garantia juntos? O que é "liquidado" fora do filtro Hoje? | Os três sempre juntos; "liquidado no período" (no filtro Hoje, "liquidado hoje"). Decisão do PO (Daniel, 11/11/2026), na revisão do Figma | `97`, FP 3 |
| L7 | Colunas do Livro Razão de Hoje | Hora, pedido, comprador, vendedor, tipo (pagamento ou liberação) e valor, mais os totais recebido, liberado e retido. Frame `795-2761`. Decisão do PO (Daniel, 11/11/2026), na revisão do Figma | `97`, FP 8 |
| L8 | A CCD110 libera o pagamento de verdade (`COMPLETED`, com `released_at`) e a custódia não contava os pedidos entregues ainda não liberados. Como ficam custódia, liquidado e Livro Razão? | Custódia = total dos `PAID`, `SHIPPED` e `DELIVERED` ainda não liberados; "Liquidado" e a entrada "Liberação" do Livro Razão = `COMPLETED` por `released_at`. A CCD110 ajusta as consultas de `src/domains/admin/finance/finance.repository.ts` num commit próprio. Decisão do Daniel, 29/11/2026, na CCD110 (L18). Avisar o Lucca Rocha, dono do Dashboard | `97`, FP 2, 3 e 8; R2, R3, R7; spec CCD110, R24 |
