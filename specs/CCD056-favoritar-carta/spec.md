# CCD056 — Favoritar Carta

- **Status:** Em implementação
- **Fase:** MVP
- **User story:** #1325 `CCD056 - Favoritar Carta` (criada em 22/11/2026)
- **Caso de uso:** [56-favoritar-carta.md](../../docs/Casos-De-Uso/56-favoritar-carta.md) · relacionado: [30-visualizar-detalhes.md](../../docs/Casos-De-Uso/30-visualizar-detalhes.md) (FA 1–2) · escopo adicional: EA-056-01 a EA-056-03 ([escopo-adicional.md](../../docs/Casos-De-Uso/escopo-adicional.md))
- **Atores:** Cliente · **Pré-condições:** autenticado; carta disponível para visualização
- **Data:** 2026-11-21 (decisões em 2026-11-28 e 2026-11-29) · **Autor:** Daniel Andrade
- **Aprovação:** Daniel Andrade, 2026-11-28 (decisões L1–L7) e 2026-11-29 (L8 e L9, vindas da CCD055); validada pelo PO (Felipe Consulim, 30/11/2026), com o ADR-078, na revisão de codaqui/cromocard-workspace#78; L10 decidida pelo PO (Felipe Consulim, 30/11/2026) na revisão de codaqui/cromocard-frontend#44

## Objetivo

> Como Cliente preciso favoritar uma carta para acessá-la posteriormente com facilidade.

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
| R1 | Favoritar exige login: a API responde `401` sem token; o visitante que seleciona "Favoritar" no perfil da carta ou no detalhe do anúncio vê "Entre para continuar", com "Continuar com Google", "Entrar com e-mail e senha" e "Criar conta grátis" | Permissão | `56`, Pré-condições; `30`, FA 1–2; ADR-005 |
| R2 | Depois do login pelo "Entre para continuar", o usuário volta para a página de onde veio (a carta ou o anúncio) | Ação | `30`, FA 2 |
| R3 | O perfil da carta mostra a opção "Favoritar" ao visitante, ao cliente e ao vendedor; o administrador não vê a opção, porque não favorita (decisão do PO (Felipe, 30/11/2026, na revisão de codaqui/cromocard-frontend#44)) | Tela | `56`, FP 1–2; `30`, Pré-condições (L10) |
| R4 | Selecionar "Favoritar" grava o favorito: `favorites` com `user_id`, `type = CARD` e `card_id`, e só o `card_id` preenchido entre os alvos (`CHECK` no banco) | Regra | `56`, FP 3–4; DBML `favorites`; ADR-032; ADR-078, item 4 |
| R5 | Depois de favoritar, a opção passa a "♥ Favoritada" e o sistema confirma com "Carta adicionada aos favoritos." | Estado | `56`, FP 5 (L2) |
| R6 | Selecionar de novo numa carta favoritada, ou o ♥ dela em "Meus Favoritos", remove o favorito (`deleted_at = now()`), a opção volta a "Favoritar" e o sistema confirma com "Carta removida dos favoritos." | Ação | `56`, FA 1–2 (L2); ADR-015, item 1 |
| R7 | O usuário tem no máximo um favorito ativo por carta: favoritar é idempotente, e favoritar de novo depois de remover cria outra linha | Regra | `56`, FA 1–2; ADR-078, itens 1–3 (L1) |
| R8 | Carta indisponível (`cards.status = DRAFT` ou excluída) não pode ser favoritada: a API recusa com `404 CARD_NOT_FOUND` e a tela informa "Esta carta não está disponível para ser favoritada." | Regra | `56`, FA 3–4 (L2); DBML `cards.status` |
| R9 | "Meus Favoritos" > "Cartas" lista as cartas favoritadas do usuário, das mais recentes para as mais antigas, e cada uma abre o perfil da carta | Tela | `56`, FP 6–7; EA-056-01 |
| R10 | Cada tela desta user story fica igual ao seu frame do Figma (seção **Telas (Figma)**): layout, medidas, espaçamentos, cores, tipografia, ícones, imagens, textos e estados | Fidelidade | Figma (frames da seção Telas); ADR-060, itens 1 e 5; `CLAUDE.md`, Figma |
| R11 | O detalhe do anúncio também mostra "Favoritar", com o mesmo estado e as mesmas mensagens, e favorita a carta do anúncio | Ação | `56`, FP 1 e 4; EA-056-03 (L3) |
| R12 | O cartão da carta em "Meus Favoritos" mostra imagem, nome, coleção • número, o menor preço entre os anúncios ativos, com estoque e de vendedor ativo (decisão do PO (Felipe, 30/11/2026, na revisão de codaqui/cromocard-workspace#78)), e "Comprar", que abre os anúncios no perfil da carta; sem esse anúncio, mostra "Sem anúncios" e não mostra "Comprar" | Tela | `56`, FP 7; EA-056-02 (L4) |
| R13 | "Meus Favoritos" mostra as abas "Cartas", "Álbuns" e "Grupos" com a contagem de cada uma e o total "Itens Salvos" no topo da central; "Álbuns" abre a aba de álbuns da CCD055 (o "Em construção" só enquanto ela não entra) e "Grupos" leva ao "Em construção" até a CCD057 | Tela | EA-056-01 (L6); CCD055 (L6) |
| R14 | "Buscar nos favoritos..." filtra as cartas favoritadas pelo nome, sem diferenciar maiúsculas e acentos | Ação | `56`, FA 5–6; EA-056-01 (L6) |
| R15 | Sem cartas favoritadas, a aba mostra "Você ainda não favoritou nenhuma carta." e o link "Explorar o Marketplace", que leva à busca (`/pesquisar`), o Marketplace enquanto ele não tem página própria (decisão do PO (Felipe, 30/11/2026, na revisão de codaqui/cromocard-frontend#44)) | Estado | `56`, FA 7 (L5) |
| R16 | A aba "Cartas" traz 20 cartas por vez; "Carregar mais", no fim da lista, traz as próximas 20, também na busca, e some quando não há mais | Ação | `56`, FP 7; EA-056-01; ADR-011, Paginação (L8) |
| R17 | Favoritar é só do cliente e do vendedor: o administrador não vê "Favoritar" no perfil da carta nem no detalhe do anúncio, não abre "Meus Favoritos" e recebe `403 FORBIDDEN` em todas as rotas de `/api/v1/me/favorites` (decisão do PO (Felipe Consulim, 30/11/2026, na revisão de codaqui/cromocard-frontend#44)) | Permissão | `56`, Pré-condições; ADR-005 (L10) |

## Critérios de aceite

- **CA1** (R3–R5) — **Dado** o cliente logado no perfil da carta "Lionel Messi", não favoritada, **quando** seleciona "Favoritar", **então** uma linha `favorites` com `type = CARD` e o `card_id` é gravada, o botão passa a "♥ Favoritada" e aparece "Carta adicionada aos favoritos.".
- **CA2** (R6) — **Dado** a carta favoritada, **quando** o cliente seleciona a opção de novo ou o ♥ dela em "Meus Favoritos", **então** o favorito fica com `deleted_at` preenchido, a carta sai da lista e aparece "Carta removida dos favoritos.".
- **CA3** (R7) — **Dado** a carta não favoritada, **quando** chegam duas chamadas de favoritar a mesma carta ao mesmo tempo, **então** existe um só favorito ativo e as duas respondem `favorited: true`; **dado** um favorito removido, **quando** o cliente favorita de novo, **então** uma linha nova é gravada e a antiga continua com `deleted_at`.
- **CA4** (R8) — **Dado** uma carta com `status = DRAFT` ou excluída, **quando** alguém tenta favoritá-la pela API, **então** recebe `404 CARD_NOT_FOUND` e nada é gravado; **dado** o perfil aberto de uma carta que deixou de estar disponível, **quando** o cliente seleciona "Favoritar", **então** a tela mostra "Esta carta não está disponível para ser favoritada.".
- **CA5** (R1, R2) — **Dado** um visitante no perfil da carta, **quando** seleciona "Favoritar", **então** vê "Entre para continuar"; **quando** entra com e-mail e senha, **então** volta ao perfil da mesma carta. Sem token, a API responde `401`.
- **CA6** (R9, R12) — **Dado** o cliente com 3 cartas favoritadas, uma delas sem anúncio ativo, **quando** abre "Meus Favoritos" > "Cartas", **então** vê as 3, da mais recente para a mais antiga, cada uma com imagem, nome, coleção • número e o menor preço ou "Sem anúncios"; o nome abre o perfil da carta e "Comprar" abre os anúncios dele; a carta sem anúncio não mostra "Comprar"; um anúncio pausado, esgotado ou de vendedor suspenso não entra no menor preço.
- **CA7** (R9) — **Dado** a lista abrindo, **quando** a busca não respondeu ou falhou, **então** a tela mostra o carregamento ou um aviso de erro no estilo da tela.
- **CA8** (R10) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é comparado lado a lado com o print do frame `1112-4615`, **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA9** (R10) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é comparado lado a lado com o print do frame `1112-5461`, **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA10** (R10) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é comparado lado a lado com o print do frame `675-10296`, **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem, fora as diferenças decididas (L4, L6); e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA11** (R11) — **Dado** o cliente logado no detalhe de um anúncio do "Lionel Messi", **quando** seleciona "Favoritar", **então** a carta "Lionel Messi" fica favoritada (o mesmo favorito do perfil da carta), o botão passa a "♥ Favoritada" e aparece "Carta adicionada aos favoritos."; **dado** um visitante, **então** vê "Entre para continuar" e, depois do login, volta ao anúncio.
- **CA12** (R13) — **Dado** o cliente com 3 cartas favoritadas, **quando** abre "Meus Favoritos", **então** a aba "Cartas" mostra "Cartas (3)", o topo mostra "3 Itens Salvos", "Álbuns" abre a aba de álbuns da CCD055 (ou o "Em construção", enquanto ela não entra) e "Grupos" leva ao "Em construção".
- **CA13** (R14) — **Dado** as cartas favoritadas "Lionel Messi", "Neymar Jr" e "Charizard", **quando** o cliente digita "messi" em "Buscar nos favoritos...", **então** só "Lionel Messi" aparece; **quando** digita um nome que não está nos favoritos, **então** vê "Nenhuma carta favoritada encontrada." (decisão do PO (Felipe, 30/11/2026, na revisão de codaqui/cromocard-workspace#78)).
- **CA14** (R15) — **Dado** o cliente sem cartas favoritadas, **quando** abre "Meus Favoritos" > "Cartas", **então** vê "Você ainda não favoritou nenhuma carta." e o link "Explorar o Marketplace", que abre o Marketplace.
- **CA15** (R10, R11) — **Dado** o detalhe do anúncio aberto em 1280 px com os mesmos dados do frame, **quando** o print dele é comparado lado a lado com o frame `1112-5772`, **então** o botão "Favoritar" fica igual ao do frame; e em 375, 768 e 1024 px o botão se adapta sem quebra.
- **CA16** (R16) — **Dado** o cliente com 25 cartas favoritadas, **quando** abre "Meus Favoritos" > "Cartas", **então** vê as 20 mais recentes e "Carregar mais"; **quando** seleciona "Carregar mais", **então** vê as 25, na mesma ordem, e o botão some.
- **CA17** (R3, R17) — **Dado** o administrador logado no perfil da carta "Lionel Messi" ou no detalhe de um anúncio dela, **quando** a página abre, **então** não aparece "Favoritar"; **quando** ele chama `PUT /api/v1/me/favorites/cards/:id` ou `GET /api/v1/me/favorites/cards`, **então** recebe `403 FORBIDDEN` e nada é gravado.

## Dados

| Tabela | Colunas e enums usados | Observação |
|---|---|---|
| `favorites` | `id`, `user_id`, `type` (`favorite_type`: `ALBUM`, `CARD`, `GROUP`), `album_id`, `card_id`, `group_id`, `created_at`, `updated_at`, `deleted_at` | criada inteira nesta user story (ADR-078, item 5; L7): índices únicos parciais por alvo e `CHECK` de alvo único; esta spec só usa `CARD` |
| `cards` | `id`, `name`, `number`, `status` (`card_status`: `DRAFT`, `ACTIVE`), `deleted_at`, `front_image_url`, `album_id` | disponibilidade (R8) e cartão da lista (R12) |
| `albums` | `id`, `title` | coleção no cartão (R12) |
| `listings` | `card_id`, `price`, `status` (`ACTIVE`), `deleted_at` | menor preço e "Comprar" (R12); o anúncio dá o `card_id` do R11 |

## Telas (Figma)

| Tela | Frame | Requisitos | Veredito |
|---|---|---|---|
| Público — Perfil da carta | [1112-4615](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1112-4615) | R3, R5, R8 | ⚠️ Botão "Favoritar" bate; o estado favoritado e os avisos não estão desenhados (seguem o estilo da tela) |
| Público — Entre para continuar | [1112-5461](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1112-5461) | R1, R2 | ✅ Bate |
| Público — Detalhe do anúncio | [1112-5772](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1112-5772) · indisponível [1112-6152](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1112-6152) | R11 | ✅ Botão "Favoritar" bate (L3) |
| Notificações — meus favoritos (cartas) | [675-10296](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=675-10296) | R6, R9, R12–R16 | ⚠️ Diferenças decididas (L4, L6) |

- Textos: "Favoritar", "♥ Favoritada", "Carta adicionada aos favoritos.", "Carta removida dos favoritos.", "Esta carta não está disponível para ser favoritada.", "Ainda não tem conta? Você pode ver tudo nesta página; para comprar, favoritar ou adicionar à coleção, basta entrar."; no modal, "Entre para continuar", "Faça login para continuar. É rápido e grátis.", "Continuar com Google", "ou", "Entrar com e-mail e senha", "Criar conta grátis", "Ao continuar, você aceita os Termos de Uso e a Política de Privacidade."; em Meus Favoritos, "Cartas (n)", "Álbuns (n)", "Grupos (n)", "n Itens Salvos", "Buscar nos favoritos...", "Recentes", "Comprar", "Sem anúncios", "Você ainda não favoritou nenhuma carta.", "Explorar o Marketplace", "Nenhuma carta favoritada encontrada.", "Carregar mais".
- **Diferenças com o Figma** (decididas): no cartão de `675-10296`, "coleção • número" no lugar da graduação ("PSA 10", "BGS 9.5"), sem a variação do preço ("-3% hoje", "Estável") e sem "🔔 Avisar abaixo de R$ …" (L4); "Recentes" sem a seta ▾ e sem menu (L6); a contagem da aba Álbuns vem da CCD055 e a da aba Grupos fica `0` até a CCD057.
- **O que falta no Figma** (implementar no estilo da tela): R5 o botão favoritado e a confirmação; R8 o aviso de carta indisponível; R15 a lista vazia; a busca sem resultado (CA13); R16 o "Carregar mais" (L8).

## Fora do escopo

- Favoritar álbum e grupo e as abas "Álbuns" e "Grupos" com conteúdo — CCD055 e CCD057.
- Menu de ordenação dos favoritos (L6).
- Graduação PSA/BGS e variação do preço no cartão (L4; EA-061-05).
- "Adicionar à coleção" — CCD022; "Ver anúncios" e o restante do perfil da carta — CCD030 e CCD031.
- "Comprar" no anúncio — CCD072.
- "🔔 Avisar abaixo de R$ …" — alerta de preço, fase Futuro ("Configurar Alertas de Preço", `**`).

## Lacunas e decisões

| ID | Pergunta | Decisão | Onde foi registrada |
|---|---|---|---|
| L1 | `favorites` não tem índice único. Favoritar de novo restaura a linha ou cria outra? | Índice único parcial por alvo, só nos favoritos ativos; favoritar é idempotente e favoritar de novo cria outra linha; `CHECK` de alvo único (Daniel, 28/11/2026) | ADR-078; `03-der-completo.dbml` e `01-diagrama-entidades.dbml` (`favorites`); diagrama de classes (`Favorito`); R4, R7, CA3 |
| L2 | Textos da confirmação ao favoritar e do aviso de carta indisponível | "♥ Favoritada", "Carta adicionada aos favoritos.", "Carta removida dos favoritos." e "Esta carta não está disponível para ser favoritada." (Daniel, 28/11/2026) | `56`, FP 5 e FA 2 e 4; R5, R6, R8 |
| L3 | "Favoritar" no detalhe do anúncio (`1112-5772`, `1112-6152`): faz sentido? | Sim: favorita a carta do anúncio, sem coluna nova (Daniel, 28/11/2026) | `56`, FP 1 e 4; EA-056-03; R11, CA11, CA15 |
| L4 | Cartão da carta em Meus Favoritos: o que entra? | Imagem, nome, coleção • número, menor preço dos anúncios ativos (ou "Sem anúncios") e "Comprar", que abre os anúncios no perfil da carta; ficam fora graduação, variação e alerta (Daniel, 28/11/2026). O menor preço considera só anúncios ativos, com estoque e de vendedor ativo, como no detalhe do anúncio e no checkout: decisão do PO (Felipe, 30/11/2026, na revisão de codaqui/cromocard-workspace#78) | `56`, FP 7; EA-056-02; R12, CA6 |
| L5 | Lista de cartas favoritas vazia | "Você ainda não favoritou nenhuma carta." e o link "Explorar o Marketplace" (Daniel, 28/11/2026). O link leva à busca (`/pesquisar`): decisão do PO (Felipe, 30/11/2026, na revisão de codaqui/cromocard-frontend#44) | `56`, FA 7; R15, CA14 |
| L6 | Abas, contadores, "Itens Salvos", busca e ordenação de Meus Favoritos (só no Figma; a mesma L6 da CCD055) | As três abas com contagem, "Itens Salvos" e busca pelo nome; "Recentes" fixo, sem menu; Álbuns e Grupos em construção até a CCD055 e a CCD057 (Daniel, 28/11/2026) | `56`, FA 5–6; EA-056-01; R13, R14, CA12, CA13 |
| L7 | A base de favoritos (tabela, módulo `/favorites` e `FavoriteButton`) estava no plano da CCD055, que ainda não tem código | A CCD056 cria a base: a tabela inteira, o módulo genérico por `:type` com o alvo `CARD`, o botão e a página Meus Favoritos; a CCD055 e a CCD057 acrescentam os seus alvos (28/11/2026) | ADR-078, item 5; plano.md |
| L8 | A aba "Cartas" só trazia a primeira página (20 cartas): como ver as outras? | 20 por vez, com "Carregar mais", nas abas Cartas e Álbuns (Daniel, 29/11/2026, decisão tomada na CCD055, L12) | `56`, FP 7; EA-056-01; R16, CA16; plano.md |
| L9 | As rotas `/api/v1/favorites/...` ficam fora do `/me` e usam `PUT`, que o ADR-011 não usa | Os favoritos vão para `/api/v1/me/favorites/...`, e o `PUT` idempotente de favoritar fica como exceção registrada ao ADR-011 (Daniel, 29/11/2026, decisão tomada na CCD055, L8; vale para as CCD055, CCD056 e CCD057) | ADR-078, item 6; plano.md |
| L10 | O administrador vê "Favoritar"? O backend #58 recusa o administrador nas rotas `/me/favorites` com `403 FORBIDDEN`, e a rota `/favoritos` do frontend já é só de cliente e vendedor | Não vê: o administrador não favorita, não vê o botão no perfil da carta nem no detalhe do anúncio e recebe `403 FORBIDDEN` da API. Decisão do PO (Felipe Consulim, 30/11/2026, na revisão de codaqui/cromocard-frontend#44); vale também para a CCD055 (L14) e a CCD057 | `56`, Pré-condições; R3, R17, CA17; plano.md; spec da CCD055, L14 |
