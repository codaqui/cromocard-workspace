# Plano — CCD052 Exclusão da Conta

- **Spec:** [spec.md](spec.md), `Aprovada` (PO, 01/12/2026)
- **Repositórios:** backend · frontend
- **Data:** 2026-11-22, revisado em 2026-12-01 com as decisões do PO · **Autor:** Daniel Andrade (revisão: Gabriel Nascimento)
- **Código lido:** `develop` dos dois apps em 01/12/2026. Já existem `DELETE /users/me` (soft delete sem confirmação e sem
  revogar sessões), `authService.revokeAllSessions`, o login que responde `403 ACCOUNT_DELETED` (CCD004) e, no frontend,
  `DeleteAccountSection` na `ProfilePage` e o `LoginPanel`. Não existem `POST /auth/restore`, a página de Configurações
  (CCD051) nem o `CURRENT_PASSWORD_INCORRECT`.

## Solução

O bloco "Excluir conta" abre o modal "Excluir sua conta?". "Confirmar Exclusão da Conta" só libera com a confirmação de
segurança (senha atual; na conta Google, "EXCLUIR") e a caixa "Entendi o que acontece com a minha conta.". O
`DELETE /users/me` confere a confirmação e os bloqueios (pedido em andamento, único admin de grupo), e numa transação
preenche `users.deleted_at`, encerra os anúncios e grava o `audit_logs`; depois revoga todas as sessões. O frontend limpa a
sessão e vai para o login com um aviso. No login de conta excluída, "Reativar conta" chama `POST /auth/restore` com as
mesmas credenciais (ou o mesmo token do Google), que limpa o `deleted_at` e já devolve a sessão.

## Dependências

- **CCD051** (Configurações e `CURRENT_PASSWORD_INCORRECT`): ainda não está em `develop`. O bloco fica na `ProfilePage`
  até a CCD051 entrar; quem mesclar por último move o `<DeleteAccountSection />` para a página de Configurações. O erro
  `CURRENT_PASSWORD_INCORRECT` é criado aqui no domínio `users` (a CCD051 reaproveita).
- **CCD004:** o login, o `403 ACCOUNT_DELETED` e o `LoginPanel` (frame `1160-561`).
- **CCD049** (perfil público `/profiles/:username`): ainda não está em `develop`. As consultas públicas que existem
  (anúncios, detalhe do anúncio e vendedores) já filtram o dono excluído; a T3 cobre isso com testes.

## Dados

Nenhuma migration.

| Tabela | Colunas | Uso | Requisitos |
|---|---|---|---|
| `users` | `deleted_at`, `password_hash`, `role` | excluir e reativar; confirmação por senha ou "EXCLUIR" (sem `password_hash`) | R4, R5, R10 |
| `refresh_tokens` | `revoked_at` | todas revogadas na exclusão | R5 |
| `orders` | `buyer_id`, `seller_id`, `status` | bloqueio com `PAID`, `SHIPPED` ou `DELIVERED` (L4, L9) | — |
| `group_members` | `role`, `user_id` | bloqueio de único admin com outros membros (L4, L10) | — |
| `listings` | `status` | `ACTIVE` e `PAUSED` viram `CLOSED` (L4, L11) | R6 |
| `audit_logs` | `action = USER_SELF_DELETED` | registro da exclusão (L8, L13) | — |

## Regras

- **Confirmação** (L2): conta com senha confirma com `password`; conta sem senha (Google) com `confirmation = "EXCLUIR"`.
  Sem a confirmação certa: `400 CONFIRMATION_REQUIRED`; senha errada: `422 CURRENT_PASSWORD_INCORRECT` (R7).
- **Bloqueios** (L4): pedido em andamento → `422 ORDERS_IN_PROGRESS`; único admin de grupo com outros membros →
  `422 SOLE_GROUP_ADMIN` (com os nomes dos grupos na mensagem).
- **Excluir:** numa transação, `users.deleted_at = now()`, anúncios encerrados e `audit_logs`; depois
  `authService.revokeAllSessions` (o mesmo caminho da exclusão pelo admin).
- **Mensagens** (L4): o autor excluído aparece como "Usuário excluído" (sem `username`) nas mensagens do chat; as conversas
  com o contato excluído já somem da lista (comportamento atual). O chat de grupo ainda não existe; quando existir, segue a
  mesma regra.
- **Stripe** (L4): nada muda.
- **Papéis** (L6): `CUSTOMER` e `SELLER`; `ADMIN` recebe `403`.
- **Reativar** (L7, L12): `POST /auth/restore` com o corpo do login ou do Google. Confere as credenciais, exige conta
  excluída, aplica as mesmas checagens do login (suspensa, e-mail não confirmado), limpa `deleted_at` e responde como o login.

## Contrato da API

### `DELETE /api/v1/users/me` (já existe, muda) — R1, R4, R5, R7

- **Acesso:** `authenticate` + `authorize('CUSTOMER', 'SELLER')`
- **Entrada:** `{ "password": "string" }` ou `{ "confirmation": "EXCLUIR" }`
- **Sucesso:** `204`
- **Erros:**

  | Status | `error` | Quando | Requisito |
  |---|---|---|---|
  | 400 | `CONFIRMATION_REQUIRED` | sem a confirmação que a conta pede, ou texto diferente de "EXCLUIR" | R7 |
  | 401 | `UNAUTHORIZED` | sem token | R1 |
  | 403 | `FORBIDDEN` | `ADMIN` | R1 |
  | 422 | `CURRENT_PASSWORD_INCORRECT` | senha não confere | R7 |
  | 422 | `ORDERS_IN_PROGRESS` | pedido `PAID`, `SHIPPED` ou `DELIVERED` como comprador ou vendedor | — |
  | 422 | `SOLE_GROUP_ADMIN` | único admin de grupo com outros membros | — |

### `POST /api/v1/auth/restore` — R9, R10

- **Acesso:** público, com o `rateLimitRequests(loginLimit)` do login
- **Entrada:** `{ "login": "string", "password": "string", "rememberMe": false }` ou `{ "idToken": "string", "rememberMe": false }`
- **Sucesso:** `200` com o mesmo corpo e o mesmo cookie de refresh do `POST /auth/login`
- **Erros:**

  | Status | `error` | Quando | Requisito |
  |---|---|---|---|
  | 400 | `VALIDATION_ERROR` | corpo inválido | R10 |
  | 401 | `INVALID_CREDENTIALS` / `INVALID_GOOGLE_TOKEN` | credenciais não conferem | R10 |
  | 403 | `ACCOUNT_SUSPENDED` / `EMAIL_NOT_VERIFIED` | as mesmas checagens do login | R10 |
  | 409 | `ACCOUNT_NOT_DELETED` | a conta não está excluída | R10 |

## Backend — `apps/cromocard-backend`

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `src/domains/users/users.validator.ts` | `deleteMeSchema` | R4, R7 |
| `src/domains/users/users.errors.ts` | `ConfirmationRequiredError`, `CurrentPasswordIncorrectError`, `OrdersInProgressError`, `SoleGroupAdminError` | R7 |
| `src/domains/users/account-deletion.repository.ts` | conta, bloqueios, soft delete com anúncios encerrados | R5, R6 |
| `src/domains/users/account-deletion.service.ts` + `.spec.ts` | confirmação, bloqueios, transação, auditoria e sessões | R4, R5, R7 |
| `src/domains/users/users.controller.ts` · `users.routes.ts` · `users.module.ts` · `users.swagger.ts` | `DELETE /me` com o corpo e o `authorize` | R1 |
| `src/domains/users/users.repository.ts` · `users.service.ts` | `restore` (limpa `deleted_at`) | R10 |
| `src/domains/admin/audit-logs/audit-logs.validator.ts` | ação `USER_SELF_DELETED` | — |
| `src/domains/chat/chat.repository.ts` | autor excluído vira "Usuário excluído" | — |
| `src/domains/auth/auth.validator.ts` · `auth.errors.ts` · `auth.service.ts` + spec · `auth.controller.ts` · `auth.routes.ts` · `auth.swagger.ts` | `POST /restore` | R9, R10 |
| `tests/integration/account-deletion.spec.ts` | exclusão, bloqueios, refresh recusado, anúncios e vendedor fora das consultas públicas, restore | R1, R5–R7, R10 |

## Frontend — `apps/cromocard-frontend`

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `features/users/users.types.ts` · `users.labels.ts` · `users.api.ts` · `users.queries.ts` | `DeleteMeInput`, textos do bloco e do modal, `deleteMe` com o corpo | R3–R5, R7 |
| `features/users/components/DeleteAccountSection/` | o bloco com o texto da R2 e "Excluir minha conta", que abre o modal | R2 |
| `features/users/components/DeleteAccountDialog/` | modal: consequências, campo da confirmação (senha ou "EXCLUIR"), caixa "Entendi…", botão desabilitado, "Cancelar"/"✕", erros | R3, R4, R7, R8 |
| `features/auth/auth.api.ts` · `auth.queries.ts` · `auth.types.ts` | `restore` | R10 |
| `features/auth/components/LoginPanel/` | no `ACCOUNT_DELETED`, "Esta conta foi excluída. Quer voltar? Reativar conta." que reativa e entra; aviso depois da exclusão | R9, R10 |

## Testes

| Critério | O que o teste verifica | Onde |
|---|---|---|
| CA1 | `deleted_at`, refresh tokens revogados, auditoria, sessão encerrada | `account-deletion.service.spec.ts` · `account-deletion.spec.ts` · `DeleteAccountDialog.spec.tsx` |
| CA2 | botão desabilitado sem a confirmação e a caixa | `DeleteAccountDialog.spec.tsx` |
| CA3 | senha errada (`422`) ou texto diferente de "EXCLUIR" (`400`) | `account-deletion.service.spec.ts` · `DeleteAccountDialog.spec.tsx` |
| CA4 | "Cancelar" e "✕" não chamam a API | `DeleteAccountDialog.spec.tsx` |
| CA5 | anúncios e vendedor excluído fora das consultas públicas | `account-deletion.spec.ts` |
| CA6 | "Reativar conta" e o `restore` | `auth.service.spec.ts` · `account-deletion.spec.ts` · `LoginPanel.spec.tsx` |
| CA7 | `401` sem login | `account-deletion.spec.ts` |
| CA8 | refresh anterior recusado | `account-deletion.spec.ts` |
| CA9–CA11 | prints iguais aos frames | revisão visual (`/cromocard-revisor`) |

## Decisões técnicas

- A exclusão continua no `DELETE /users/me` (com corpo, como o `DELETE /users/:id` do admin).
- A regra fica num `AccountDeletionService` próprio, para não inchar o `UsersService`.
- O `restore` responde como o login, para a pessoa já entrar (L7).
