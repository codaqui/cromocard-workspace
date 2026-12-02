# CCD008 — Listar Álbum

- **Status:** Em implementação (planejada em 01/12/2026)
- **Fase:** MVP
- **User story:** #114 `CCD008-Listar Álbum`
- **Caso de uso:** [08-listar-album.md](../../docs/Casos-De-Uso/08-listar-album.md) · complementos EA-007-01 e EA-008-01 a EA-008-04 em [escopo-adicional.md](../../docs/Casos-De-Uso/escopo-adicional.md)
- **Atores:** Cliente · **Pré-condições:** autenticado e com a opção "Álbuns" selecionada no menu
- **Data:** 2026-11-21 · **Autor:** Daniel Andrade
- **Aprovação:** Lucca Rocha, 2026-11-30 (decisões L1–L11); validada pelo PO (Felipe Consulim, 30/11/2026) na revisão de codaqui/cromocard-workspace#102; Daniel Andrade, em 01/12/2026, com as decisões de Lucca Rocha; sem a validação do PO, por falta de tempo (L12–L19)

## Objetivo

> Como Cliente preciso listar meus álbuns para visualizar as coleções cadastradas em minha conta.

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
| R1 | Listar os álbuns exige login: sem token, a API responde `401`. Cada cliente vê só os álbuns da própria coleção | Permissão | `08`, Pré-condições; ADR-005, item 4; ADR-011 (papel `ADMIN`: L1) |
| R2 | A opção "Álbuns" do menu principal abre a página "Meus álbuns", com a lista de álbuns do cliente | Ação | `08`, Pré-condições e FP 1 (L11) |
| R3 | A lista mostra todos os álbuns da coleção do cliente (`user_albums` sem `deleted_at`, de álbuns sem `deleted_at`; o álbum `INACTIVE` continua), sem paginação; álbum só favoritado (CCD055) não entra | Regra | `08`, Finalidade e FP 2 (L3, L7) |
| R4 | Cada álbum mostra a capa, o título e a barra de progresso individual (`user_albums.progress_percentage`) | Tela | `08`, FP 3 |
| R5 | Cada álbum mostra o valor estimado do álbum: a soma do preço médio das cartas dele marcadas como possuo (preço médio = média de `price_history` com `source = SALE` nos últimos 30 dias) | Campo | EA-007-01; EA-061-05 (L17) |
| R6 | Cada álbum tem a ação de abrir o álbum, que leva ao detalhe com as cartas (CCD013) | Ação | `13`, FP 1 |
| R7 | Sem álbuns na coleção, a tela mostra a mensagem do frame `1160-29088`, que convida a procurar um álbum no catálogo, com os botões "Ver catálogo" (Pesquisar) e "Solicitar álbum", que usa `underConstructionRoute` até a CCD010 entrar | Estado | `08`, FA 1 (L4, L12) |
| R8 | Enquanto a lista carrega, a tela mostra o estado de carregando; se a API falha, mostra o estado de erro com a mensagem da API | Estado | ADR-041, Erros e Consequências (`LoadingState`, `ErrorState`) |
| R9 | Cada tela desta user story fica igual ao seu frame do Figma (seção **Telas (Figma)**): layout, medidas, espaçamentos, cores, tipografia, ícones, imagens, textos e estados | Fidelidade | Figma (frames da seção Telas: `1160-23080`, `1160-29088`); ADR-060, itens 1 e 5; `CLAUDE.md`, Figma |
| R10 | O topo de "Meus álbuns" mostra os indicadores "Álbuns" (<n> na sua coleção), "Cartas que possuo" (<n> de <total>, com "+<n> esta semana" = cartas marcadas como possuo nos últimos 7 dias, por `collection_cards.updated_at`), "Cartas faltantes" e "Repetidas", com as regras de contagem da CCD007 (L3) | Tela | `08`, FP 3; EA-008-01 (L5) |
| R11 | Cada cartão de álbum mostra, além do R4, a categoria, o subtítulo "<editora> • <descrição>" (`albums.publisher` e `albums.description`; sem descrição, só a editora), o rodapé da capa com "Ano <ano>" e o valor estimado, "<n> de <total> cartas", "<n>% concluído", as faltantes e as repetidas ("a mais"); os outros selos e a série do rodapé do Figma não entram (o "QUASE COMPLETO!" fica, R16) | Tela | `08`, FP 3 (L6, L16) |
| R12 | A lista abre do mais recente para o mais antigo (`user_albums.created_at`) e pode ser reordenada por "Mais recentes", "Maior progresso" (empate pelo nome) ou "Nome" (sem diferenciar maiúsculas e acentos) | Ação | `08`, FP 2, FA 2 e FA 3; EA-008-02 (L8, L10, L19) |
| R13 | O menu "⋮" de cada cartão abre as ações "Resetar progresso" (CCD035) e "Remover da minha coleção" (CCD011), que levam a `underConstructionRoute` até essas stories entrarem; a lupa ao lado de "Abrir álbum" não entra | Ação | `08`, FA 4 e FA 5; EA-008-03 (L9, L14) |
| R14 | O topo de "Meus álbuns" tem "Compartilhar coleção" (CCD012) e "Solicitar álbum" (CCD010), e a lista termina com o bloco "Não encontrou a coleção que você coleciona?", com "Solicitar álbum"; como no Figma, os botões levam a `underConstructionRoute` até essas stories entrarem | Ação | Figma `1160-23080` e `1160-29088` (L12) |
| R15 | As abas por categoria ("Todos (<n>)" e uma aba por categoria dos álbuns da coleção, com a contagem) filtram a lista já carregada, no navegador | Ação | `08`, FA 6 e FA 7; EA-008-04 (L13) |
| R16 | O cartão mostra o selo "QUASE COMPLETO!" na capa com o álbum de 90% a 99%, e as faltantes trocam para "Apenas <n> cartas!" quando faltam 5 ou menos (regras da CCD019, L6) | Tela | Figma `1160-23080` (L15); `19`, FA 2, que entra com o codaqui/cromocard-workspace#111 |

## Critérios de aceite

- **CA1** (R2, R3, R4) — **Dado** um cliente com 4 álbuns na coleção, **quando** ele seleciona o item de álbuns no menu, **então** vê os 4 álbuns, cada um com a capa, o título e a barra de progresso com o percentual do álbum.
- **CA2** (R3) — **Dado** um cliente que removeu um álbum (CCD011), **quando** abre a lista, **então** o álbum removido não aparece.
- **CA3** (R5) — **Dado** um álbum com 2 cartas marcadas como possuo, com preço médio de R$ 100,00 e R$ 50,00 nos últimos 30 dias, **quando** o cliente abre a lista, **então** o álbum mostra o valor estimado de R$ 150,00.
- **CA4** (R6) — **Dado** a lista aberta, **quando** o cliente seleciona a ação de abrir um álbum, **então** vai para o detalhe desse álbum.
- **CA5** (R7) — **Dado** um cliente sem álbuns, **quando** abre a lista, **então** vê a mensagem do frame `1160-29088` e os botões "Ver catálogo" (Pesquisar) e "Solicitar álbum".
- **CA6** (R1) — **Dado** um visitante sem login, **quando** chama a API da lista, **então** recebe `401`; **dado** dois clientes, **quando** o primeiro abre a lista, **então** não vê os álbuns do segundo.
- **CA7** (R8) — **Dado** a API da lista fora do ar, **quando** o cliente abre a tela, **então** vê o estado de erro com a mensagem da API, e enquanto a resposta não chega vê o estado de carregando.
- **CA8** (R9) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é comparado lado a lado com o print do frame `1160-23080`, **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA9** (R9) — **Dado** a tela implementada aberta em 1280 px sem álbuns, **quando** o print dela é comparado lado a lado com o print do frame `1160-29088`, **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA10** (R10) — **Dado** um cliente que marcou 3 cartas como possuo nos últimos 7 dias, **quando** abre "Meus álbuns", **então** o indicador "Cartas que possuo" mostra "+3 esta semana", e os demais indicadores batem com os do Início (CCD007).
- **CA11** (R12) — **Dado** um cliente com álbuns adicionados em datas diferentes, **quando** abre a lista, **então** o mais recente vem primeiro; **quando** escolhe "Maior progresso", **então** a lista passa a começar pelo álbum mais completo.
- **CA12** (R13) — **Dado** a lista aberta, **quando** o cliente abre o menu "⋮" de um álbum, **então** vê "Resetar progresso" e "Remover da minha coleção", e cada um leva à página em construção da sua story.
- **CA13** (R15) — **Dado** um cliente com álbuns de Futebol e de Pokémon, **quando** escolhe a aba "Pokémon TCG (1)", **então** vê só o álbum de Pokémon; **quando** volta a "Todos (2)", **então** vê os dois.
- **CA14** (R16) — **Dado** um álbum de 50 cartas com 45 possuídas (90%), **quando** o cliente abre a lista, **então** o cartão mostra "QUASE COMPLETO!" e "Apenas 5 cartas!"; **dado** um álbum com 44 de 54 (81%), **então** não mostra o selo.
- **CA15** (R5) — **Dado** uma carta possuída com preço de venda (`SALE`) de R$ 100,00 e outro registro de outra fonte de R$ 900,00 nos últimos 30 dias, **quando** o cliente abre a lista, **então** o valor estimado conta só R$ 100,00.
- **CA16** (R14) — **Dado** a lista aberta, **quando** o cliente vê o topo e o fim da lista, **então** encontra "Compartilhar coleção", "Solicitar álbum" e o bloco "Não encontrou a coleção que você coleciona?", e cada botão leva à página em construção da sua story.

## Dados

| Tabela | Colunas e enums usados | Observação |
|---|---|---|
| `collections` | `id`, `user_id` | 1:1 com o usuário; quando nasce: L2 da CCD007 |
| `user_albums` | `collection_id`, `album_id`, `is_favorite`, `progress_percentage`, `created_at`, `deleted_at` | único por (`collection_id`, `album_id`); `is_favorite` default `false`; `progress_percentage` default 0 |
| `albums` | `title`, `cover_url`, `publisher`, `year`, `description`, `total_cards`, `category_id`, `status` (`album_status`: `ACTIVE`, `INACTIVE`), `deleted_at` | `title` obrigatório; `total_cards` default 0 |
| `categories` | `name` | categoria do álbum, se o card a mostrar (L6) |
| `collection_cards` | `card_id`, `status` (`OWNED`, `MISSING`, `DUPLICATE`), `quantity`, `deleted_at` | cartas possuídas para o valor (R5) |
| `price_history` | `card_id`, `price`, `reference_date`, `source` (`price_source`: só `SALE`) | só leitura (R5, L17) |

## Telas (Figma)

| Tela | Frame | Requisitos | Veredito |
|---|---|---|---|
| Álbuns - Meus álbuns | [1160-23080](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1160-23080) | R2–R6, R9–R16 | ✅ Bate, com as decisões de 30/11/2026: sem os selos (menos o "QUASE COMPLETO!", L15) e a série do rodapé, "prontas p/ troca" vira "a mais", a lupa sai (L6, L9) e o percentual de exemplo vira 81% pela regra da CCD019 (L3) |
| Álbuns - sem álbuns | [1160-29088](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1160-29088) | R7, R9 | ✅ Bate, com o botão "Ver catálogo" ao lado de "Solicitar álbum" (L4); o Gabriel ajusta o frame |

- **Diferenças com o Figma** (decisão em Lacunas e decisões):
  - Sem álbuns — mostra "Você ainda não tem álbuns", "Procure um álbum no catálogo e use "Adicionar à minha coleção". Não achou? Peça o cadastro." e o botão "Solicitar álbum"; o caso de uso pedia um botão que leva ao Catálogo Global. Decidido: os dois botões, "Ver catálogo" e "Solicitar álbum" (L4).
  - Menu — o item se chama "Álbuns" e a página, "Meus álbuns"; o caso de uso chamava a opção de "Meus Álbuns". Decidido: como no Figma (L11).
- **Só no Figma** (faz sentido implementar? decisão em Lacunas e decisões):
  - Meus álbuns e sem álbuns — indicadores "Álbuns" (<n> coleções na sua coleção), "Cartas que possuo" (<n> de <total>, "+<n> esta semana"), "Cartas faltantes" (<n> para fechar) e "Repetidas" (<n> unidades) (L5).
  - Meus álbuns — no cartão: selo sobre a capa ("OFICIAL FIFA", "EXPANSÃO", "BANDAI OFICIAL", "KONAMI 1ST ED."), selo na capa ("Prizm", "Shining Fates", "QUASE COMPLETO!", "Vintage 2002"), categoria, subtítulo, "<n> de <total> cartas", "<n>% concluído", "Faltantes" ("<n> cartas restantes", "Apenas <n> cartas!"), "Repetidas" ("<n> prontas p/ troca") e o rodapé da capa ("Ano 2026", "SWSH Series", "OP-01", "Série LOB") (L6).
  - Meus álbuns — "Ordenar por: Mais recentes" (L8).
  - Meus álbuns — abas por categoria ("Todos (4)", "Futebol / Esportes (1)"…) (L13).
  - Meus álbuns — "Compartilhar coleção" e "Solicitar álbum" no topo e o bloco "Não encontrou a coleção que você coleciona?" no fim da lista (L12).
  - Meus álbuns — botão com lupa ao lado de "Abrir álbum" e o menu "⋮" do cartão (L9).
- **O que falta no Figma** (implementar mesmo assim, no estilo da tela):
  - R7 botão que leva ao Catálogo Global (L4).
  - R8 estados de carregando e de erro.

## Fora do escopo

- Busca de álbum na lista — CCD009.
- A solicitação de álbum — CCD010; os botões "Solicitar álbum" (no topo, no estado vazio e no bloco "Não encontrou a coleção que você coleciona?") aparecem e levam à página em construção (L12).
- Remover o álbum — CCD011; o item do menu "⋮" aparece e leva à página em construção (L14).
- O compartilhamento da coleção — CCD012; o botão "Compartilhar coleção" aparece e leva à página em construção (L12).
- Detalhe do álbum aberto por "Abrir álbum" — CCD013.
- Cálculo do progresso do álbum — CCD019; esta story só lê `progress_percentage`.
- Adicionar um álbum à coleção — CCD022 e página pública do álbum (EA-002-01).

## Lacunas e decisões

| ID | Pergunta | Decisão | Onde foi registrada |
|---|---|---|---|
| L1 | O `ADMIN` acessa a lista de álbuns do Painel Cliente? (proposta: não; `CUSTOMER` e `SELLER` acessam, o `ADMIN` recebe `403` na API, como na CCD007, L1) | Não: `CUSTOMER` e `SELLER` acessam; o `ADMIN` recebe `403` e o frontend o leva ao BackOffice, como na CCD007 (L1) e no ADR-043. Lucca Rocha, 30/11/2026; validada pelo PO (Felipe Consulim, 30/11/2026) na revisão de codaqui/cromocard-workspace#102 | R1 |
| L2 | O FP 2 do caso de uso ("exibe um formulário solicitando Título, Editora/Ano e uma descrição opcional") é cópia do Solicitar Álbum (CCD010) e não pertence à lista. Tirar do caso de uso? (proposta: sim) | Sim: o formulário sai do caso de uso 08 e fica só na CCD010. Lucca Rocha, 30/11/2026; validada pelo PO (Felipe Consulim, 30/11/2026) na revisão de codaqui/cromocard-workspace#102 | `08`, FP 2 |
| L3 | "Iniciados ou favoritados": um álbum favoritado pela CCD055 (`favorites` do tipo `ALBUM`) que não está na coleção aparece? Álbum `INACTIVE` ou excluído do catálogo continua na lista? (proposta: a lista mostra só `user_albums`; favoritar fica na CCD055; álbum excluído do catálogo some, álbum `INACTIVE` continua) | Só os álbuns da coleção (`user_albums`); favoritar fica na CCD055; álbum excluído do catálogo some e o `INACTIVE` continua. Lucca Rocha, 30/11/2026; validada pelo PO (Felipe Consulim, 30/11/2026) na revisão de codaqui/cromocard-workspace#102 | `08`, Finalidade e FP 2 |
| L4 | Estado vazio: o caso de uso pede o botão para o Catálogo Global; o Figma mostra o texto "Procure um álbum no catálogo…" e o botão "Solicitar álbum". Qual vale? (proposta: o texto do Figma com dois botões: "Ver catálogo" (Pesquisar) e "Solicitar álbum"; o Gabriel ajusta o frame) | O texto do Figma com dois botões, "Ver catálogo" (Pesquisar) e "Solicitar álbum" (CCD010); o Gabriel ajusta o frame `1160-29088`. Lucca Rocha, 30/11/2026; validada pelo PO (Felipe Consulim, 30/11/2026) na revisão de codaqui/cromocard-workspace#102 | `08`, FA 1 |
| L5 | Os indicadores do topo só existem no Figma. Fazem sentido? Como se calcula "+<n> esta semana"? (proposta: sim, com as regras da CCD007, L3; "+<n> esta semana" = cartas marcadas como possuo nos últimos 7 dias, por `collection_cards.updated_at`) | Sim, com as regras da CCD007 (L3); "+<n> esta semana" = cartas marcadas como possuo nos últimos 7 dias, por `collection_cards.updated_at`. Lucca Rocha, 30/11/2026; validada pelo PO (Felipe Consulim, 30/11/2026) na revisão de codaqui/cromocard-workspace#102 | `08`, FP 3 |
| L6 | Os campos extras do cartão só existem no Figma, e o DBML não tem coluna para os selos nem para a série do rodapé ("SWSH Series", "OP-01"). Quais entram? "prontas p/ troca" fala de trocas, que estão fora do MVP (ADR-027). (proposta: entram categoria, editora e ano, "<n> de <total> cartas", "<n>% concluído", faltantes e repetidas; os selos e a série saem do Figma; "prontas p/ troca" vira "a mais", como no detalhe do álbum) | Entram categoria, editora e ano, "<n> de <total> cartas", "<n>% concluído", faltantes e repetidas; os selos e a série do rodapé saem do Figma; "prontas p/ troca" vira "a mais", como no detalhe do álbum. Lucca Rocha, 30/11/2026; validada pelo PO (Felipe Consulim, 30/11/2026) na revisão de codaqui/cromocard-workspace#102 | `08`, FP 3; Telas |
| L7 | Paginação: o caso de uso não diz quantos álbuns aparecem por vez. (proposta: todos, sem paginação, porque a coleção de um cliente tem poucos álbuns) | Todos os álbuns, sem paginação. Lucca Rocha, 30/11/2026; validada pelo PO (Felipe Consulim, 30/11/2026) na revisão de codaqui/cromocard-workspace#102 | `08`, FP 3 |
| L8 | "Ordenar por: Mais recentes" só existe no Figma. Faz sentido? Quais outras ordens? (proposta: sim, com "Mais recentes" (`user_albums.created_at`), "Maior progresso" e "Nome") | Sim: "Mais recentes" (`user_albums.created_at`), "Maior progresso" e "Nome". Lucca Rocha, 30/11/2026; validada pelo PO (Felipe Consulim, 30/11/2026) na revisão de codaqui/cromocard-workspace#102 | `08`, FA 2 e 3 |
| L9 | O botão com lupa ao lado de "Abrir álbum" e o menu "⋮" do cartão não têm função descrita nem frame aberto. O que fazem? (proposta: a lupa sai; o "⋮" abre o mesmo menu do detalhe, com "Resetar progresso" e "Remover da minha coleção") | A lupa sai; o "⋮" abre o menu do detalhe, com "Resetar progresso" (CCD035) e "Remover da minha coleção" (CCD011). Lucca Rocha, 30/11/2026; validada pelo PO (Felipe Consulim, 30/11/2026) na revisão de codaqui/cromocard-workspace#102 | `08`, FA 4 e 5; Telas |
| L10 | Ordem padrão da lista sem a ordenação do Figma. (proposta: mais recentes primeiro) | Mais recentes primeiro (`user_albums.created_at` decrescente). Lucca Rocha, 30/11/2026; validada pelo PO (Felipe Consulim, 30/11/2026) na revisão de codaqui/cromocard-workspace#102 | `08`, FP 2 |
| L11 | O caso de uso chama a opção de "Meus Álbuns"; no Figma, o item do menu é "Álbuns" e a página, "Meus álbuns". (proposta: como no Figma) | Como no Figma: o item do menu é "Álbuns" e a página, "Meus álbuns". Lucca Rocha, 30/11/2026; validada pelo PO (Felipe Consulim, 30/11/2026) na revisão de codaqui/cromocard-workspace#102 | `08`, Pré-condições, FP 1 e FP 3 |
| L12 | O frame tem "Solicitar álbum" (topo, vazio e bloco do fim da lista, CCD010) e "Compartilhar coleção" (topo, CCD012); a spec deixava as ações fora do escopo sem dizer se os botões aparecem. | Aparecem como no Figma e levam a `underConstructionRoute` até a CCD010 e a CCD012 entrarem, como o Início da CCD007. Lucca Rocha, 30/11/2026, no início do desenvolvimento | R7, R14; Fora do escopo |
| L13 | As abas por categoria do frame estavam com a CCD034, que não as implementa (ela filtra cartas). Fazer agora? | Sim: as abas filtram a lista já carregada, no navegador, com a contagem de cada categoria; saem do Fora do escopo. Lucca Rocha, 30/11/2026, no início do desenvolvimento | `08`, FA 6 e FA 7; EA-008-04; R15 |
| L14 | O que fazem os itens do menu "⋮" enquanto a CCD035 e a CCD011 não existem? | Levam a `underConstructionRoute` da story de cada um. Lucca Rocha, 30/11/2026, no início do desenvolvimento | R13, CA12 |
| L15 | O selo "QUASE COMPLETO!" e o aviso "Apenas <n> cartas!" do frame (regras da CCD019, L6): agora ou na CCD019? | Agora: é exibição com os dados que o cartão já tem; a CCD019 só confere. Lucca Rocha, 30/11/2026, no início do desenvolvimento | R16 |
| L16 | O cartão mostra um subtítulo ("The Pokémon Company • Edição Especial de Expansão") e, no rodapé da capa, "Ano 2026" e o valor; a R11 dizia "categoria, editora e ano". | Subtítulo "<editora> • <descrição>" (`albums.publisher` e `albums.description`; sem descrição, só a editora), e o rodapé com "Ano <ano>" e o valor estimado. Lucca Rocha, 30/11/2026, no início do desenvolvimento | R11 |
| L17 | O EA-061-05 define o preço médio só com `source = SALE`, e o backend da CCD007 não filtrava a fonte. | Só `SALE`; a consulta de preços compartilhada passa a filtrar a fonte, em commit próprio de correção, o que vale também para a CCD007. Lucca Rocha, 30/11/2026, no início do desenvolvimento | R5, CA15 |
| L18 | O caso de uso 08 (FP 3) listava os indicadores como "total, possuo, faltantes e marcadas nos últimos 7 dias", diferente da R10 e do frame. | O FP 3 passa a citar os quatro indicadores do frame ("Álbuns", "Cartas que possuo" com o total e o "+<n> esta semana", "Cartas faltantes" e "Repetidas"). Lucca Rocha, 30/11/2026, no início do desenvolvimento | `08`, FP 3 |
| L19 | Como desempatar "Maior progresso", como comparar "Nome", e o "+<n> esta semana" conta qualquer mudança da carta possuída? | "Maior progresso" empata pelo nome; "Nome" sem diferenciar maiúsculas e acentos; "+<n>" = cartas possuídas com `updated_at` nos últimos 7 dias corridos, como a L5. Lucca Rocha, 30/11/2026, no início do desenvolvimento | R12 |
| L20 | No frame do vazio (`1160-29088`), o indicador "Cartas que possuo" mostra "0 cartas", sem "+<n> esta semana"; a R10 só descreve "<n> de <total>" com o "+<n> esta semana". Qual vale com a coleção vazia? | Pendente. Proposta: como no frame, porque o CA9 pede a tela vazia igual ao `1160-29088` (sem cartas, "0 cartas" e sem a contagem da semana; com cartas, a R10). Até a decisão, vale a R10, e a tela vazia difere do frame nesse ponto. Levantada por Daniel Andrade em 01/12/2026, na comparação com o Figma | R10, CA9 (a decidir) |
