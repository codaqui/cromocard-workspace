# CCD013 — Visualizar Cartas

- **Status:** Em implementação
- **Fase:** MVP
- **User story:** #119 `CCD013 -Visualizar Cartas`
- **Caso de uso:** [13-visualizar-cartas.md](../../docs/Casos-De-Uso/13-visualizar-cartas.md)
- **Atores:** Cliente · **Pré-condições:** autenticado e acessando os detalhes de um álbum da sua coleção
- **Data:** 2026-11-21 · **Autor:** Daniel Andrade
- **Aprovação:** Daniel Andrade, em 01/12/2026, com as decisões de Lucca Rocha; sem a validação do PO, por falta de tempo

## Objetivo

> Como Cliente preciso visualizar as cartas de um álbum para acompanhar os itens que fazem parte da coleção.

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
| R1 | Ver as cartas do álbum exige login: sem token, a API responde `401`; o `ADMIN` recebe `403` e vai ao BackOffice. O status de cada carta é o da coleção do próprio cliente, e álbum fora da coleção responde `404` | Permissão | `13`, Pré-condições e FA 6; ADR-005, item 4; ADR-011; ADR-043 (L1, L2) |
| R2 | O cliente seleciona um álbum da sua coleção e abre o detalhe dele | Ação | `13`, FP 1 (L2) |
| R3 | O detalhe busca as cartas do álbum selecionado: `cards` com o `album_id` do álbum, sem `deleted_at` e com `status = ACTIVE` (rascunhos, `DRAFT`, ficam fora) | Regra | `13`, FP 2; DBML `cards.status` |
| R4 | As cartas aparecem em grade, o padrão, ou em lista, com as mesmas informações; a lista segue o estilo da tela até ter frame | Tela | `13`, FP 3, FA 2 e FA 3 (L5) |
| R5 | Cada carta mostra o seu status na coleção do cliente com os rótulos do frame: "NO ÁLBUM" (`OWNED`), "<n> REPETIDAS" (`DUPLICATE`, com <n> = `quantity − 1`; "1 REPETIDA" no singular) e "FALTANDO" (`MISSING`); carta nunca marcada aparece "FALTANDO" com "Qtd: 0", sem gravar nada | Tela | `13`, FP 2 e FP 4; DBML `collection_card_status` (L3, L4, L14) |
| R6 | Álbum sem cartas mapeadas mostra, no lugar da grade, o estado vazio no estilo de `1160-29088` com a mensagem "Nenhuma carta cadastrada para este álbum ainda" | Estado | `13`, FA 1 (L6) |
| R7 | Enquanto as cartas carregam, a tela mostra o estado de carregando; se a API falha, mostra o estado de erro com a mensagem da API | Estado | ADR-041, Erros e Consequências (`LoadingState`, `ErrorState`) |
| R8 | Cada tela desta user story fica igual ao seu frame do Figma (seção **Telas (Figma)**): layout, medidas, espaçamentos, cores, tipografia, ícones, imagens, textos e estados | Fidelidade | Figma (frames da seção Telas: `1160-23696`); ADR-060, itens 1 e 5; `CLAUDE.md`, Figma |
| R9 | Cada carta mostra a imagem, o número (`cards.number`), o nome, o subtítulo (`cards.description`), a variante (a primeira de `cards.variants`) e o "Preço médio" (média de `price_history` com `source = SALE` nos últimos 30 dias; sem preço, "—") | Tela | `13`, FP 4; EA-061-05 (L7) |
| R10 | As abas "Todas", "Possuo", "Faltantes" e "Repetidas" filtram pelo status e mostram a contagem; as cartas vêm pelo número, 24 por vez, com "Carregar mais" e "Exibindo <n> de <total> itens" | Ação | `13`, FP 3, FA 4 e FA 5 (L8) |
| R11 | O cabeçalho mostra a capa, o título, a editora, a categoria e o total de cartas do álbum, e o seletor "COLEÇÃO:" troca entre os álbuns da coleção do cliente; os selos do Figma não entram | Tela | `13`, FP 3 (L9) |
| R12 | O bloco "Dica: marque cada carta do álbum" aparece como no frame, e "Comprar Faltantes" usa `underConstructionRoute` até existir a busca do marketplace (CCD078) | Tela | `13`, FP 5; Figma `1160-23696` (L10) |
| R13 | O "+ Adicionar carta" do cabeçalho abre o modal "Adicionar carta" (`AddCardModal`, da CCD021) com o álbum do detalhe, e a busca procura só nas cartas desse álbum; o "Adicionar" de cada resultado é da CCD022 | Ação | `21`, Pré-condições; CCD021 L10 (L11) |

## Critérios de aceite

- **CA1** (R2, R3, R4, R5) — **Dado** o álbum "Copa do Mundo 2026" na coleção do cliente, com 54 cartas publicadas, **quando** ele seleciona "Abrir álbum", **então** vê as cartas do álbum em grade, cada uma com o seu status na coleção dele.
- **CA2** (R3) — **Dado** um álbum com uma carta em rascunho (`DRAFT`) e uma carta excluída, **quando** o cliente abre o álbum, **então** nenhuma das duas aparece.
- **CA3** (R4) — **Dado** as cartas em grade, **quando** o cliente seleciona o ícone de lista, **então** as mesmas cartas aparecem em lista, com o status de cada uma.
- **CA4** (R5) — **Dado** uma carta marcada como repetida pelo cliente e não marcada por outro cliente, **quando** cada um abre o álbum, **então** o primeiro vê a carta como repetida e o segundo não.
- **CA5** (R6) — **Dado** um álbum sem cartas, **quando** o cliente o abre, **então** vê "Nenhuma carta cadastrada para este álbum ainda".
- **CA6** (R1) — **Dado** um visitante sem login, **quando** chama a API das cartas do álbum com status da coleção, **então** recebe `401`.
- **CA7** (R7) — **Dado** a API fora do ar, **quando** o cliente abre o álbum, **então** vê o estado de erro com a mensagem da API, e enquanto a resposta não chega vê o estado de carregando.
- **CA8** (R8) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é comparado lado a lado com o print do frame `1160-23696`, **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA9** (R1) — **Dado** um álbum do catálogo que não está na coleção do cliente, **quando** ele abre `/albuns/<id>`, **então** a API responde `404` e a tela informa que o álbum não foi encontrado.
- **CA10** (R5, R10) — **Dado** um álbum de 54 cartas em que o cliente marcou 44, **quando** ele abre a aba "Faltantes", **então** vê as 10 cartas restantes com "FALTANDO" e "Qtd: 0", e a aba mostra "Faltantes (10)".
- **CA11** (R10) — **Dado** um álbum com 54 cartas, **quando** o cliente abre o detalhe, **então** vê as 24 primeiras pelo número e "Exibindo 24 de 54 itens"; **quando** seleciona "Carregar mais", **então** passa a ver 48.
- **CA12** (R11) — **Dado** um cliente com dois álbuns na coleção, **quando** troca o álbum no seletor "COLEÇÃO:", **então** a tela passa a mostrar as cartas do outro álbum.
- **CA13** (R13) — **Dado** o detalhe do álbum "Copa do Mundo 2026" aberto, **quando** o cliente seleciona "+ Adicionar carta", **então** o modal "Adicionar carta" abre e a busca procura só nas cartas desse álbum.

## Dados

| Tabela | Colunas e enums usados | Observação |
|---|---|---|
| `collections` | `user_id`, `deleted_at` | a coleção do cliente logado (R1) |
| `user_albums` | `collection_id`, `album_id`, `deleted_at` | o álbum está na coleção (L2) |
| `albums` | `title`, `publisher`, `cover_url`, `total_cards`, `category_id`, `deleted_at` | cabeçalho (L9) |
| `categories` | `name`, `deleted_at` | a categoria do álbum no cabeçalho (L9) |
| `cards` | `album_id`, `number`, `name`, `description`, `variants`, `front_image_url`, `status` (`card_status`: `ACTIVE`), `deleted_at` | único por (`album_id`, `number`); `status` default `ACTIVE` |
| `collection_cards` | `collection_id`, `card_id`, `status` (`OWNED`, `MISSING`, `DUPLICATE`), `quantity`, `deleted_at` | único por (`collection_id`, `card_id`) |
| `price_history` | `card_id`, `price`, `reference_date`, `source` (`SALE`) | preço médio dos últimos 30 dias (L7; EA-061-05) |

## Telas (Figma)

| Tela | Frame | Requisitos | Veredito |
|---|---|---|---|
| Álbuns - detalhe do álbum | [1160-23696](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1160-23696) | R2–R5, R8–R13 | ✅ Bate, com as decisões de 30/11 e 01/12/2026: sem os selos do cabeçalho (L9), com a lista e o vazio no estilo da tela até terem frame (L5, L6), "Comprar Faltantes" em construção (L10), os controles de outras stories sem ação (L12) e sem a barra de progresso e os indicadores até a CCD019 (L13). Revisto em 01/12/2026 pelo Playwright: o frame tem 1280 × 2343 px |

- **Diferenças com o Figma** (decisão em Lacunas e decisões):
  - Detalhe do álbum — os selos de status são "NO ÁLBUM", "<n> REPETIDAS" e "FALTANDO"; o caso de uso chama os status de Possuo, Faltante e Repetida, e o Início (`1122-17812`) usa "Possuo", "Repetida (x2)" e "Faltante" (L3).
  - Detalhe do álbum — só a grade está desenhada; o ícone de lista existe, mas a lista não tem frame (L5).
  - Detalhe do álbum — "Possuo", "Falta" e "Repetida", "Qtd:" com "−" e "+", a lixeira, "Compartilhar progresso", "⋯", a busca, "Nº (#01 a #54)", "Todas as seleções", "Todos os idiomas", "Raridades" e o texto "Clique nos marcadores…" aparecem como no frame, sem ação, até a story dona (L12); "Ver Detalhes" leva ao perfil da carta (L17).
  - Detalhe do álbum — a barra "Progresso do Álbum" e os indicadores "NO ÁLBUM", "FALTANTES", "REPETIDAS" e "VALOR ESTIMADO" não aparecem até a CCD019 e o EA-007-01 (L13).
  - Detalhe do álbum — o selo de variante usa o mesmo estilo em todas as cartas; o Figma destaca "HOLO PRIZM" e "PRIZM OURO 1/10" com outras cores e ícones (L15).
- **Só no Figma** (faz sentido implementar? decisão em Lacunas e decisões):
  - Detalhe do álbum — no cartão: número ("#01"), selo de variante ("BASE FOIL", "HOLO PRIZM", "REFRACTOR SILVERY", "PRIZM OURO 1/10"), "Preço médio:" com o valor e o subtítulo ("Bélgica • Goleiro (GK)") (L7).
  - Detalhe do álbum — abas "Todas", "Possuo", "Faltantes" e "Repetidas" com contagem, "Ordenar por: Número (#01 a #54)" e "Exibindo <n> de <total> itens" (L8).
  - Detalhe do álbum — cabeçalho: caminho "Início / Álbuns / <álbum>", seletor "COLEÇÃO:", selos "PANINI PRIZM 2026", "LICENCIADO FIFA" e "OFICIAL", e "Panini • Futebol • 54 cartas catalogadas" (L9).
  - Detalhe do álbum — bloco "Dica: marque cada carta do álbum" com "Comprar Faltantes" (L10).
  - Detalhe do álbum — filtro "Todas as seleções", sem caso de uso (L16).
- **O que falta no Figma** (implementar mesmo assim, no estilo da tela):
  - R4 exibição em lista (L5).
  - R6 álbum sem cartas (L6).
  - R7 estados de carregando e de erro.

## Fora do escopo

- Marcar Possuo, Falta ou Repetida — CCD014, CCD015 e CCD016 (spec CCD014).
- "Qtd:" com "−" e "+" — CCD017 e CCD018; ícone de lixeira do cartão — CCD018 (L2 da CCD018).
- Barra "Progresso do Álbum" e os indicadores "NO ÁLBUM", "FALTANTES", "REPETIDAS" e "VALOR ESTIMADO" — CCD019 e EA-007-01.
- "Compartilhar progresso" — CCD020; o "Adicionar" de cada resultado do modal "Adicionar carta" — CCD022 (L11); menu "⋯" ("Resetar progresso", "Remover da minha coleção") — CCD035 e CCD011.
- "Ver Detalhes" — CCD030 e CCD031; aqui ele só leva ao perfil da carta, que já existe (L17).
- "Buscar carta pelo nome ou número" e "Nº (#01 a #54)" — CCD024 e CCD025; "Todos os idiomas" — CCD029; "Raridades" — CCD028; "Todas as seleções" — sem caso de uso (L16).
- Os controles acima aparecem como no frame, sem ação, até a story dona (L12).

## Lacunas e decisões

| ID | Pergunta | Decisão | Onde foi registrada |
|---|---|---|---|
| L1 | O `ADMIN` acessa o detalhe do álbum do Painel Cliente? (proposta: não, como na CCD007, L1) | Não: `CUSTOMER` e `SELLER` acessam; o `ADMIN` recebe `403` e o frontend o leva ao BackOffice, como na CCD007 (L1) e no ADR-043. Lucca Rocha, 30/11/2026 | R1 |
| L2 | O detalhe vale só para álbum da coleção do cliente ou para qualquer álbum do catálogo? (proposta: só da coleção; álbum fora dela responde `404` e o catálogo usa a página pública do álbum, EA-002-01) | Só álbum da coleção do cliente; fora dela, a API responde `404` e o catálogo usa a página pública do álbum (EA-002-01). Lucca Rocha, 30/11/2026 | `13`, Pré-condições, FP 1 e FA 6; R1, R2 |
| L3 | Rótulos dos status: o caso de uso diz Possuo, Faltante e Repetida; o detalhe mostra "NO ÁLBUM", "<n> REPETIDAS" e "FALTANDO"; o Início mostra "Possuo", "Repetida (x2)" e "Faltante". Qual vale? (proposta: os do Figma em cada tela) | Os do Figma em cada tela: no detalhe, "NO ÁLBUM", "<n> REPETIDAS" e "FALTANDO"; no Início (CCD007), "Possuo", "Repetida (xN)" e "Faltante". Lucca Rocha, 30/11/2026 | `13`, FP 4; R5 |
| L4 | Carta do álbum que o cliente nunca marcou (sem linha em `collection_cards`): aparece como faltante? (proposta: sim, "FALTANDO" com "Qtd: 0", sem gravar nada até o cliente marcar) | Sim: aparece "FALTANDO" com "Qtd: 0", sem gravar nada até o cliente marcar. Lucca Rocha, 30/11/2026 | `13`, FP 2; R5 |
| L5 | Falta o desenho da exibição em lista (o caso de uso pede lista ou grade; o Figma tem os dois ícones e só desenha a grade). (proposta: o Gabriel desenha a lista; a grade é o padrão) | A grade é o padrão; a lista é feita no estilo da tela até o Gabriel desenhar o frame. Lucca Rocha, 30/11/2026 | `13`, FA 2 e FA 3; R4 |
| L6 | Falta o desenho do álbum sem cartas. (proposta: o estado vazio no lugar da grade, no estilo de "Álbuns - sem álbuns", com o texto do FA 1) | O estado vazio no lugar da grade, no estilo de "Álbuns - sem álbuns" (`1160-29088`), com o texto do FA 1. Lucca Rocha, 30/11/2026 | `13`, FA 1; R6 |
| L7 | Os campos do cartão do Figma não estão no caso de uso. Fazem sentido? De onde vêm? (proposta: sim; número = `cards.number`, variante = primeira de `cards.variants`, subtítulo = `cards.description`, preço médio = média de `price_history` nos últimos 30 dias, como no EA-061-05) | Sim: número = `cards.number`, variante = primeira de `cards.variants`, subtítulo = `cards.description`, preço médio = média de `price_history` nos últimos 30 dias (EA-061-05). Lucca Rocha, 30/11/2026 | `13`, FP 4; R9 |
| L8 | Abas por status com contagem, ordenação e "Exibindo <n> de <total> itens" só existem no Figma. Fazem sentido? Há paginação? (proposta: sim; abas filtram pelo status; ordem por número; 24 cartas por página com "Carregar mais") | Sim: as abas filtram pelo status, com contagem; a ordem é pelo número; 24 cartas por vez com "Carregar mais" e "Exibindo <n> de <total> itens". Lucca Rocha, 30/11/2026 | `13`, FP 3, FA 4 e FA 5; R10 |
| L9 | O cabeçalho do Figma (seletor "COLEÇÃO:" para trocar de álbum, selos e "Panini • Futebol • 54 cartas catalogadas") não está no caso de uso, e o DBML não tem coluna para os selos. O que entra? (proposta: capa, título, editora, categoria e total de cartas; o seletor lista os álbuns da coleção; os selos saem do Figma) | Capa, título, editora, categoria e total de cartas; o seletor "COLEÇÃO:" lista os álbuns da coleção; os selos saem do Figma. Lucca Rocha, 30/11/2026 | `13`, FP 3; R11; Telas |
| L10 | O bloco "Dica: marque cada carta do álbum" com "Comprar Faltantes" só existe no Figma. Faz sentido? O que "Comprar Faltantes" abre? (proposta: sim; abre o marketplace filtrado pelas cartas faltantes do álbum, CCD078) | A dica aparece como no frame; "Comprar Faltantes" usa `underConstructionRoute` até existir a busca do marketplace (CCD078). Lucca Rocha, 30/11/2026 | `13`, FP 5; R12; Telas |
| L11 | O "+ Adicionar carta" do cabeçalho faz o quê nesta story? O Fora do escopo dizia CCD022, e a CCD021 entregou o modal "Adicionar carta" | Abre o `AddCardModal` (`src/features/collection/card-search/components/AddCardModal/`) com o `albumId` do detalhe; o "Adicionar" de cada resultado é da CCD022. Felipe Consulim (PO), 30/11/2026, na L10 da CCD021 | `21`, Pré-condições; R13, CA13; Fora do escopo |
| L12 | Como aparecem no detalhe os controles do frame que são de outras stories ("Possuo", "Falta" e "Repetida", "Qtd:" com "−" e "+", a lixeira, "Compartilhar progresso", "⋯", a busca e os filtros, e o texto "Clique nos marcadores…")? | Aparecem como no frame e sem ação (desabilitados) até a story dona, que liga a ação: CCD014, CCD017, CCD018, CCD020, CCD035/CCD011, CCD024, CCD025, CCD028 e CCD029. Os marcadores mostram o status da carta e o "Qtd:" mostra a quantidade (R5). Daniel Andrade, 01/12/2026 | Telas; Fora do escopo |
| L13 | A barra "Progresso do Álbum" e os indicadores "NO ÁLBUM", "FALTANTES", "REPETIDAS" e "VALOR ESTIMADO" são da CCD019 e do EA-007-01 (Fora do escopo). Como fica o espaço deles nesta story? | O bloco não aparece até a CCD019 e o EA-007-01, sem os números fixos do Figma; a CCD019 encaixa o `AlbumProgress` entre o cabeçalho e a barra de filtros. Proposta de Daniel Andrade, 01/12/2026, aguardando o PO | Telas |
| L14 | O selo "<n> REPETIDAS" usa `quantity − 1` (no Figma, "Qtd: 3" com "2 REPETIDAS"). Com uma cópia a mais (`quantity = 2`, o caso mais comum), o texto fica "1 REPETIDAS"? | "1 REPETIDA", no singular; de 2 em diante, "<n> REPETIDAS". Proposta de Daniel Andrade, 01/12/2026, aguardando o PO | R5 |
| L15 | O Figma pinta os selos de variante de jeitos diferentes ("HOLO PRIZM" em azul com ícone, "PRIZM OURO 1/10" em dourado com estrela, os outros em cinza), mas nenhum dado diz qual variante leva qual destaque. Como mostrar? | O mesmo estilo neutro (o de "BASE FOIL") em todas as variantes, até haver uma regra. Proposta de Daniel Andrade, 01/12/2026, aguardando o PO | Telas |
| L16 | O filtro "Todas as seleções" do frame não tem caso de uso nem aparece no Fora do escopo. Faz sentido? | Aparece sem ação, como os outros filtros (L12), até o PO decidir se entra (por exemplo, como filtro por seleção ou equipe) e em qual story. Proposta de Daniel Andrade, 01/12/2026, aguardando o PO | Telas; Fora do escopo |
| L17 | Para onde leva o "Ver Detalhes" do cartão? O Fora do escopo o atribui à CCD030 e à CCD031, e o perfil da carta da CCD030 (`/cartas/:id`) já está no `develop`. | Leva ao perfil da carta (`/cartas/:id`, CCD030), que já existe, em vez de ficar sem ação como os outros controles (L12). Proposta de Daniel Andrade, 01/12/2026, aguardando o PO | Telas; Fora do escopo |
