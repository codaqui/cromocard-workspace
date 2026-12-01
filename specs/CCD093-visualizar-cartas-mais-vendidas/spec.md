# CCD093 — Visualizar Cartas Mais Vendidas

- **Status:** Em implementação
- **Fase:** MVP (sem marca nas user stories do Painel Vendedor)
- **User story:** #352 `CCD093-Visualizar Cartas Mais Vendidas`
- **Caso de uso:** [93-visualizar-cartas-mais-vendidas.md](../../docs/Casos-De-Uso/93-visualizar-cartas-mais-vendidas.md)
- **Atores:** Vendedor · **Pré-condições:** autenticado como `SELLER`, no painel de métricas da conta (Visão geral do Painel do vendedor)
- **Data:** 2026-11-21 · **Autor:** Daniel Andrade
- **Aprovação:** Felipe Consulim (PO), em 30/11/2026

## Objetivo

> Como Vendedor preciso visualizar as cartas mais vendidas para identificar quais produtos possuem maior procura.

## Fidelidade ao Figma (obrigatória)

> ⚠️ **A tela implementada tem que ficar IGUAL ao Figma.** Os frames listados em **Telas (Figma)** são o contrato visual
> desta user story: não são referência, sugestão nem inspiração. Layout, ordem dos blocos, medidas, espaçamentos,
> alinhamentos, cores, tipografia (fonte, peso, tamanho e altura de linha), raios, bordas, sombras, ícones, imagens, textos
> (letra por letra) e estados (vazio, erro, carregando, hover, foco, desabilitado) seguem o frame. Medidas e cores saem do
> Figma, nunca "a olho".
>
> - Nada é inventado, trocado ou "melhorado" fora do frame. Diferença entre o Figma e a documentação vira lacuna em
>   **Lacunas e decisões** e é decidida antes do código (ADR-060). Até a decisão, vale a documentação.
> - O que o Figma não desenha (R marcado em "O que falta no Figma") segue o estilo da própria tela: os mesmos componentes,
>   tokens e espaçamentos.
> - A tela só está pronta quando o print dela em 1280 px, lado a lado com o print do frame, não mostra diferença. Em
>   celular (375 px), tablet (768 px) e laptop (1024 px), mantém o mesmo design adaptado, sem quebra, corte nem rolagem
>   horizontal.
> - A revisão (`/cromocard-revisor`) reprova o PR que não estiver igual ao Figma.

## Requisitos

| ID | Requisito | Tipo | Origem |
|---|---|---|---|
| R1 | Só `SELLER` vê o ranking, e só das próprias vendas: `401` sem token, `403` para outro papel | Permissão | `93`, Atores e Pré-condições; ADR-005, item 4; ADR-011 |
| R2 | O ranking "Cartas mais vendidas" é um bloco da Visão geral do Painel do vendedor | Tela | `93`, FP 1 (L1); Figma `492-2007` |
| R3 | O sistema agrupa por carta as vendas do vendedor no período (pedidos `PAID`, `SHIPPED`, `DELIVERED` e `COMPLETED`; `AWAITING_PAYMENT` e `CANCELED` ficam fora) e ordena pelo faturamento total, de maior para menor | Regra | `93`, FP 2 (L2, L6); DBML `orders`, `listings.card_id` |
| R4 | O ranking mostra as 5 primeiras cartas, cada uma com a posição, a miniatura, o nome e o número, a coleção, o selo da condição mais vendida, "<n> vendidas", o preço médio e o faturamento total | Tela | `93`, FP 3 (L4, L5) |
| R5 | O ranking respeita o período: a API recebe o período (padrão "Este Mês", pela data `paid_at`) e, até a CCD092 trazer o seletor, a tela mostra o mês atual | Regra | `93`, FP 2 (L7); `92`, L2 |
| R6 | Vazio: quem nunca vendeu vê "Nenhuma carta vendida ainda."; quem tem vendas, mas nenhuma no período, vê "Não há dados suficientes para formar o ranking no período escolhido" | Estado | `93`, FA 3–4 (L3) |
| R8 | "Ordenar por:" alterna entre "Volume Total (R$)" (padrão) e "Unidades vendidas", que ordena pelas unidades, de maior para menor | Ação | `93`, FA 1–2 (L2) |
| R7 | Cada tela desta user story fica igual ao seu frame do Figma (seção **Telas (Figma)**): layout, medidas, espaçamentos, cores, tipografia, ícones, imagens, textos e estados | Fidelidade | Figma (frames `492-2007`, `1112-9866`); ADR-060, itens 1 e 5; `CLAUDE.md`, Figma |

## Critérios de aceite

- **CA1** (R2–R4) — **Dado** um vendedor com 8 Charizard vendidos por R$ 6.400,00, 6 Messi por R$ 4.200,00 e 15 Suicune por R$ 3.600,00 no mês, **quando** abre a Visão geral, **então** "Cartas mais vendidas" lista Charizard, Messi e Suicune, nessa ordem, com "8 vendidas", o preço médio de R$ 800,00 e o faturamento de R$ 6.400,00 na primeira linha.
- **CA2** (R3) — **Dado** vendas de outro vendedor e pedidos `CANCELED` e `AWAITING_PAYMENT`, **quando** o vendedor abre o ranking, **então** nenhum deles entra na contagem.
- **CA3** (R5) — **Dado** vendas de Charizard pagas só no mês passado, **quando** a API recebe o período "Este Mês", **então** Charizard não aparece no ranking; com o período de 1 ano, aparece.
- **CA4** (R6) — **Dado** um vendedor com vendas só no mês passado, **quando** abre o ranking de "Este Mês", **então** vê "Não há dados suficientes para formar o ranking no período escolhido"; **dado** um vendedor que nunca vendeu, vê "Nenhuma carta vendida ainda.".
- **CA5** (R1) — **Dado** um visitante sem login, **quando** chama o ranking, **então** recebe `401`; **dado** um `CUSTOMER` ou `ADMIN`, recebe `403`.
- **CA6** (R4) — **Dado** o ranking carregando, **quando** a Visão geral abre, **então** a tabela mostra o carregamento; se a API falhar, mostra o erro com a opção de tentar de novo.
- **CA9** (R8) — **Dado** o ranking do CA1, **quando** o vendedor muda "Ordenar por:" para "Unidades vendidas", **então** a ordem passa a Suicune, Charizard e Messi.
- **CA10** (R4) — **Dado** um vendedor com 7 cartas diferentes vendidas no período, **quando** abre a Visão geral, **então** o ranking mostra só as 5 primeiras; **dado** um Charizard vendido 3 vezes como Mint e 1 como Near Mint, **então** a linha dele mostra o selo "Mint".
- **CA7** (R7) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é comparado lado a lado com o print do frame `492-2007` (bloco "Cartas mais vendidas"), **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA8** (R7) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é comparado lado a lado com o print do frame `1112-9866` (ranking vazio), **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.

## Dados

| Tabela | Colunas e enums usados | Observação |
|---|---|---|
| `orders` | `seller_id`, `listing_id`, `status` (`order_status`), `quantity`, `items_amount`, `paid_at` | só leitura; quais status contam, como na CCD092 (L1 de lá) |
| `listings` | `card_id`, `condition_id` | carta e condição da venda |
| `cards` | `name`, `number`, `album_id`, `front_image_url` | nome, número e miniatura |
| `albums` | `title` | subtítulo da carta (coleção) |
| `card_conditions` | `name` | coluna "Condição" (L4) |

## Telas (Figma)

| Tela | Frame | Requisitos | Veredito |
|---|---|---|---|
| Painel Vendedor (bloco "Cartas mais vendidas") | [492-2007](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=492-2007) | R2–R5, R8 | ⚠️ Decidido (30/11/2026): segue o frame, com até 5 linhas e "Unidades vendidas" no "Ordenar por:" |
| Painel Vendedor - ranking vazio (sem conta de recebimento) | [1112-9866](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1112-9866) | R6 | ✅ Bate para quem nunca vendeu; o vazio do período usa o texto do caso de uso (L3) |

- Bloco: "Cartas mais vendidas" com troféu, "As cartas que mais venderam no período.", "Ordenar por:" "Volume Total (R$)",
  colunas "CLASSIFICAÇÃO & CARTA", "CONDIÇÃO", "VENDAS REALIZADAS", "PREÇO MÉDIO" e "FATURAMENTO TOTAL"; cada linha tem a
  posição, a miniatura, o nome e o número da carta, a coleção, o selo de condição, "<n> vendidas", o preço médio e o
  faturamento. O frame mostra 3 linhas. Vazio: "Nenhuma carta vendida ainda." (o mesmo texto aparece em `1112-10347`).
- **Diferenças com o Figma** (decisão em Lacunas e decisões): o caso de uso fala em "relatório de 'Cartas Mais Vendidas'";
  o Figma é um bloco da Visão geral (L1). Ordem: o caso de uso ordena por maior saída (volume); o Figma ordena por "Volume
  Total (R$)", o faturamento (L2). Vazio: o caso de uso pede "Não há dados suficientes para formar o ranking no período
  escolhido"; o Figma mostra "Nenhuma carta vendida ainda." (L3).
- **Só no Figma** (faz sentido implementar? decisão em Lacunas e decisões): colunas "Condição", "Preço médio" e
  "Faturamento total" (L4); seletor "Ordenar por:" (L2); limite de 3 linhas (L5).
- **O que falta no Figma** (implementar mesmo assim, no estilo da tela): R6 o ranking vazio de um vendedor com conta pronta
  num período sem vendas.

## Fora do escopo

- Cartão "Total de Vendas", gráfico, filtro de período e demais métricas da Visão geral — CCD092 (o ranking usa o período
  escolhido lá).
- Avisos de conta de recebimento — CCD108.

## Lacunas e decisões

| ID | Pergunta | Decisão | Onde foi registrada |
|---|---|---|---|
| L1 | O ranking é um relatório próprio (`93`, FP 1) ou o bloco da Visão geral (Figma)? (proposta: o bloco da Visão geral; ajustar o FP 1) | Bloco da Visão geral, como no Figma; o FP 1 do caso de uso foi ajustado. Decisão do PO (Felipe, 30/11/2026) | `93`, FP 1; R2 |
| L2 | Ordem padrão: unidades vendidas (`93`, FP 2) ou "Volume Total (R$)" (Figma)? Que opções o "Ordenar por:" tem? (proposta: duas opções, "Unidades vendidas" e "Volume Total (R$)", começando por unidades, como no caso de uso) | "Ordenar por:" com "Volume Total (R$)" (padrão, como no frame) e "Unidades vendidas". Decisão do PO (Felipe, 30/11/2026) | `93`, FP 2 e FA 1–2; R3, R8 |
| L3 | Texto do vazio: "Não há dados suficientes para formar o ranking no período escolhido" (caso de uso) ou "Nenhuma carta vendida ainda." (Figma)? (proposta: o do caso de uso quando há vendas fora do período; o do Figma quando o vendedor nunca vendeu) | Os dois: "Nenhuma carta vendida ainda." para quem nunca vendeu e o texto do caso de uso para o período sem vendas. Decisão do PO (Felipe, 30/11/2026) | `93`, FA 3–4; R6 |
| L4 | Colunas "Condição", "Preço médio" e "Faturamento total" só existem no Figma, e a condição na linha faz o ranking agrupar por carta e condição. Faz sentido implementar? (proposta: sim; agrupar por carta, com a condição mais vendida no selo) | Sim, as três colunas; o ranking agrupa por carta, e o selo mostra a condição mais vendida dela. Decisão do PO (Felipe, 30/11/2026) | `93`, FP 3; R4 |
| L5 | Quantas cartas o ranking mostra? O frame mostra 3 (proposta: as 5 primeiras) | As 5 primeiras. Decisão do PO (Felipe, 30/11/2026) | `93`, FP 3; R4 |
| L6 | Quais pedidos contam como venda? (mesma pergunta da L1 da CCD092) | Pedidos pagos e não cancelados: `PAID`, `SHIPPED`, `DELIVERED` e `COMPLETED`, com o valor `items_amount`. Decisão do PO (Felipe, 30/11/2026) | `93`, FP 2; R3; CCD092, L1 |
| L7 | O filtro de período é da CCD092, ainda não feita. Como fazer a CCD093 agora? | A API recebe o período (padrão "Este Mês", pela data `paid_at`); a tela mostra o mês atual até a CCD092 trazer o seletor, que só passa o período ao bloco. Decisão do PO (Felipe, 30/11/2026) | `93`, FP 2; R5; CCD092, L2 |
