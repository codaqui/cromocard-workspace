# Plano — CCD044 Interagir no Chat do Grupo

> Plano feito com a spec em Rascunho, a pedido do Daniel (22/11/2026). Revisto em 02/12/2026 com as decisões do PO
> (L1–L13) e as da implementação (L14–L16); veja as notas em **Regras** e **Contrato da API**.

- **Spec:** [spec.md](spec.md), em `Em implementação` (L1–L13 decididas pelo PO; L14–L16 aguardam a validação dele)
- **Repositórios:** backend · frontend
- **Data:** 2026-11-22 · **Autor:** Daniel Andrade

> **Divisão por módulo (22/11/2026):** o servidor Socket.IO e o cliente do frontend passam a ser criados na CCD046 (Daniel, dono de Mensagens e Notificações), e não mais na CCD044. Onde este plano diz "criado na CCD044", leia "criado na CCD046".

## Solução

Esta story cria o servidor Socket.IO autenticado por JWT (ADR-012), que ainda não existe: o `src/ws-server.ts` (imagem
`cromocard-ws`, `ws.cromocard.com.br` e `hml-ws.cromocard.com.br`) hoje só expõe `/health`. A tela do grupo
(`/comunidades/:id`) busca o cabeçalho e o histórico pela API (cursor de 50), conecta no WS com o access token, entra na
room `group:<id>` e envia texto por `group-message:send`; o servidor valida com o Zod do domínio, grava e só então emite
`group-message:new` para a room. O chat pessoal (CCD045–CCD047) e as notificações em tempo real (CCD053) usam o mesmo
servidor.

## Dependências

- CCD039: domínio `community/groups/`, `group-access.ts` (`assertMember`) e a rota `groupChat` em `routes/paths.ts`.
- Seed existente (`data/groups.json`, `data/group-messages.json`) para os dados do frame e do CA1.
- Dependem desta: CCD040, CCD041, CCD042 e CCD043 (R14, indicador de fixada), e as specs de tempo real do chat pessoal
  e das notificações.

## Dados

| Tabela | Já no `schema.prisma`? | Migration | Observação |
|---|---|---|---|
| `group_messages` | sim | — | lida e gravada (`content_type = TEXT`) |
| `groups`, `group_members` | sim | — | cabeçalho, membro e suspensão |
| `polls`, `poll_options`, `poll_votes` | não | — | não entram: no MVP só texto (depende da L1) |

Seed: `data/group-messages.json` ganha mensagens suficientes num grupo para o CA1 (mais de 50) e uma `pinned = true`.

## Regras

- **Acesso:** `CUSTOMER` e `SELLER` membros ativos (`assertMember`); grupo excluído responde `404 GROUP_NOT_FOUND`.
- **Envio:** só `TEXT`, `content` de 1 a 2.000 caracteres sem espaços nas pontas (depende da L1 e da L9).
- **Grupo suspenso:** histórico liberado, envio recusado com `GROUP_SUSPENDED` (R10).
- **Conteúdo bloqueado:** lista fixa da plataforma em `group-message.policy.ts` (telefone, aplicativo de mensagem e
  pagamento fora da plataforma), recusa com `MESSAGE_BLOCKED` (L2).
- **Histórico:** `deleted_at` nulo; ordem por `id` (UUID v7, ordem de criação), devolvido do mais antigo ao mais novo
  dentro da página; `nextCursor` aponta para a página anterior.
- **Fixada:** a mais recente com `pinned = true` e não excluída vem no cabeçalho (`pinnedMessage`).
- **Aviso de mensagem nova:** um aviso `type = GROUP_MESSAGE` por membro (menos o autor) e por grupo enquanto houver um
  não lido do mesmo grupo, respeitando as preferências (CCD053); quem silenciou fica de fora pelo `notifiableMembers` da
  CCD041 (L10). Uma falha no aviso vai para o log e não desfaz o envio.
- **Sair do grupo:** `POST /groups/:id/leave` grava `deleted_at` no membro (o último administrador não sai, L11) e, depois
  do commit, tira os sockets dele da room `group:<id>` pelo emitter do ADR-075; remover (CCD043) faz o mesmo.
- **Reconexão:** ao reconectar, o cliente entra de novo na room e busca as mensagens posteriores à última recebida com
  `?after=<id>`, juntando pelo `id` (L12, L15).

## Contrato da API

> Revisto em 02/12/2026 (L14–L16): o cabeçalho do chat vem de `GET /api/v1/groups/:id/chat` (no lugar de `GET /groups/:id`, que a CCD039 usa e esconde o grupo suspenso); o histórico aceita `cursor` (mais antigas) ou `after` (posteriores, para a reconexão); `POST /api/v1/groups/:id/leave` (`204`, `422 LAST_GROUP_ADMIN`) faz o "Sair do grupo"; a notificação `GROUP_MESSAGE` sai uma por grupo enquanto não lida, sem quem silenciou.

Convenções do ADR-011: `/api/v1`, `{ data }` / `{ data, meta }`, JSON camelCase, erros `{ error, message, details? }`.

### `GET /api/v1/groups/:id` — R1, R2, R8, R10

- **Acesso:** `authenticate` + `authorize('CUSTOMER', 'SELLER')` + membro
- **Sucesso:** `200`

  ```json
  { "data": { "id": "uuid", "name": "Pokémon TCG São Paulo", "description": "…", "accessType": "CLOSED",
      "status": "ACTIVE", "memberCount": 184, "myRole": "ADMIN",
      "pinnedMessage": { "id": "uuid", "content": "Regras do encontro…", "author": { "name": "…", "username": "…" } } } }
  ```

- **Erros:** `401`, `403 NOT_GROUP_MEMBER`, `404 GROUP_NOT_FOUND`

### `GET /api/v1/groups/:id/messages` — R1–R3, R11

- **Acesso:** igual ao anterior
- **Entrada:** `cursor?` (id de mensagem), `limit` (1–50, padrão 50)
- **Sucesso:** `200`

  ```json
  { "data": [{ "id": "uuid", "groupId": "uuid", "contentType": "TEXT", "content": "Alguém tem Charizard?",
      "pinned": false, "createdAt": "…", "author": { "id": "uuid", "name": "…", "username": "…", "avatarUrl": null } }],
    "meta": { "nextCursor": "uuid" } }
  ```

- **Erros:** `400 VALIDATION_ERROR`, `401`, `403 NOT_GROUP_MEMBER`, `404 GROUP_NOT_FOUND`

### Socket.IO — `wss://ws.cromocard.com.br` — R1, R4, R5, R9, R10

- **Handshake:** `auth: { token }`; token ausente ou inválido recusa a conexão (`connect_error` `UNAUTHORIZED`). Ao
  conectar, o socket entra em `user:<id>`. A conexão dura até o `exp` do access token: quando ele vence, o servidor
  desconecta (`disconnect` com o motivo `io server disconnect`), e o cliente renova o token e reconecta (revisão de
  codaqui/cromocard-backend#42).
- **`group:join`** `{ groupId }` → ack `{ data: { groupId } }` ou `{ error: 'NOT_GROUP_MEMBER' | 'GROUP_NOT_FOUND' }`;
  entra em `group:<id>`. **`group:leave`** `{ groupId }` sai da room.
- **`group-message:send`** `{ groupId, content }` → ack `{ data: GroupMessage }` ou `{ error, message, details? }`:

  | `error` | Quando | Requisito |
  |---|---|---|
  | `VALIDATION_ERROR` | payload inválido, vazio ou acima de 2.000 (depende da L9) | R4 |
  | `NOT_GROUP_MEMBER` | não é membro | R1 |
  | `GROUP_SUSPENDED` | grupo suspenso | R10 |
  | `MESSAGE_BLOCKED` | conteúdo bloqueado (depende da L2) | R9 |
  | `INTERNAL_ERROR` | falha ao gravar: nada é emitido | R5 |

- **`group-message:new`** (servidor → room `group:<id>`): o mesmo `GroupMessage` do histórico.

## Backend — `apps/cromocard-backend`

Domínio `src/domains/community/group-messages/` (ADR-004) e infraestrutura do tempo real em `src/socket/`.

> A infraestrutura do Socket.IO (`src/socket/`, `src/ws-server.ts`, `socket.io` e `socket.io-client`) foi criada na
> CCD046 (divisão por módulo); esta story só registra os handlers do grupo.

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `group-messages.validator.ts` | `groupMessagesQuerySchema` (`cursor` ou `after`), `groupRoomSchema`, `sendGroupMessageSchema` | R3, R4, R13, R16 |
| `group-message.policy.ts` | lista fixa de conteúdo bloqueado (L2) | R9 |
| `group-message.mapper.ts` | `messageSelect`, `toMessage`, `visibleMessages` e `cursorAfter`, divididos com a busca (CCD042) | R2, R11 |
| `group-messages.repository.ts` | histórico por cursor e `after`, cabeçalho com fixada e contagem, `create` e os outros membros | R2, R3, R8, R11, R14, R16 |
| `group-messages.service.ts` | `header`, `history`, `assertCanRead`, `send` (membro, suspenso, regras, grava, aviso sem quem silenciou) | R1–R5, R8–R11, R14 |
| `group-messages.socket.ts` · `src/socket/socket-handlers.ts` · `src/socket/socket-rooms.ts` | handlers `group:join`, `group:leave`, `group-message:send` (persistência primeiro) e a room `group:<id>` | R1, R5 |
| `group-messages.controller.ts` · `.routes.ts` · `.swagger.ts` · `.errors.ts` | `GET /groups/:id/chat`, `GET /groups/:id/messages`, `GROUP_SUSPENDED`, `MESSAGE_BLOCKED` | R1–R3, R8, R10 |
| `src/domains/notifications/notifications.service.ts` · `group-message.notification.ts` | `notifyGroupMessage`, um aviso por grupo enquanto não lido (L10) | R14 |
| `src/domains/community/groups/group-administration.*` (CCD043) | `POST /groups/:id/leave`, com a saída da room (L11) | R15 |
| `database/seeds/data/group-messages.json` | uma fixada por grupo do seed | R8 |

## Frontend — `apps/cromocard-frontend`

Feature `src/features/community/chat/` (ADR-040) e o cliente do tempo real em `src/lib/`.

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `package.json` | `socket.io-client` (mesma major do servidor) | R1 |
| `src/lib/socket.ts` | cliente único com `auth: { token }` do `access-token.ts`, reconexão e renovação do token no `connect_error` e no `disconnect` `io server disconnect` (token vencido; o cliente não reconecta sozinho nesse motivo) | R1, R5 |
| `.env.example` · `public/env.js` · `src/config` | `VITE_WS_URL` (local `http://localhost:3001`) | R1 |
| `group-chat.types.ts` · `group-chat.api.ts` · `group-chat.queries.ts` | cabeçalho e histórico (`useInfiniteQuery` por cursor) | R2, R3, R8 |
| `hooks/useGroupChat.ts` | entra na room, envia com ack, recebe `group-message:new`, recarrega ao reconectar (L12) | R4, R5, R9, R10 |
| `pages/GroupChatPage/` | tela do frame `675-14037` | R2, R4, R8, R10, R12 |
| `components/GroupChatHeader/` | nome, membros, ícones de pesquisa, sino e membros (as ações são das CCD041–CCD043) | R2, R12 |
| `components/MessageList/` · `components/MessageBubble/` | lista com rolagem para cima carregando o `nextCursor`; balão do frame | R2, R3, R12 |
| `components/PinnedMessageBanner/` | indicador da fixada do topo (sem "FIXADA POR", L15 da CCD043) | R8, R12 |
| `components/MessageComposer/` | campo "Mensagem para <grupo>..." e "Enviar", sem ícones de ação (depende da L1); erro de envio, bloqueio e suspenso no estilo do frame | R4, R5, R9, R10, R12 |
| `community.routes.ts` · `routes/paths.ts` | `/comunidades/:id` com `RequireAuth` (a `groupChat` da CCD039) | R1 |

- **Estados:** carregando, erro, sem mensagens e reconectando com `LoadingState`, `ErrorState`, `EmptyState` e um aviso
  no topo do chat (depende da L13).
- **Componentes reaproveitados de `src/components/`:** `Button`, `Textarea`, `Icon`, `Toast`, `Badge`.
- Fora do frame até decisão: reações (L3), resposta citada (L4), avisos de sistema (L5), "✓✓" (L6), online (L7),
  painel "Sobre o grupo" com hashtags e regras (L8), menu "⋯" (L11).

## Testes

| Critério | O que o teste verifica | Onde |
|---|---|---|
| CA1 | 50 mais recentes em ordem cronológica e a página anterior pelo `nextCursor` | `tests/integration/group-chat.spec.ts` · `GroupChatPage.spec.tsx` |
| CA2 | dois clientes `socket.io-client` na room: o ack traz o id e o outro recebe `group-message:new` | `tests/integration/group-chat.spec.ts` · `useGroupChat.spec.tsx` |
| CA3 | falha simulada no service: nenhum evento e ack com erro; a tela avisa | `tests/integration/group-chat.spec.ts` · `MessageComposer.spec.tsx` |
| CA5 | cabeçalho com e sem fixada | `group-messages.service.spec.ts` · integração · `PinnedMessageBanner.spec.tsx` |
| CA6 | conteúdo da lista fixa recusado com `MESSAGE_BLOCKED` | `group-message.policy.spec.ts` · `group-messages.service.spec.ts` · socket |
| CA7 | grupo suspenso: histórico `200`, envio `GROUP_SUSPENDED` | `group-messages.service.spec.ts` · integração · socket |
| CA8 | mensagem com `deleted_at` fora do histórico | integração |
| CA9 | `401` sem token, handshake recusado, `403` e `group:join` recusado para não membro | `group-messages.service.spec.ts` · integração · socket |
| CA10 | print em 1280 px igual ao frame `675-14037`; 375/768/1024 px sem quebra | revisão visual (`/cromocard-revisor`) |
| CA11 | 2.001 caracteres devolvem `VALIDATION_ERROR` | socket |
| CA12 | um aviso por grupo, sem quem silenciou | `group-messages.service.spec.ts` · `group-message.notification.spec.ts` · socket |
| CA13 | sair do grupo; o único administrador não sai; a saída tira o socket da room | `group-administration.service.spec.ts` · integração · `tests/integration/group-chat-rooms.spec.ts` |
| CA14 | `after` traz só as posteriores | integração |

Cobertura de 90% nos arquivos alterados (ADR-060).

## Dependências e riscos

- Tipos `IMAGE`, `CARD`, `LISTING` e `POLL` (R6, R7) dependem da L1: se o PO aceitar algum, o plano ganha as migrations
  de `polls`, `poll_options` e `poll_votes` (copiadas do DBML), os ícones de ação e os formatos, e o Figma precisa do
  frame. Hoje o R6 e o R7 ficam atendidos pela proposta da L1 (só texto).
- Regras de bloqueio (L2), limite de texto (L9) e aviso de mensagem nova (L10) seguem as propostas e podem mudar.
- O processo `api` emite pelo `pg_notify` no formato do adapter (ADR-075): é por ele que sair do grupo e a remoção pela
  CCD043 tiram os sockets da room `group:<id>`.

## Decisões técnicas

- O servidor Socket.IO fica no processo `ws` já previsto na infraestrutura (ADR-007, ADR-012), com os handlers no
  domínio (`group-messages.socket.ts`) e a infraestrutura em `src/socket/`, para o chat pessoal e as notificações só
  registrarem os seus handlers.
- Entrar na room é um evento explícito (`group:join`) com checagem de membro, porque a tela abre um grupo por vez e a
  lista de grupos do usuário pode ser grande.
- Ao reconectar, o cliente pede as posteriores à última recebida (`after`, L15): recupera o que se perdeu mesmo que a
  queda passe de 50 mensagens.
- Os testes de tempo real sobem o servidor numa porta livre e conectam dois `socket.io-client`, sem mock do Socket.IO.
