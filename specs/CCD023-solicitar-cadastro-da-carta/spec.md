# CCD023 — Solicitar Cadastro da Carta

- **Status:** Em implementação
- **Fase:** MVP
- **User story:** #156 `CCD023 - Solicitar Cadastro da Carta`
- **Caso de uso:** [23-solicitar-cadastro-da-carta.md](../../docs/Casos-De-Uso/23-solicitar-cadastro-da-carta.md)
- **Atores:** Cliente · **Pré-condições:** cliente autenticado, que pesquisou a carta sem encontrá-la
- **Data:** 2026-11-21 · **Autor:** Daniel Andrade
- **Aprovação:** Daniel Andrade, em 01/12/2026, com as decisões de Lucca Rocha; sem a validação do PO, por falta de tempo

## Objetivo

> Como Cliente preciso solicitar o cadastro de uma carta para que itens ainda não disponíveis na plataforma possam ser adicionados posteriormente.

A seção 3 de `user-stories.md` repete a story como "Solicitar Cadastro de Carta" ("caso ela não exista na busca global").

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
| R1 | Solicitar exige login: sem token, `401`; o `ADMIN` recebe `403` | Permissão | `23`, Pré-condições; ADR-005, item 4; ADR-011 (L13) |
| R2 | A opção "Solicitar cadastro da carta →" aparece no modal "Adicionar carta" e na busca do catálogo sem resultado, e abre o formulário | Ação | `23`, FP 1; `36`, FA 2; Figma `1160-28449`, `1112-4356` (L8) |
| R3 | A página "Solicitar cadastro da carta" mostra "Não achou a carta no catálogo? Informe os dados e envie uma foto da frente para a equipe da CromoCard conferir.", o caminho "Início › Álbuns › Solicitar Cadastro › Nova Carta" e "Voltar aos álbuns" | Tela | `23`, FP 2; Figma `1160-24389` |
| R4 | O formulário pede nome, número, álbum (ou "Carta avulsa (sem álbum)"), franquia, raridade, idioma e o "Ano de lançamento" opcional, com os rótulos e os textos de ajuda do Figma; obrigatórios: nome, número, álbum, franquia, raridade, idioma e a foto da frente | Campo | `23`, FP 2 e FA 1; Figma `1160-24389` (L1, L2, L9) |
| R5 | Álbum, raridade e idioma são escolhidos entre os cadastrados: álbuns ativos, `rarities` e `languages` | Regra | `23`, FP 2; DBML `albums.status`, `rarities`, `languages`; CCD064, R5 |
| R6 | "Foto da frente da carta" é obrigatória e "Foto do verso" é "Opcional"; JPG, PNG ou WEBP até 4 MB, enviados pelo `POST /uploads`; "Alterar Foto" e "Procurar Arquivo" abrem o seletor do sistema, com arrastar e soltar | Campo | `23`, FP 2; ADR-050, item 1; ADR-087 (L4, L12) |
| R7 | "Enviar solicitação" grava em `catalog_requests` uma solicitação `type` = `CARD`, `status` = `PENDING`, com o cliente em `requester_id` e os dados e as URLs das imagens em `data`, para a análise do administrador (CCD064) | Ação | `23`, FP 3–4; DBML `catalog_requests`; CCD064, R5 e L8 |
| R8 | Depois do envio, a tela mostra "Solicitação enviada", "A equipe da CromoCard vai analisar o pedido e avisar você pela notificação.", o resumo da carta, o status "Em análise", "1 Foto Anexada (Frente)", "Solicitar Outra Carta", "Acompanhar Solicitações (<n>)" e "Ficou com dúvida? Central de ajuda" | Tela | `23`, FP 4; Figma `1160-24932` (L6) |
| R9 | "Solicitar Outra Carta" abre o formulário vazio | Ação | Figma `1160-24932` |
| R10 | Sem um campo obrigatório, cada campo pendente mostra "Informe o <campo>." abaixo dele, o formulário fica aberto com o que já foi preenchido, e a API responde `400 VALIDATION_ERROR` | Mensagem | `23`, FA 1 e FA 2; ADR-011 (L1, L10) |
| R11 | Cada tela desta user story fica igual ao seu frame do Figma (seção **Telas (Figma)**): layout, medidas, espaçamentos, cores, tipografia, ícones, imagens, textos e estados | Fidelidade | Figma (frames `1160-28449`, `1160-24389`, `1160-24932`); ADR-060, itens 1 e 5; `CLAUDE.md`, Figma |
| R12 | Escolher o álbum preenche e trava a franquia dele; na carta avulsa, a franquia é escolhida entre as categorias cadastradas, na ordem da CCD104 | Regra | `23`, FP 2; ADR-064 (L3) |
| R13 | A "Prévia no catálogo" mostra a foto, o nome, o álbum e a franquia, atualizada enquanto o cliente digita, sem preço | Tela | `23`, FP 2 (L5) |
| R14 | "Minhas solicitações" mostra as 3 últimas solicitações do cliente com o status; "Ver todas" e "Acompanhar Solicitações" usam `underConstructionRoute` | Tela | `23`, FP 2 (L6) |

## Critérios de aceite

- **CA1** (R4–R8) — **Dado** o formulário preenchido com nome, número, álbum, franquia, raridade, idioma e a foto da
  frente, **quando** o cliente seleciona "Enviar solicitação", **então** a API responde `201`, grava a solicitação `CARD`
  `PENDING` com o cliente em `requester_id`, e a tela mostra "Solicitação enviada" com o status "Em análise".
- **CA2** (R6, R10) — **Dado** o formulário completo sem a foto da frente, **quando** o cliente envia, **então** a tela
  indica a foto da frente como pendente, o formulário continua aberto com os dados e nada é gravado.
- **CA3** (R10) — **Dado** o formulário sem um dos campos obrigatórios (nome, número, álbum, franquia, raridade ou
  idioma), **quando** o cliente envia, **então** "Informe o <campo>." aparece abaixo do campo pendente e a API responde
  `400 VALIDATION_ERROR`.
- **CA4** (R6) — **Dado** o formulário completo sem a foto do verso, **quando** o cliente envia, **então** a solicitação é
  gravada.
- **CA5** (R6) — **Dado** um arquivo PDF ou maior que 4 MB, **quando** o cliente tenta anexá-lo, **então** a tela
  recusa o arquivo com a mensagem do tipo ou do tamanho, e a API responde `400` ou `413`.
- **CA6** (R9) — **Dado** a confirmação na tela, **quando** o cliente seleciona "Solicitar Outra Carta", **então** vê o
  formulário vazio.
- **CA7** (R2) — **Dado** o modal "Adicionar carta" aberto, **quando** o cliente seleciona "Solicitar cadastro da carta →",
  **então** a página do formulário abre.
- **CA8** (R1) — **Dado** um visitante sem login, **quando** chama a rota de solicitar carta, **então** recebe `401`.
- **CA9** (R11) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é
  comparado lado a lado com o print do frame `1160-28449`, **então** não há diferença de layout, medida, espaçamento, cor,
  fonte, texto, ícone ou imagem no bloco "Não encontrou a carta? Solicitar cadastro da carta →"; e em 375, 768 e 1024 px o
  mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA10** (R11) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é
  comparado lado a lado com o print do frame `1160-24389`, **então** não há diferença de layout, medida, espaçamento, cor,
  fonte, texto, ícone ou imagem; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem
  horizontal.
- **CA11** (R11) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é
  comparado lado a lado com o print do frame `1160-24932`, **então** não há diferença de layout, medida, espaçamento, cor,
  fonte, texto, ícone ou imagem; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem
  horizontal.
- **CA12** (R12) — **Dado** o formulário aberto, **quando** o cliente escolhe o álbum "Copa do Mundo 2026", **então** a franquia vira "Futebol" e fica travada; **quando** escolhe "Carta avulsa (sem álbum)", **então** escolhe a franquia na lista de categorias.
- **CA13** (R6) — **Dado** uma foto de 5 MB, **quando** o cliente a envia, **então** a API responde `413` e a tela avisa o limite de 4 MB.
- **CA14** (R2) — **Dado** uma busca do catálogo sem resultado, **quando** o cliente vê a tela vazia, **então** encontra "Solicitar cadastro da carta →", que abre o formulário.

## Dados

| Tabela | Colunas e enums usados | Observação |
|---|---|---|
| `catalog_requests` | `requester_id`, `type` (`catalog_request_type`: `CARD`), `data`, `status` (`request_status`: `PENDING`, `APPROVED`, `REJECTED`), `created_at`, `deleted_at` | `data` `jsonb` obrigatório, com as chaves que a aprovação da CCD064 lê (`createCardSchema`); `status` default `PENDING`; as consultas filtram `deleted_at` (ADR-015); as 3 últimas do cliente em "Minhas solicitações" (L6) |
| `albums` | `id`, `title`, `category_id`, `status` (`album_status`: `ACTIVE`) | lista de álbuns; a franquia do álbum preenche e trava a da carta (L3, ADR-064) |
| `categories` | `id`, `name`, `display_order`, `deleted_at` | franquias da carta avulsa, na ordem da CCD104 (L3) |
| `rarities` | `id`, `name`, `sort_order` | opções de raridade |
| `languages` | `id`, `name`, `code` | opções de idioma |
| `cards` | `release_year` | "Ano de lançamento" opcional, guardado em `data` e usado pelo admin ao publicar (L2; a coluna é da CCD106) |

## Telas (Figma)

| Tela | Frame | Requisitos | Veredito |
|---|---|---|---|
| Álbuns - adicionar carta (link de solicitar) | [1160-28449](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1160-28449) | R2 | ✅ Bate; o link também aparece na busca sem resultado, no estilo da tela (L8) |
| Álbuns - solicitar carta | [1160-24389](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1160-24389) | R3–R6, R10, R12–R14 | ⚠️ Bate com as decisões de 30/11/2026, mas o frame precisa de ajuste: sem o prazo "24H ÚTEIS" (L7), "até 4 MB" no lugar de "15 MB" (L4), prévia sem preço (L5), franquia vinda do álbum e "Carta avulsa (sem álbum)" (L1, L3) |
| Álbuns - solicitação enviada | [1160-24932](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1160-24932) | R8, R9, R14 | ⚠️ Bate, sem o "Análise em até 24h úteis" (L7, o frame precisa de ajuste); "Acompanhar Solicitações" fica em construção até ter caso de uso (L6) |

- O fundo borrado do frame `1160-24932` traz textos antigos ("Solicitar Nova Carta ao Catálogo", "livro de ofertas do
  vault") que não entram na tela: o fundo é o formulário de `1160-24389` (`escopo-adicional.md`, seção 3, "vault").
- **Diferenças com o Figma** (decisão em Lacunas e decisões): formulário — "JPG, PNG ou WEBP até 15 MB"; o ADR-050 limita
  a 4 MB (L4). Franquia em botões fixos ("Futebol / Esportes", "Pokémon TCG", "Anime & Mangá", "Yu-Gi-Oh!", "Magic / TCGs
  Diversos"), independente do álbum escolhido (L3). Ponto de entrada no modal, não "na tela de busca", e o texto "Solicitar
  cadastro da carta" no lugar de "Solicitar Cadastro de Carta" (L8).
- **Só no Figma** (faz sentido implementar? decisão em Lacunas e decisões): "Ano de lançamento" (L2); "Prévia no catálogo",
  com preço (L5); "Minhas solicitações", "Ver todas", "Minhas Solicitações Anteriores" e "Acompanhar Solicitações (<n>)"
  (L6); "ANÁLISE EM ATÉ 24H ÚTEIS" (L7); textos de ajuda "Dica", "Conforme estampado no papel", "Dados que aparecem
  impressos na carta", "Fotos reais aceleram o processo de checagem do comitê de catalogação", "Pronto para conferência" e
  "Dúvidas no cadastro? Ver ajuda" (L9).
- **O que falta no Figma** (implementar mesmo assim, no estilo da tela): R2 o link na busca do catálogo sem resultado
  (`1112-4356`, L8); R10 o estado de erro com os campos pendentes (L10).
- **Propostas do replanejamento** (L14 a L20, pendentes de validação do PO): a prévia e a confirmação mostram os dados do
  frame que vêm do próprio formulário (editora, ano, raridade, idioma e número); o selo "ANÁLISE EM ATÉ 24H ÚTEIS" sai
  (L7); as franquias usam o mesmo ícone (L20).

## Fora do escopo

- Analisar, aprovar ou recusar a solicitação e notificar o cliente — CCD064.
- Votar na sugestão — CCD103 (só categorias).
- "+ Não encontrou o Álbum? Sugerir Álbum" — CCD010 (Solicitar Álbum).
- "Ficou com dúvida? Central de ajuda" e "Ver ajuda" levam à Central de ajuda — CCD005.
- Bloquear a solicitação de carta que já está no catálogo ou que o cliente já pediu: o administrador recusa na CCD064 (L11).

## Lacunas e decisões

| ID | Pergunta | Decisão | Onde foi registrada |
|---|---|---|---|
| L1 | Quais campos são obrigatórios? O FP 2 só diz que a frente é obrigatória e o verso opcional; o Figma marca a seção 01 como "OBRIGATÓRIO"; a CCD064 (L8) exige franquia, raridade, idioma e frente para publicar. (proposta: nome, número, álbum, franquia, raridade, idioma e frente) E uma carta avulsa, sem álbum, pode ser solicitada? | Obrigatórios: nome, número, álbum, franquia, raridade, idioma e foto da frente; o álbum aceita "Carta avulsa (sem álbum)", e então a franquia é escolhida à mão. Lucca Rocha, 30/11/2026 | `23`, FP 2 e FA 1; R4, R12 |
| L2 | "Ano de lançamento" só existe no Figma (o DBML já tem `cards.release_year`, da CCD106): faz sentido implementar? | Sim, opcional, gravado na solicitação e usado pelo admin ao publicar (`cards.release_year`). Lucca Rocha, 30/11/2026 | `23`, FP 2; R4 |
| L3 | O álbum já tem franquia (`albums.category_id`), e o ADR-064 diz que a carta com álbum tem a franquia do álbum. Escolher o álbum preenche a franquia? As opções vêm das categorias cadastradas em vez dos botões fixos do Figma? | Sim e sim: escolher o álbum preenche e trava a franquia (ADR-064); a carta avulsa escolhe entre as categorias cadastradas, na ordem da CCD104. Lucca Rocha, 30/11/2026 | `23`, FP 2; R12 |
| L4 | Limite das fotos: o Figma diz "até 15 MB"; o ADR-050 limita o upload a 4 MB. Qual vale? E o `POST /api/v1/uploads` da fundação é só para `ADMIN`: o cliente usa a mesma rota com outra permissão ou manda as imagens junto da solicitação? | Vale o ADR-050: JPG, PNG ou WEBP até 4 MB (o "15 MB" do Figma muda); o cliente usa o mesmo `POST /uploads`, liberado ao `CUSTOMER` pelo ADR-087 (Proposto). Lucca Rocha, 30/11/2026 | `23`, FP 2; ADR-087; R6 |
| L5 | "Prévia no catálogo" só existe no Figma, e mostra preço ("R$ 850,00") de uma carta que ainda não está no catálogo: faz sentido implementar? Sem o preço? | Sim, sem preço: atualizada enquanto o cliente digita, com a foto, o nome, o álbum e a franquia. Lucca Rocha, 30/11/2026 | `23`, FP 2; R13 |
| L6 | "Minhas solicitações" (com status "Aprovado" e "Em análise" e "Ver todas"), "Minhas Solicitações Anteriores" e "Acompanhar Solicitações (<n>)" só existem no Figma, e nenhum caso de uso lista as solicitações do cliente: faz sentido implementar? Que tela "Ver todas" abre? | Sim: as 3 últimas solicitações do cliente com o status ("Em análise", "Aprovado" ou "Recusado"); "Ver todas" e "Acompanhar Solicitações" usam `underConstructionRoute` até virar caso de uso próprio (como na CCD010, L8). Lucca Rocha, 30/11/2026 | `23`, FP 2; R8, R14 |
| L7 | "ANÁLISE EM ATÉ 24H ÚTEIS" promete um prazo que nenhuma regra da documentação garante: manter o texto? | Sai do texto, a menos que o PO confirme o prazo (como na CCD010, L9). Lucca Rocha, 30/11/2026 | Telas |
| L8 | O FP 1 põe a opção "na tela de busca" e a chama de "Solicitar Cadastro de Carta"; o Figma a põe no modal "Adicionar carta" como "Solicitar cadastro da carta →", e a busca sem resultados (`1112-4356`) não tem o link. Onde ela aparece e com que texto? | "Solicitar cadastro da carta →" no modal "Adicionar carta" (CCD036, L7) e também na busca do catálogo sem resultado (`1112-4356`), no estilo da tela. Lucca Rocha, 30/11/2026 | `23`, FP 1; R2 |
| L9 | Os textos de ajuda do formulário só existem no Figma ("Dica", "Conforme estampado no papel" etc.): manter como estão? | Mantém os textos de ajuda do Figma como estão. Lucca Rocha, 30/11/2026 | R4 |
| L10 | O Figma não desenha o erro de campo obrigatório (FA 2): mensagem por campo, texto e lugar | "Informe o <campo>." abaixo de cada campo pendente, no estilo de `1160-786`, mantendo o que já foi preenchido (como na CCD010, L11). Lucca Rocha, 30/11/2026 | `23`, FA 2; R10 |
| L11 | Bloquear solicitação de carta que já está no catálogo ou que o cliente já pediu? (proposta: não bloquear; o admin recusa na CCD064) | Não bloqueia; o admin recusa na CCD064. Lucca Rocha, 30/11/2026 | Fora do escopo |
| L12 | Que tela abre "Alterar Foto" e o que faz "Procurar Arquivo"/arrastar a foto? (proposta: o seletor de arquivos do sistema, com arrastar e soltar na área da foto) | "Alterar Foto" e "Procurar Arquivo" abrem o seletor de arquivos do sistema, com arrastar e soltar na área da foto. Lucca Rocha, 30/11/2026 | R6 |
| L13 | "Cliente" são os papéis `CUSTOMER` e `SELLER`? E o `ADMIN`? (proposta: `CUSTOMER` e `SELLER`; `ADMIN` recebe `403`, como na CCD103, L8) | `CUSTOMER` e `SELLER`; o `ADMIN` recebe `403`, porque cadastra direto na CCD061. Lucca Rocha, 30/11/2026 | R1 |
| L14 | A prévia do frame `1160-24389` mostra, além da foto, do nome, do álbum e da franquia (R13), a editora do álbum ("PANINI PRIZM"), o ano ("2026") e a raridade ("Prizm Ouro"), e a opção do álbum aparece como "Copa do Mundo 2026 — Panini Prizm". Mostrar? | **Pendente de validação do PO.** Proposta aplicada (dado já informado no formulário, sem regra nova): a prévia mostra também a editora do álbum (ou "CARTA AVULSA"), o ano e a raridade, e a opção do álbum é "<título> — <editora>". Daniel Andrade, 01/12/2026, no replanejamento | R13; Telas |
| L15 | A confirmação do frame `1160-24932` mostra a franquia acima do nome, a linha "<álbum> • <ano>", as etiquetas de idioma, franquia e número e uma barra de status, que R8 não cita. Mostrar? | **Pendente de validação do PO.** Proposta aplicada: como no frame, com os dados enviados; a barra fica no tamanho do frame enquanto a solicitação está "Em análise". Daniel Andrade, 01/12/2026, no replanejamento | R8; Telas |
| L16 | "1 Foto Anexada (Frente)" (R8) não cobre o envio com o verso. | **Pendente de validação do PO.** Proposta aplicada: com o verso, "2 Fotos Anexadas (Frente e Verso)". Daniel Andrade, 01/12/2026, no replanejamento | R8 |
| L17 | "+ Não encontrou o Álbum? Sugerir Álbum" fica fora do escopo (CCD010), mas o frame mostra o link. Mostrar e levar para onde? | **Pendente de validação do PO.** Proposta aplicada: mostrar como no frame, levando à página "Solicitar álbum" da CCD010 (`/albuns/solicitar`), em construção até a CCD010 entrar. Daniel Andrade, 01/12/2026, no replanejamento | Fora do escopo; Telas |
| L18 | "Minhas Solicitações Anteriores", "Ver todas" e "Acompanhar Solicitações" usam `underConstructionRoute` (L6), que precisa de uma rota e de uma user story. Qual? | **Pendente de validação do PO.** Proposta aplicada: a rota `/solicitacoes`, em construção, com "user story a definir" até a página virar caso de uso próprio. Daniel Andrade, 01/12/2026, no replanejamento | R14 |
| L19 | O frame não fixa o texto das linhas de "Minhas solicitações" ("Cristiano Ronaldo #007 / Prizm Gold • Copa 2026", "Luffy Gear 5 Manga OP-05 / One Piece • Há 4 horas"). | **Pendente de validação do PO.** Proposta aplicada: o nome (com "#<número>" na carta), "<álbum ou franquia> • <há quanto tempo>", a foto enviada e o selo do status; a lista mostra solicitações de carta e de álbum. Daniel Andrade, 01/12/2026, no replanejamento | R14 |
| L20 | As franquias do frame têm um ícone cada ("Futebol / Esportes", "Pokémon TCG"...), mas vêm do cadastro (L3), que não guarda ícone. | **Pendente de validação do PO.** Proposta aplicada: o mesmo ícone de categoria em todas as franquias. Daniel Andrade, 01/12/2026, no replanejamento | R12; Telas |
| L21 | As fotos do cliente vão para a mesma pasta `cards` do catálogo, que exige 1200×1600 px (CCD106)? E o vendedor, que só envia para `listings`? | Decisão técnica: a pasta própria `requests`, separada por usuário, sem o tamanho mínimo, para `CUSTOMER` e `SELLER`. Daniel Andrade, 01/12/2026, no replanejamento | ADR-087, item 4 (Proposto); R6 |
