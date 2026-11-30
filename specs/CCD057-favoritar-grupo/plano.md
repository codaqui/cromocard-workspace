# Plano — CCD057 Favoritar Grupo

- **Spec:** [spec.md](spec.md), aprovada em 29/11/2026 (decisões L1–L9)
- **Repositórios:** backend e frontend, branch `feature/1330-favoritar-grupo` sobre a `feature/1315-favoritar-album` nos
  dois apps (no frontend, a 1315 sai da `feature/1308-limpar-central-de-notificacoes`). Quando este plano foi escrito, a
  `feature/1315-favoritar-album` ainda não estava publicada: o código foi lido de `origin/feature/1325-favoritar-carta`
  nos dois apps, e o desenho da CCD055 vem do [plano dela](../CCD055-favoritar-album/plano.md). O grupo foi lido do
  `schema.prisma`, do seed e do domínio `community` dessa mesma branch.
- **Data:** 2026-11-29 (refeito depois das decisões; o plano de 22/11 era sobre a spec em Rascunho) · **Autor:** Daniel Andrade

## Solução

A base de favoritos é da CCD056 e da CCD055: a tabela `favorites` com o índice `uq_favorites_user_id_group_id_active` e o
`CHECK` (ADR-078), o módulo `/me/favorites` genérico por `:type`, o Strategy de alvos em `favorite-targets.ts`, a lista
despachada por tipo, o `FavoriteButton` genérico (alvo + id), a aba ativa vinda da rota e o "Carregar mais". A CCD057
acrescenta o alvo `groups`. No backend, a disponibilidade do alvo passa a ter três estados (não encontrado, indisponível,
disponível) e recebe o `userId`, para o alvo grupo recusar quem não é membro; a lista de grupos e o resumo só contam os
grupos de que o usuário é membro ativo e que não foram excluídos. No frontend, `/favoritos/grupos` troca o
"Em construção" pela aba Grupos (`675-11250`), e `/comunidades/:id` ganha o "Em construção" do chat do grupo (CCD044),
destino de "Abrir chat". O botão "Favoritar" no topo do chat (T2) só entra quando a tela da CCD044 existir (L1).

## Dependências

- **CCD056** (`feature/1325-favoritar-carta`, nos dois apps): a tabela, o módulo em `/me/favorites` e a aba Cartas.
- **CCD055** (`feature/1315-favoritar-album`, nos dois apps): o despacho da lista por tipo, o `summary` filtrando os alvos
  disponíveis, o `FavoriteButton` genérico, o `FavoritesToolbar` com a aba ativa, a `FavoritesPage` com a aba vinda da rota,
  o "Carregar mais" e o `useInfiniteQuery`. A CCD057 sai dela; se ela mudar antes do merge, este plano segue o que entrar.
- **CCD044** (Gabriel): a tela do chat do grupo (`GroupChatPage`, `/comunidades/:id`), onde a T2 monta o botão. Até lá,
  `/comunidades/:id` mostra o "Em construção" (T9) e a T2 fica bloqueada. A rota e o nome `groupChat` vêm dos planos da
  CCD039 e da CCD044 e precisam ser combinados com o Gabriel.
- **CCD041**: silenciar e reativar; aqui o `muted_until` só é lido (R14).
- **CCD039**: a listagem `/comunidades`, destino de "Explorar comunidades" (R17); hoje um `underConstructionRoute`.

## Dados

| Tabela | Já no `schema.prisma`? | Migration | Observação |
|---|---|---|---|
| `favorites` | sim (CCD056) | — | o alvo `GROUP` já está no enum, na FK `group_id`, no índice parcial `uq_favorites_user_id_group_id_active` e no `CHECK` `ck_favorites_single_target` (ADR-078, item 5) |
| `groups` | sim | — | leitura: `name` (R12, R16), `status` (R7) e `deleted_at` (R7, R11) |
| `group_members` | sim | — | leitura: membro ativo (`deleted_at` nulo) para R10 e R11, contagem de membros ativos (R12) e `muted_until` (R14); `@@unique([groupId, userId])`, então quem volta ao grupo restaura a mesma linha |

Nada muda no DER.

## Regras

- **Favoritar** (R3, R6, R7, R10; L2, L9, L11): antes do alvo, a rota recusa o administrador com `403 FORBIDDEN`
  (`authorize('CUSTOMER', 'SELLER')` em todas as rotas `/me/favorites`, desde o backend #58). Depois, o alvo grupo responde, nesta ordem:
  1. inexistente ou excluído (`groups.deleted_at` preenchido) → `404 GROUP_NOT_FOUND`;
  2. o usuário não é membro ativo do grupo (sem `group_members` com `deleted_at` nulo) → `403 NOT_GROUP_MEMBER`;
  3. `status = SUSPENDED` → `422 GROUP_UNAVAILABLE`;
  4. `ACTIVE` ou `WARNED` → grava com `INSERT … ON CONFLICT DO NOTHING` no índice parcial e responde `{ favorited: true }`,
     também quando já existia (ADR-078, itens 2 e 3).

  A regra de membro vem antes do status porque ser membro é a pré-condição do caso de uso (`57`, Pré-condições). Nos três
  casos de recusa nada é gravado.
- **Estado e remover** (R4, R5): `GET` responde se há favorito ativo, sem olhar a regra de membro (o botão só aparece para
  membros, e quem volta ao grupo encontra o favorito como deixou, L7); `DELETE` preenche o `deleted_at` do favorito ativo e
  responde `204` também sem favorito ativo ou sem ser membro.
- **Lista de grupos** (R8, R11, R12, R14, R16, R18; L7, L8): favoritos ativos de `GROUP` cujo grupo não foi excluído e de
  que o usuário é membro ativo; o grupo suspenso entra, sem campo de status. Ordem `favorites.created_at DESC, id DESC`,
  20 por página; `q` filtra pelo nome com a normalização da lista de cartas (`translate(lower(…))` e o curinga escapado).
  `memberCount` conta os `group_members` do grupo com `deleted_at` nulo; `muted` é `group_members.muted_until > now()` da
  linha do próprio usuário.
- **Resumo** (R15; L8): `groups` passa a contar com a mesma regra da lista (membro ativo e grupo não excluído); `total`
  soma os três tipos.
- **Vazio e busca sem resultado** (R16, R17): `data: []` com `meta.total = 0`; a tela diferencia os dois pelo `q`.

## Contrato da API

Rotas da CCD056 em `/api/v1/me/favorites`, com o `PUT` de favoritar como exceção registrada ao ADR-011 (ADR-078, item 6).
`:type` passa a aceitar `cards`, `albums` e `groups`. Acesso: `authenticate` em todas (o módulo já faz `router.use`).

```ts
FavoriteState = { favorited: boolean }
FavoriteGroupItem = {
  id: string;            // id do favorito
  favoritedAt: string;   // favorites.created_at, ISO 8601
  group: { id: string; name: string; memberCount: number }; // memberCount: membros ativos
  muted: boolean;        // muted_until do usuário no futuro
}
FavoritesSummary = { cards: number; albums: number; groups: number; total: number }
// groups: membro ativo e grupo não excluído (o suspenso conta)
```

| Método e caminho | Sucesso | Erros | Requisitos |
|---|---|---|---|
| `GET /api/v1/me/favorites/groups/:id` | `200` `{ data: FavoriteState }` | `400 VALIDATION_ERROR`, `401` | R2, R4 |
| `PUT /api/v1/me/favorites/groups/:id` | `200` `{ data: FavoriteState }` (`favorited: true`, também quando já existia) | `400 VALIDATION_ERROR`, `401`, `404 GROUP_NOT_FOUND`, `403 NOT_GROUP_MEMBER`, `422 GROUP_UNAVAILABLE` | R1, R3, R6, R7, R10 |
| `DELETE /api/v1/me/favorites/groups/:id` | `204` | `400 VALIDATION_ERROR`, `401` | R5 |
| `GET /api/v1/me/favorites/groups?q=&page=&pageSize=` | `200` `{ data: FavoriteGroupItem[], meta }` | `400 VALIDATION_ERROR`, `401` | R8, R11, R12, R14, R16, R18 |
| `GET /api/v1/me/favorites/summary` | `200` `{ data: FavoritesSummary }` | `401` | R15 |

| Status | `error` | Quando | Requisito |
|---|---|---|---|
| 404 | `GROUP_NOT_FOUND` | grupo inexistente ou excluído | R7 |
| 403 | `NOT_GROUP_MEMBER` | o usuário não é membro ativo do grupo (nunca entrou, saiu ou foi removido) | R10 |
| 422 | `GROUP_UNAVAILABLE` | grupo `SUSPENDED` | R7 |

## Backend — `apps/cromocard-backend`

Domínio `src/domains/notifications/favorites/` (CCD056), no modelo de `src/domains/users/` (ADR-004). O módulo já está
registrado em `src/routes.ts`.

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `src/domains/community/community.errors.ts` (novo) | `GroupNotFoundError` (`404 GROUP_NOT_FOUND`, movido de `community-admin.errors.ts`) e `NotGroupMemberError` (`403 NOT_GROUP_MEMBER`, "Você não é membro deste grupo", no padrão de `auth.errors.ts`: `AppError` com `statusCode: 403`, porque o `ForbiddenError` só tem o código `FORBIDDEN`) | R7, R10 |
| `src/domains/community/admin/community-admin.errors.ts` | reexporta o `GroupNotFoundError` de `@/domains/community/community.errors`; a service e o `.spec` do admin não mudam | R7 |
| `favorites.errors.ts` (novo) | `GroupUnavailableError` (`422 GROUP_UNAVAILABLE`, "Este grupo não está disponível para ser favoritado.") | R7 |
| `favorites.types.ts` | `TargetAvailability = 'AVAILABLE' \| 'NOT_FOUND' \| 'UNAVAILABLE' \| 'NOT_MEMBER'` e `FavoriteGroupItem` do contrato | R7, R8, R10, R12, R14 |
| `favorite-targets.ts` | `FAVORITE_TARGET_KEYS = ['cards', 'albums', 'groups']`; o alvo `groups` com `FavoriteType.GROUP`, a coluna `group_id` e o campo `groupId`; o `notFound` de cada alvo vira `reject(availability)`: cartas e álbuns devolvem o `404` deles para qualquer recusa, e grupos devolve `GroupNotFoundError`, `NotGroupMemberError` ou `GroupUnavailableError` | R3, R7, R10 |
| `favorites.validator.ts` | nada além do enum, que vem de `FAVORITE_TARGET_KEYS` (`groups` deixa de ser `400`) | R3 |
| `favorites.repository.ts` | `isTargetAvailable(ref): boolean` vira `targetAvailability(userId, ref): TargetAvailability`; cartas e álbuns respondem `AVAILABLE` ou `NOT_FOUND` como hoje; grupos lê o grupo não excluído com a linha de membro ativo do usuário (`group.findFirst` com `members` filtrado) e aplica a ordem das Regras numa função pura. `findGroupsPage(userId, { q, skip, take })` com a consulta das Regras (um `SELECT` da página e um `count`, como `findCardsPage`). O `summary` cruza o `GROUP` com `groups` não excluídos e o `group_members` ativo do usuário | R7, R8, R10–R12, R14–R16, R18 |
| `favorites.service.ts` · `favorites.service.spec.ts` | `add` chama `targetAvailability(userId, ref)` e lança o `reject` do alvo quando não é `AVAILABLE`; a lista despacha `groups` para `findGroupsPage` (sem enriquecer, o item já vem completo) | R3, R6–R8, R10, R11, R15, R16, R18 |
| `favorites.swagger.ts` | `groups` no `:type`, o schema e o exemplo de `FavoriteGroupItem`, e no `PUT` os erros `403 NOT_GROUP_MEMBER`, `404 GROUP_NOT_FOUND` e `422 GROUP_UNAVAILABLE` | R7, R8, R10 |
| `database/seeds/data/groups.json` · `database/seeds/community.seed.ts` | a Ana entra como membro de "Mestres Pokémon" (silenciada por 7 dias) e de "Veteranos do Magic" (suspenso); o membro aceita o campo opcional `mutedDays`, que o seed converte em `muted_until` no futuro | R12, R14 |
| `database/seeds/data/favorites.json` · `database/seeds/favorites.seed.ts` · `favorites.seed.spec.ts` | `groups: [{ group, daysAgo }]` com os três grupos da Ana em dias diferentes (`favoriteGroupsSeed`, com o `groupIdOf` do seed de comunidade) | R8, R12, R14 |
| `tests/integration/favorites.spec.ts` | o caso de tipo inválido, que a CCD055 passou a fazer com `groups`, usa um tipo que não existe (`listings`); um `describe` da CCD057 | CA2–CA6, CA9–CA13, CA15 |

- O repository de favoritos lê as tabelas `groups` e `group_members` na própria consulta, como já lê `cards` e `albums`,
  sem importar o repository de comunidade (regra `no-restricted-imports` do ESLint).
- `community.errors.ts` e `community-admin.errors.ts` são do módulo do Gabriel: a mudança é mover uma classe e acrescentar
  outra, combinada com ele antes do PR.

## Frontend — `apps/cromocard-frontend`

Feature `src/features/notifications/favorites/` (desvio da CCD056), no modelo de `src/features/users/` (ADR-040).

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `favorites.types.ts` | o alvo `groups`, `FavoriteGroup` e a página de grupos do contrato | R8, R12, R14 |
| `favorites.api.ts` · `favorites.api.spec.ts` | a lista de `groups` em `/me/favorites/groups` com `q` e `page` de 20 em 20; estado, favoritar e remover já são genéricos (CCD055) | R3–R8, R16, R18 |
| `favorites.queries.ts` | a lista de grupos com `useInfiniteQuery` e a chave do alvo; remover um grupo invalida a lista de grupos e o resumo | R5, R15, R18 |
| `favorites.labels.ts` | textos do alvo grupo: "♥ Favoritado", "Grupo adicionado aos favoritos.", "Grupo removido dos favoritos.", "Este grupo não está disponível para ser favoritado."; os da aba: "Grupos", "1 membro" / "<n> membros", "Notificações ativas", "Silenciado", "Abrir chat", "Remover <nome> dos favoritos", "Você ainda não favoritou nenhum grupo.", "Explorar comunidades" e "Nenhum grupo favoritado corresponde à busca." | R4, R5, R7, R12–R14, R16, R17 |
| `favorites.format.ts` · `favorites.format.spec.ts` | `groupInitials(nome)` (Decisões técnicas) e a contagem de membros com o separador de milhar do pt-BR ("2.380 membros") | R12 |
| `src/lib/api-error.ts` · `hooks/useFavoriteToggle.ts` | `HTTP_UNPROCESSABLE_ENTITY = 422`; o botão mostra o indisponível do alvo no `404` e no `422`; outro erro (inclusive o `403`) mostra a falha genérica | R7 |
| `components/FavoriteGroupItem/` | cartão do frame `675-11250`: avatar com as iniciais, nome, "<n> membros", a chave de notificações só para leitura (indicador sem clique nem foco, com o texto ao lado), "Abrir chat" e ♥ para remover; o avatar e o nome levam ao chat, sem pôr o ♥ e o "Abrir chat" dentro de um link | R5, R12–R14 |
| `components/FavoriteGroupsList/` · `FavoriteGroupsList.spec.tsx` | lista dos cartões, "Carregar mais", o vazio com "Explorar comunidades" (`paths.communities`) e o sem resultado | R8, R16–R18 |
| `hooks/useFavoriteGroupsPage.ts` | busca com o mesmo atraso das outras abas, lista paginada e remover pelo ♥ com o aviso "Grupo removido dos favoritos." (sem "Desfazer": EA-055-02 só o põe na aba Álbuns, e o `57` FA 2 confirma só com o texto) | R5, R16, R18 |
| `components/FavoritesToolbar/` | a aba ativa aceita `groups` | R15 |
| `src/features/notifications/pages/FavoritesPage/` · `FavoritesPage.spec.tsx` | `/favoritos/grupos` abre a aba Grupos; carregando e erro como nas outras abas | R8, R15 |
| `notifications.routes.ts` · `notifications.routes.spec.ts` | `/favoritos/grupos` deixa o `underConstructionRoute` e abre a `FavoritesPage` na aba Grupos | R8 |
| `src/routes/paths.ts` · `paths.spec.ts` | `groupChat: '/comunidades/:id'` com `groupChatPathFor(id)` (nomes dos planos da CCD039 e da CCD044) | R13 |
| `src/features/community/community.routes.ts` | `underConstructionRoute` em `/comunidades/:id` (título "Chat do grupo", story CCD044) até a CCD044 entrar | R13 |
| `src/features/community/chat/components/GroupChatHeader/` (CCD044) | **T2, bloqueada:** monta `<FavoriteButton target="groups" id={group.id} />` no topo, ao lado do menu "⋯"; a `GroupChatPage` só abre para membros (CCD044, R1), então só membros veem o botão | R2, R4, R5, R7, R9 |

- **Rotas:** `/favoritos/grupos`, no mesmo layout autenticado de `/favoritos`; `/comunidades/:id`, "Em construção".
- **Estados:** carregando e erro com `LoadingState` e `ErrorState`; vazio e sem resultado com `EmptyState`.
- **Componentes reaproveitados de `src/components/`:** `Button`, `ButtonLink`, `Toast`, `EmptyState`, `ErrorState`,
  `LoadingState`, `UnderConstructionPage`; o `FavoriteButton` da CCD055.
- `community.routes.ts` e `paths.ts` (`groupChat`) tocam o módulo do Gabriel: quem entrar primeiro (CCD057, CCD039 ou
  CCD044) cria a rota, e os outros só reaproveitam.

## Testes

| Critério | O que o teste verifica | Onde |
|---|---|---|
| CA1 | grava `GROUP` com só o `group_id`; o botão passa a "♥ Favoritado" e aparece "Grupo adicionado aos favoritos." | `favorites.service.spec.ts` · `tests/integration/favorites.spec.ts` · `FavoriteButton.spec.tsx` (alvo `groups`) · T2: `GroupChatHeader.spec.tsx` |
| CA2 | remover preenche o `deleted_at`; o botão volta a "Favoritar"; o ♥ da aba tira o grupo e mostra "Grupo removido dos favoritos." | integração · `FavoriteButton.spec.tsx` · `FavoritesPage.spec.tsx` |
| CA3 | duas chamadas simultâneas deixam um favorito ativo; favoritar de novo cria outra linha | integração (`Promise.all`) |
| CA4 | `SUSPENDED` → `422 GROUP_UNAVAILABLE`; excluído e inexistente → `404 GROUP_NOT_FOUND`; `WARNED` grava; nada gravado nas recusas; o aviso de indisponível no `404` e no `422` | service · integração · `FavoriteButton.spec.tsx` |
| CA5 | `401` sem token nas rotas de grupo | integração |
| CA6 | ordem, nome, `memberCount` só com membros ativos; "Abrir chat" e o nome levam a `/comunidades/:id` | service · integração · `FavoriteGroupsList.spec.tsx` |
| CA7 | carregando e erro | `FavoritesPage.spec.tsx` |
| CA9 | não membro e quem saiu → `403 NOT_GROUP_MEMBER`, nada gravado; a ordem 404 → 403 → 422 | service · integração |
| CA10 | quem saiu: o grupo some da lista e do resumo e o favorito continua sem `deleted_at`; ao voltar, reaparece; suspenso fica; excluído some | integração |
| CA11 | `muted_until` no futuro → `muted: true`; no passado ou nulo → `false`; a chave mostra "Silenciado" ou "Notificações ativas" e não responde ao clique | integração · `FavoriteGroupsList.spec.tsx` |
| CA12 | o resumo conta os grupos pela regra; "Grupos (3)" e "5 Itens Salvos" | integração · `FavoritesPage.spec.tsx` |
| CA13 | "pokemon" acha "Mestres Pokémon"; o sem resultado | integração · `FavoritesPage.spec.tsx` |
| CA14 | o vazio com "Explorar comunidades" levando a `/comunidades` | `FavoriteGroupsList.spec.tsx` |
| CA15 | 25 grupos: a primeira página traz 20 e `meta.totalPages` 2; "Carregar mais" soma os 25 e some | integração · `FavoritesPage.spec.tsx` |
| R13 | `/comunidades/:id` mostra o "Em construção" da CCD044; `/favoritos/grupos` abre a aba e não o "Em construção" | `paths.spec.ts` · `notifications.routes.spec.ts` |
| CA8, CA16 | a aba igual a `675-11250` em 1280 px (fora as diferenças decididas) e, na T2, o botão igual ao de `675-14037` ajustado; sem quebra em 375/768/1024 px | validação no navegador (ADR-060, item 5) |

Os testes da CCD055 e da CCD056 (abas Cartas e Álbuns, `FavoriteButton.spec.tsx`, perfil da carta e detalhe do anúncio)
continuam passando.

## Decisões técnicas

- ADR-078: índice parcial, `CHECK`, idempotência e as rotas em `/me/favorites` com o `PUT` como exceção ao ADR-011.
- **Disponibilidade com três estados e o `userId`:** `targetAvailability(userId, ref)` devolve `NOT_FOUND`, `UNAVAILABLE` ou
  `AVAILABLE`, e o alvo grupo acrescenta `NOT_MEMBER` (a regra de membro precisa do `userId`). Cada alvo traduz a recusa no
  seu erro (`reject`), o que mantém a service igual para os três alvos (Strategy de `favorite-targets.ts`).
- **Ordem das recusas:** `401` → `403 FORBIDDEN` (perfil, L11) → `404` → `403 NOT_GROUP_MEMBER` → `422`, porque ser membro é pré-condição e vem antes do status do grupo.
- **Lugar dos erros de grupo (L9):** `GroupNotFoundError` e `NotGroupMemberError` em `src/domains/community/community.errors.ts`.
  O backend não tem `index.ts` por domínio: o precedente é o `catalog.errors.ts`, na raiz do domínio, importado direto pela
  CCD056 (`@/domains/catalog/catalog.errors`). O `community-admin.errors.ts` reexporta o `GroupNotFoundError`. O plano da
  CCD039 (Rascunho) previa os mesmos códigos em `community/groups/groups.errors.ts`: com este arquivo, a CCD039, a CCD044 e
  as outras stories de grupo importam daqui em vez de recriar. **Combinar com o Gabriel.** O `GroupUnavailableError` fica em
  `favorites.errors.ts`, porque a mensagem é sobre favoritar.
- **Regra de membro na consulta (L7, L8):** a lista, a contagem e o resumo resolvem a regra no SQL do repository de
  favoritos, sem coluna nova nem gatilho ao sair do grupo. `muted` é calculado no SQL (`muted_until > now()`), com o relógio
  do banco.
- **Contrato sem a capa do grupo:** o frame `675-11250` mostra as iniciais do grupo ("MK", "PP", "CR", "VT") e não uma
  imagem, então o item não traz `coverImageUrl` (nada para depois).
- **Iniciais do avatar:** as primeiras letras das duas primeiras palavras do nome que começam com letra, pulando "de",
  "da", "do", "das", "dos" e "e" ("Mestres de Kanto TCG" → "MK", "Trocas da Copa 2026" → "TC"). Os exemplos do frame não
  seguem uma regra única ("Colecionadores Panini Prizm Brasil" → "PP"), então vale esta.
- **Rota do grupo:** `/comunidades/:id`, com os nomes `groupChat` e `groupChatPathFor` dos planos da CCD039 e da CCD044.
  **Combinar com o Gabriel.**
- **Sem "Desfazer" na aba Grupos:** o EA-055-02 restringe o "Desfazer" à aba Álbuns e o frame `675-11250` não o mostra.

## Pontos decididos depois do plano

Os sete pontos que as decisões não cobriam foram decididos como o plano propõe (Daniel, 29/11/2026; L10 da spec): aviso genérico de falha no 403 do botão; recusas na ordem 404 → 403 → 422; iniciais do grupo no lugar da capa; iniciais das duas primeiras palavras com letra, sem "de", "da", "do", "das", "dos" e "e"; "1 membro" no singular; contagem dos membros ativos sem descontar contas bloqueadas ou excluídas; sem "Desfazer" na aba Grupos.
