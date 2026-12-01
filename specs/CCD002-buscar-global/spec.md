# CCD002 — Buscar Global

- **Status:** Em implementação
- **Fase:** MVP
- **User story:** #107 `CCD002-Buscar Global`
- **Caso de uso:** [02-buscar-global.md](../../docs/Casos-De-Uso/02-buscar-global.md) · complemento: [escopo-adicional.md](../../docs/Casos-De-Uso/escopo-adicional.md) (EA-002-01)
- **Atores:** Visitante (o cliente logado usa a mesma busca) · **Pré-condições:** estar na Home ou com a barra de busca visível
- **Data:** 2026-11-21 · **Autor:** Daniel Andrade · **Revisão:** 2026-11-30, Felipe Consulim (decisões L1–L3 da CCD024: a pesquisa de cartas com filtros entra na aba "Cartas" desta página, e as duas stories são feitas juntas)
- **Aprovação:** Felipe Consulim (PO), 30/11/2026 (de novo em 30/11/2026, com a L21)

## Objetivo

> Como visitante eu quero buscar cartas, usuários e grupos diretamente no painel público.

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
| R1 | A busca e a página do álbum do catálogo funcionam sem login, e a API responde sem token. O cliente logado usa a mesma busca, com o menu da Área do Cliente (item "Pesquisar") | Permissão | `02`, Atores; EA-001-01 |
| R2 | Barra de busca global no topo de todas as telas públicas, com o texto de exemplo "Buscar cartas, álbuns, usuários e grupos"; selecioná-la habilita a digitação | Campo | `02`, FP 1–2 |
| R3 | Submeter o termo abre a página de resultados com o termo no título | Ação | `02`, FP 3 |
| R4 | O sistema valida o termo antes de consultar (regra: L1) | Regra | `02`, FP 4 (L1) |
| R5 | Página de resultados com o rótulo "BUSCA", o título "Resultados para “<termo>”" e o resumo "<n> cartas, <n> usuários, <n> grupos e <n> álbuns" | Tela | `02`, FP 5 |
| R6 | Abas "Tudo (<n>)", "Cartas (<n>)", "Usuários (<n>)", "Grupos (<n>)" e "Álbuns (<n>)": "Tudo" mostra todos os grupos; cada uma das outras mostra só o seu | Tela | `02`, FP 5 |
| R7 | Grupo "Cartas" com os anúncios ativos cuja carta corresponde ao termo: imagem, "<categoria> • <coleção>", nome da carta, condição, "Preço", preço e @vendedor; "Ver todas →" abre a aba Cartas | Tela | `02`, FP 5 |
| R8 | Selecionar um anúncio da aba "Tudo" abre o detalhe do anúncio (`/anuncios/:id`), como na Home e no Explorar; selecionar uma carta da aba "Cartas" abre o perfil da carta (CCD030) | Ação | `02`, FP 5 (L21) |
| R9 | Grupo "Usuários" com iniciais (ou avatar), nome de usuário, "<n> vendas" e "Ver perfil", que abre o perfil público do usuário (CCD080); "Ver todos →" abre a aba Usuários | Tela | `02`, FP 5; EA-080-01 |
| R10 | Grupos com nome, "<n> membros", o selo "PÚBLICO" (`access_type = OPEN`) ou "REQUER APROVAÇÃO" (`CLOSED`) e o botão "Entrar no grupo" ou "Solicitar entrada" | Tela | `02`, FP 5; DBML `groups.access_type` |
| R11 | Álbuns com "Álbum <título>", "<categoria> • <n> cartas", o selo "ÁLBUM OFICIAL" e "Ver álbum", que abre a página pública do álbum | Tela | `02`, FP 5; EA-002-01 |
| R12 | Página pública do álbum do catálogo: trilha "Início / Busca / Álbum <título>", rótulo "ÁLBUM OFICIAL • <categoria>", capa, título, descrição, "Cartas", "Lançamento" e "Categoria", os botões "Adicionar à minha coleção" e "Favoritar" e "Cartas do álbum (<n>)" com Nº, imagem, nome e "Ver carta" em cada carta | Tela | EA-002-01 (L20) |
| R13 | "Ver carta" abre o perfil da carta (CCD030) | Ação | EA-002-01 |
| R14 | Para o visitante, "Adicionar à minha coleção" e "Favoritar" pedem login: abrem "Entre para continuar" com o texto da ação ("Faça login para adicionar o álbum à sua coleção." ou "Faça login para favoritar o álbum.", seguido de "É rápido e grátis."), o "✕", "Continuar com Google", o separador "ou", "Entrar com e-mail e senha", "Criar conta grátis" e "Ao continuar, você aceita os Termos de Uso e a Política de Privacidade." | Regra | EA-002-01; `30`, FA 1–2; Figma `1160-2457` (L18, L19) |
| R15 | Sem nenhum resultado, a página mostra "0 resultados" e "Nenhum resultado encontrado para o termo pesquisado" | Mensagem | `02`, FA 1 |
| R16 | Só entram cartas `ACTIVE` não excluídas, anúncios `ACTIVE` não excluídos e registros sem `deleted_at` | Regra | ADR-053, item 5; ADR-015; DBML `listings.status` |
| R17 | Cada tela desta user story fica igual ao seu frame do Figma (seção **Telas (Figma)**): layout, medidas, espaçamentos, cores, tipografia, ícones, imagens, textos e estados | Fidelidade | Figma (frames da seção Telas); ADR-060, itens 1 e 5; ADR-070; `CLAUDE.md`, Figma |
| R18 | A aba "Cartas" aberta sozinha recebe a pesquisa de cartas da CCD024: as cartas do catálogo com o painel de filtros (nome ou número, coleção, categoria, raridade e idioma), aberta ao visitante | Tela | `24`–`29`, Atores e Pré-condições (reescritos em 30/11/2026); CCD024, L1–L3 (L16) |

## Critérios de aceite

- **CA1** (R2, R3, R5, R6, R7, R9–R11) — **Dado** anúncios, usuários, grupos e álbuns que correspondem a "charizard",
  **quando** o visitante digita "charizard" na barra do topo e confirma, **então** abre "Resultados para “charizard”" com o
  resumo, as abas com as contagens e os grupos de cartas, usuários, grupos e álbuns.
- **CA2** (R6) — **Dado** os resultados abertos em "Tudo", **quando** o visitante seleciona "Usuários (<n>)", **então** só os
  usuários aparecem; "Ver todos →" do grupo Usuários leva à mesma aba.
- **CA3** (R8) — **Dado** os resultados, **quando** o visitante seleciona um anúncio da aba "Tudo", **então** abre o detalhe do anúncio; **quando** seleciona uma carta da aba "Cartas", **então** abre o perfil daquela carta.
- **CA4** (R9) — **Dado** os resultados, **quando** o visitante seleciona "Ver perfil" de um usuário, **então** abre o perfil
  público dele.
- **CA5** (R11–R13) — **Dado** um álbum no resultado, **quando** o visitante seleciona "Ver álbum", **então** abre a página do
  álbum com capa, dados e a lista de cartas; **quando** seleciona "Ver carta", **então** abre o perfil da carta.
- **CA6** (R14) — **Dado** um visitante na página do álbum, **quando** seleciona "Favoritar" ou "Adicionar à minha coleção",
  **então** abre "Entre para continuar" e nada é gravado.
- **CA7** (R15) — **Dado** um termo sem correspondência, **quando** o visitante busca, **então** vê "0 resultados" e
  "Nenhum resultado encontrado para o termo pesquisado".
- **CA8** (R1) — **Dado** uma requisição sem token, **quando** o frontend chama a busca, **então** a API responde `200`;
  **dado** um cliente logado, **então** a mesma página aparece com o menu da Área do Cliente e "Pesquisar" destacado.
- **CA9** (R4) — **Dado** um termo que não passa na validação da L1, **quando** o visitante tenta buscar, **então** a busca
  não é enviada (ou a API responde `400 VALIDATION_ERROR`) e a tela explica o motivo.
- **CA10** (R16) — **Dado** um anúncio pausado e uma carta em rascunho com o termo no nome, **quando** o visitante busca,
  **então** nenhum dos dois aparece.
- **CA11** (R10) — **Dado** um grupo fechado no resultado, **quando** a página abre, **então** ele mostra "REQUER APROVAÇÃO" e
  "Solicitar entrada"; um grupo aberto mostra "PÚBLICO" e "Entrar no grupo".
- **CA12** (R17 de Fidelidade) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o
  print dela é comparado lado a lado com o print do frame `1112-3970`, **então** não há diferença de layout, medida,
  espaçamento, cor, fonte, texto, ícone ou imagem; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem
  rolagem horizontal.
- **CA13** (R17 de Fidelidade) — Idem ao CA12, com o estado sem resultados e o frame `1112-4356`.
- **CA14** (R17 de Fidelidade) — Idem ao CA12, com o modal "Entre para continuar" sobre os resultados e o frame `1160-2457`
  (depende da L6).
- **CA15** (R17 de Fidelidade) — Idem ao CA12, com a página do álbum do catálogo e o frame `1160-1845`.

- **CA16** (R17) — **Dado** cada tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é comparado lado a lado com o print do frame correspondente (`1112-4356`, `1160-2457`, `1160-1845`), **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA17** (R18) — **Dado** o visitante sem login em "Resultados para “charizard”", **quando** seleciona a aba "Cartas (<n>)", **então** vê as cartas do catálogo com o painel de filtros da CCD024 (o conteúdo da lista depende da L16).
## Dados

| Tabela | Colunas e enums usados | Observação |
|---|---|---|
| `listings` | `card_id`, `seller_id`, `condition_id`, `price`, `status` (`ACTIVE`), `deleted_at` | grupo Cartas |
| `listing_photos` | `url`, `sort_order` | imagem do anúncio (L13) |
| `cards` | `name`, `number`, `front_image_url`, `album_id`, `category_id`, `status` (`ACTIVE`), `deleted_at` | busca e página do álbum |
| `albums` | `title`, `description`, `cover_url`, `total_cards`, `year`, `category_id`, `status` (`album_status`), `deleted_at` | grupo Álbuns e página do álbum |
| `categories` | `name`, `parent_category_id` | rótulos |
| `card_conditions` | `name` | condição do anúncio |
| `users` | `username`, `role`, `status`, `deleted_at` | grupo Usuários (L3) |
| `profiles` | `avatar_url` | avatar; sem foto, as iniciais |
| `orders` | `seller_id`, `status` | "<n> vendas" (L4) |
| `groups` | `name`, `access_type` (`group_access_type`), `status` (`group_status`), `deleted_at` | grupo Grupos (L5) |
| `group_members` | `group_id` | "<n> membros" |

## Telas (Figma)

| Tela | Frame | Requisitos | Veredito |
|---|---|---|---|
| Público - Busca | [1112-3970](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1112-3970) | R2, R3, R5–R11 | ⚠️ Difere: grupos e álbuns numa seção só (L12) |
| Público - Busca - sem resultados | [1112-4356](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1112-4356) | R15 | ⚠️ Difere: texto de apoio só no Figma (L7) |
| Público - Busca - entre para continuar | [1160-2457](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1160-2457) | — | ✅ Bate com as decisões de 30/11/2026 (L6, L18, L19) |
| Público - Álbum do catálogo | [1160-1845](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1160-1845) | R12–R14 | ✅ Bate com as decisões de 30/11/2026 (L9, L20) |

- O frame de referência "Referência - Pesquisar" (`1122-18396`) diz que o cliente logado usa a mesma busca, com o menu do
  cliente e o topo com notificações e perfil (o topo e o menu do cliente seguem `1122-17812`).
- **Diferenças com o Figma** (decisão em Lacunas e decisões): Busca — o `02`, FP 5, agrupa em Cartas, Usuários, Grupos e
  Álbuns; o frame junta "Grupos e álbuns" numa seção (L12).
- **Só no Figma** (faz sentido implementar? decisão em Lacunas e decisões): "Entre para continuar" ao entrar num grupo
  (L6); "Confira a grafia ou busque pelo nome da coleção." no vazio (L7); "Buscar carta no álbum" e "Carregar mais cartas"
  na página do álbum (L9).
- **O que falta no Figma** (implementar mesmo assim, no estilo da tela): R6 a aba de um grupo só (ex.: "Cartas") aberta
  (L10); R4 o aviso de termo inválido (L1); R14 o modal "Entre para continuar" sobre a página do álbum (o desenho do modal
  está em `1160-2457` e `1112-5461`); R18 o painel de filtros da aba "Cartas", que o Gabriel vai desenhar (CCD024, L1).
- **Diferenças aceitas na validação (01/12/2026):** os cartões de anúncio usam o `ListingCard` compartilhado (Home e Explorar), 3 px mais alto que o frame; as abas ganharam a variante `chips` do `Tabs`, igual ao frame; no celular, as abas rolam na própria faixa, os botões dos cartões e o "Ver todas →" crescem para 40 px de toque e o "✕" do "Entre para continuar" continua com 28 px, como no perfil da carta (componente compartilhado). A aba de um grupo só, a página sem termo e o carregando seguem o estilo da página (L10, L14, L15).

## Fora do escopo

- Entrar no grupo ou solicitar entrada (cliente logado) — CCD039.
- Perfil público do usuário — CCD080 (EA-080-01).
- Perfil da carta — CCD030.
- "Adicionar à minha coleção" e "Favoritar" para o cliente logado — Minha Coleção (CCD008/CCD022) e CCD055 (a página só monta o `FavoriteButton` da CCD055, L22).
- Login e cadastro a partir de "Entre para continuar" — CCD004 e CCD003.
- Explorar marketplace com filtros e ordenação — CCD078 e CCD068.
- As regras dos filtros da aba "Cartas" (nome, número, coleção, categoria, raridade e idioma) — CCD024 a CCD029, feitas junto
  com esta story; aqui fica só o lugar delas na página (R18).

## Lacunas e decisões

| ID | Pergunta | Decisão | Onde foi registrada |
|---|---|---|---|
| L1 | Que validação o termo recebe (`02`, FP 4)? Tamanho mínimo e máximo, termo só com espaços? (proposta: de 2 a 100 caracteres sem contar os espaços das pontas; vazio não envia) | De 2 a 100 caracteres, sem contar os espaços das pontas; vazio não envia e, com 1 caractere, a tela pede pelo menos 2. Felipe Consulim (PO), 30/11/2026 | `02`, FP 4; R4; CA9 |
| L2 | Quais campos cada grupo pesquisa e como compara? (proposta: cartas por `cards.name` dos anúncios ativos; usuários por `username`; grupos por `name`; álbuns por `title`; sem diferenciar maiúsculas e acentos, por trecho) | Por trecho, sem diferenciar maiúsculas (o acento conta, como na CCD021 L5, pelos índices `pg_trgm` do ADR-082): cartas por nome e número, usuários por `username`, grupos por `name`, álbuns por `title`. Felipe Consulim (PO), 30/11/2026 | `02`, FP 4; R4 |
| L3 | Quais usuários aparecem? O Figma mostra vendedores com "<n> vendas". Entram colecionadores sem vendas, `ADMIN`, suspensos e bloqueados? (proposta: `CUSTOMER` e `SELLER` com `status = ACTIVE`; "<n> vendas" só para `SELLER`) | `CUSTOMER` e `SELLER` com `status = ACTIVE` e sem `deleted_at`; "<n> vendas" só para o `SELLER`, e o colecionador aparece sem essa linha. Felipe Consulim (PO), 30/11/2026 | `02`, FP 5; R9 |
| L4 | O que conta em "<n> vendas"? Mesma pergunta da L3 da CCD001 (status `DELIVERED` ou `COMPLETED`). (proposta: pedidos `COMPLETED` do vendedor) | Pedidos `COMPLETED` do vendedor, como a CCD001 (L3). Felipe Consulim (PO), 30/11/2026 | R9 |
| L5 | Grupos suspensos (`group_status.SUSPENDED`) aparecem na busca? (proposta: só `ACTIVE` e `WARNED`) | Só grupos `ACTIVE` e `WARNED`; o suspenso não aparece. Felipe Consulim (PO), 30/11/2026 | `02`, FP 5; R10 |
| L6 | O Figma (`1160-2457`) mostra "Entre para continuar" com "Faça login para entrar no grupo. É rápido e grátis." quando o visitante seleciona "Entrar no grupo"; o `02` não fala disso. Faz sentido implementar? (proposta: sim, o mesmo modal do `30`, FA 2; depois do login, volta à busca) | Sim: "Entrar no grupo" e "Solicitar entrada" abrem para o visitante o mesmo "Entre para continuar" da CCD030; depois do login, volta à busca. Felipe Consulim (PO), 30/11/2026 | `02`, FA 2; R14 |
| L7 | O vazio do Figma tem o texto de apoio "Confira a grafia ou busque pelo nome da coleção.", que o `02`, FA 1, não traz. Faz sentido implementar? | Sim, como no Figma: o vazio mostra também "Confira a grafia ou busque pelo nome da coleção." Felipe Consulim (PO), 30/11/2026 | `02`, FA 1; R15 |
| L8 | O que significa o selo "ÁLBUM OFICIAL"? Todo álbum do catálogo é oficial? Álbum `INACTIVE` aparece? (proposta: todo álbum `ACTIVE` mostra o selo; `INACTIVE` não aparece) | Todo álbum `ACTIVE` do catálogo é oficial e mostra o selo; o álbum `INACTIVE` não aparece (como na CCD021 L8). Felipe Consulim (PO), 30/11/2026 | `02`, FP 5; R11 |
| L9 | Na página do álbum, "Buscar carta no álbum" e "Carregar mais cartas" só existem no Figma (o EA-002-01 fala só da lista). Faz sentido implementar? (proposta: sim; busca por nome ou número e 8 cartas por vez, como no Explorar) | Sim: "Buscar carta no álbum" por nome ou número e 8 cartas por vez com "Carregar mais cartas". Felipe Consulim (PO), 30/11/2026 | EA-002-01; R12 |
| L10 | A aba de um grupo só (ex.: "Cartas (842)") não tem desenho: quantos itens e como carrega mais? (proposta: o mesmo cartão, com "Carregar mais" de 8 em 8) | A aba de um grupo só usa o mesmo cartão, numa grade, com "Carregar mais" de 8 em 8; a aba "Cartas" segue a CCD024 (L8). Felipe Consulim (PO), 30/11/2026 | `02`, FP 5; R6 |
| L11 | Quantos itens cada grupo mostra na aba "Tudo"? O Figma mostra 4 cartas, 2 usuários, 2 grupos e 2 álbuns. (proposta: como o Figma) | Como o Figma: 4 anúncios, 2 usuários, 2 grupos e 2 álbuns na aba "Tudo"; grupo sem resultado não aparece. Felipe Consulim (PO), 30/11/2026 | `02`, FP 5; R6 |
| L12 | O `02`, FP 5, separa Grupos e Álbuns; o Figma junta os dois na seção "Grupos e álbuns" (as abas continuam separadas). Qual vale? | Seguir o Figma: na aba "Tudo", uma seção "Grupos e álbuns"; as abas "Grupos" e "Álbuns" continuam separadas. Felipe Consulim (PO), 30/11/2026 | `02`, FP 5; R10, R11 |
| L13 | Imagem e categoria do cartão do anúncio: mesma pergunta da CCD001 (L7 e L8). Decidir uma vez para CCD001, CCD002 e CCD078 | Segue a CCD001 (L7 e L8): a primeira foto do anúncio e, sem foto, a frente da carta; a categoria raiz, pela carta, incluindo as subcategorias. Felipe Consulim (PO), 30/11/2026 | R7; CCD001 |
| L14 | O que abre o item "Pesquisar" do menu, sem termo? Não há frame nem passo. (proposta: a página "BUSCA" com o campo do topo em foco e sem resultados) | Abre a página "BUSCA" sem resultados, com o pedido para digitar um termo e o foco no campo do topo. Felipe Consulim (PO), 30/11/2026 | `02`, FP 1–2; R3 |
| L15 | Estados de carregando e de erro não estão na documentação nem no Figma. (proposta: o padrão da Área do Cliente) | O padrão do projeto: `LoadingState` e `ErrorState` no estilo da página. Felipe Consulim (PO), 30/11/2026 | Telas |
| L16 | O `02`, FP 5, diz que "Cartas" são os anúncios ativos (e o Figma `1112-3970` mostra anúncios com preço e @vendedor), mas a CCD024 (L1, L3) pôs na aba "Cartas" a pesquisa das cartas do catálogo com filtros. Como a aba junta as duas coisas? (proposta: na aba "Tudo", o grupo "Cartas" continua com os anúncios do frame; a aba "Cartas" aberta sozinha lista as cartas do catálogo com os filtros, e cada carta leva ao perfil dela, onde estão os anúncios, CCD030) | Na aba "Tudo", o grupo "Cartas" mostra os anúncios do frame; a aba "Cartas" aberta sozinha lista as cartas do catálogo com os filtros da CCD024, e cada carta abre o perfil dela (CCD030), onde estão os anúncios. Felipe Consulim (PO), 30/11/2026 | `02`, FP 5; R7, R18 |
| L17 | O que a contagem "Cartas (<n>)" e o "<n> cartas" do resumo contam: anúncios ativos ou cartas do catálogo? Depende da L16. (proposta: cartas do catálogo, a mesma lista da aba) | As cartas do catálogo: "Cartas (<n>)" e "<n> cartas" do resumo contam a mesma lista da aba "Cartas". Felipe Consulim (PO), 30/11/2026 | `02`, FP 5; R5, R6 |
| L18 | O único frame do "Entre para continuar" (`1160-2457`) é o do grupo ("Faça login para entrar no grupo. É rápido e grátis."). Que texto aparece para "Adicionar à minha coleção" e "Favoritar" na página do álbum? | O mesmo modal, com o texto da ação: "Faça login para adicionar o álbum à sua coleção." ou "Faça login para favoritar o álbum.", seguido de "É rápido e grátis.", como o modal da CCD030. Felipe Consulim (PO), 30/11/2026 | R14 |
| L19 | O modal do Figma tem o separador "ou", o "✕" e "Ao continuar, você aceita os Termos de Uso e a Política de Privacidade.", que o R14 não listava. Faz sentido implementar? | Sim, como no Figma, reaproveitando o modal da CCD030. Felipe Consulim (PO), 30/11/2026 | R14 |
| L20 | A trilha da página do álbum é "Início / Busca / <álbum>" (EA-002-01) ou "Início / Busca / Álbum <título>" (Figma `1160-1845`)? | Seguir o Figma: "Álbum <título>". Felipe Consulim (PO), 30/11/2026 | R12 |
| L21 | O R8 dizia que a carta do resultado abre o perfil da carta, mas a aba "Tudo" mostra anúncios (L16), e o `ListingCard` leva ao detalhe do anúncio. Para onde vai o anúncio? | Para o detalhe do anúncio, como na Home e no Explorar; a carta da aba "Cartas" abre o perfil da carta. Felipe Consulim (PO), 30/11/2026 | `02`, FP 5; R8; CA3 |
| L22 | Quem faz o "Favoritar" da página pública do álbum (`1160-1845`)? | A CCD055 entrega o `FavoriteButton` genérico (alvo + id), exportado por `@/features/notifications`, com o favoritar, o estado "♥ Favoritado", os avisos e o "Entre para continuar" do visitante; esta página só o monta no `CatalogAlbumPage`, com o alvo álbum e o id do álbum, e os CA1 e CA5 da CCD055 são validados aqui quando a página entrar (Daniel, 29/11/2026, L10 da CCD055); validada pelo PO (Felipe Consulim, 01/12/2026) na revisão de codaqui/cromocard-workspace#90 | spec da CCD055 (L10, R2); plano.md (Dependências) |
