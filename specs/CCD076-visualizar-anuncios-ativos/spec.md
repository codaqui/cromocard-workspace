# CCD076 — Visualizar Anúncios Ativos

- **Status:** Em implementação
- **Fase:** MVP (era Futuro Marketplace; puxada para o MVP em 22/11/2026 com as telas já no Figma, ADR-069)
- **User story:** #1384 `CCD076 - Visualizar Anúncios Ativos` (criada em 22/11/2026)
- **Caso de uso:** [76-visualizar-anuncios-ativos.md](../../docs/Casos-De-Uso/76-visualizar-anuncios-ativos.md)
- **Atores:** Vendedor · **Pré-condições:** autenticado com o papel `SELLER`
- **Data:** 2026-11-21 · **Autor:** Daniel Andrade · **Revisão:** 2026-11-29, decisões do PO (L1, L2, L3, L5, L6)
- **Aprovação:** Felipe Consulim (PO), em 29/11/2026

## Objetivo

> Como Vendedor preciso visualizar meus anúncios ativos para acompanhar os itens que estão atualmente disponíveis para venda.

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

> **Fase MVP** desde 22/11/2026: as telas já estão no Figma, e o Daniel puxou a story para o MVP (ADR-069).
>
> **Divisão com a CCD085** (L3): esta story monta a tela "Meus Anúncios" (`675-1452`) e o `GET /me/listings`; os botões
> Editar, Pausar, Reativar, Repor estoque e Excluir de cada linha são da CCD085 a CCD088.

| ID | Requisito | Tipo | Origem |
|---|---|---|---|
| R1 | Só o vendedor vê a lista: `401` sem token e `403` para quem não é `SELLER` | Permissão | `76`, Pré-condições; ADR-005 (L1) |
| R2 | O vendedor abre "Meus Anúncios" pelo item "Meus anúncios" do grupo Vendedor do menu lateral, ou pelo indicador "Anúncios Ativos" da Visão geral do vendedor | Ação | `76`, FP 1 (L2) |
| R3 | O sistema busca os anúncios ativos do próprio vendedor: `listings` com `seller_id` = vendedor, `status = ACTIVE`, `available_quantity > 0` e `deleted_at` nulo | Regra | `76`, FP 4; Regras (L1, L5) |
| R4 | A lista mostra a carta (imagem, nome e coleção), a condição, o preço, o estoque e o status, dos mais recentes para os mais antigos, 20 por página, com "Mostrando N de T anúncios" e a paginação | Tela | `76`, FP 4 (L5, L6); ADR-011 |
| R5 | Sem anúncios ativos, a lista mostra "Não existem anúncios ativos no momento." | Mensagem | `76`, FA 1 |
| R6 | Cada tela desta user story fica igual ao seu frame do Figma (seção **Telas (Figma)**): layout, medidas, espaçamentos, cores, tipografia, ícones, imagens, textos e estados | Fidelidade | Figma (frames da seção Telas); ADR-060, itens 1 e 5; `CLAUDE.md`, Figma |
| R7 | Os cartões "Anúncios ativos", "Pausados" e "Esgotados" mostram o total do vendedor; o de ativos mostra também os criados nos últimos 7 dias ("+6 esta semana") | Tela | `76`, FP 2 (L6) |
| R8 | Abas "Todos", "Ativos", "Pausados" e "Esgotados", com o total no rótulo. Todos = ativos, pausados e esgotados; Pausado = `PAUSED`; Esgotado = `ACTIVE` com `available_quantity = 0` (calculado, sem enum novo). A aba "Ativos" é a desta story | Regra | `76`, FA 6–7; Regras (L3, L5) |
| R9 | A busca "Buscar por carta ou coleção..." filtra pelo nome da carta ou da coleção, sem diferenciar maiúsculas | Regra | `76`, FA 2–3 (L6) |
| R10 | A ordenação oferece "Mais recentes" (padrão), "Menor preço" e "Maior preço" | Regra | `76`, FA 4–5 (L6) |
| R11 | O indicador "Anúncios Ativos" da Visão geral do vendedor mostra o total de ativos ("86 cartas") e "<n> pausados • <n> esgotados", e leva a "Meus Anúncios" | Tela | `76`, FP 1 (L2) |

## Critérios de aceite

- **CA1** (R3, R4) — **Dado** um vendedor com 3 anúncios `ACTIVE` com estoque, 1 `ACTIVE` sem estoque, 1 `PAUSED` e 1 excluído, **quando** ele abre a aba "Ativos", **então** vê só os 3 ativos com estoque.
- **CA2** (R3) — **Dado** anúncios ativos de outros vendedores, **quando** o vendedor abre a aba, **então** eles não aparecem.
- **CA3** (R5) — **Dado** um vendedor sem anúncios ativos, **quando** abre a aba "Ativos", **então** vê "Não existem anúncios ativos no momento."
- **CA4** (R1) — **Dado** uma chamada sem token, **quando** pede a lista, **então** recebe `401`; **dado** um `CUSTOMER`, **então** recebe `403`.
- **CA5** (R4) — **Dado** a lista abrindo, **quando** a busca não respondeu ou falhou, **então** a tela mostra o carregamento ou um aviso de erro no estilo da tela, e não a mensagem de lista vazia.
- **CA6** (R6) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é comparado lado a lado com o print do frame `675-1452`, **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem, fora as diferenças aceitas em **Telas**; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA7** (R6, R11) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é comparado lado a lado com o print do frame `492-2007`, **então** o indicador "Anúncios Ativos" não tem diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA8** (R7, R8) — **Dado** um vendedor com 2 ativos (1 criado há 3 dias e 1 há 10 dias), 1 pausado e 1 esgotado, **quando** abre "Meus Anúncios", **então** os cartões mostram 2 (com "+1 esta semana"), 1 e 1, e as abas mostram "Todos (4)", "Ativos (2)", "Pausados (1)" e "Esgotados (1)".
- **CA9** (R9) — **Dado** a aba "Ativos" com "Charizard" e "Messi", **quando** o vendedor busca "chari", **então** só o Charizard aparece.
- **CA10** (R10) — **Dado** a aba "Ativos", **quando** o vendedor escolhe "Menor preço", **então** a lista vem do menor para o maior preço.
- **CA11** (R2, R11) — **Dado** a Visão geral do vendedor, **quando** ele seleciona o indicador "Anúncios Ativos" ou o item "Meus anúncios" do menu, **então** abre "Meus Anúncios", com o item do menu destacado.

## Dados

| Tabela | Colunas e enums usados | Observação |
|---|---|---|
| `listings` | `seller_id`, `card_id`, `condition_id`, `price`, `available_quantity`, `status` (`listing_status`: `ACTIVE`, `PAUSED`), `created_at`, `deleted_at` | "Esgotado" = `ACTIVE` com `available_quantity = 0`, calculado (L5) |
| `cards`, `albums`, `card_conditions` | `name`, `front_image_url`; `name` (coleção); `name` | linha da lista e busca (L6) |

## Telas (Figma)

| Tela | Frame | Requisitos | Veredito |
|---|---|---|---|
| Painel Vendedor — Meus Anúncios | [675-1452](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=675-1452) | R2–R10 | ⚠️ Com diferenças decididas (29/11/2026): sem a coluna "Visitas" (L5), sem "Exportar CSV", e os botões de ação das linhas ficam para a CCD085 (L3) |
| Painel Vendedor — Visão geral (indicador "Anúncios Ativos") | [492-2007](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=492-2007) | R2, R11 | ✅ Só o indicador "Anúncios Ativos" entra nesta story (L2) |

- Textos de `675-1452` (conferidos em 29/11/2026): selo "VENDEDOR • 86 ativos • 14 pausados", "Meus Anúncios", "Gerencie as cartas que você colocou à venda: edite, pause, reative ou exclua anúncios do marketplace.", "Exportar CSV", "+ Criar Novo Anúncio", cartões "ANÚNCIOS ATIVOS 86 +6 esta semana", "PAUSADOS 14 Fora do marketplace", "ESGOTADOS 3 Sem estoque", abas "Todos (103)", "Ativos (86)", "Pausados (14)", "Esgotados (3)", "Buscar por carta ou coleção...", "Mais recentes", colunas "CARTA", "CONDIÇÃO", "PREÇO", "ESTOQUE", "VISITAS", "STATUS", "AÇÕES", status "Ativo", "Pausado", "Esgotado", "Mostrando 4 de 103 anúncios". Em `492-2007`: "Anúncios Ativos", "86 cartas", "14 pausados • 3 esgotados".
- **Diferenças aceitas** (decididas em Lacunas e decisões): sem a coluna "Visitas" (L5); sem "Exportar CSV"; a coluna "AÇÕES" e seus botões entram com a CCD085 (L3); 20 anúncios por página, e não 4 (ADR-011).
- **O que falta no Figma** (implementar mesmo assim, no estilo da tela): R5 a lista vazia; carregando e erro (CA5).

## Fora do escopo

- Editar, pausar, reativar, repor estoque e excluir anúncio (botões da coluna "AÇÕES") — CCD085 a CCD088 (L3).
- "Exportar CSV" de Meus Anúncios — não está na documentação.
- Coluna "Visitas" — não há dado de visualizações no DER (L5).
- Demais indicadores da Visão geral (vendas, liberado, visualizações) — CCD092 e CCD093.
- Anúncios ativos no perfil público do vendedor — CCD080 (EA-080-01).

## Lacunas e decisões

| ID | Pergunta | Decisão | Onde foi registrada |
|---|---|---|---|
| L1 | De quem são os anúncios? A user story diz "meus anúncios ativos" (do próprio vendedor); a Finalidade do caso de uso fala em "cartas disponíveis para compra no marketplace" e o FP 3 em anúncios "relacionados ao cliente". O ator é Cliente, mas anunciar é do Vendedor | Seguir o Figma: os anúncios do próprio vendedor, só para `SELLER` (`403` para os demais); o ator passa a ser Vendedor. Decisão do PO (Felipe, 29/11/2026) | `76`, Finalidade, Atores e Pré-condições; `user-stories.md`; R1, R3 |
| L2 | Onde fica a lista? O Início do cliente (`1122-17812`) não tem seção "Anúncios Ativos"; o Figma tem a aba "Ativos" de "Meus Anúncios" (`675-1452`) e o indicador da Visão geral do vendedor (`492-2007`) | Item "Meus anúncios" no grupo Vendedor do menu lateral e o indicador "Anúncios Ativos" da Visão geral, que entra nesta story. Decisão do PO (Felipe, 29/11/2026) | `76`, FP 1; R2, R11 |
| L3 | A lista é a mesma tela de "Meus Anúncios" das CCD085–088? Se sim, a CCD076 vira só a aba "Ativos" e o cartão "Anúncios ativos" dela? | A CCD076 monta a tela "Meus Anúncios" inteira (cartões, abas, busca, ordenação, tabela e paginação) e o `GET /me/listings` com o contrato do plano da CCD085; os botões de ação das linhas ficam para a CCD085 a CCD088. Decisão do PO (Felipe, 29/11/2026) | `76`, FP 2 e FA 6–7; R7, R8; Fora do escopo; CCD085, L1 |
| L4 | Fase: Futuro Marketplace, mas o ADR-027 pôs "criar o anúncio" na fatia mínima do MVP e "Meus Anúncios" está desenhado. Puxar para o MVP? | Entra no MVP (decisão do Daniel em 22/11/2026) | ADR-069 |
| L5 | O que é "ativo": o anúncio `ACTIVE` com `available_quantity = 0` aparece no Figma como "Esgotado"; conta como ativo? Quais colunas a lista mostra? "Visitas" não tem coluna no DBML | Ativo = `ACTIVE` com `available_quantity > 0`; Esgotado = `ACTIVE` com 0, calculado, sem enum novo (como no Figma: 86 + 14 + 3 = 103). Colunas: Carta (imagem, nome e coleção), Condição, Preço, Estoque e Status; "Visitas" sai. Decisão do PO (Felipe, 29/11/2026) | `76`, FP 4 e Regras; R3, R4, R8; CCD085, L2 |
| L6 | Busca "Buscar por carta ou coleção...", ordenação "Mais recentes ▾", paginação e "+6 esta semana" (só no Figma). Faz sentido implementar nesta story? | Sim: busca por carta ou coleção, ordenação "Mais recentes", "Menor preço" e "Maior preço", paginação de 20 (ADR-011) e "+N esta semana" = ativos criados nos últimos 7 dias. "Exportar CSV" fica fora. Decisão do PO (Felipe, 29/11/2026) | `76`, FP 2 e FA 2–5; R4, R7, R9, R10 |
