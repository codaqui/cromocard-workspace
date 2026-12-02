# CCD018 — Remover Carta

- **Status:** Em implementação
- **Fase:** MVP
- **User story:** #124 `CCD018 -Remover Carta`
- **Caso de uso:** [18-remover-carta.md](../../docs/Casos-De-Uso/18-remover-carta.md)
- **Atores:** Cliente · **Pré-condições:** autenticado e com a carta na sua coleção
- **Data:** 2026-11-21 · **Autor:** Daniel Andrade
- **Aprovação:** Daniel Andrade, em 01/12/2026, com as decisões de Lucca Rocha; sem a validação do PO, por falta de tempo

## Objetivo

> Como Cliente preciso remover uma carta da minha coleção para manter meus registros atualizados.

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
| R1 | Remover exige login e só vale para carta da coleção do próprio cliente: sem token, a API responde `401`; o `ADMIN` recebe `403` | Permissão | `18`, Pré-condições; ADR-005, item 4; ADR-011 (L1) |
| R2 | Cada carta tem o botão de diminuir a quantidade ("−") e a lixeira, que é o "Remover", com o texto de ajuda e o nome acessível "Remover da coleção" | Ação | `18`, FP 1 (L2) |
| R3 | O "−" tira 1 unidade de `collection_cards.quantity`; o "Remover" zera a quantidade | Regra | `18`, FP 2 (L3) |
| R4 | Quando a quantidade chega a zero, o status da carta passa a Faltante (`MISSING`), sem preencher `deleted_at` | Regra | `18`, FP 3; ADR-086 (L6) |
| R5 | Depois da remoção, a carta e o progresso do álbum (`user_albums.progress_percentage`) são atualizados na tela | Regra | `18`, FP 4; `19`, FP 2 |
| R6 | Com a quantidade já em zero, o "−" e a lixeira ficam desabilitados, sem aviso; a API responde `422` | Estado | `18`, FA 1 e FA 2; ADR-011 (L5) |
| R7 | Se a API falha ao salvar, a tela mostra a mensagem de erro da API e a quantidade anterior continua | Estado | ADR-041, Erros |
| R8 | Cada tela desta user story fica igual ao seu frame do Figma (seção **Telas (Figma)**): layout, medidas, espaçamentos, cores, tipografia, ícones, imagens, textos e estados | Fidelidade | Figma (frames da seção Telas: `1160-23696`); ADR-060, itens 1 e 5; `CLAUDE.md`, Figma |
| R9 | A lixeira pede confirmação num modal no estilo de `1160-27915`: "Remover <carta> da sua coleção?", com "Cancelar" e "Remover carta"; "Cancelar" não muda nada | Ação | `18`, FP 2 (L4) |
| R10 | Descer de 2 para 1 unidade volta a carta de `DUPLICATE` para `OWNED` (selo "NO ÁLBUM") | Regra | `18`, FP 3; CCD014, L4 (L7) |

## Critérios de aceite

- **CA1** (R2, R3, R5) — **Dado** uma carta com "Qtd: 3", **quando** o cliente seleciona "−", **então** a API grava `quantity = 2` e a carta mostra "Qtd: 2".
- **CA2** (R3, R4, R5) — **Dado** uma carta possuída com "Qtd: 1" num álbum de 54 cartas com 44 possuídas, **quando** o cliente seleciona "−", **então** a API grava `quantity = 0` e status `MISSING`, a carta aparece como faltante e `progress_percentage` cai para 79,63 (79% na tela, CCD019, L3).
- **CA3** (R2, R3, R4) — **Dado** uma carta com "Qtd: 3", **quando** o cliente usa "Remover" e confirma, **então** a carta fica faltante com quantidade 0.
- **CA4** (R6) — **Dado** uma carta com "Qtd: 0", **quando** o cliente olha o controle, **então** o "−" e a lixeira estão desabilitados; a API, chamada para remover, responde `422`.
- **CA5** (R1) — **Dado** um visitante sem login, **quando** chama a API de remoção, **então** recebe `401`; **dado** uma carta que não está na coleção do cliente, **quando** ele tenta removê-la, **então** nenhuma coleção muda.
- **CA6** (R7) — **Dado** a API fora do ar, **quando** o cliente seleciona "−", **então** vê a mensagem de erro e a quantidade anterior continua.
- **CA7** (R8) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é comparado lado a lado com o print do frame `1160-23696`, **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem no "−" (normal e desabilitado em "Qtd: 0") e no ícone de lixeira do cartão; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA8** (R9) — **Dado** uma carta com "Qtd: 3", **quando** o cliente seleciona a lixeira e depois "Cancelar", **então** a carta continua com 3 unidades; **quando** confirma "Remover carta", **então** ela fica "FALTANDO" com 0.
- **CA9** (R10) — **Dado** uma carta repetida com "Qtd: 2", **quando** o cliente seleciona "−", **então** ela fica com "Qtd: 1" e o selo "NO ÁLBUM".

## Dados

| Tabela | Colunas e enums usados | Observação |
|---|---|---|
| `collection_cards` | `collection_id`, `card_id`, `status` (`OWNED`, `MISSING`, `DUPLICATE`), `quantity`, `deleted_at` | `quantity` obrigatória, default 1; zerar muda o status para `MISSING` e mantém a linha (L6) |
| `user_albums` | `album_id`, `progress_percentage` | recalculado (R5) |
| `albums` | `total_cards` | denominador do progresso |

## Telas (Figma)

| Tela | Frame | Requisitos | Veredito |
|---|---|---|---|
| Álbuns - detalhe do álbum | [1160-23696](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1160-23696) | R2, R6, R8–R10 | ✅ Bate, com as decisões de 30/11/2026: a lixeira é o "Remover" (L2) e o modal de confirmação segue o estilo de `1160-27915` até ter frame (L4). Revisto em 01/12/2026 pelo Playwright (`1160-23696` com 1280 × 2343 px e `1160-27915` com 1280 × 1561 px): sem mudança no "−", na lixeira e no modal de remover o álbum |

- **Diferenças com o Figma** (decisão em Lacunas e decisões): o caso de uso pede o "−" ou "Remover"; o frame tem o "−" e um ícone de lixeira no canto de cada cartão, sem rótulo e sem modal (L2).
- **Só no Figma**: ícone de lixeira (L2).
- **O que falta no Figma** (implementar mesmo assim, no estilo da tela):
  - R9 modal de confirmação da lixeira, no estilo de `1160-27915` até o Gabriel desenhar (L4).
  - R7 mensagem de erro ao salvar.
- O "−" desabilitado em "Qtd: 0" (carta faltante) bate com o FA 1–2.

## Fora do escopo

- Aumentar a quantidade ("+") — CCD017.
- Marcar Faltante pelo marcador "Falta" — spec CCD014 (CCD015).
- Remover o álbum inteiro da coleção — CCD011.
- Zerar todas as marcações do álbum — CCD035.

## Lacunas e decisões

| ID | Pergunta | Decisão | Onde foi registrada |
|---|---|---|---|
| L1 | O `ADMIN` remove cartas pelo Painel Cliente? (proposta: não, `403`, como na CCD007, L1) | Não: só `CUSTOMER` e `SELLER`; o `ADMIN` recebe `403`, como na CCD007 (L1). Lucca Rocha, 30/11/2026 | R1 |
| L2 | O ícone de lixeira no canto do cartão (só no Figma, sem rótulo) é o "Remover" do caso de uso? (proposta: sim, com o texto de ajuda "Remover da coleção" ao passar o mouse) | Sim: a lixeira é o "Remover", com o texto de ajuda e o nome acessível "Remover da coleção". Lucca Rocha, 30/11/2026 | `18`, FP 1; R2 |
| L3 | "Subtrai a quantidade informada": o "−" tira 1 e o "Remover" tira todas as unidades? (proposta: sim; o "Remover" zera a quantidade e marca a carta como faltante) | Sim: o "−" tira 1 unidade; o "Remover" zera a quantidade e marca a carta como faltante. Lucca Rocha, 30/11/2026 | `18`, FP 2; R3 |
| L4 | O "Remover" pede confirmação? O Figma não tem o modal. (proposta: sim, um modal no estilo de "Remover o álbum da sua coleção?", `1160-27915`: "Remover <carta> da sua coleção?", "Cancelar" e "Remover carta"; o Gabriel desenha) | Sim: modal no estilo de `1160-27915`, "Remover <carta> da sua coleção?", com "Cancelar" e "Remover carta"; o Gabriel desenha. Lucca Rocha, 30/11/2026 | `18`, FP 2; R9 |
| L5 | Com quantidade zero: o caso de uso aceita ação desabilitada ou aviso; o Figma desenha o "−" desabilitado. E a lixeira numa carta já faltante? (proposta: os dois desabilitados, sem aviso) | Os dois ("−" e lixeira) ficam desabilitados na carta com quantidade 0, sem aviso; a API responde `422` se receber. Lucca Rocha, 30/11/2026 | `18`, FA 2; R6 |
| L6 | O ADR-015 cita a CCD018 entre as exclusões com `deleted_at`, mas o caso de uso muda o status para Faltante (FP 3). Remover a carta preenche `deleted_at` ou só grava `MISSING` com 0? (proposta: segue o caso de uso: `MISSING` com quantidade 0, sem `deleted_at`; a citação do ADR-015 é revista num ADR novo) | Segue o caso de uso: `MISSING` com quantidade 0, sem `deleted_at`; registrado no ADR-086 (Proposto), que revê a citação do ADR-015. Lucca Rocha, 30/11/2026 | `18`, FP 3; ADR-086; R4 |
| L7 | Descer de 2 para 1 unidade volta a carta de Repetida para Possuo? (proposta: sim, a regra da CCD014, L4) | Sim: com 1 unidade a carta volta a `OWNED` (CCD014, L4). Lucca Rocha, 30/11/2026 | `18`, FP 3; R10 |
| L8 | O modal da lixeira tem título e botões decididos (L4), mas o modal de `1160-27915` também tem um texto explicando o efeito ("… sai da sua lista de álbuns e as marcações das cartas são apagadas…"). Qual é o texto do modal da carta? | "<carta> fica como faltante neste álbum e a quantidade volta a 0. Você pode marcá-la de novo quando quiser.", no lugar do texto do modal do álbum, descrevendo o R4. Proposta de Daniel Andrade, 01/12/2026, aguardando o PO | R9 |
| L9 | O CA2 cita o progresso "79% na tela", mas a barra de progresso é da CCD019 e não aparece no detalhe do álbum até lá (CCD013, L13, aguardando o PO). O que muda na tela nesta story? | A carta (selo, marcadores e "Qtd:") e as contagens das abas mudam com a resposta; a API grava o `progress_percentage` e o devolve, e a CCD019 liga a barra a essa resposta (igual à CCD014, L12). Proposta de Daniel Andrade, 01/12/2026, aguardando o PO | CA2; R5 |
| L10 | O R5 e o CA2 dizem que a API grava `user_albums.progress_percentage` (79,63), mas a L12 da CCD014 (decisão do PO de 01/12/2026) passou a calcular o progresso na hora, sem gravar a coluna. O que vale aqui? | Segue a CCD014 (L12): a resposta do "−" e da lixeira traz o `progressPercentage` calculado na hora (79,63 no CA2), e a gravação da coluna sai junto com a da CCD014, cujo código ainda a grava. O CA2 vale pela resposta. Proposta de Daniel Andrade, 01/12/2026, seguindo a decisão do PO na CCD014; aguardando o PO | CA2; R5 |
