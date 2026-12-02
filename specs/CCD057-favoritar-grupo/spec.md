# CCD057 — Favoritar Grupo

- **Status:** Em implementação · o botão "Favoritar" (T2) espera o chat do grupo da CCD044 (L1): com o backend e a aba Grupos prontos, a spec fica `Em implementação` até a T2
- **Fase:** MVP
- **User story:** #1330 `CCD057 - Favoritar Grupo` (criada em 22/11/2026)
- **Caso de uso:** [57-favoritar-grupo.md](../../docs/Casos-De-Uso/57-favoritar-grupo.md) · relacionados: [44-interagir-no-chat-do-grupo.md](../../docs/Casos-De-Uso/44-interagir-no-chat-do-grupo.md) (onde fica o botão) e [41-silenciar-notificacoes-de-grupo.md](../../docs/Casos-De-Uso/41-silenciar-notificacoes-de-grupo.md) (silenciar) · escopo adicional: EA-056-01, EA-057-01 e EA-057-02 ([escopo-adicional.md](../../docs/Casos-De-Uso/escopo-adicional.md))
- **Atores:** Cliente · **Pré-condições:** autenticado; membro ativo do grupo; grupo disponível para visualização
- **Dependências:** CCD056 (base de favoritos, em `/me/favorites`) e CCD055 (alvo genérico do `FavoriteButton`, aba ativa e "Carregar mais"); **CCD044** (chat do grupo, onde o botão "Favoritar" é montado, L1)
- **Data:** 2026-11-21 (decisões em 2026-11-29) · **Autor:** Daniel Andrade
- **Aprovação:** Daniel Andrade, 2026-11-29 (decisões L1–L9)

## Objetivo

> Como Cliente preciso favoritar um grupo para acessá-lo posteriormente com facilidade.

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
| R1 | Favoritar exige login: a API responde `401` sem token | Permissão | `57`, Pré-condições; ADR-005 |
| R2 | O chat do grupo mostra a opção "Favoritar" no topo, ao lado do menu "⋯", só para os membros do grupo que são cliente ou vendedor (o administrador não vê a opção). O botão é montado na tela do chat da CCD044 | Tela | `57`, FP 1–2 (L1, L11); CCD044 (L14) |
| R3 | Selecionar "Favoritar" grava o favorito: `favorites` com `user_id`, `type = GROUP` e `group_id`, e só o `group_id` preenchido entre os alvos (`CHECK` no banco) | Regra | `57`, FP 3–4; DBML `favorites`; ADR-032; ADR-078, item 4 |
| R4 | Depois de favoritar, a opção passa a "♥ Favoritado" e o sistema confirma com "Grupo adicionado aos favoritos." | Estado | `57`, FP 5 (L4) |
| R5 | Selecionar de novo num grupo favoritado, ou o ♥ dele em "Meus Favoritos", remove o favorito (`deleted_at = now()`), a opção volta a "Favoritar" e o sistema confirma com "Grupo removido dos favoritos." | Ação | `57`, FA 1–2 (L4); ADR-015, item 1 |
| R6 | O usuário tem no máximo um favorito ativo por grupo: favoritar é idempotente, e favoritar de novo depois de remover cria outra linha | Regra | `57`, FA 1–2; ADR-078, itens 1–3 (L3) |
| R7 | Grupo indisponível não pode ser favoritado e nada é gravado: excluído ou inexistente, a API responde `404 GROUP_NOT_FOUND`; `status = SUSPENDED`, `422 GROUP_UNAVAILABLE`. `ACTIVE` e `WARNED` ficam disponíveis. Nos dois casos de recusa, a tela informa "Este grupo não está disponível para ser favoritado." | Regra | `57`, FA 3–4 (L2, L4, L9); DBML `groups.status`, `groups.deleted_at` |
| R8 | "Meus Favoritos" > "Grupos" lista os grupos favoritados do usuário, dos mais recentes para os mais antigos | Tela | `57`, FP 6–7; EA-056-01 (L5, L6) |
| R9 | Cada tela desta user story fica igual ao seu frame do Figma (seção **Telas (Figma)**): layout, medidas, espaçamentos, cores, tipografia, ícones, imagens, textos e estados, fora as diferenças decididas (L5, L6). Vale também para o botão "Favoritar" do chat do grupo, quando o frame `675-14037` ganhar o botão (L1) | Fidelidade | Figma (frames da seção Telas); ADR-060, itens 1 e 5; `CLAUDE.md`, Figma |
| R10 | Só o membro ativo do grupo (`group_members` com `deleted_at` nulo) pode favoritá-lo: quem não é membro recebe `403 NOT_GROUP_MEMBER` e nada é gravado. O administrador recebe antes `403 FORBIDDEN`, mesmo sendo membro | Permissão | `57`, Pré-condições e FA 5–6 (L2, L11) |
| R11 | A lista e a contagem mostram só os grupos favoritados de que o usuário é membro ativo e que não foram excluídos. O favorito de quem saiu ou foi removido continua no banco e volta a aparecer se a pessoa entrar de novo. O grupo suspenso continua na lista, sem selo | Regra | `57`, FA 10–11 (L7, L8) |
| R12 | O cartão do grupo mostra as iniciais e o nome do grupo, "<n> membros" (contando só os membros ativos) e o ♥ para remover | Tela | `57`, FP 7; EA-057-01 (L5) |
| R13 | "Abrir chat" e o próprio cartão levam ao chat do grupo, na rota `/comunidades/:id`, que fica "Em construção" até a CCD044 | Ação | `57`, FP 7; EA-057-01 (L5) |
| R14 | O cartão mostra a situação das notificações do grupo para o usuário, só para leitura: "Silenciado" quando `group_members.muted_until` está no futuro e "Notificações ativas" nos outros casos. A chave não troca o estado (CCD041) | Estado | `57`, FP 7; EA-057-02; DBML `group_members.muted_until` (L5) |
| R15 | A aba mostra "Grupos (n)" com a contagem do R11, e o total "Itens Salvos" do topo da central soma os grupos com a mesma regra; a ordem é fixa ("Recentes", sem menu) | Tela | EA-056-01 (L6) |
| R16 | "Buscar nos favoritos..." filtra os grupos favoritados pelo nome, sem diferenciar maiúsculas e acentos; sem resultado, a aba mostra "Nenhum grupo favoritado corresponde à busca." | Ação | `57`, FA 7–8; EA-056-01 (L6) |
| R17 | Sem grupos favoritados, a aba mostra "Você ainda não favoritou nenhum grupo." e o link "Explorar comunidades", que abre `/comunidades` | Estado | `57`, FA 9 (L6) |
| R18 | A aba traz 20 grupos por vez; "Carregar mais", no fim da lista, traz os próximos 20, também na busca, e some quando não há mais | Ação | `57`, FP 7; EA-056-01; ADR-011, Paginação (L6) |

## Critérios de aceite

- **CA1** (R2–R4, R10) — **Dado** a Ana, membro do grupo "Trocas da Copa 2026", no chat do grupo, sem o grupo favoritado, **quando** seleciona "Favoritar", **então** uma linha `favorites` com `type = GROUP` e o `group_id` é gravada, o botão passa a "♥ Favoritado" e aparece "Grupo adicionado aos favoritos."; **dado** um usuário que não é membro, **então** o chat não mostra o botão.
- **CA2** (R5) — **Dado** o grupo favoritado, **quando** a Ana seleciona a opção de novo ou o ♥ dele em "Meus Favoritos", **então** o favorito fica com `deleted_at` preenchido, o grupo sai da lista e aparece "Grupo removido dos favoritos.".
- **CA3** (R6) — **Dado** o grupo não favoritado, **quando** chegam duas chamadas de favoritar o mesmo grupo ao mesmo tempo, **então** existe um só favorito ativo e as duas respondem `favorited: true`; **dado** um favorito removido, **quando** a Ana favorita de novo, **então** uma linha nova é gravada e a antiga continua com `deleted_at`.
- **CA4** (R7) — **Dado** um grupo com `status = SUSPENDED` de que a Ana é membro, **quando** ela tenta favoritá-lo, **então** a API responde `422 GROUP_UNAVAILABLE` e nada é gravado; **dado** um grupo excluído ou um id que não existe, **então** a API responde `404 GROUP_NOT_FOUND`; **dado** um grupo `WARNED`, **então** o favorito é gravado; **quando** o botão recebe `404` ou `422`, **então** a tela mostra "Este grupo não está disponível para ser favoritado.".
- **CA5** (R1) — **Dado** uma chamada sem token, **quando** pede para favoritar um grupo, **então** recebe `401`.
- **CA6** (R8, R12, R13) — **Dado** a Ana com 3 grupos favoritados de que é membro, **quando** abre "Meus Favoritos" > "Grupos", **então** vê os 3, do mais recente para o mais antigo, cada um com as iniciais, o nome e "<n> membros" contando só os membros ativos; "Abrir chat" e o cartão levam a `/comunidades/:id`, que mostra o "Em construção" da CCD044.
- **CA7** (R8) — **Dado** a lista abrindo, **quando** a busca não respondeu ou falhou, **então** a tela mostra o carregamento ou um aviso de erro no estilo da tela.
- **CA8** (R9) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é comparado lado a lado com o print do frame `675-11250`, **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem, fora as diferenças decididas (L5, L6); e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA9** (R10) — **Dado** um cliente que não é membro do grupo, ou que saiu dele, **quando** pede para favoritá-lo pela API, **então** recebe `403 NOT_GROUP_MEMBER` e nada é gravado.
- **CA10** (R11) — **Dado** a Ana com o grupo "Mestres Pokémon" favoritado, **quando** ela sai do grupo, **então** o grupo some da aba, de "Grupos (n)" e do "Itens Salvos", e o favorito continua no banco sem `deleted_at`; **quando** ela volta a ser membro, **então** o grupo volta a aparecer. **Dado** um grupo favoritado suspenso, **então** ele continua na lista, sem selo; **dado** um grupo favoritado excluído, **então** ele some da lista e da contagem.
- **CA11** (R14) — **Dado** a Ana com `muted_until` no futuro num grupo favoritado e sem silêncio em outro, **quando** abre a aba, **então** o primeiro mostra "Silenciado" e o segundo "Notificações ativas"; **dado** um `muted_until` no passado, **então** mostra "Notificações ativas"; **quando** ela seleciona a chave, **então** nada muda.
- **CA12** (R15) — **Dado** a Ana com 2 cartas favoritadas, nenhum álbum, 3 grupos favoritados de que é membro e 1 grupo favoritado de que saiu, **quando** abre "Meus Favoritos", **então** vê "Grupos (3)" e "5 Itens Salvos".
- **CA13** (R16) — **Dado** os grupos favoritados "Trocas da Copa 2026", "Mestres Pokémon" e "Veteranos do Magic", **quando** a Ana digita "pokemon" em "Buscar nos favoritos...", **então** só "Mestres Pokémon" aparece; **quando** digita um nome que não está nos favoritos, **então** vê "Nenhum grupo favoritado corresponde à busca.".
- **CA14** (R17) — **Dado** a Ana sem grupos favoritados, **quando** abre "Meus Favoritos" > "Grupos", **então** vê "Você ainda não favoritou nenhum grupo." e o link "Explorar comunidades", que abre `/comunidades`.
- **CA15** (R18) — **Dado** a Ana com 25 grupos favoritados de que é membro, **quando** abre a aba, **então** vê os 20 mais recentes e "Carregar mais"; **quando** seleciona "Carregar mais", **então** vê os 25, na mesma ordem, e o botão some.
- **CA16** (R2, R9) — **Dado** o chat do grupo da CCD044 aberto em 1280 px, **quando** o print do topo é comparado lado a lado com o frame `675-14037` já com o botão (L1), **então** o botão "Favoritar" fica igual ao do frame; e em 375, 768 e 1024 px o botão se adapta sem quebra.

## Dados

| Tabela | Colunas e enums usados | Observação |
|---|---|---|
| `favorites` | `id`, `user_id`, `type` (`favorite_type`: `GROUP`), `group_id`, `created_at`, `updated_at`, `deleted_at` | criada pela CCD056 com o índice `uq_favorites_user_id_group_id_active` e o `CHECK` de alvo único (ADR-078); esta spec só usa `GROUP` (R3, R6) |
| `groups` | `id`, `name`, `status` (`group_status`: `ACTIVE`, `WARNED`, `SUSPENDED`), `deleted_at` | disponibilidade (R7), cartão (R12) e lista (R11); não tem coluna de cidade (L5) |
| `group_members` | `group_id`, `user_id`, `muted_until`, `deleted_at` | membro ativo (R10, R11), contagem de membros (R12) e silenciado (R14) |

## Telas (Figma)

| Tela | Frame | Requisitos | Veredito |
|---|---|---|---|
| Notificações — meus favoritos (grupos) | [675-11250](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=675-11250) | R5, R8, R11–R18 | ⚠️ Diferenças decididas (L5, L6) |
| Comunidade — chat do grupo (botão "Favoritar") | [675-14037](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=675-14037) | R2, R4, R5, R7 | ❌ O frame ainda não tem o botão: ajuste do Figma pendente (L1); o botão entra com a CCD044 |

- Textos de `675-11250` (Playwright, 29/11/2026): "Cartas (14)", "Álbuns (8)", "Grupos (6)", "28 Itens Salvos", "⌕", "Buscar nos favoritos...", "Recentes ▾"; nos cartões, as iniciais ("MK", "PP", "CR", "VT"), o nome ("Mestres de Kanto TCG"), "142 membros • São Paulo - SP" (também "2.380 membros • Nacional" e "89 membros • Online"), os selos ("12 mensagens novas", "Encontro sábado, 14h", "3 menções a você", "Sem novidades"), "Notificações ativas" / "Silenciado", "Abrir chat" e "♥".
- Textos desta spec: "Favoritar", "♥ Favoritado", "Grupo adicionado aos favoritos.", "Grupo removido dos favoritos.", "Este grupo não está disponível para ser favoritado.", "Grupos (n)", "n membros", "Notificações ativas", "Silenciado", "Abrir chat", "Nenhum grupo favoritado corresponde à busca.", "Você ainda não favoritou nenhum grupo.", "Explorar comunidades", "Carregar mais".
- **Diferenças com o Figma** (decididas):
  - `675-11250` — só "<n> membros", sem a cidade ou o alcance ("• São Paulo - SP", "• Nacional", "• Online") (L5a);
    sem os selos de novidade e sem "Encontro sábado, 14h" (L5b); a chave "Notificações ativas"/"Silenciado" é só leitura
    (L5d); "Recentes" sem a seta ▾ e sem menu (L6, como na CCD056).
  - `675-14037` — o botão "Favoritar" ao lado do menu "⋯" não está no frame: o frame será ajustado pelo Playwright (L1).
    Enquanto a CCD044 não existir, nenhuma tela mostra o botão.
- **O que falta no Figma** (implementar no estilo da tela): R4 o botão favoritado e a confirmação; R7 o aviso de grupo
  indisponível; R16 a busca sem resultado; R17 a lista vazia; R18 o "Carregar mais".

## Fora do escopo

- Favoritar álbum e carta — CCD055 e CCD056.
- Silenciar e reativar as notificações do grupo pela chave do cartão — CCD041; aqui a chave é só leitura (L5d).
- O chat do grupo e a página do grupo — CCD044; até lá, "Abrir chat" e o cartão levam ao "Em construção" (L5c).
- Entrar no grupo e a listagem de comunidades — CCD039; o link "Explorar comunidades" abre `/comunidades`, que segue a CCD039.
- Cidade ou alcance do grupo no cartão — o DER não tem a coluna (L5a).
- Selos de novidade ("12 mensagens novas", "3 menções a você", "Sem novidades") — L5b.
- "Encontro sábado, 14h" — encontro presencial (`escopo-adicional.md`, seção 3).
- Menu de ordenação dos favoritos ("Recentes ▾") — L6 da CCD056.

## Lacunas e decisões

| ID | Pergunta | Decisão | Onde foi registrada |
|---|---|---|---|
| L1 | Falta o desenho do botão "Favoritar" do grupo no Figma: nenhuma tela de Comunidades tem a opção. Em qual tela ele fica (chat do grupo `675-14037`, detalhes `675-17336` ou cartão em Comunidades `417-2915`)? | No topo do chat do grupo (`675-14037`, CCD044), ao lado do menu "⋯", só para membros; o frame será ajustado pelo Playwright. Como o chat ainda não existe, a CCD057 entrega agora o backend e a aba "Grupos", e o botão (T2) entra com a CCD044, que monta o `FavoriteButton` de grupo (Daniel, 29/11/2026) | `57`, FP 1–2; spec da CCD044 (L14); R2, R9, CA1, CA16; tarefas.md (T2 bloqueada) |
| L2 | Quem pode favoritar? Só membro, ou também quem vê o grupo restrito sem ser membro (`access_type`)? `WARNED` conta como disponível? | Só o membro ativo (`group_members.deleted_at` nulo); `ACTIVE` e `WARNED` disponíveis; quem não é membro recebe `403 NOT_GROUP_MEMBER` (Daniel, 29/11/2026) | `57`, Pré-condições e FA 3–6; R7, R10, CA4, CA9; plano.md |
| L3 | `favorites` não tem índice único. Favoritar de novo restaura a linha ou cria outra? | Como na CCD056: índice único parcial `uq_favorites_user_id_group_id_active`, já criado; favoritar é idempotente e favoritar de novo cria outra linha (Daniel, 28/11/2026, L1 da CCD056) | ADR-078; R6, CA3 |
| L4 | Textos da confirmação ao favoritar e do aviso de grupo indisponível: a documentação não define e o Figma não desenha | "Favoritar" / "♥ Favoritado", "Grupo adicionado aos favoritos.", "Grupo removido dos favoritos." e "Este grupo não está disponível para ser favoritado." (Daniel, 29/11/2026) | `57`, FP 5 e FA 2 e 4; R4, R5, R7 |
| L5 | Cartão do grupo em Meus Favoritos (só no Figma): membros • cidade, selos de novidade, chave de notificações e "Abrir chat". Faz sentido implementar? | (a) só "<n> membros", contando os ativos, sem cidade; (b) selos de novidade fora do escopo; (c) "Abrir chat" e o clique no cartão como no Figma, levando a `/comunidades/:id`, em construção até a CCD044 (rota proposta, a combinar com o Gabriel); (d) a chave aparece só para leitura, com o estado real de `muted_until`, e trocar fica para a CCD041 (Daniel, 29/11/2026) | `57`, FP 7; EA-057-01, EA-057-02; R12–R14, CA6, CA11 |
| L6 | Lista de grupos favoritos vazia: sem texto na documentação e sem desenho. E a aba segue as regras de Meus Favoritos? | "Você ainda não favoritou nenhum grupo." com o link "Explorar comunidades" para `/comunidades`; "Grupos (n)", busca pelo nome, "Recentes" fixo, "Nenhum grupo favoritado corresponde à busca." e "Carregar mais" de 20 em 20, como as abas Cartas e Álbuns (Daniel, 29/11/2026) | `57`, FP 7 e FA 7–9; EA-056-01; R15–R18, CA12–CA15 |
| L7 | O que acontece com o favorito de quem sai do grupo ou é removido? | A linha fica no banco, mas some da lista e da contagem enquanto a pessoa não for membro, e volta se ela entrar de novo; resolvido só na consulta (Daniel, 29/11/2026) | `57`, FA 10; R11, CA10 |
| L8 | Grupo favoritado que é suspenso ou excluído continua na lista? | O excluído some. O suspenso continua para os membros, sem selo. Lista, aba e `summary` usam a mesma regra (L7 e L8) (Daniel, 29/11/2026) | `57`, FA 11; R11, R15, CA10, CA12 |
| L9 | Que erro a API devolve ao favoritar um grupo indisponível? | Excluído ou inexistente, `404 GROUP_NOT_FOUND`; suspenso, `422 GROUP_UNAVAILABLE`; a tela mostra o mesmo aviso nos dois (Daniel, 29/11/2026). O lugar do `GroupNotFoundError` fica no plano | `57`, FA 3–4; R7, CA4; plano.md (Decisões técnicas) |
| L10 | Sete pontos que as decisões não cobriam, levantados no plano: 403 no botão, ordem das recusas, capa, regra das iniciais, singular, contagem de membros e "Desfazer" | Como o plano propõe: o 403 (membro removido com a página aberta) mostra o aviso genérico de falha; a API recusa na ordem 404 (excluído ou inexistente) → 403 (não membro) → 422 (suspenso); o cartão mostra as iniciais do grupo, sem capa, como no frame `675-11250`; as iniciais são as das duas primeiras palavras com letra, pulando "de", "da", "do", "das", "dos" e "e"; o singular é "1 membro"; a contagem soma os membros ativos do grupo, sem descontar contas bloqueadas ou excluídas; a aba Grupos não tem "Desfazer" (só a de álbuns, EA-055-02). Daniel, 29/11/2026 | `plano.md`, "Pontos decididos depois do plano" |
| L11 | O administrador pode favoritar grupo? Desde o backend #58, as rotas `/me/favorites` usam `authorize('CUSTOMER', 'SELLER')` | Não: o administrador não vê o botão (o mesmo `FavoriteButton` da carta, decisão do PO na CCD056, Felipe Consulim, 30/11/2026, na revisão de codaqui/cromocard-frontend#44) e recebe `403 FORBIDDEN`. Essa checagem de perfil vem antes de todas as outras, e a ordem das recusas da L10 fica `401` → `403 FORBIDDEN` → `404` → `403 NOT_GROUP_MEMBER` → `422` | spec da CCD056, R3; R2, R10; `plano.md` |
