# Plano — CCD042 Pesquisar no Histórico do Grupo

> Plano feito com a spec em Rascunho, a pedido do Daniel (22/11/2026). Revisto em 02/12/2026 com as decisões do PO
> (L1–L10) e as da implementação (L11–L13): busca só no texto, filtro por autor, `translate()` para os acentos e o
> contexto em rota própria.

- **Spec:** [spec.md](spec.md), em `Em implementação` (L1–L10 decididas pelo PO; L11–L13 aguardam a validação dele)
- **Repositórios:** backend · frontend
- **Data:** 2026-11-22 · **Autor:** Daniel Andrade

## Solução

O ícone "⌕" do topo do chat abre o painel "Buscar no grupo" (frame `675-14484`). Digitar o termo (e, se quiser, o
autor) chama `GET /groups/:id/messages/search`, que procura no texto das mensagens não excluídas, sem diferenciar
maiúsculas nem acentos, e devolve cada resultado com o autor, a data e o `pinned` (selo "Mensagem fixada"), com o total.
Selecionar um resultado chama `GET /groups/:id/messages/:messageId/context`, que traz as 25 mensagens antes e as 25
depois; o chat rola até ela e a destaca.

## Dependências

- CCD039: `group-access.ts` (`assertMember`).
- CCD044: histórico por cursor (`GET /groups/:id/messages`), `MessageList` e `GroupChatHeader`.
- CCD044, L1: o chat do MVP é só texto, e a busca também (L1).

## Dados

| Tabela | Já no `schema.prisma`? | Migration | Observação |
|---|---|---|---|
| `group_messages` | sim | — | `content`, `author_id`, `pinned`, `deleted_at` |
| `users` | sim | — | autor do resultado; conta excluída fica de fora, como no histórico |

## Regras

- **Termo:** 2 a 100 caracteres, sem espaços nas pontas (L6); `authorId` opcional filtra pelo autor (L3).
- **Onde procura:** só `group_messages.content` (L1), com `translate(lower(...))` dos dois lados (texto e termo), sem
  diferenciar maiúsculas nem acentos e sem extensão nova (L11); os curingas do `LIKE` no termo são escapados.
- **Só não excluídas:** `group_messages.deleted_at` nulo (inclui as removidas pela moderação) e autor não excluído.
- **Ordem e página:** da mais nova para a mais antiga, por cursor (`id`, UUID v7), `limit` 20 (1–50), com `meta.total`
  (L8).
- **Destaque:** o frontend pinta o termo no `content`; o selo "Mensagem fixada" sai do `pinned` (L5).
- **Contexto:** até 25 mensagens antes e 25 depois, em ordem cronológica, com `meta.olderCursor` e `meta.newerCursor`
  para continuar pelo histórico (`?cursor=` e `?after=` da CCD044) (L7, L12).

## Contrato da API

Convenções do ADR-011: `/api/v1`, `{ data }` / `{ data, meta }`, JSON camelCase, erros `{ error, message, details? }`.
Acesso: `authenticate` + `authorize('CUSTOMER', 'SELLER')` + membro (`403 NOT_GROUP_MEMBER`), como o histórico da
CCD044 (vale também no grupo suspenso); grupo inexistente ou excluído `404 GROUP_NOT_FOUND`.

### `GET /api/v1/groups/:id/messages/search` — R1, R3–R6, R8

- **Entrada:** `q` (2–100), `authorId?` (uuid), `cursor?` (uuid), `limit` (1–50, padrão 20)
- **Sucesso:** `200`

  ```json
  { "data": [{ "id": "uuid", "groupId": "uuid", "contentType": "TEXT", "content": "Alguém tem Charizard?",
      "pinned": false, "createdAt": "…",
      "author": { "id": "uuid", "name": "…", "username": "…", "avatarUrl": null } }],
    "meta": { "nextCursor": null, "total": 12 } }
  ```

- **Erros:** `400 VALIDATION_ERROR` (termo curto ou longo, `authorId` ou `cursor` inválidos), `401`, `403`, `404`

### `GET /api/v1/groups/:id/messages/:messageId/context` — R7

- **Sucesso:** `200` `{ data: GroupMessage[], meta: { olderCursor, newerCursor } }`, a mensagem pedida no meio
- **Erros:** `401`, `403`, `404 GROUP_NOT_FOUND`, `404 GROUP_MESSAGE_NOT_FOUND` (excluída ou de outro grupo)

## Backend — `apps/cromocard-backend`

Domínio `src/domains/community/group-messages/` (da CCD044).

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `group-message-search.validator.ts` | `groupMessageSearchQuerySchema` e `messageContextParamsSchema` | R3, R7 |
| `group-message-search.repository.ts` | `search` (texto, autor, total) e `findContext` | R4, R5, R7, R8 |
| `group-message-search.service.ts` | acesso de leitura do chat (`assertCanRead` da CCD044) antes de buscar | R1 |
| `group-message.mapper.ts` | `messageSelect`, `toMessage`, `visibleMessages` e `cursorAfter`, divididos com o histórico | R5, R6 |
| `group-messages.controller.ts` · `.routes.ts` · `.swagger.ts` · `.module.ts` | as duas rotas | R1, R4, R7 |
| `database/seeds/data/group-messages.json` | mensagem com acento para a busca | R4 |

## Frontend — `apps/cromocard-frontend`

Feature `src/features/community/chat/` (da CCD044).

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `group-chat-search.api.ts` · `.queries.ts` | busca com debounce, filtro por autor e contexto | R3, R4, R7 |
| `components/GroupSearchPanel/` | painel "Buscar no grupo" do frame `675-14484`: campo, filtro "De:" por autor (L3), total, lista com autor, data, trecho destacado e selo "Mensagem fixada" (L5), "✕" (L10); sem abas Links e Fotos (L1, L2), sem filtro de período (L3) e sem selo "Carta compartilhada" (L5) | R2, R3, R6, R8, R9 |
| `components/HighlightedText/` | pinta o termo no texto, sem diferenciar maiúsculas nem acentos | R6 |
| `components/MessageList/` · `hooks/useGroupChat.ts` (CCD044) | modo "contexto": carrega a página do `context`, rola até a mensagem e a destaca, com os cursores para os dois lados | R7 |
| `components/GroupChatHeader/` (CCD044) | "⌕" abre o painel | R2 |

- **Estados:** sem resultado ("nenhum conteúdo correspondente foi encontrado no histórico do grupo"), carregando e erro
  dentro do painel, com `EmptyState`, `LoadingState` e `ErrorState` (L9).
- **Componentes reaproveitados de `src/components/`:** `SearchBar`, `Drawer`, `EmptyState`, `LoadingState`, `ErrorState`.
- Faixa "Resultado 1 de 12 para “termo”" com "↑" e "↓" no topo do chat, navegando entre os resultados (L4).

## Testes

| Critério | O que o teste verifica | Onde |
|---|---|---|
| CA1 | resultados da mais recente à mais antiga, com o autor, a data, o `pinned` e o total | `group-message-search.service.spec.ts` · `tests/integration/group-message-search.spec.ts` · `GroupSearchPanel.spec.tsx` |
| CA3 | `context` traz a página ao redor; o chat rola e destaca | integração · `MessageList.spec.tsx` |
| CA4 | sem resultado: lista vazia e total 0; a tela mostra o aviso | integração · `GroupSearchPanel.spec.tsx` |
| CA5 | mensagem excluída fora dos resultados e `404` no contexto | integração |
| CA6 | `401` sem token, `403` para não membro | `group-message-search.service.spec.ts` · integração |
| CA7 | print em 1280 px igual ao frame `675-14484`; 375/768/1024 px sem quebra | revisão visual (`/cromocard-revisor`) |
| CA8 | filtro por autor e `400` com termo de 1 caractere | integração |
| CA9 | "pokemon" acha "Pokémon" | integração |
| CA10 | 25 antes e 25 depois em ordem cronológica, com os cursores (e sem cursor perto das pontas) | integração |

Cobertura de 90% nos arquivos alterados (ADR-060).

## Dependências e riscos

- Volume: o `LIKE '%termo%'` com `translate()` não usa índice; com o histórico grande, um índice (`pg_trgm` ou coluna
  normalizada) vira ADR.
- O `translate()` cobre os acentos do português (á à â ã ä é è ê ë í ì î ï ó ò ô õ ö ú ù û ü ç); outros alfabetos
  continuam diferenciando.

## Decisões técnicas

- O destaque fica no frontend, que já tem o termo; a API devolve a mensagem igual à do histórico.
- O contexto tem rota própria (L12), porque devolve dois cursores e não mistura com os parâmetros do histórico.
- Os acentos saem com `translate()` do PostgreSQL, sem a extensão `unaccent` e sem ADR (L11).
