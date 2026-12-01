# CCD021 — Pesquisar Carta

- **Status:** Em implementação
- **Fase:** MVP
- **User story:** #127 `CCD021 -Pesquisar Carta`
- **Caso de uso:** [21-pesquisar-carta.md](../../docs/Casos-De-Uso/21-pesquisar-carta.md)
- **Atores:** Cliente (`CUSTOMER` e `SELLER`) · **Pré-condições:** cliente autenticado, com o modal "Adicionar carta" aberto
- **Data:** 2026-11-21 · **Autor:** Daniel Andrade · **Revisão:** 2026-11-30, decisões do PO (L1–L11)
- **Aprovação:** Felipe Consulim (PO), 30/11/2026

## Objetivo

> Como Cliente preciso pesquisar uma carta para localizar o item que desejo adicionar à minha coleção.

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
| R1 | Pesquisar exige login com o papel `CUSTOMER` ou `SELLER`: sem token, `401`; `ADMIN`, `403` | Permissão | `21`, Pré-condições; ADR-005, item 4; ADR-011; CCD022, L8 (L7) |
| R2 | O modal "Adicionar carta" tem o campo de busca com a orientação "Procure a carta no catálogo pelo nome ou pelo número." | Campo | `21`, FP 1; Figma `1160-28449` (L1, L2) |
| R3 | A busca roda a partir de 2 caracteres e procura o termo no nome e no número das cartas do catálogo inteiro, sem diferenciar maiúsculas (acento conta) | Regra | `21`, FP 1–2 (L2, L3, L5) |
| R4 | Só entram cartas publicadas e não excluídas de álbum ativo: `cards.status` = `ACTIVE`, `deleted_at` nulo e, com álbum, `albums.status` = `ACTIVE` e não excluído; a carta avulsa (sem álbum) entra | Regra | `21`, FP 2; DBML `cards.status`, `albums.status`; ADR-015, item 5; CCD022, L5 (L8) |
| R5 | Cada resultado mostra a imagem da carta, o nome e a linha "<álbum> • Nº <número> • <variante>", com a primeira de `cards.variants`; a avulsa mostra "Carta avulsa" no lugar do álbum, e o que não existir sai da linha | Tela | `21`, FP 3; `36`, FP 3; Figma `1160-28449`; CCD013, L7 (L4, L8) |
| R6 | O cliente seleciona a carta nos resultados, o que leva à ação de adicionar (CCD022 e CCD036) | Ação | `21`, FP 4; Figma `1160-28449` ("Adicionar") |
| R7 | Sem nenhum resultado, a tela mostra "Nenhuma carta encontrada com os termos informados" | Mensagem | `21`, FA 1 |
| R8 | "Fechar" e "✕" fecham o modal | Ação | Figma `1160-28449` |
| R9 | Cada tela desta user story fica igual ao seu frame do Figma (seção **Telas (Figma)**): layout, medidas, espaçamentos, cores, tipografia, ícones, imagens, textos e estados | Fidelidade | Figma (frame `1160-28449`); ADR-060, itens 1 e 5; ADR-070; `CLAUDE.md`, Figma |
| R10 | Até 20 resultados, com as cartas do álbum aberto primeiro e depois por nome | Regra | `21`, FP 3 (L3, L5) |
| R11 | Enquanto a busca roda, o modal mostra o carregando; o vazio e o carregando seguem o estilo do modal | Tela | `21`, FA 1 (L6) |
| R12 | O rodapé do modal e o vazio mostram "Não encontrou a carta? Solicitar cadastro da carta →", que leva à CCD023 (rota em construção até a tela existir) | Ação | Figma `1160-28449`; `36`, FA 2; CCD036, L7 (L11) |

## Critérios de aceite

- **CA1** (R2, R3, R5) — **Dado** o catálogo com três cartas chamadas "Kylian Mbappé", **quando** o cliente digita
  "mbappé" no campo de busca do modal, **então** vê as três, cada uma com imagem, nome e a linha "<álbum> • Nº <número> •
  <…>".
- **CA2** (R3) — **Dado** a carta Nº 09 da Copa do Mundo 2026, **quando** o cliente busca "09", **então** a carta aparece
  nos resultados.
- **CA3** (R4) — **Dado** uma carta em rascunho (`DRAFT`) e uma carta excluída com o termo no nome, **quando** o cliente
  busca o termo, **então** nenhuma das duas aparece.
- **CA4** (R7) — **Dado** um termo que não corresponde a nenhuma carta, **quando** o cliente busca, **então** vê
  "Nenhuma carta encontrada com os termos informados".
- **CA5** (R6) — **Dado** os resultados na tela, **quando** o cliente seleciona "Adicionar" numa carta, **então** segue o
  fluxo da CCD022 para essa carta.
- **CA6** (R8) — **Dado** o modal aberto, **quando** o cliente seleciona "Fechar" ou "✕", **então** o modal fecha.
- **CA7** (R1) — **Dado** um visitante sem login, **quando** chama a rota de busca de cartas do cliente, **então** recebe
  `401`; **dado** um `ADMIN`, **então** recebe `403`.
- **CA9** (R4, R5) — **Dado** uma carta avulsa e uma carta de álbum `INACTIVE` com o termo no nome, **quando** o cliente
  busca, **então** só a avulsa aparece, com "Carta avulsa" no lugar do álbum.
- **CA10** (R3, R10) — **Dado** o modal aberto na Copa do Mundo 2026 e cartas com o termo nela e na Copa do Mundo 2022,
  **quando** o cliente busca "MBAPPÉ", **então** as da Copa do Mundo 2026 vêm primeiro, no máximo 20; com 1 caractere, a
  busca não roda.
- **CA8** (R9) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é
  comparado lado a lado com o print do frame `1160-28449`, **então** não há diferença de layout, medida, espaçamento, cor,
  fonte, texto, ícone ou imagem; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem
  horizontal.

## Dados

| Tabela | Colunas e enums usados | Observação |
|---|---|---|
| `cards` | `name`, `number`, `album_id`, `variants`, `front_image_url`, `status` (`card_status`: `DRAFT`, `ACTIVE`), `deleted_at` | só `ACTIVE` e não excluídas (R4); a primeira variante na linha (R5) |
| `albums` | `title`, `status` (`album_status`), `deleted_at` | nome do álbum na linha; álbum `INACTIVE` ou excluído fica de fora (R4) |

## Telas (Figma)

| Tela | Frame | Requisitos | Veredito |
|---|---|---|---|
| Álbuns - adicionar carta | [1160-28449](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1160-28449) | R2–R6, R8 | ✅ Bate com as decisões de 30/11/2026 (L2: nome e número, como o Figma). O campo de quantidade e o "Atualizar quantidade" em cada resultado são da CCD036 e da CCD022, e o Gabriel ajusta o frame |

- A busca do menu "Pesquisar" (`1122-18396`, que aponta para "2. Público › Busca", `1112-3970` e sem resultados `1112-4356`)
  é a Buscar Global, da CCD002 (L1).
- **Diferenças com o Figma:** nenhuma. O FP 1 aceitava "característica", e a decisão L2 seguiu o Figma: só nome e número.
- **Só no Figma** (faz sentido implementar? decisão em Lacunas e decisões): nenhum elemento além dos que pertencem à
  CCD022, CCD023 e CCD036 (selo "JÁ ESTÁ NA COLEÇÃO", "Adicionar" e "Solicitar cadastro da carta →").
- **O que falta no Figma** (implementar mesmo assim, no estilo da tela): R7 a mensagem "Nenhuma carta encontrada com os
  termos informados" e R11 o carregando, com `EmptyState` e `LoadingState` dentro do modal (L6).
- **Diferenças aceitas na validação (30/11/2026):** o botão "Fechar" tem 40 px de altura (o `Button` do projeto), e o frame tem 38; o "Adicionar" e o selo "JÁ ESTÁ NA COLEÇÃO" de cada resultado são da CCD022 e da CCD036, e o modal só reserva o espaço deles. Até 768 px, a ação do resultado desce para uma linha própria, e o "✕" ganha a área de toque de 40 px.

## Fora do escopo

- Adicionar a carta e o selo "JÁ ESTÁ NA COLEÇÃO" — CCD022 e CCD036.
- "Não encontrou a carta? Solicitar cadastro da carta →" — CCD023.
- Busca global de cartas, usuários, grupos e álbuns (menu "Pesquisar") — CCD002.
- Filtros por coleção, categoria, raridade e idioma no marketplace — CCD024–CCD029.
- Busca por código (`cards.code`), por característica (raridade, idioma) ou por escaneamento de imagem (L2).
- Ignorar acento na busca ("mbappe" achar "Mbappé"): pede `unaccent` e um ADR, e fica para depois (L5).
- Ligar o "+ Adicionar carta" do detalhe do álbum ao modal: o detalhe é da CCD013, que usa o `AddCardModal` desta story (L10).

## Lacunas e decisões

| ID | Pergunta | Decisão | Onde foi registrada |
|---|---|---|---|
| L1 | Em que tela o cliente pesquisa para adicionar? O Figma tem o modal "Adicionar carta" (`1160-28449`, no detalhe do álbum) e a busca do menu "Pesquisar" (`1122-18396`, a mesma da CCD002). (proposta: o modal, que leva direto a "Adicionar") | O modal "Adicionar carta", aberto pelo "+ Adicionar carta" do detalhe do álbum (decidido na CCD036, L2). Lucca Rocha, 30/11/2026 | `21`, Pré-condições; R2 |
| L2 | O FP 1 aceita "característica" da carta; o Figma só fala em nome e número. Quais características (raridade, idioma, álbum) ou tirar do caso de uso? | Só nome e número, como o Figma; "característica" sai do caso de uso; código e escaneamento ficam fora. Felipe Consulim (PO), 30/11/2026 | `21`, FP 1; R3; Fora do escopo |
| L3 | A busca do modal procura só no álbum aberto ou no catálogo inteiro? O Figma, dentro da Copa do Mundo 2026, mostra "Copa do Mundo 2022 • Nº 21". (proposta: catálogo inteiro, com as cartas do álbum aberto primeiro) | Catálogo inteiro, com as cartas do álbum aberto primeiro (a CCD022, L5, já põe na coleção o álbum da carta de outro álbum). Felipe Consulim (PO), 30/11/2026 | `21`, FP 2–3; R3, R10 |
| L4 | O terceiro item da linha ("Refractor", "Paralela") é a raridade (`rarities.name`) ou as variantes (`cards.variants`, CCD105)? | A variante: a primeira de `cards.variants`, como no cartão do detalhe (CCD013, L7); sem variante, o item sai da linha. Felipe Consulim (PO), 30/11/2026 | `21`, FP 3; R5 |
| L5 | A partir de quantos caracteres a busca roda, quantos resultados mostra, em que ordem, e se ignora acento e maiúsculas ("mbappé" = "mbappe")? (proposta: a partir de 2 caracteres, até 20 resultados, por nome, ignorando acento e maiúsculas) | A partir de 2 caracteres, até 20 resultados, o álbum aberto primeiro e depois por nome, sem diferenciar maiúsculas; o acento conta (usa os índices `pg_trgm` do ADR-082; `unaccent` fica para depois). Felipe Consulim (PO), 30/11/2026 | `21`, FP 1–3; R3, R10; Fora do escopo |
| L6 | O Figma não desenha o estado sem resultados (FA 1) nem o carregando. Pedir o desenho ou seguir o estilo do modal? | Seguir o estilo do modal, com `EmptyState` e `LoadingState`. Felipe Consulim (PO), 30/11/2026 | R7, R11; Telas |
| L7 | "Cliente" são os papéis `CUSTOMER` e `SELLER`? E o `ADMIN`? (proposta: `CUSTOMER` e `SELLER`; `ADMIN` recebe `403`, como na CCD103, L8) | `CUSTOMER` e `SELLER`; o `ADMIN` recebe `403`, como na CCD022 (L8). Felipe Consulim (PO), 30/11/2026 | R1; CA7 |
| L8 | A carta avulsa (`album_id` nulo) e a carta de álbum `INACTIVE` entram no resultado? | A avulsa entra, com "Carta avulsa" no lugar do álbum; a de álbum `INACTIVE` fica de fora. Felipe Consulim (PO), 30/11/2026 | `21`, FP 2–3; R4, R5; CA9 |
| L9 | O backend já tem `GET /cards?q=` (CCD084, picker do anúncio: só nome, qualquer logado). A busca do modal usa essa rota ou uma nova? | Rota nova `GET /cards/search`, restrita a `CUSTOMER` e `SELLER`, onde a CCD022 acrescenta `inCollection`; o `GET /cards` do vendedor não muda. Felipe Consulim (PO), 30/11/2026 | `plano.md`, Decisões técnicas |
| L10 | A T6 liga o "+ Adicionar carta" do detalhe do álbum (CCD013), que ainda não existe no frontend. O que fazer? | Esta story entrega a API e o `AddCardModal` (recebe `albumId` e a ação de adicionar); a CCD013 liga o botão ao modal. Felipe Consulim (PO), 30/11/2026 | `tarefas.md`, T6; Fora do escopo |
| L11 | O rodapé do modal (`1160-28449`) tem "Não encontrou a carta? Solicitar cadastro da carta →", ação da CCD023, ainda sem tela. O que fazer nesta story? | Mostrar como no Figma, no rodapé e junto do vazio (CCD036, L7), levando a uma rota em construção até a CCD023 existir. Felipe Consulim (PO), 30/11/2026 | R12; Telas |
