# CCD055 — Favoritar Álbum

- **Status:** Em implementação
- **Fase:** MVP
- **User story:** #1315 `CCD055 - Favoritar Álbum` (criada em 22/11/2026)
- **Caso de uso:** [55-favoritar-album.md](../../docs/Casos-De-Uso/55-favoritar-album.md) · relacionado: [56-favoritar-carta.md](../../docs/Casos-De-Uso/56-favoritar-carta.md) (a mesma central "Meus Favoritos") · escopo adicional: EA-002-01, EA-055-01, EA-055-02 e EA-056-01 ([escopo-adicional.md](../../docs/Casos-De-Uso/escopo-adicional.md))
- **Atores:** Cliente · **Pré-condições:** autenticado; álbum disponível para visualização
- **Data:** 2026-11-21 (decisões em 2026-11-29) · **Autor:** Daniel Andrade
- **Aprovação:** Daniel Andrade, 2026-11-29 (decisões L1–L14); validada pelo PO (Felipe Consulim, 01/12/2026) na revisão de codaqui/cromocard-workspace#90

## Objetivo

> Como Cliente preciso favoritar álbuns para acessá-los rapidamente posteriormente.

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
| R1 | Favoritar exige login: a API responde `401` sem token; o visitante que seleciona "Favoritar" na página pública do álbum vê "Entre para continuar", com "Continuar com Google", "Entrar com e-mail e senha" e "Criar conta grátis" | Permissão | `55`, Pré-condições; EA-002-01; `30`, FA 1–2; ADR-005 |
| R2 | A página pública do álbum mostra a opção "Favoritar" ao visitante, ao cliente e ao vendedor (o administrador não vê a opção e recebe `403 FORBIDDEN` em `/me/favorites`): esta spec entrega o botão, e a CCD002 o monta na página quando ela existir | Tela | `55`, FP 1–2; EA-002-01 (L4, L10, L14) |
| R3 | Selecionar "Favoritar" grava o favorito: `favorites` com `user_id`, `type = ALBUM` e `album_id`, e só o `album_id` preenchido entre os alvos (`CHECK` no banco) | Regra | `55`, FP 3–4; DBML `favorites`; ADR-032; ADR-078, item 4 (L1) |
| R4 | Depois de favoritar, a opção passa a "♥ Favoritado" e o sistema confirma com "Álbum adicionado aos favoritos." | Estado | `55`, FP 5 (L3) |
| R5 | Selecionar de novo num álbum favoritado remove o favorito (`deleted_at = now()`), a opção volta a "Favoritar" e o sistema confirma com "Álbum removido dos favoritos." | Ação | `55`, FA 1–2 (L3); ADR-015, item 1 |
| R6 | O usuário tem no máximo um favorito ativo por álbum: favoritar é idempotente, e favoritar de novo depois de remover cria outra linha | Regra | `55`, FA 1–2; ADR-078, itens 1–3 (L2) |
| R7 | Álbum indisponível (inexistente, excluído ou `albums.status = INACTIVE`) não pode ser favoritado: a API recusa com `404 ALBUM_NOT_FOUND` e a tela informa "Este álbum não está disponível para ser favoritado." | Regra | `55`, FA 3–4 (L3, L9); DBML `albums.status` |
| R8 | "Meus Favoritos" > "Álbuns" lista os álbuns favoritados do usuário, dos mais recentes para os mais antigos, só os `ACTIVE` e não excluídos, e "Abrir álbum" abre a página pública do álbum (o "Em construção" até a CCD002) | Tela | `55`, FP 6–7; EA-056-01 (L9, L11) |
| R9 | Cada tela desta user story fica igual ao seu frame do Figma (seção **Telas (Figma)**): layout, medidas, espaçamentos, cores, tipografia, ícones, imagens, textos e estados | Fidelidade | Figma (frames da seção Telas); ADR-060, itens 1 e 5; `CLAUDE.md`, Figma |
| R10 | O cartão do álbum mostra capa, título, editora • total de cartas, o ♥ e "Abrir álbum"; com o álbum na coleção do usuário, mostra também o progresso ("<possuídas> / <total> cartas" e o percentual) e "Faltantes", que abre o álbum na coleção (o "Em construção" até a CCD013) | Tela | `55`, FP 7; EA-055-01 (L5) |
| R11 | O ♥ do cartão remove o favorito (`deleted_at = now()`), tira o álbum da lista e mostra o aviso "Álbum “<título>” removido dos favoritos" com "Desfazer"; "Desfazer" favorita o álbum de novo, numa linha nova, e ele volta ao topo da lista | Ação | `55`, FA 5–8; EA-055-02 (L3); ADR-078, item 2 |
| R12 | A aba "Álbuns" deixa de levar ao "Em construção" (CCD056, R13) e mostra "Álbuns (n)"; essa contagem e o total "Itens Salvos" só contam álbuns `ACTIVE` e não excluídos; "Recentes" fica fixo, sem menu | Tela | EA-056-01 (L6, L9) |
| R13 | "Buscar nos favoritos..." filtra os álbuns favoritados pelo título, sem diferenciar maiúsculas e acentos; sem resultado, a aba mostra "Nenhum álbum favoritado corresponde à busca." | Ação | `55`, FA 9–10; EA-056-01 (L6, L7) |
| R14 | Sem álbuns favoritados, a aba mostra "Você ainda não favoritou nenhum álbum." e o link "Buscar álbuns", que abre Pesquisar (o "Em construção" até a CCD002) | Estado | `55`, FA 11 (L7) |
| R15 | A aba "Álbuns" traz 20 álbuns por vez; "Carregar mais", no fim da lista, traz os próximos 20, também na busca, e some quando não há mais | Ação | `55`, FP 7; EA-056-01; ADR-011, Paginação (L12) |

## Critérios de aceite

- **CA1** (R2–R4) — **Dado** o cliente logado na página do álbum "Destinos Brilhantes", não favoritado, **quando** seleciona "Favoritar", **então** uma linha `favorites` com `type = ALBUM` e só o `album_id` é gravada, o botão passa a "♥ Favoritado" e aparece "Álbum adicionado aos favoritos.". A gravação e o botão são verificados nesta spec (API e `FavoriteButton`); na página, quando a CCD002 entrar (L10).
- **CA2** (R5) — **Dado** o álbum favoritado, **quando** o cliente seleciona a opção de novo, **então** o favorito fica com `deleted_at` preenchido, o botão volta a "Favoritar", aparece "Álbum removido dos favoritos." e o álbum sai de "Meus Favoritos".
- **CA3** (R6) — **Dado** o álbum não favoritado, **quando** chegam duas chamadas de favoritar o mesmo álbum ao mesmo tempo, **então** existe um só favorito ativo e as duas respondem `favorited: true`; **dado** um favorito removido, **quando** o cliente favorita de novo, **então** uma linha nova é gravada e a antiga continua com `deleted_at`.
- **CA4** (R7) — **Dado** um álbum com `status = INACTIVE`, excluído ou inexistente, **quando** alguém tenta favoritá-lo pela API, **então** recebe `404 ALBUM_NOT_FOUND` e nada é gravado; **dado** o botão de um álbum que deixou de estar disponível, **quando** o cliente seleciona "Favoritar", **então** a tela mostra "Este álbum não está disponível para ser favoritado.".
- **CA5** (R1) — **Dado** um visitante na página pública do álbum, **quando** seleciona "Favoritar", **então** vê "Entre para continuar" e nada é gravado; **dado** uma chamada sem token, **então** a API responde `401`. O modal é verificado no `FavoriteButton` nesta spec; na página, quando a CCD002 entrar (L10).
- **CA6** (R8, R10) — **Dado** o cliente com 2 álbuns favoritados, "Destinos Brilhantes" na coleção dele e "Clássico" fora dela, **quando** abre "Meus Favoritos" > "Álbuns", **então** vê os 2, do mais recente para o mais antigo, cada um com capa, título, editora • total de cartas, ♥ e "Abrir álbum"; só "Destinos Brilhantes" mostra "<possuídas> / 73 cartas", o percentual e "Faltantes"; "Abrir álbum" leva à página pública do álbum e "Faltantes", ao álbum na coleção (as duas no "Em construção" até a CCD002 e a CCD013).
- **CA7** (R8) — **Dado** a lista abrindo, **quando** a busca não respondeu ou falhou, **então** a tela mostra o carregamento ou um aviso de erro no estilo da tela.
- **CA8** (R9, R2) — **Dado** o botão "Favoritar" aberto em 1280 px, **quando** o print dele é comparado lado a lado com o botão do frame `1160-1845`, **então** fica igual ao do frame (o mesmo botão já comparado com os frames `1112-4615` e `1112-5772` na CCD056); e em 375, 768 e 1024 px o botão se adapta sem quebra. A comparação da página inteira com o frame é da CCD002 (L10).
- **CA9** (R9) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é comparado lado a lado com o print do frame `675-10770`, **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem, fora as diferenças decididas (L5, L6); e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA10** (R11) — **Dado** o álbum "Destinos Brilhantes" em "Meus Favoritos" > "Álbuns", **quando** o cliente seleciona o ♥ dele, **então** o favorito fica com `deleted_at` preenchido, o álbum sai da lista e aparece "Álbum “Destinos Brilhantes” removido dos favoritos" com "Desfazer"; **quando** seleciona "Desfazer", **então** uma linha nova é gravada e o álbum volta ao topo da lista.
- **CA11** (R12) — **Dado** o cliente com 3 cartas favoritadas, 2 álbuns favoritados `ACTIVE` e 1 álbum favoritado que passou a `INACTIVE`, **quando** abre "Meus Favoritos", **então** a aba mostra "Álbuns (2)", o topo mostra "5 Itens Salvos", a aba "Álbuns" abre a lista (e não o "Em construção") e o álbum `INACTIVE` não aparece.
- **CA12** (R13) — **Dado** os álbuns favoritados "Destinos Brilhantes" e "Clássico", **quando** o cliente digita "classico" em "Buscar nos favoritos...", **então** só "Clássico" aparece; **quando** digita um título que não está nos favoritos, **então** vê "Nenhum álbum favoritado corresponde à busca.".
- **CA13** (R14) — **Dado** o cliente sem álbuns favoritados, **quando** abre "Meus Favoritos" > "Álbuns", **então** vê "Você ainda não favoritou nenhum álbum." e o link "Buscar álbuns", que leva a Pesquisar.
- **CA14** (R15) — **Dado** o cliente com 25 álbuns favoritados, **quando** abre "Meus Favoritos" > "Álbuns", **então** vê os 20 mais recentes e "Carregar mais"; **quando** seleciona "Carregar mais", **então** vê os 25, na mesma ordem, e o botão some.

## Dados

| Tabela | Colunas e enums usados | Observação |
|---|---|---|
| `favorites` | `id`, `user_id`, `type` (`favorite_type`: `ALBUM`), `album_id`, `created_at`, `deleted_at` | criada pela CCD056 com os índices únicos parciais e o `CHECK` de alvo único (ADR-078); esta spec só acrescenta o alvo `ALBUM` na aplicação |
| `albums` | `id`, `title`, `publisher`, `total_cards`, `cover_url`, `status` (`album_status`: `ACTIVE`, `INACTIVE`), `deleted_at` | disponibilidade (R7), cartão (R10) e contagem (R12) |
| `collections` · `user_albums` | `collections.user_id`; `user_albums.collection_id`, `album_id`, `deleted_at` (a porcentagem é calculada pelas cartas marcadas, L13) | o álbum está na coleção do usuário? e o percentual (R10); `user_albums.is_favorite` não é usado (L1) |
| `collection_cards` · `cards` | `collection_cards.card_id`, `status` (`OWNED`, `DUPLICATE`), `deleted_at`; `cards.album_id`, `deleted_at` | as cartas possuídas do álbum (R10), com a regra da coleção |

## Telas (Figma)

| Tela | Frame | Requisitos | Veredito |
|---|---|---|---|
| Público — Álbum do catálogo | [1160-1845](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1160-1845) | R1, R2, R4, R5, R7 | ⚠️ Botão "Favoritar" bate; o estado favoritado e os avisos não estão desenhados (seguem o estilo da tela). A página é da CCD002 e ainda não existe: esta spec entrega o botão, e a CCD002 o monta (L10) |
| Notificações — meus favoritos (álbuns) | [675-10770](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=675-10770) | R8, R10–R15 | ⚠️ Diferenças decididas (L5, L6) |

- Textos: "Favoritar", "♥ Favoritado", "Álbum adicionado aos favoritos.", "Álbum removido dos favoritos.", "Este álbum não está disponível para ser favoritado."; no modal, os mesmos da CCD056 (`1112-5461`); em Meus Favoritos, "Meus Favoritos", "Cartas (n)", "Álbuns (n)", "Grupos (n)", "n Itens Salvos", "Buscar nos favoritos...", "Recentes", "<editora> • <total> cartas", "<possuídas> / <total> cartas", "Abrir álbum", "Faltantes", ♥ para remover, "Álbum “<título>” removido dos favoritos", "Desfazer", "Carregar mais", "Você ainda não favoritou nenhum álbum.", "Buscar álbuns", "Nenhum álbum favoritado corresponde à busca.".
- **Diferenças com o Figma** (decididas): no cartão de `675-10770`, sem os avisos com sino ("🔔 Atualizado: 18 novas cartas", "Checklist oficial atualizado", "Faltam só 11 cartas!") (L5); progresso e "Faltantes" só no álbum que está na coleção do usuário (L5); "Recentes" sem a seta ▾ e sem menu (L6); a contagem da aba Grupos fica `0` até a CCD057; o botão "Favoritar" fica sem a página do frame `1160-1845` até a CCD002 (L10).
- **O que falta no Figma** (implementar no estilo da tela): R4 o botão favoritado e a confirmação; R7 o aviso de álbum indisponível; R1 o modal "Entre para continuar" sobre a página do álbum (igual ao de `1112-5461`); R10 o cartão do álbum fora da coleção (sem progresso nem "Faltantes"); R13 a busca sem resultado; R14 a lista vazia; R15 o "Carregar mais".

## Fora do escopo

- Favoritar carta e grupo — CCD056 e CCD057; "Desfazer" na aba Cartas (L3).
- A página pública do álbum (trilha, capa, dados, lista de cartas, "Adicionar à minha coleção") e a montagem do botão nela — CCD002 (EA-002-01; L10).
- Favoritar pelo detalhe do álbum na coleção (`1160-23696`) — CCD013 (L4).
- `user_albums.is_favorite`, o favorito da coleção que escolhe o "Álbum em destaque" — CCD007 (L7 dela); nenhuma tela desta spec o grava (L1).
- Os avisos com sino no cartão ("Atualizado: 18 novas cartas", "Checklist oficial atualizado", "Faltam só 11 cartas!") — sem caso de uso (L5).
- Menu de ordenação dos favoritos (L6).
- A aba "Central de Notificações" — CCD053.

## Lacunas e decisões

| ID | Pergunta | Decisão | Onde foi registrada |
|---|---|---|---|
| L1 | O DBML tem duas marcas de favorito de álbum: `favorites` (`type = ALBUM`) e `user_albums.is_favorite`. Qual vale? | Vale `favorites` (`type = ALBUM`), que serve também para álbum fora da coleção. O `user_albums.is_favorite` continua como o PO decidiu na CCD007 L7 (favorito da coleção, para o "Álbum em destaque"), e nenhuma tela desta spec o grava. Sem mudança no DER (Daniel, 29/11/2026); validada pelo PO (Felipe Consulim, 01/12/2026) na revisão de codaqui/cromocard-workspace#90 | R3; Dados; Fora do escopo |
| L2 | `favorites` não tem índice único. Favoritar de novo depois de remover restaura a linha ou cria outra? Como evitar duplicata? | Aplica o ADR-078: um favorito ativo por alvo (índice único parcial), favoritar idempotente e favoritar de novo cria outra linha. A tabela e os índices já vêm da CCD056, e a tarefa de docs do índice (T1 antiga) sai (Daniel, 29/11/2026); validada pelo PO (Felipe Consulim, 01/12/2026) na revisão de codaqui/cromocard-workspace#90 | ADR-078, itens 1–5; R3, R6, CA3; tarefas.md |
| L3 | Textos da confirmação ao favoritar e do aviso de álbum indisponível. O Figma só desenha o aviso de remoção, com "Desfazer": faz sentido? | "Favoritar" / "♥ Favoritado", "Álbum adicionado aos favoritos.", "Álbum removido dos favoritos." e "Este álbum não está disponível para ser favoritado.", espelhando a CCD056. "Desfazer" na remoção pela aba Álbuns, como no Figma (`675-10770`): favorita de novo, numa linha nova (ADR-078), e o álbum volta ao topo de "Recentes"; usa o `Toast` com ação da CCD054. A aba Cartas continua sem "Desfazer" (Daniel, 29/11/2026); validada pelo PO (Felipe Consulim, 01/12/2026) na revisão de codaqui/cromocard-workspace#90 | `55`, FP 5 e FA 2, 4 e 5–8; EA-055-02; R4, R5, R7, R11; CA10 |
| L4 | Onde fica o botão para o cliente logado? O Figma só tem "Favoritar" na página pública do álbum (`1160-1845`); o detalhe do álbum da coleção (`1160-23696`) não tem | Só na página pública, como no Figma; o detalhe da coleção (CCD013) fica fora (Daniel, 29/11/2026); validada pelo PO (Felipe Consulim, 01/12/2026) na revisão de codaqui/cromocard-workspace#90 | `55`, FP 1; R2; Fora do escopo |
| L5 | Cartão do álbum em Meus Favoritos (só no Figma): editora • total de cartas, progresso ("412 / 680 cartas", %), avisos com sino e "Faltantes". Faz sentido implementar? | Capa, título, editora • total de cartas, ♥ e "Abrir álbum"; com o álbum na coleção do usuário, também o progresso ("<possuídas> / <total> cartas" e %) e "Faltantes", que leva ao álbum na coleção (CCD013, em construção até ela entrar). Os avisos com sino ficam fora do escopo, e a tela difere do frame nesse ponto (Daniel, 29/11/2026); validada pelo PO (Felipe Consulim, 01/12/2026) na revisão de codaqui/cromocard-workspace#90 | `55`, FP 7; EA-055-01; R10, CA6; Telas; Fora do escopo |
| L6 | Busca "Buscar nos favoritos...", ordenação "Recentes ▾", contadores por aba e "Itens Salvos" (só no Figma, valem também para a CCD056 e a CCD057) | Aplica a CCD056 L6 / EA-056-01: a aba Álbuns substitui o "Em construção" em `/favoritos/albuns`, com a contagem, "Itens Salvos", "Buscar nos favoritos..." pelo título (sem diferenciar maiúsculas e acentos) e "Recentes" fixo, sem menu (Daniel, 29/11/2026); validada pelo PO (Felipe Consulim, 01/12/2026) na revisão de codaqui/cromocard-workspace#90 | `55`, FA 9–10; EA-056-01; R12, R13, CA11, CA12 |
| L7 | Lista de favoritos vazia: sem texto na documentação e sem desenho | "Você ainda não favoritou nenhum álbum." e o link "Buscar álbuns" para Pesquisar (CCD002, em construção); busca sem resultado: "Nenhum álbum favoritado corresponde à busca." (Daniel, 29/11/2026); validada pelo PO (Felipe Consulim, 01/12/2026) na revisão de codaqui/cromocard-workspace#90 | `55`, FA 10–11; R13, R14, CA12, CA13 |
| L8 | O plano de 22/11 punha as rotas em `/api/v1/favorites/...` com `PUT`; o ADR-011 põe os recursos do usuário logado em `/me` e não usa `PUT` | `/api/v1/me/favorites/...`, com o `PUT` idempotente para favoritar como exceção registrada no ADR-078; vale para as CCD055, CCD056 e CCD057 (Daniel, 29/11/2026); validada pelo PO (Felipe Consulim, 01/12/2026) na revisão de codaqui/cromocard-workspace#90 | ADR-078, item 6; plano.md; CCD056 (L9) |
| L9 | Álbum `INACTIVE`: o plano de 22/11 respondia `422 ALBUM_UNAVAILABLE`, e o excluído, `404`. E o que a lista e as contagens mostram? | Inexistente, excluído ou `INACTIVE` → `404 ALBUM_NOT_FOUND`, reaproveitando o `AlbumNotFoundError` do catálogo. A lista e as contagens só mostram álbuns `ACTIVE` e não excluídos (Daniel, 29/11/2026); validada pelo PO (Felipe Consulim, 01/12/2026) na revisão de codaqui/cromocard-workspace#90 | `55`, FA 3–4; R7, R8, R12; CA4, CA11 |
| L10 | A página pública do álbum (`1160-1845`), onde fica o botão, é da CCD002 (Felipe) e ainda não existe | A CCD055 entrega o backend, a aba Álbuns e um `FavoriteButton` genérico (alvo + id), exportado pelo índice `@/features/notifications`; a CCD002 monta o botão no `CatalogAlbumPage` quando a página existir. O CA8 vira "o botão igual ao do frame", e o CA1 e o CA5 são validados na página quando a CCD002 entrar (Daniel, 29/11/2026); validada pelo PO (Felipe Consulim, 01/12/2026) na revisão de codaqui/cromocard-workspace#90 | R2, CA1, CA5, CA8; Telas; spec da CCD002 (L22); plano.md |
| L11 | Para onde vai "Abrir álbum" no cartão? | Para a página pública do álbum (CCD002), com o "Em construção" (`underConstructionRoute`) até ela entrar (Daniel, 29/11/2026); validada pelo PO (Felipe Consulim, 01/12/2026) na revisão de codaqui/cromocard-workspace#90 | `55`, FP 7; R8, CA6 |
| L12 | A lista pagina? O contrato da CCD056 já aceita `page` e `pageSize`, mas a aba Cartas só mostrava a primeira página | "Carregar mais", de 20 em 20, nas abas Álbuns e Cartas; a CCD056 é corrigida no mesmo trabalho (Daniel, 29/11/2026); validada pelo PO (Felipe Consulim, 01/12/2026) na revisão de codaqui/cromocard-workspace#90 | `55`, FP 7; `56`, FP 7; EA-056-01; R15, CA14; CCD056 (R16, L8) |
| L13 | A porcentagem do progresso vem de `user_albums.progress_percentage`, que nada no código atualiza quando o cliente marca cartas (só o seed grava). Como fica? | Calculada na hora, possuídas ÷ total × 100 (CCD014 R9), na função única da coleção: vale para o cartão do álbum favorito e também para o resumo e o "Álbum em destaque" da CCD007, num commit próprio (`fix(collection)`). A coluna fica sem uso no código e não muda no DER por enquanto. Avisar o Lucca. Daniel, 29/11/2026; validada pelo PO (Felipe Consulim, 01/12/2026) na revisão de codaqui/cromocard-workspace#90 | `plano.md`; spec da CCD007, L21 |
| L14 | O administrador vê "Favoritar"? Desde o backend #58, as rotas `/me/favorites` usam `authorize('CUSTOMER', 'SELLER')` e respondem `403 FORBIDDEN` a ele | Não vê: o `FavoriteButton` é o mesmo da carta, e o PO decidiu na CCD056 que o administrador não vê o botão nem consulta o estado (Felipe Consulim, 30/11/2026, na revisão de codaqui/cromocard-frontend#44). Vale para o álbum sem decisão nova; validada pelo PO (Felipe Consulim, 01/12/2026) na revisão de codaqui/cromocard-workspace#90 | spec da CCD056, R3, R17, CA17 e L10; casos de uso `55` e `56`, Pré-condições; R2; plano.md (erros) |
