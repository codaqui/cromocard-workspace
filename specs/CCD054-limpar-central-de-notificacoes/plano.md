# Plano — CCD054 Limpar Central de Notificações

- **Spec:** [spec.md](spec.md), aprovada em 29/11/2026 (decisões L1–L7)
- **Repositórios:** backend (sai de `feature/1294-visualizar-notificacoes`, CCD053) · frontend (sai de
  `feature/1325-favoritar-carta`, CCD056, que já traz a CCD053 e a CCD072)
- **Data:** 2026-11-29 (refeito depois das decisões) · **Autor:** Daniel Andrade

## Solução

O domínio `notifications` da CCD053 ganha quatro ações, todas só nas notificações do usuário do token: marcar todas
como lidas (devolve os ids marcados), desfazer (volta a não lidas os ids recebidos), limpar a central e excluir uma
notificação, as duas últimas com soft delete (ADR-079). Na central, o botão "Marcar todas como lidas" ganha ação e o
aviso com "Desfazer"; "Limpar notificações" entra ao lado, com `ConfirmDialog`; o menu "⋮" ganha "Excluir notificação"; e
o grupo "HOJE" passa a mostrar só as não lidas.

## Dependências

- **CCD053** (backend #56, frontend #41): o domínio `notifications`, a central, o sino, o menu "⋮" e as contagens.
- **CCD056** (frontend #44): o cabeçalho e as abas da central com os "Itens Salvos".

## Dados

| Tabela | Já no `schema.prisma`? | Migration | Observação |
|---|---|---|---|
| `notifications` | sim | — | `is_read` (R8, R10) e `deleted_at` (R4, R11, ADR-079) |

## Regras

- **Escopo** (R1, L7): toda ação filtra `user_id` do token e `deleted_at` nulo; marcar todas e limpar valem para a central
  inteira, sem filtro.
- **Marcar todas** (R8): um `UPDATE … SET is_read = true WHERE user_id = … AND is_read = false AND deleted_at IS NULL
  RETURNING id`; a resposta traz os ids.
- **Desfazer** (R10): `is_read = false` só nos ids recebidos que são do usuário, estão lidos e não foram removidos; até 500
  ids por chamada. Com mais de 500 marcadas, o frontend manda o `mark-unread` em lotes de 500 (decisão do PO, Felipe
  Consulim, 30/11/2026, na revisão do Lucca em codaqui/cromocard-backend#61).
- **Limpar** (R4, R7): `updateMany` → `deleted_at = now()`; responde `204` sem corpo, também com a central vazia; "Sua central já está vazia." é decidido na tela, pela contagem.
- **Excluir uma** (R11): `updateMany` por `id` e `user_id`; nenhuma linha → `404 NOTIFICATION_NOT_FOUND`.
- **HOJE** (R12): só no frontend: o grupo "HOJE" omite as lidas; as contagens vêm da API como hoje.

## Contrato da API

Convenções do ADR-011, com a central em `/me/notifications` (CCD053) e o `DELETE` respondendo `204` sem corpo: decisão do PO na revisão de codaqui/cromocard-workspace#83. "Sua central já está vazia." (R7) é decidido na tela, pela contagem `counts.ALL`, sem chamar a API. Acesso: `authenticate` + `authorize('CUSTOMER', 'SELLER')` (CCD053, L1).

| Método e caminho | Corpo | Sucesso | Erros | Requisitos |
|---|---|---|---|---|
| `POST /api/v1/me/notifications/read-all` | — | `200` `{ data: { ids: string[] } }` | `401`, `403` | R1, R8 |
| `POST /api/v1/me/notifications/mark-unread` | `{ ids: string[] }` (1 a 500 UUIDs) | `200` `{ data: { updated: number } }` | `400 VALIDATION_ERROR`, `401`, `403` | R1, R10 |
| `DELETE /api/v1/me/notifications` | — | `204` | `401`, `403` | R1, R4, R7 |
| `DELETE /api/v1/me/notifications/:id` | — | `204` | `400`, `401`, `403`, `404 NOTIFICATION_NOT_FOUND` | R1, R11 |

## Backend — `apps/cromocard-backend`

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `notifications.repository.ts` | `markAllAsRead`, `markAsUnread`, `clearAll`, `remove` | R4, R8, R10, R11 |
| `notifications.service.ts` + `.spec.ts` | as quatro ações | R1, R4, R7, R8, R10, R11 |
| `notifications.validator.ts` · `.controller.ts` · `.routes.ts` · `.swagger.ts` | rotas, corpo de `mark-unread` e documentação | R1 |
| `tests/integration/notifications.spec.ts` | as quatro rotas, `401` e o isolamento entre usuários | R1 |

## Frontend — `apps/cromocard-frontend`

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `notifications.api.ts` · `.queries.ts` | as quatro chamadas e as mutations que recarregam a lista e as contagens | R4, R8, R10, R11 |
| `hooks/useNotificationActions.ts` | marcar todas com o aviso e o "Desfazer", limpar com a confirmação, excluir uma; avisos de sucesso e erro | R3, R5–R8, R10, R11 |
| `components/NotificationsHeader/` | "Marcar todas como lidas" com ação e o botão "Limpar notificações" | R2, R8, R9 |
| `components/NotificationMenu/` | "Excluir notificação" no "⋮" | R11, R9 |
| `components/NotificationList/` | grupo "HOJE" só com as não lidas | R12 |
| `pages/NotificationsPage/` | monta o `ConfirmDialog` e os avisos | R3, R5, R7, R9 |

## Testes

| Critério | O que o teste verifica | Onde |
|---|---|---|
| CA1, CA2, CA3 | limpar confirma, cancelar não chama a API, central vazia avisa sem chamar | service · integração · `NotificationsPage.spec.tsx` |
| CA4, CA10 | marcar todas devolve os ids, zera "Não Lidas", aviso com "Desfazer"; desfazer só nos ids | service · integração · `NotificationsPage.spec.tsx` |
| CA5 | `401` sem token; as de B não mudam | integração |
| CA6 | erro mantém a lista e mostra o aviso | `NotificationsPage.spec.tsx` |
| CA11 | excluir uma pelo "⋮", `404` na de outro usuário | service · integração · `NotificationMenu.spec.tsx` |
| CA12 | "HOJE" sem as lidas, "ANTERIORES" com todas | `NotificationList.spec.tsx` |
| CA13 | com filtro, a ação vale para a central inteira | integração · `NotificationsPage.spec.tsx` |
| CA7–CA9 | prints iguais aos frames `490-796`, `675-11716` e `675-12111` | validação no navegador (ADR-060, item 5) |

## Decisões técnicas

- ADR-079 (soft delete pelo dono).
- Marcar todas usa `UPDATE … RETURNING id` numa instrução só, para o "Desfazer" receber exatamente as que mudaram.
- O `read-all` devolve todos os ids, sem limite, e o `mark-unread` aceita até 500 por chamada: o "Desfazer" do frontend
  divide os ids em lotes de 500 (decisão do PO na revisão do Lucca em codaqui/cromocard-backend#61; as alternativas, limitar o "marcar todas" a 500 ou tirar o
  limite do `mark-unread`, foram descartadas).

## Desvios durante o código

- **"Marcar todas como lidas" virou componente próprio** (`components/MarkAllAsReadButton/`), com o aviso e o "Desfazer"
  dentro dele: o cabeçalho também aparece em "Meus Favoritos" (CCD056), e o botão passa a funcionar nas duas páginas.
  "Limpar notificações" (`components/ClearNotificationsButton/`) aparece só na central (`clearable`). Os hooks ficaram em
  `hooks/useCentralActions.ts` (`useMarkAllWithUndo`, `useClearCentral`, `useRemoveWithFeedback`), sem o
  `useNotificationActions` único previsto.
- **O `Toast` compartilhado ganhou a prop `action`** ("Desfazer" do `675-11716`), que entra no lugar do botão de fechar, com
  o ícone do tom e a borda neutra.
- **Os botões do topo ficaram mais estreitos** (até 152 px, contra cerca de 166 px no frame), para os três caberem ao lado
  do título numa linha só em 1280 px; no celular, quebram em duas linhas.
- **"Marcar todas como lidas" fica desabilitado sem não lidas** e "Limpar notificações" enquanto a central carrega.
- O teste CA22 da CCD053 foi ajustado à regra nova do grupo "HOJE" (R12).
