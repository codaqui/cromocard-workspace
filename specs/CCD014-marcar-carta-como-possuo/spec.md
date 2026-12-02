# CCD014 — Marcar Carta como Possuo

- **Status:** Em implementação
- **Fase:** MVP
- **User story:** #120 `CCD014 -Marcar Carta como Possuo`
- **Agrupa:** CCD015 Marcar Carta como Faltante (#121 `CCD015 -Marcar Carta como Faltante`), CCD016 Marcar Carta Repetida (#122 `CCD016 -Marcar Carta Repetida`)
- **Caso de uso:** [14-marcar-carta-como-possuo.md](../../docs/Casos-De-Uso/14-marcar-carta-como-possuo.md) · [15-marcar-carta-como-faltante.md](../../docs/Casos-De-Uso/15-marcar-carta-como-faltante.md) · [16-marcar-carta-repetida.md](../../docs/Casos-De-Uso/16-marcar-carta-repetida.md)
- **Atores:** Cliente · **Pré-condições:** autenticado e na tela de cartas de um álbum da sua coleção (CCD014, CCD015); para Repetida, possuir pelo menos uma unidade da carta (CCD016)
- **Data:** 2026-11-21 · **Autor:** Daniel Andrade
- **Aprovação:** Daniel Andrade, em 01/12/2026, com as decisões de Lucca Rocha; sem a validação do PO, por falta de tempo

## Objetivo

> Como Cliente preciso marcar uma carta como possuo para registrar que o item faz parte da minha coleção.
>
> Como Cliente preciso marcar uma carta como faltante para identificar quais itens ainda preciso adquirir.
>
> Como Cliente preciso marcar uma carta como repetida para identificar os itens duplicados da minha coleção.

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
| R1 | Marcar exige login e só altera a coleção do próprio cliente: sem token, a API responde `401`; o `ADMIN` recebe `403`; carta de álbum fora da coleção do cliente, ou avulsa, responde `404` | Permissão | `14`, `15` e `16`, Pré-condições; `14`, FA 3; ADR-005, item 4; ADR-011 (L1, L11) |
| R2 | Cada carta da tela de cartas do álbum tem os marcadores "Possuo", "Falta" e "Repetida" e o selo do status: "NO ÁLBUM", "<n> REPETIDAS" ou "FALTANDO" | Ação | `14`, FP 1; `15`, FP 1 e FP 3; `16`, FP 1 e FP 3 (L2) |
| R3 | "Possuo": a API valida a alteração e grava o status `OWNED` com `quantity` 1 na coleção do cliente (`collection_cards`; a linha excluída antes é restaurada, sem criar outra), inclusive quando a carta estava repetida | Regra | `14`, FP 2–3; DBML `collection_cards`; ADR-015, item 7 (L4, L6) |
| R4 | "Falta": a API grava o status `MISSING` e zera a quantidade, sem pedir confirmação, inclusive numa carta repetida | Regra | `15`, FP 2 (L7) |
| R5 | O marcador "Falta" fica desabilitado quando a carta já está como faltante; carta nunca marcada (sem linha em `collection_cards`) conta como faltante na tela e nas contagens, e a linha só nasce na primeira marcação | Estado | `15`, FA 1 (L3) |
| R6 | "Repetida" só vale para carta que o cliente possui: a API valida se o status atual permite a ação | Regra | `16`, Pré-condições e FP 2 |
| R7 | "Repetida" leva a carta possuída a `DUPLICATE` com `quantity` 2 e mostra o selo "<n> REPETIDAS", com repetidas = `quantity` − 1 | Regra | `16`, FP 3 (L4, L5) |
| R8 | "Repetida" numa carta faltante converte o status para Possuo antes de contar a repetição | Regra | `16`, FA 1–2 |
| R9 | Depois de cada marcação, o progresso exibido do álbum acompanha a marcação, calculado na hora: cartas com `OWNED` ou `DUPLICATE` do álbum, cada uma uma vez, dividido pelo total de cartas do álbum; a API não grava `user_albums.progress_percentage` | Regra | `14`, FP 4; `15`, FP 3; `19`, FP 2 (L8, L12) |
| R10 | A carta e o progresso do álbum mudam na tela na mesma hora, sem esperar a resposta da API (atualização otimista) | Tela | `14`, FP 5; `15`, FP 3; `16`, FP 3 (L9) |
| R11 | Se a marcação falha, a carta volta ao status anterior e o aviso mostra "Não foi possível salvar. Verifique a conexão e tente novamente." | Mensagem | `14`, FA 1 (L9) |
| R12 | Carta marcada na coleção de algum cliente passa a contar como "usada em coleções" e não pode ser excluída no catálogo (a trava da `CardUsage` que a CCD061 deixou pendente foi ligada pela CCD007, que cria `collection_cards`; esta story garante que a marcação a aciona) | Regra | `61`, FA 5; CCD061, L2; CCD007, `plano.md` (Decisões técnicas) |
| R13 | Cada tela desta user story fica igual ao seu frame do Figma (seção **Telas (Figma)**): layout, medidas, espaçamentos, cores, tipografia, ícones, imagens, textos e estados | Fidelidade | Figma (frames da seção Telas: `1160-23696`); ADR-060, itens 1 e 5; `CLAUDE.md`, Figma |
| R14 | O marcador "Possuo" fica desabilitado quando a carta já está como possuída | Estado | `14`, FA 2 (L6) |
| R15 | O marcador "Repetida" fica selecionado e desabilitado quando a carta já está repetida; mais unidades entram pelo controle de quantidade da CCD017 | Estado | `16`, FA 3 (L5) |
| R16 | A marcação acontece só no detalhe do álbum; o Início (CCD007) só mostra o status | Tela | `14` e `15`, Pré-condições (L10) |

## Critérios de aceite

- **CA1** (R2, R3, R9, R10) — **Dado** um álbum de 54 cartas com 43 possuídas e a carta #09 faltante, **quando** o cliente marca "Possuo" na #09, **então** a API grava `OWNED` para a carta, `progress_percentage` passa a 81,48 e a carta e a barra de progresso mudam na tela.
- **CA2** (R3) — **Dado** uma carta cuja marcação foi excluída (álbum removido e adicionado de novo), **quando** o cliente marca "Possuo", **então** a linha antiga de `collection_cards` é restaurada com `OWNED`, sem criar outra.
- **CA3** (R4, R9, R10) — **Dado** uma carta possuída com quantidade 1, **quando** o cliente marca "Falta", **então** a API grava `MISSING` com quantidade 0, o progresso do álbum cai e a carta muda na tela.
- **CA4** (R5) — **Dado** uma carta faltante, **quando** o cliente olha as opções dela, **então** o marcador "Falta" está desabilitado.
- **CA5** (R6, R7, R10) — **Dado** uma carta possuída, **quando** o cliente marca "Repetida", **então** a carta passa a `DUPLICATE` com 2 unidades e o selo muda para "1 REPETIDAS".
- **CA6** (R8, R9) — **Dado** uma carta faltante, **quando** o cliente marca "Repetida", **então** a carta passa a possuída antes de contar a repetição, fica como repetida e o progresso do álbum sobe.
- **CA7** (R11) — **Dado** a conexão com a API caída, **quando** o cliente marca "Possuo", **então** a carta volta ao status anterior e o aviso mostra "Não foi possível salvar. Verifique a conexão e tente novamente.".
- **CA8** (R1) — **Dado** um visitante sem login, **quando** chama a API de marcação, **então** recebe `401`; **dado** dois clientes, **quando** o primeiro marca uma carta, **então** a coleção do segundo não muda.
- **CA9** (R12) — **Dado** uma carta marcada como possuo por um cliente, **quando** o admin tenta excluí-la na Gestão de Catálogo, **então** a exclusão é bloqueada com o modal "Não é possível excluir esta carta" da CCD061.
- **CA10** (R13) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é comparado lado a lado com o print do frame `1160-23696`, **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem nos marcadores "Possuo", "Falta" e "Repetida" (normal e selecionado) e nos selos das cartas; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA11** (R3, R14) — **Dado** uma carta repetida com 3 unidades, **quando** o cliente marca "Possuo", **então** ela fica `OWNED` com 1 unidade, mostra "NO ÁLBUM" e o marcador "Possuo" fica desabilitado.
- **CA12** (R7, R15) — **Dado** uma carta possuída, **quando** o cliente marca "Repetida", **então** ela fica com 2 unidades e "1 REPETIDAS", e o marcador "Repetida" fica selecionado e desabilitado.
- **CA13** (R1) — **Dado** uma carta de um álbum que não está na coleção do cliente, **quando** ele tenta marcá-la pela API, **então** recebe `404` e nada é gravado.

## Dados

| Tabela | Colunas e enums usados | Observação |
|---|---|---|
| `collection_cards` | `collection_id`, `card_id`, `status` (`collection_card_status`: `OWNED`, `MISSING`, `DUPLICATE`), `quantity`, `deleted_at` | `status` obrigatório; `quantity` obrigatória, default 1; único por (`collection_id`, `card_id`), então marcar de novo restaura a linha (ADR-015, item 7) |
| `user_albums` | `collection_id`, `album_id`, `progress_percentage`, `deleted_at` | `progress_percentage` `decimal(5,2)`, default 0 |
| `albums` | `total_cards` | denominador do progresso; total 0 é a CCD019 ("Progresso indisponível") |
| `cards` | `album_id`, `status`, `deleted_at` | a carta pertence ao álbum |
| `collections` | `id`, `user_id` | quando nasce: L2 da CCD007 |

## Telas (Figma)

| Tela | Frame | Requisitos | Veredito |
|---|---|---|---|
| Álbuns - detalhe do álbum | [1160-23696](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1160-23696) | R2, R5, R7, R10, R13–R15 | ✅ Bate, com as decisões de 30/11/2026: marcadores e selos do frame (L2), repetidas = unidades − 1 (L4) e os estados desabilitados e o aviso de erro no estilo da tela (L5, L6, L9). Revisto em 01/12/2026 pelo Playwright (1280 × 2343 px): sem mudança nos marcadores e nos selos; a barra de progresso do frame só aparece com a CCD019 (L13) |

- Textos do frame para esta story: marcadores "Possuo", "Falta" e "Repetida"; selos "NO ÁLBUM", "2 REPETIDAS" e "FALTANDO"; "Clique nos marcadores Possuo, Falta ou Repetida para atualizar instantaneamente."; e o bloco "Dica: marque cada carta do álbum" / "Marque Possuo, Falta ou Repetida em cada carta: o progresso do álbum é recalculado na hora. As repetidas podem ser anunciadas no marketplace.".
- **Diferenças com o Figma** (decisão em Lacunas e decisões):
  - Detalhe do álbum — o marcador é "Falta"; o caso de uso chama a opção de "Faltante" (L2).
  - Detalhe do álbum — "2 REPETIDAS" aparece numa carta com "Qtd: 3", ou seja, repetidas = quantidade − 1; o caso de uso fala de um "contador de repetidas" que o DBML não tem (L4).
- **Só no Figma**: o texto "atualizar instantaneamente" sugere atualização otimista (L9).
- **O que falta no Figma** (implementar mesmo assim, no estilo da tela):
  - R5 marcador "Falta" desabilitado (no frame, a carta faltante mostra "Falta" selecionado, sem estado desabilitado).
  - R14 marcador "Possuo" desabilitado e R15 marcador "Repetida" selecionado e desabilitado (L5, L6).
  - R11 aviso de erro ao salvar (L9).

## Fora do escopo

- Lista das cartas do álbum e os selos de status — CCD013.
- "Qtd:" com "+" — CCD017; com "−" e a lixeira — CCD018.
- Barra e indicadores de progresso do álbum — CCD019 (esta story só grava o `progress_percentage`).
- Zerar todas as marcações do álbum — CCD035.
- Anunciar as repetidas no marketplace — CCD084.

## Lacunas e decisões

| ID | Pergunta | Decisão | Onde foi registrada |
|---|---|---|---|
| L1 | O `ADMIN` marca cartas pelo Painel Cliente? (proposta: não, `403`, como na CCD007, L1) | Não: só `CUSTOMER` e `SELLER` marcam; o `ADMIN` recebe `403`, como na CCD007 (L1). Lucca Rocha, 30/11/2026 | R1 |
| L2 | Rótulos: o caso de uso diz "Faltante"; o detalhe mostra o marcador "Falta" e os selos "NO ÁLBUM", "<n> REPETIDAS" e "FALTANDO"; o Início mostra "Possuo", "Repetida (x2)" e "Faltante". Qual vale? (proposta: os do Figma em cada tela) | Os do Figma em cada tela: no detalhe, os marcadores "Possuo", "Falta" e "Repetida" e os selos "NO ÁLBUM", "<n> REPETIDAS" e "FALTANDO"; no Início, os da CCD007 (igual à CCD013, L3). Lucca Rocha, 30/11/2026 | `15`, FP 1 e FP 3; `16`, FP 3; R2 |
| L3 | Carta nunca marcada (sem linha em `collection_cards`) conta como faltante na tela e nas contagens? (proposta: sim; a linha só nasce quando o cliente marca; igual à CCD013, L4) | Sim: carta sem linha em `collection_cards` conta como faltante na tela e nas contagens, e a linha só nasce quando o cliente marca (igual à CCD013, L4). Lucca Rocha, 30/11/2026 | `15`, FA 1; R5 |
| L4 | O DBML só tem `status` e `quantity` (default 1). Como ficam status, quantidade e o "contador de repetidas"? (proposta: `quantity` = unidades que o cliente tem; `OWNED` com 1; `DUPLICATE` com 2 ou mais; repetidas = `quantity` − 1, como no Figma; `MISSING` com 0) | `quantity` = unidades que o cliente tem: `OWNED` com 1, `DUPLICATE` com 2 ou mais, `MISSING` com 0; repetidas = `quantity` − 1, como no Figma; sem coluna nova no DER. Lucca Rocha, 30/11/2026 | `14`, FP 3; `16`, FP 3; R3, R7 |
| L5 | "Repetida" soma uma unidade a cada clique ou só marca? E numa carta que já está repetida? (proposta: em Possuo, vai para 2 unidades; já repetida, o marcador fica selecionado e desabilitado, e mais unidades entram pelo "+" da CCD017) | Em "Possuo", "Repetida" vai para 2 unidades; numa carta já repetida, o marcador fica selecionado e desabilitado, e mais unidades entram pelo "+" da CCD017. Lucca Rocha, 30/11/2026 | `16`, FP 3 e FA 3; R7, R15 |
| L6 | "Possuo" numa carta repetida volta para 1 unidade? "Possuo" numa carta já possuída fica desabilitado, como o "Faltante" (`15`, FA 1)? (proposta: sim nos dois) | Sim nos dois: "Possuo" numa carta repetida volta para 1 unidade, e "Possuo" numa carta já possuída fica desabilitado. Lucca Rocha, 30/11/2026 | `14`, FP 3 e FA 2; R3, R14 |
| L7 | "Faltante" numa carta repetida zera tudo sem confirmação? (proposta: sim, como o `15`, FP 2) | Sim: "Falta" numa carta repetida vai direto para `MISSING` com 0, sem confirmação. Lucca Rocha, 30/11/2026 | `15`, FP 2; R4 |
| L8 | Repetidas contam no progresso? (proposta: sim, uma vez cada carta, com status `OWNED` ou `DUPLICATE`) | Sim, uma vez cada carta: progresso = cartas com `OWNED` ou `DUPLICATE` ÷ total de cartas do álbum. Lucca Rocha, 30/11/2026 | `14`, FP 4; R9 |
| L9 | Texto e desenho do erro ao salvar (`14`, FA 1) não existem. A atualização é otimista, como sugere "atualizar instantaneamente"? (proposta: otimista; em erro, a carta volta ao status anterior e o aviso padrão mostra "Não foi possível salvar. Verifique a conexão e tente novamente.") | Otimista: a carta e o progresso mudam na hora; em erro, a carta volta ao status anterior e o aviso mostra "Não foi possível salvar. Verifique a conexão e tente novamente.". Lucca Rocha, 30/11/2026 | `14`, FP 5 e FA 1; R10, R11 |
| L10 | O Início (`1122-17812`) também mostra o status das cartas. A marcação acontece só no detalhe do álbum? (proposta: só no detalhe, como dizem as pré-condições; o Início só mostra) | Só no detalhe do álbum, como dizem as pré-condições; o Início só mostra. Lucca Rocha, 30/11/2026 | R16 |
| L11 | Carta de um álbum que não está na coleção do cliente, ou carta avulsa (`album_id` nulo): pode marcar? (proposta: não; a API responde `404` e o cliente adiciona o álbum antes, CCD022) | Não: a API responde `404` e o cliente adiciona o álbum antes (CCD022), coerente com a CCD013 (L2). Lucca Rocha, 30/11/2026 | `14`, Pré-condições e FA 3; R1 |
| L12 | (Aberta em 29/11/2026, vinda da CCD055 L13.) O resumo da coleção (CCD007, L21) e os álbuns favoritos (CCD055) passaram a calcular a porcentagem na hora, pelas cartas marcadas, e nenhuma tela lê mais `user_albums.progress_percentage`. A CCD014 ainda precisa gravar a coluna no R9? (proposta: não; o R9 passa a ser "depois de cada marcação, o progresso exibido acompanha a marcação, calculado na hora", e a coluna pode sair do DER num ADR futuro) | Aceita a proposta: o progresso é calculado na hora e a CCD014 não grava a coluna; ela fica no DER sem uso pela tela até um ADR decidir tirá-la. Decisão do PO (Felipe Consulim, 01/12/2026) na revisão de codaqui/cromocard-workspace#90 | R9 |
| L13 | O CA1 e o R10 dizem que a barra de progresso muda na tela, mas a barra é da CCD019 (Fora do escopo) e não aparece no detalhe do álbum até lá (CCD013, L13, aguardando o PO). O que muda na tela nesta story? | O que muda na hora são a carta (selo, marcadores e "Qtd:") e as contagens das abas "Todas", "Possuo", "Faltantes" e "Repetidas"; a API grava o `progress_percentage` e o devolve na resposta, e a CCD019 liga a barra a essa mesma resposta. Proposta de Daniel Andrade, 01/12/2026, aguardando o PO. Esta lacuna era a L12 e passou a L13 na junção com a `development`, onde a L12 já era a decisão do PO de 01/12/2026 (progresso calculado na hora, sem gravar a coluna); a gravação do `progress_percentage` citada aqui e no plano sai quando a CCD014 for ajustada a essa decisão | CA1; R9, R10 |
| L14 | O CA5 e o CA12 escrevem o selo "1 REPETIDAS", mas o selo é da CCD013, que mostra "1 REPETIDA" no singular (CCD013, L14, aguardando o PO). Qual texto vale aqui? | O selo segue a CCD013: com uma cópia a mais, "1 REPETIDA"; de 2 em diante, "<n> REPETIDAS". O CA5 e o CA12 valem com o texto que a L14 da CCD013 decidir. Proposta de Daniel Andrade, 01/12/2026, aguardando o PO | CA5, CA12 |
| L15 | Numa aba filtrada (por exemplo "Faltantes"), a carta marcada com outro status ("Possuo") continua na lista ou sai dela? Nenhum documento diz. | A carta muda na hora e continua visível até a resposta da API; com a resposta, a lista da aba é recarregada e a carta sai dela, como o filtro manda. As contagens das abas mudam na hora (L13). Proposta de Daniel Andrade, 01/12/2026, aguardando o PO | R10 |
