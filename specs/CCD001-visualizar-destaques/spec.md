# CCD001 — Visualizar Destaques

- **Status:** Em implementação
- **Fase:** MVP
- **User story:** #88 `CCD001-Visualizar Destaques`
- **Caso de uso:** [01-visualizar-destaques.md](../../docs/Casos-De-Uso/01-visualizar-destaques.md) · complementos: [escopo-adicional.md](../../docs/Casos-De-Uso/escopo-adicional.md) (EA-001-01, EA-001-03, EA-001-05, EA-001-06, EA-001-07)
- **Atores:** Visitante · **Pré-condições:** acessar a URL base da aplicação (sem login)
- **Data:** 2026-11-21 · **Autor:** Daniel Andrade
- **Aprovação:** 2026-11-29, Lucas Oliveira Lima, com as propostas da spec (L5 e L9, sem proposta na spec, seguem a documentação); validada pelo PO (Felipe Consulim, 29/11/2026) na revisão de codaqui/cromocard-workspace#80; fatia da demo (L12–L15) aprovada em 2026-11-30 por Lucas Oliveira Lima

## Objetivo

> Como visitante eu quero ver destaques, cartas mais procuradas, anúncios recentes e categorias na tela Home.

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
| R1 | A Home abre na URL base sem login, e a API que alimenta a Home responde sem token | Permissão | `01`, Atores e Pré-condições |
| R2 | Destaque principal com o rótulo "MARKETPLACE DE CARTAS COLECIONÁVEIS", o título "Organize, encontre e compre cartas", o texto de apoio e os atalhos "Criar conta grátis" e "Explorar o marketplace" | Tela | `01`, FP 2 |
| R3 | "Criar conta grátis" abre o cadastro (CCD003); "Explorar o marketplace" abre o Explorar marketplace (CCD078) | Ação | `01`, FP 2; `78`, FP 1 |
| R4 | Seção "Mais procuradas nos últimos 30 dias" com as 4 cartas do catálogo que têm mais vendas concluídas nos últimos 30 dias, em ordem decrescente de vendas: imagem, quantidade de vendas e categoria ("<n> vendas • <categoria>") e nome da carta | Tela | `01`, FP 2 |
| R5 | Só contam as vendas concluídas com data dentro dos últimos 30 dias: pedido `COMPLETED`, contado por `released_at`, somando `quantity` por carta (L3) | Regra | `01`, FP 2 (L3) |
| R6 | Seção "Cartas recém-anunciadas" com os 8 anúncios ativos mais recentes (`listings.status = ACTIVE`, não excluídos, `available_quantity > 0` e vendedor `ACTIVE`, L10), do mais novo para o mais antigo (`created_at`): imagem, categoria e coleção ("<categoria> • <coleção>"), nome da carta, condição, "Preço", preço e o nome de usuário do vendedor (@) | Tela | `01`, FP 2; DBML `listings` |
| R7 | O filtro de "Cartas recém-anunciadas" tem "Todas" e as categorias padrão (`is_default`), com a fixada (`is_pinned`) primeiro e as demais por `display_order` | Campo | `01`, FP 2; `104`, FP 9 (CCD104, R6 e L12) |
| R8 | Selecionar uma carta de "Mais procuradas" abre o perfil da carta (CCD030) | Ação | `01`, FP 3–4 |
| R9 | Selecionar um anúncio de "Cartas recém-anunciadas" abre o detalhe do anúncio | Ação | `01`, FP 3–4 |
| R10 | Escolher uma categoria abre o Explorar marketplace filtrado nela, incluindo as subcategorias; não filtra a seção na própria Home, como o Figma (L5, L7) | Ação | `01`, FP 4 (L5, L7) |
| R11 | Sem vendas concluídas nos últimos 30 dias, a seção "Mais procuradas" não aparece | Estado | `01`, FA 1 |
| R12 | Sem anúncios ativos, a seção "Cartas recém-anunciadas" informa "Ainda não há anúncios" (L6) | Estado | `01`, FA 2 (L6) |
| R13 | Menu lateral do visitante com Início, Marketplace e Pesquisar e, abaixo da divisória, Como funciona e Central de ajuda; o item da tela aberta fica destacado. Logado, o menu é o da Área do Cliente | Tela | EA-001-01 |
| R14 | Rodapé em todas as telas públicas com "© 2026 CromoCard" e os links "Como funciona", "Central de ajuda" e "Termos de Uso e Privacidade" | Tela | EA-001-03 |
| R15 | Topo com a barra de busca global "Buscar cartas, álbuns, usuários e grupos" (comportamento na CCD002) e os botões "Entrar" (CCD004) e "Criar conta grátis" (CCD003) | Tela | `02`, Pré-condições; Figma `1112-2169` |
| R16 | Cada tela desta user story fica igual ao seu frame do Figma (seção **Telas (Figma)**): layout, medidas, espaçamentos, cores, tipografia, ícones, imagens, textos e estados | Fidelidade | Figma (frames da seção Telas); ADR-060, itens 1 e 5; `CLAUDE.md`, Figma |
| R17 | Abaixo do destaque, o bloco estático "1 Encontre a carta / 2 Pague com proteção / 3 Receba e confirme", com os textos de apoio do frame | Tela | EA-001-05 (L1) |
| R18 | Cada carta de "Mais procuradas" mostra "A partir de" com o menor preço entre os anúncios ativos da carta; sem anúncio ativo, não mostra preço | Tela | EA-001-06 (L2) |
| R19 | "Ver no marketplace →" (Mais procuradas) e "Ver todas →" (Cartas recém-anunciadas) abrem o Explorar marketplace; "Ver todas" na ordem "Mais recentes" | Ação | EA-001-07 (L4) |

## Critérios de aceite

- **CA1** (R2, R4, R6) — **Dado** anúncios ativos e vendas concluídas nos últimos 30 dias, **quando** o visitante abre a URL
  base sem login, **então** vê o destaque principal com os dois atalhos, "Mais procuradas nos últimos 30 dias" com 4 cartas em
  ordem decrescente de vendas e "Cartas recém-anunciadas" do anúncio mais novo para o mais antigo.
- **CA2** (R1) — **Dado** uma requisição sem token, **quando** o frontend chama a API da Home, **então** ela responde `200`
  com os destaques.
- **CA3** (R5) — **Dado** uma carta com 10 vendas concluídas há 40 dias e nenhuma nos últimos 30, **quando** a Home abre,
  **então** essa carta não aparece em "Mais procuradas".
- **CA4** (R7) — **Dado** Pokémon fixada e a ordem salva Futebol, Magic: The Gathering, **quando** a Home abre, **então** o
  filtro mostra "Todas", Pokémon, Futebol e Magic: The Gathering, nessa ordem.
- **CA5** (R10) — **Dado** a Home aberta, **quando** o visitante escolhe "Pokémon" no filtro, **então** abre o Explorar
  marketplace com o filtro Categoria em Pokémon (L5).
- **CA6** (R8) — **Dado** a seção "Mais procuradas", **quando** o visitante seleciona uma carta, **então** abre o perfil
  daquela carta.
- **CA7** (R9) — **Dado** a seção "Cartas recém-anunciadas", **quando** o visitante seleciona um anúncio, **então** abre o
  detalhe daquele anúncio.
- **CA8** (R3) — **Dado** a Home, **quando** o visitante seleciona "Criar conta grátis" ou "Explorar o marketplace", **então**
  abre o cadastro ou o Explorar marketplace.
- **CA9** (R11) — **Dado** nenhuma venda concluída nos últimos 30 dias, **quando** a Home abre, **então** a seção "Mais
  procuradas" não aparece e o resto da página continua igual.
- **CA10** (R12) — **Dado** nenhum anúncio ativo, **quando** a Home abre, **então** "Cartas recém-anunciadas" mostra o aviso
  "Ainda não há anúncios".
- **CA11** (R13, R14) — **Dado** um visitante, **quando** abre a Home, **então** vê o menu lateral do visitante com "Início"
  destacado e o rodapé com os três links; **dado** um cliente logado, **então** o menu é o da Área do Cliente.
- **CA12** (R15) — **Dado** a Home, **quando** o visitante digita um termo na barra do topo e confirma, **então** abre a
  busca global (CCD002) com esse termo.
- **CA13** (R16 de Fidelidade) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o
  print dela é comparado lado a lado com o print do frame `1112-2169`, **então** não há diferença de layout, medida,
  espaçamento, cor, fonte, texto, ícone ou imagem; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem
  rolagem horizontal.
- **CA14** (R17) — **Dado** a Home, **quando** ela abre, **então** mostra, abaixo do destaque, os passos "1 Encontre a carta",
  "2 Pague com proteção" e "3 Receba e confirme".
- **CA15** (R18) — **Dado** em "Mais procuradas" uma carta com anúncios ativos de R$ 120,00 e R$ 95,00 e outra sem anúncio
  ativo, **quando** a Home abre, **então** a primeira mostra "A partir de" R$ 95,00 e a segunda não mostra preço.
- **CA16** (R19) — **Dado** a Home, **quando** o visitante seleciona "Ver no marketplace →" ou "Ver todas →", **então** abre o
  Explorar marketplace; por "Ver todas →", na ordem "Mais recentes".

## Dados

| Tabela | Colunas e enums usados | Observação |
|---|---|---|
| `listings` | `id`, `card_id`, `seller_id`, `condition_id`, `price`, `available_quantity`, `status` (`listing_status.ACTIVE`), `created_at`, `deleted_at` | `status` default `ACTIVE`; `price` decimal(10,2), devolvido como string (ADR-011) |
| `listing_photos` | `listing_id`, `url`, `sort_order` | imagem do anúncio (L8) |
| `cards` | `id`, `name`, `front_image_url`, `album_id`, `category_id`, `status` (`card_status.ACTIVE`), `deleted_at` | só `ACTIVE` (ADR-053, item 5) |
| `albums` | `title`, `category_id` | a "coleção" do cartão |
| `categories` | `name`, `parent_category_id`, `is_default`, `is_pinned`, `display_order`, `deleted_at` | filtro e rótulo da categoria (L7) |
| `card_conditions` | `name` | Mint, Near Mint, Ótimo, Bom, Regular |
| `users` | `username` | vendedor (@); `username` aceita nulo no DBML |
| `orders` | `listing_id`, `quantity`, `status` (`order_status`), datas | "vendas concluídas" (L3) |

## Telas (Figma)

| Tela | Frame | Requisitos | Veredito |
|---|---|---|---|
| Público - Home | [1112-2169](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1112-2169) | R2–R10, R13–R15, R17–R19 | ⚠️ Difere (decidido): o filtro de categoria abre o Explorar, e não filtra na própria Home (L5), e na fatia da demo fica escondido (L13); o bloco de 3 passos, o "A partir de" e os links "Ver …" entram (L1, L2, L4: R17–R19) |

- **Diferenças com o Figma** (decididas em Lacunas e decisões): Home — filtro "Todas / Pokémon / Magic …": no frame, os chips
  parecem filtrar a seção na própria Home; o `01`, FP 4, manda abrir o Explorar marketplace filtrado, e vale a documentação (L5).
- **Diferença aceita no topo (L15):** a logo fica na barra de topo de largura inteira, e não na coluna do menu, e a busca é a `SearchBar` compartilhada, com os botões Cartas/Usuários/Grupos, até a CCD002.
- **Só no Figma** (entram, decididos em Lacunas e decisões): Home — bloco "1 Encontre a carta / 2 Pague com
  proteção / 3 Receba e confirme" (L1, R17); "A partir de" com o preço nas cartas de "Mais procuradas" (L2, R18); links "Ver no
  marketplace →" e "Ver todas →" (L4, R19).
- **O que falta no Figma** (implementar mesmo assim, no estilo da tela): R11 Home sem a seção "Mais procuradas"; R12 aviso de
  que ainda não há anúncios; R13 Home com o menu da Área do Cliente (L9).

## Fora do escopo

- Busca global (comportamento da barra do topo) — CCD002.
- Cadastro e login ("Criar conta grátis", "Entrar") — CCD003 e CCD004.
- Explorar marketplace, filtros e ordenação — CCD078 e CCD068.
- Perfil da carta — CCD030; detalhe do anúncio — CCD079, CCD080 e CCD072.
- Como funciona e Central de ajuda (destino dos links do menu e do rodapé) — CCD005; Termos de Uso — CCD003 (EA-001-04).
- Gravar a ordem das categorias padrão — CCD104 (esta story só aplica a ordem).
- **Fatia da demo (L13):** o filtro de categorias (R7, R10; CA4, CA5) fica escondido até a CCD078 entregar `GET /categories/default` e o Explorar marketplace; "Explorar o marketplace", "Ver no marketplace →" e "Ver todas →" abrem `/marketplace` em construção até lá.
- "Categorias", "Comunidades", "Recursos" e "notícias" no menu ou na Home — saíram na revisão da Área Pública (EA-001-01; `escopo-adicional.md`, seção 3).

## Lacunas e decisões

| ID | Pergunta | Decisão | Onde foi registrada |
|---|---|---|---|
| L1 | O Figma (`1112-2169`) mostra, abaixo do destaque, o bloco "1 Encontre a carta / 2 Pague com proteção / 3 Receba e confirme" com textos de apoio; o `01` não fala dele. Faz sentido implementar? (proposta: sim, estático) | Sim: o bloco "1 Encontre a carta / 2 Pague com proteção / 3 Receba e confirme" é implementado, estático | EA-001-05; R17 |
| L2 | O Figma mostra "A partir de" e um preço em cada carta de "Mais procuradas"; o `01` não fala de preço. Faz sentido implementar? Se sim, é o menor preço entre os anúncios ativos da carta? E se a carta não tiver anúncio ativo? (proposta: sim, menor anúncio ativo; sem anúncio, sem preço) | Sim: "A partir de" é o menor preço entre os anúncios ativos da carta; sem anúncio ativo, o cartão não mostra preço | EA-001-06; R18 |
| L3 | O que é "venda concluída" e por qual data conta os 30 dias? O `order_status` tem `DELIVERED` e `COMPLETED`, e `orders` tem `paid_at`, `delivered_at` e `released_at`. Conta pedidos ou a soma de `quantity`? (proposta: `COMPLETED` por `released_at`, somando `quantity`) | Venda concluída é o pedido `COMPLETED`, contado por `released_at` nos últimos 30 dias, somando `quantity` por carta | `01`, FP 2 (ajustado); `orders` no DBML |
| L4 | Os links "Ver no marketplace →" (Mais procuradas) e "Ver todas →" (Cartas recém-anunciadas) só existem no Figma. Faz sentido implementar? Para onde levam? (proposta: os dois abrem o Explorar marketplace; "Ver todas" na ordem "Mais recentes") | Sim: "Ver no marketplace →" e "Ver todas →" abrem o Explorar marketplace; "Ver todas" na ordem "Mais recentes" | EA-001-07; R19 |
| L5 | O filtro de categorias filtra "Cartas recém-anunciadas" na própria Home (como o Figma sugere e o EA-001-01 chama de "abas na Home") ou abre o Explorar marketplace filtrado (`01`, FP 4)? | Vale a documentação: escolher a categoria abre o Explorar marketplace filtrado nela (o Figma filtra na própria Home; a diferença fica registrada) | `01`, FP 4 |
| L6 | Qual o texto do aviso sem anúncios ativos (`01`, FA 2)? Não há frame desse estado. (proposta: "Ainda não há anúncios", no estilo do vazio do Explorar `1112-3674`) | "Ainda não há anúncios", no estilo do vazio do Explorar (`1112-3674`) | `01`, FA 2; R12 |
| L7 | Qual categoria do anúncio aparece no cartão e conta no filtro: a da carta (`cards.category_id`) ou a do álbum (`albums.category_id`)? Uma carta de subcategoria (ex.: "Seleções", filha de Futebol) entra no filtro da categoria raiz? (proposta: a categoria raiz, pela carta ou pelo álbum, incluindo as subcategorias; decidir junto com CCD027 e CCD078) | Categoria raiz, pela carta ou pelo álbum (a carta com álbum tem a franquia do álbum, ADR-064), incluindo as subcategorias; alinhar com CCD027 e CCD078 | `01`, FP 4; ADR-064; R10 |
| L8 | Qual imagem o cartão do anúncio mostra: a primeira foto do anúncio (`listing_photos`) ou a frente da carta do catálogo? (proposta: a primeira foto e, sem foto, a frente da carta, como no `74`, FA 1) | A primeira foto do anúncio; sem foto, a frente da carta (como no `74`, FA 1) | `74`, FA 1 |
| L9 | O que o cliente logado vê na URL base: esta Home com o menu da Área do Cliente (EA-001-01) ou o Início da coleção (CCD007, `1122-17812`)? | Vale a documentação: o cliente logado vê esta Home com o menu da Área do Cliente | EA-001-01 |
| L10 | Quantos anúncios "Cartas recém-anunciadas" mostra? O Figma mostra 8 (duas linhas de 4) e o `01` não diz. Anúncio com `available_quantity = 0` ou de vendedor suspenso aparece? (proposta: 8; só `available_quantity > 0` e vendedor `ACTIVE`) | 8 anúncios (duas linhas de 4); só `available_quantity > 0` e vendedor `ACTIVE`, como na CCD078 | `01`, FP 2 (ajustado) |
| L11 | Os estados de carregando e de erro da Home não estão na documentação nem no Figma. (proposta: o padrão de carregando e erro já usado na Área do Cliente, por seção) | O padrão de carregando e erro já usado na Área do Cliente, por seção | ADR-041 (`LoadingState` e `ErrorState`) |
| L12 | `GET /listings` (CCD078, spec em Rascunho) não existe e "Cartas recém-anunciadas" depende dele. Esperar a CCD078 ou entregar já uma parte? | Esta story cria `GET /api/v1/listings` mínimo, público, só com `sort=-createdAt`, `page` e `pageSize`, no contrato e nas regras do plano da CCD078; a CCD078 acrescenta os filtros e o `ListingCard` completo | `plano.md` (Contrato da API); plano da CCD078 |
| L13 | O filtro de categorias e os destinos "Explorar o marketplace" / "Ver todas →" / "Ver no marketplace →" dependem da CCD078. O que fazer na fatia da demo? | Os chips ficam escondidos (R7, R10, CA4, CA5 ⏳ CCD078) e os três links abrem `/marketplace` em construção (`underConstructionRoute`); a tela difere do frame nos chips | Fora do escopo; Telas |
| L14 | O menu do visitante, o rodapé, o `router.tsx` e a feature `public` também mudam no PR codaqui/cromocard-frontend#42 (CCD005), aberto. Onde fazer o T4? | A branch do frontend sai da branch do #42 e reaproveita o que ele já trouxe; o PR desta story depende do merge do #42 | `tarefas.md` |
| L15 | O topo do frame `1112-2169` põe a logo na coluna do menu lateral e usa um campo de busca estreito, sem os botões de escopo; o `SiteShell` tem uma barra de topo de largura inteira, com a `SearchBar` compartilhada (Cartas/Usuários/Grupos, CCD002), usada em todas as telas do site. Seguir o frame agora? | Não nesta story: o topo atual fica, e a diferença vale até a CCD002 definir o campo de busca e o topo | Telas |
