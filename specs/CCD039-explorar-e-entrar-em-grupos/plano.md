# Plano — CCD039 Explorar e Entrar em Grupos

> Plano revisto em 01/12/2026 com as decisões do PO (L1–L19 da spec).

- **Spec:** [spec.md](spec.md), `Aprovada` (Felipe Consulim, PO, 01/12/2026)
- **Repositórios:** backend · frontend
- **Data:** 2026-11-22 (revisto em 2026-12-01) · **Autor:** Daniel Andrade (revisão: Gabriel Nascimento)

## Solução

O cliente abre "Comunidades" (`/comunidades`, só logado) e vê três abas: "Todos os Grupos", "Meus Grupos" (os grupos em
que é membro e as solicitações dele aguardando aprovação, L3) e "Grupos que Administro". A lista é paginada, busca por
nome e descrição (L2) e ordena por "Mais ativos" (mais mensagens nos últimos 7 dias, L4) ou por nome. Cada cartão mostra
nome, descrição, membros e tipo de acesso. "Entrar no grupo" num grupo aberto grava (ou restaura) a linha em
`group_members` e abre a tela do grupo (CCD044); "Solicitar entrada" num grupo fechado grava `group_join_requests`
`PENDING`, avisa cada administrador do grupo (L16) e o cartão passa a mostrar "Aguardando aprovação" (L5). O membro
compartilha o link fixo do grupo num modal só com "Copiar link" (L12–L14). A página do grupo antes de entrar
(`/comunidades/:id`, L11) mostra a descrição, o tipo de acesso, os membros e os administradores, com o botão de entrar.
Ao lado da lista, o quadro "Diretrizes de Segurança" com texto fixo e "Ver Termos Completos" (L10).

## Dependências

- Nenhuma spec antes desta. Ela cria o domínio `community/groups/` e o `GroupAccess` (membro e administrador do grupo),
  que CCD040–CCD044 reaproveitam.
- CCD044: a tela do grupo (`/comunidades/:id`) para quem já é membro. Até ela existir, o membro vê o aviso de página em
  construção nessa rota; quem não é membro vê a página do grupo antes de entrar.
- CCD043: "Criar grupo" (destino da sugestão do R10, `/comunidades/novo`). Até ela existir, a rota fica com o
  `UnderConstructionPage`.

## Dados

| Tabela | Já no `schema.prisma`? | Migration | Observação |
|---|---|---|---|
| `groups` | sim (`status` com `WARNED`) | — | lida |
| `group_members` | sim | — | `upsert` em `(group_id, user_id)` para restaurar (R8) |
| `group_messages` | sim | — | contagem dos últimos 7 dias para "Mais ativos" (L4) |
| `group_join_requests` | não | `create_group_join_requests_table` | copiada do DBML (`id`, `group_id`, `user_id`, `reviewed_by_id`, `status request_status`, `reviewed_at`, colunas de tempo, `deleted_at`); o enum `request_status` já existe; FKs `fk_group_join_requests_group_id`, `_user_id`, `_reviewed_by_id`; sem índice único (DBML) |
| `notifications` | sim | — | aviso `GROUP_JOIN_REQUEST` aos `ADMIN` do grupo (L16) |

Seed: `database/seeds/data/groups.json` ganha `joinRequests` (a Carla aguardando aprovação no grupo fechado "Mestres
Pokémon"), e `community.seed.ts` grava `group_join_requests`.

## Regras

- **Quem usa:** `CUSTOMER` e `SELLER`; o `ADMIN` da plataforma recebe `403` (L1).
- **Visível:** `deleted_at` nulo e `status` diferente de `SUSPENDED`; `WARNED` continua visível sem selo (L18).
- **Busca:** `search` com 2 a 120 caracteres, `ILIKE` em `name` e `description` (L2).
- **Abas (`tab`):** `ALL` (todos os visíveis), `MINE` (membro ativo ou com solicitação `PENDING`), `ADMIN` (membro ativo
  com `role = ADMIN`) (L3).
- **Ordem (`sort`):** `MOST_ACTIVE` (padrão) = mais mensagens não excluídas nos últimos 7 dias, empate por nome; `NAME` =
  por nome (L4).
- **Entrar (`OPEN`):** `upsert` da linha com `deleted_at = null`, `role = MEMBER` e `muted_until = null` (R8).
- **Solicitar (`CLOSED`):** uma `PENDING` por usuário e grupo (`409 JOIN_REQUEST_PENDING`); membro ativo recebe
  `409 ALREADY_MEMBER`; recusada permite pedir de novo (L15). Na mesma transação, um aviso `type = GROUP_JOIN_REQUEST`
  para cada `ADMIN` do grupo, com `reference_link` para `/comunidades/<id>/administrar` (CCD043) (L16).
- **Link compartilhado:** `<origem do site>/comunidades/<id>`, sem slug, prazo nem código (L13). Só o membro vê
  "Compartilhar" (L12).

## Contrato da API

Convenções do ADR-011: `/api/v1`, `{ data }` / `{ data, meta }`, JSON camelCase, erros `{ error, message, details? }`.
Todas as rotas: `authenticate` + `authorize('CUSTOMER', 'SELLER')` (`401` sem token, `403` para `ADMIN`).

### `GET /api/v1/groups` — R1, R3–R6, R9

- **Entrada:** `search?` (2–120), `tab?` (`ALL` padrão, `MINE`, `ADMIN`), `sort?` (`MOST_ACTIVE` padrão, `NAME`),
  `page`, `pageSize` (padrão 20)
- **Sucesso:** `200`

  ```json
  { "data": [{ "id": "uuid", "name": "Mestres Pokémon", "description": "…", "coverImageUrl": null,
      "accessType": "CLOSED", "memberCount": 184, "myRole": null,
      "myJoinRequest": { "status": "PENDING", "createdAt": "2026-11-20T12:00:00.000Z" } }],
    "meta": { "page": 1, "pageSize": 20, "total": 3, "totalPages": 1 } }
  ```

- **Erros:** `400 VALIDATION_ERROR` (termo curto, aba ou ordem inválida)

### `GET /api/v1/groups/:id` — R11 (L11)

- **Sucesso:** `200` `{ "data": { ...o item da lista, "createdAt": "…", "admins": [{ "id": "uuid", "name": "Ana" }] } }`
- **Erros:** `400 VALIDATION_ERROR` (id inválido), `404 GROUP_NOT_FOUND` (inexistente, excluído ou suspenso)

### `POST /api/v1/groups/:id/join` — R1, R7–R9

- **Entrada:** nenhuma
- **Sucesso:** `200` `{ "data": { "groupId": "uuid", "result": "MEMBER" } }` (aberto) ou
  `201` `{ "data": { "groupId": "uuid", "result": "PENDING", "requestId": "uuid" } }` (fechado)
- **Erros:**

  | Status | `error` | Quando | Requisito |
  |---|---|---|---|
  | 404 | `GROUP_NOT_FOUND` | inexistente, excluído ou suspenso | R5 |
  | 409 | `ALREADY_MEMBER` | já é membro ativo (L15) | R7 |
  | 409 | `JOIN_REQUEST_PENDING` | já tem solicitação pendente (L15) | R9 |

## Backend — `apps/cromocard-backend`

Domínio `src/domains/community/groups/`, no modelo de `src/domains/users/` (ADR-004), exportado por `groups.module.ts`
e registrado em `src/routes.ts` com `basePath: '/groups'`.

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `database/schema.prisma` + migration | modelo `GroupJoinRequest` e relações em `Group` e `User` | R9 |
| `database/seeds/community.seed.ts` · `data/groups.json` | solicitação pendente no grupo fechado | R9 |
| `groups.validator.ts` | `listGroupsQuerySchema`, `groupParamsSchema` | R3, R6 |
| `groups.repository.ts` | página de ids com filtro, aba e ordem (SQL), dados do cartão, detalhe com administradores, `upsertMember`, `createJoinRequest`, `findAdminIds` | R4–R9 |
| `groups.service.ts` | visibilidade, entrar e solicitar, aviso aos administradores | R5, R7–R9 |
| `group-access.ts` | `assertMember` e `assertGroupAdmin`, com `403 NOT_GROUP_MEMBER` e `403 NOT_GROUP_ADMIN`; reaproveitado por CCD040–CCD044 | R1 |
| `groups.errors.ts` | `GROUP_NOT_FOUND`, `ALREADY_MEMBER`, `JOIN_REQUEST_PENDING`, `NOT_GROUP_MEMBER`, `NOT_GROUP_ADMIN` | R5, R7, R9 |
| `group-join-request.notification.ts` | monta o aviso `GROUP_JOIN_REQUEST` | R9 |
| `groups.controller.ts` · `groups.routes.ts` · `groups.swagger.ts` · `groups.module.ts` | as três rotas | R1 |
| `src/domains/notifications/notification-types.ts` | tipo `GROUP_JOIN_REQUEST` (categoria `GROUPS`, evento `GROUP_INVITES`) | R9 |
| `src/routes.ts` | `groupsModule` | R1 |

## Frontend — `apps/cromocard-frontend`

Feature `src/features/community/groups/`, no modelo de `src/features/users/` (ADR-040).

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `groups.types.ts` · `groups.api.ts` · `groups.queries.ts` · `groups.labels.ts` | `listGroups`, `getGroup`, `joinGroup`, rótulos | R3–R9 |
| `pages/CommunitiesPage/` | página do frame `417-2915`: título, "Criar grupo", busca, abas, ordem, lista paginada, diretrizes, estados | R2–R6, R10, R12 |
| `pages/GroupPage/` | página do grupo antes de entrar (L11), sem frame próprio, no estilo das telas de grupo | R7, R9, R11 |
| `components/GroupCard/` | cartão: nome, descrição, membros, selo do acesso, "Entrar no grupo" / "Solicitar entrada" / "Aguardando aprovação" / "Abrir grupo" + "Compartilhar" | R4, R7, R9, R11, R12 |
| `components/ShareGroupDialog/` | modal do frame `675-17336` só com o link e "Copiar link" (L13, L14) | R11, R12 |
| `components/SafetyGuidelines/` | quadro "Diretrizes de Segurança" com "Ver Termos Completos" (L10) | R12 |
| `hooks/useJoinGroup.ts` | entrar ou solicitar, navegação e aviso | R7, R9 |
| `community.routes.ts` | `/comunidades` e `/comunidades/:id` saem do `PublicLayout` e vão para `RequireAuth` + `CustomerLayout`; `/comunidades/novo` em construção (CCD043) | R1, R2 |
| `app/layouts/SiteShell/siteMenu.ts` | "Comunidades" escondido do `ADMIN` (o visitante já não tem o item) | R1 |
| `routes/paths.ts` | `group: '/comunidades/:id'`, `newGroup: '/comunidades/novo'`, `groupPathFor(id)` | R7, R11 |

- **Estados:** carregando, erro e vazio com `LoadingState`, `ErrorState` e `EmptyState` (L19).
- **Componentes reaproveitados de `src/components/`:** `SearchBar`, `Tabs`, `Select`, `Pagination`, `Badge`, `Button`,
  `ButtonLink`, `Modal`, `Toast`, `Icon`.
- Fora do MVP (decisão do PO): online (L6), verificado (L7), franquia (L8), "Tópicos em Alta" e "Buscas Recentes" (L9),
  denunciar grupo (L10), QR code e atalhos (L14), convite com prazo (L13), botão só com ícone (L17). Os contadores das
  abas também ficam fora (L20).

## Testes

| Critério | O que o teste verifica | Onde |
|---|---|---|
| CA1 | busca por nome e descrição, campos do cartão, abas, ordem, paginação | `groups.service.spec.ts` · `tests/integration/groups.spec.ts` · `CommunitiesPage.spec.tsx` |
| CA2 | grupo aberto grava `MEMBER` e navega para `/comunidades/:id` | `groups.service.spec.ts` · integração · `CommunitiesPage.spec.tsx` |
| CA3 | reentrada restaura a mesma linha | `groups.service.spec.ts` · integração |
| CA4 | grupo fechado grava `PENDING`, avisa os `ADMIN` e o cartão mostra "Aguardando aprovação" | `groups.service.spec.ts` · integração · `GroupCard.spec.tsx` |
| CA5 | sem resultado mostra "Criar grupo" | `CommunitiesPage.spec.tsx` |
| CA6 | suspenso e excluído não aparecem; entrar responde `404` | integração |
| CA7 | `401` sem token, `403` para `ADMIN`; menu do `ADMIN` sem "Comunidades" | integração · `SiteShell.spec.tsx` |
| CA8 | "Copiar link" grava o link na área de transferência | `ShareGroupDialog.spec.tsx` |
| CA9, CA10 | print em 1280 px igual aos frames `417-2915` e `675-17336`; 375/768/1024 px sem quebra | revisão visual (`/cromocard-revisor`) |

Cobertura de 90% nos arquivos alterados (ADR-060).

## Decisões técnicas

- Entrar é um único `POST /groups/:id/join` que decide pelo `access_type`, para o front não precisar saber a regra.
- A página de ids (filtro, aba e ordem "Mais ativos") sai de uma consulta SQL só, porque o Prisma não ordena por uma
  contagem filtrada (mensagens dos últimos 7 dias); os dados do cartão vêm depois num `findMany` pelos ids.
- A contagem de membros é um `_count` filtrado por `deleted_at = null`.
- `group-access.ts` concentra a checagem de membro e de administrador do grupo, para CCD040–CCD044 não repetirem a regra.
- A página do grupo antes de entrar usa `/comunidades/:id`, a mesma rota da tela do grupo (CCD044): quem não é membro vê a
  apresentação; o membro vê a tela do grupo. Assim o link compartilhado serve aos dois.
