# CCD037 — Buscar Categoria do Card

- **Status:** Em implementação
- **Fase:** MVP (era Futuro; puxada para o MVP em 22/11/2026 com as telas já no Figma, ADR-069)
- **User story:** #140 `CCD037 - Buscar Categoria do Card`
- **Caso de uso:** [37-buscar-categoria-do-card.md](../../docs/Casos-De-Uso/37-buscar-categoria-do-card.md)
- **Atores:** Cliente (`CUSTOMER` e `SELLER`) · **Pré-condições:** cliente autenticado, no detalhe de um álbum da sua coleção
- **Data:** 2026-11-21 · **Autor:** Daniel Andrade
- **Aprovação:** Felipe Consulim (PO), em 02/12/2026, com as decisões L1–L7

## Objetivo

> Como Cliente preciso pesquisar e visualizar os cards através dos seus elementos específicos para encontrar Card exatos dentro da minha coleção.

A narrativa não está nas tabelas de `user-stories.md`: vem da Finalidade do caso de uso. A fase vinha da linha "** - Futuro" (até 22/11/2026, quando virou MVP)
das Observações de `user-stories.md` ("Categoria card, elementos").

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

| ID | Requisito | Tipo | Origem |
|---|---|---|---|
| R1 | Pesquisar exige login: sem token, `401`; só `CUSTOMER` e `SELLER` (`ADMIN` recebe `403`); a pesquisa só vê a coleção do próprio cliente | Permissão | `37`, Atores e Pré-condições; ADR-005, item 4; ADR-011 (L6) |
| R2 | No detalhe do álbum, o cliente informa os elementos da carta: "Buscar carta pelo nome ou número" (parte do nome ou do número), "Nº (#01 a #54)" (número exato), "Todos os idiomas" e "Raridades" | Campo | `37`, FP 1; Figma `1160-23696` (L1, L2, L5) |
| R3 | O sistema valida os parâmetros: raridade ou idioma que não é uuid, ou texto vazio ou com mais de 60 caracteres, responde `400 VALIDATION_ERROR`; um id válido que não existe só não encontra cartas | Regra | `37`, FP 2; ADR-011 (L7) |
| R4 | O resultado restringe a mesma lista do detalhe do álbum (possuídas, faltantes e repetidas, com a aba e a seleção da CCD034) às cartas que atendem a todos os elementos informados, e atualiza "Exibindo N de M itens" | Regra | `37`, FP 3 (L3) |
| R5 | Sem resultado com algum elemento informado, a tela mostra "Nenhum card encontrado com estes elementos" e o botão "Limpar filtros", que zera busca, Nº, idioma, raridade e seleção; só com a seleção, vale a mensagem da CCD034 | Mensagem | `37`, FA 1 (L4) |
| R6 | Cada tela desta user story fica igual ao seu frame do Figma (seção **Telas (Figma)**): layout, medidas, espaçamentos, cores, tipografia, ícones, imagens, textos e estados | Fidelidade | Figma (frame `1160-23696`); ADR-060, itens 1 e 5; `CLAUDE.md`, Figma |

## Critérios de aceite

- **CA1** (R2, R4) — **Dado** o detalhe da Copa do Mundo 2026 com cartas de várias raridades na coleção, **quando** o
  cliente escolhe uma raridade em "Raridades" e digita parte de um nome em "Buscar carta pelo nome ou número",
  **então** só as cartas com aquela raridade e aquele nome aparecem.
- ~~**CA2**~~ removido: a busca do Início já é da CCD007 (L1).
- **CA8** (R2, R4) — **Dado** o detalhe do álbum, **quando** o cliente digita "10" em "Nº (#01 a #54)" ou escolhe um idioma
  em "Todos os idiomas", **então** só a carta de número 10, ou só as cartas daquele idioma, aparecem (L1).
- **CA3** (R5) — **Dado** elementos que nenhuma carta da coleção atende, **quando** o cliente pesquisa, **então** vê
  "Nenhum card encontrado com estes elementos" e a opção de limpar os filtros; **quando** limpa, **então** todas as cartas
  voltam.
- **CA4** (R3) — **Dado** uma raridade que não é uuid na chamada, **quando** a rota é chamada, **então** a API responde
  `400 VALIDATION_ERROR`; com um uuid que não existe, a lista vem vazia (L7).
- **CA5** (R1) — **Dado** um visitante sem login, **quando** chama a rota de pesquisa da coleção, **então** recebe `401`;
  um `ADMIN` recebe `403`.
- **CA6** (R6) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é
  comparado lado a lado com o print do frame `1160-23696`, **então** não há diferença de layout, medida, espaçamento, cor,
  fonte, texto, ícone ou imagem na barra de busca e filtros; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra,
  corte nem rolagem horizontal.
- ~~**CA7**~~ removido: o campo "Buscar carta na coleção" do Início é da CCD007 (L1).

## Dados

| Tabela | Colunas e enums usados | Observação |
|---|---|---|
| `collection_cards` | `collection_id`, `card_id`, `status`, `deleted_at` | cartas da coleção do cliente |
| `cards` | `name`, `number`, `rarity_id`, `language_id`, `deleted_at` | "atributos" saíram do caso de uso (L2) |
| `rarities` | `id`, `name`, `sort_order` | opções de "Raridades", da rota pública `/rarities` (CCD024) |
| `languages` | `id`, `name` | opções de "Todos os idiomas", da rota pública `/languages` (CCD024) |

## Telas (Figma)

| Tela | Frame | Requisitos | Veredito |
|---|---|---|---|
| Álbuns - detalhe do álbum — busca e filtros | [1160-23696](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1160-23696) | R2, R4 | ✅ Bate, com as decisões L1 e L2 |

- **Diferenças com o Figma:** nenhuma; "atributos" saíram do caso de uso (L2), e número e idioma entraram nele (L1).
- **O que falta no Figma** (feito no estilo da tela): o vazio da R5 com "Limpar filtros", na moldura do vazio da CCD034 (`1226-3625`) (L4).
- A busca do Início (`1122-17812`) já funciona pela CCD007 e não muda (L1).

## Fora do escopo

- Botões de status ("Todas", "Possuo", "Faltantes", "Repetidas") e a grade do álbum — CCD013 e CCD014–CCD016.
- "Ordenar por" e "Ordenar" — CCD033 no board (`CCD033 - Ordenar Coleção`).
- Filtro por categoria, seleção e time — CCD034.
- Busca "Buscar carta na coleção" do Início — CCD007 (L1).
- Filtro por atributo ou variante — saiu do caso de uso (L2).
- Busca por nome, número, coleção, categoria, raridade e idioma no catálogo e no marketplace — CCD024–CCD029.

## Lacunas e decisões

| ID | Pergunta | Decisão | Onde foi registrada |
|---|---|---|---|
| L1 | Quais elementos entram? O FP 1 cita nome, raridade e atributos; o detalhe do álbum tem nome ou número, faixa de número e idioma; o Início só tem nome. Valem os do Figma, os do caso de uso ou os dois? Em qual das telas? | Os quatro do detalhe do álbum, como no Figma: busca por nome ou número, "Nº" (número exato), idioma e raridade, nesta story, pela rota da CCD013 (`/me/albums/:id/cards`). A busca do Início já é da CCD007 (PO, 02/12/2026) | `37`, FP 1; R2; CA2 e CA7 removidos, CA8 novo |
| L2 | O que são "atributos" (ex.: "Goleiro (GK)", "Refractor")? O DBML não tem coluna para eles; `cards.variants` (CCD105) serve, ou tirar do caso de uso? | Saem do caso de uso: os elementos são os do Figma (PO, 02/12/2026) | `37`, FP 1; Fora do escopo |
| L3 | A pesquisa entra também nas cartas `MISSING` da coleção, ou só nas `OWNED`/`DUPLICATE`? | A mesma lista do detalhe: possuídas, faltantes e repetidas, junto com a aba e a seleção da CCD034 (PO, 02/12/2026) | `37`, FP 3; R4 |
| L4 | O Figma não desenha o estado sem resultado (FA 1) nem o botão de limpar os filtros: pedir o desenho ou seguir o estilo da tela? | No estilo do vazio da CCD034 (`1226-3625`), com "Limpar filtros" que zera busca, Nº, idioma, raridade e seleção; só com a seleção, vale a mensagem da CCD034 (PO, 02/12/2026) | `37`, FA 1; R5 |
| L5 | A CCD037 se sobrepõe à CCD024–CCD029 (busca por nome, raridade e idioma) e à CCD034: juntar as buscas da coleção numa spec só (decisão do usuário)? | Os filtros de elementos do detalhe do álbum ficam nesta story, que encerra o conflito entre a CCD013 (L12, "CCD024–CCD029") e a CCD024 (L10, "CCD037") (PO, 02/12/2026) | L1; Fora do escopo |
| L6 | "Cliente" são os papéis `CUSTOMER` e `SELLER`? E o `ADMIN`? (proposta: `CUSTOMER` e `SELLER`; `ADMIN` recebe `403`, como na CCD103, L8) | `CUSTOMER` e `SELLER`; `ADMIN` recebe `403`, como na rota da CCD013 (PO, 02/12/2026) | `37`, Atores; R1; CA5 |
| L7 | A spec se contradizia: R3 pedia `400 VALIDATION_ERROR`, o CA4 pedia `422` e o plano `422 INVALID_FILTER` para raridade ou idioma inválido. O que vale? | `400 VALIDATION_ERROR` para id que não é uuid; um uuid que não existe só não encontra cartas, sem consulta extra (PO, 02/12/2026) | R3; CA4 |
