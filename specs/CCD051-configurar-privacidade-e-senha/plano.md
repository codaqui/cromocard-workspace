# Plano — CCD051 Configurar Privacidade e Senha

- **Spec:** [spec.md](spec.md), `Aprovada` (Felipe Consulim, PO, em 01/12/2026)
- **Repositórios:** backend · frontend · workspace (DER, caso de uso e ADR)
- **Data:** 2026-11-22 · **Autor:** Daniel Andrade · **Revisado em 01/12/2026** com as decisões do PO (L1–L11)
- **Código lido:** `develop` dos dois apps em 01/12/2026. Já existem `passwordSchema` (regra do cadastro) em
  `auth.validator.ts`, o hash em `src/lib/password.ts`, `usersService.changePassword`, o redaction do logger
  (`LOG_REDACT_PATHS`, que já cobre a chave `password`), `revokeAllRefreshTokens`, as tabelas `profiles` e `collections`
  no `schema.prisma`, o domínio `collection` (`/collections/me/...`), o componente `Switch` e a página
  `/configuracoes` da CCD053 (`NotificationSettingsPage`, com o topo "MINHA CONTA" e "Configurações").

## Solução

A página `/configuracoes` (CCD053) ganha, entre o topo e "Canais de aviso", os blocos "Conta e segurança" e
"Privacidade" do frame `1160-41305`. A chave "Coleção pública" grava `collections.is_public` na hora (L1, L5) por
`PATCH /collections/me/privacy` e confirma com um aviso. "Alterar senha" abre o modal; `POST /auth/password/change`
confere a senha atual, valida a nova pela regra do cadastro, recusa a nova igual à atual (L10), grava só o hash e
revoga os outros refresh tokens (L6). A conta só Google mostra "Conta vinculada ao Google" no lugar do botão (L7). O
helper `isCollectionVisibleTo(ownerId, viewerId)` fica pronto para as consultas públicas (CCD012, CCD080) esconderem os
álbuns, as cartas e o link da coleção privada (L2).

## Dependências

- **CCD003/CCD004:** `passwordSchema`, `lib/password.ts`, o login e o medidor `PasswordStrength` do cadastro (L9).
- **CCD053:** a página `/configuracoes` e o topo dela; esta story só acrescenta os dois blocos.
- **Consultas públicas da coleção** (CCD012, CCD080): aplicam o helper desta story; até existirem, R5 fica coberto pelo
  teste do helper (o CA2 completo depende delas).

## Dados

| Tabela | Já no `schema.prisma`? | Migration | Observação | Requisitos |
|---|---|---|---|---|
| `collections` | sim | — | `is_public` (default `false`, do DBML) é a única coluna da privacidade (L1); `upsert` por `user_id` | R3–R5 |
| `profiles` | sim | `drop_profiles_portfolio_privacy` | sai `portfolio_privacy` e o enum `privacy`, que nada usava (L1, ADR-097) | R3 |
| `users` | sim | — | `password_hash` trocado; `null` = conta só Google (L7) | R7, R9 |
| `refresh_tokens` | sim | — | `revoked_at` dos outros tokens do usuário (L6) | R9 |

## Regras

- **Privacidade:** grava na hora em que a chave muda (L5); `upsert` de `collections` se a linha ainda não existir;
  erro na gravação devolve a chave ao valor anterior (R12).
- **Visibilidade (L2):** `isCollectionVisibleTo(ownerId, viewerId)` responde `true` para o dono ou quando
  `is_public`; sem linha em `collections` vale o default `false`. O perfil continua na busca: a busca não usa o helper.
- **Senha atual:** comparada com `password_hash`; errada responde `422 CURRENT_PASSWORD_INCORRECT` e nada muda (R7, R10).
- **Nova senha:** o `passwordSchema` do cadastro (8+, letra, número e símbolo) e `confirmPassword` igual (R8, R11).
  Igual à atual responde `422 NEW_PASSWORD_SAME_AS_CURRENT` (L10).
- **Conta só Google (L7):** sem `password_hash`, responde `422 PASSWORD_NOT_SET`; a tela nem mostra o botão, porque
  `GET /auth/password` diz `hasPassword: false`.
- **Sessões (L6):** a troca revoga os refresh tokens do usuário, menos o da sessão atual (cookie da requisição); sem
  e-mail no MVP.
- **Log:** `currentPassword`, `newPassword` e `confirmPassword` entram no `LOG_REDACT_PATHS`; nenhuma linha de log leva o
  hash (R13).
- **Papéis (L11):** `CUSTOMER` e `SELLER`.

## Contrato da API

### `GET /api/v1/collections/me/privacy` — R1, R3

- **Acesso:** `authenticate` + `authorize('CUSTOMER', 'SELLER')`
- **Sucesso:** `200` `{ "data": { "isPublic": false } }` (sem coleção: o default `false`)

### `PATCH /api/v1/collections/me/privacy` — R1, R3, R4, R12

- **Acesso:** `authenticate` + `authorize('CUSTOMER', 'SELLER')`
- **Entrada:** `{ "isPublic": true }`
- **Sucesso:** `200` `{ "data": { "isPublic": true } }`
- **Erros:** `400 VALIDATION_ERROR` (não booleano), `401`, `403` (admin).

### `GET /api/v1/auth/password` — R6 (L7)

- **Acesso:** `authenticate` + `authorize('CUSTOMER', 'SELLER')`
- **Sucesso:** `200` `{ "data": { "hasPassword": true } }`

### `POST /api/v1/auth/password/change` — R1, R6–R11, R13

- **Acesso:** `authenticate` + `authorize('CUSTOMER', 'SELLER')`
- **Entrada:** `{ "currentPassword": "string", "newPassword": "string", "confirmPassword": "string" }`
- **Sucesso:** `204`
- **Erros:**

  | Status | `error` | Quando | Requisito |
  |---|---|---|---|
  | 400 | `VALIDATION_ERROR` | nova senha fora da regra ou confirmação diferente (`details` por campo) | R8, R11 |
  | 401 | `UNAUTHORIZED` | sem token | R1 |
  | 422 | `CURRENT_PASSWORD_INCORRECT` | senha atual não confere | R7, R10 |
  | 422 | `NEW_PASSWORD_SAME_AS_CURRENT` | nova senha igual à atual (L10) | R8 |
  | 422 | `PASSWORD_NOT_SET` | conta só Google (L7) | R7 |

## Backend — `apps/cromocard-backend`

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `database/schema.prisma` · `database/migrations/<ts>_drop_profiles_portfolio_privacy/` | sai `portfolio_privacy` e o enum `privacy` | R3 |
| `src/domains/collection/collection-privacy.repository.ts` · `collection-privacy.service.ts` + `.spec.ts` | `findIsPublic`, `setIsPublic` (`upsert`), `isCollectionVisibleTo` exportado pelo `collection.module.ts` | R3–R5 |
| `src/domains/collection/collection.validator.ts` · `collection.controller.ts` · `collection.routes.ts` · `collection.swagger.ts` | `GET`/`PATCH /me/privacy` | R1, R4 |
| `src/domains/auth/auth.validator.ts` | `changePasswordSchema` com o `passwordSchema` e o `refine` da confirmação | R8, R11 |
| `src/domains/auth/auth.errors.ts` | `CurrentPasswordIncorrectError`, `SamePasswordError`, `PasswordNotSetError` | R7, R10 |
| `src/domains/auth/auth.repository.ts` | `revokeAllRefreshTokens` aceita o hash do token que fica | R9 (L6) |
| `src/domains/auth/auth.service.ts` + `auth.service.spec.ts` | `hasPassword`, `changePassword` | R7–R10 |
| `src/domains/auth/auth.controller.ts` · `auth.routes.ts` · `auth.swagger.ts` | `GET /password`, `POST /password/change` | R1, R6 |
| `src/config/logger.ts` | campos de senha no `LOG_REDACT_PATHS` | R13 |
| `tests/integration/auth-password-change.spec.ts` · `collection-privacy.spec.ts` | troca, login com a nova, sessões, privacidade, `401` | R1, R3–R5, R7–R11 |

## Frontend — `apps/cromocard-frontend`

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `features/collection/collection.{types,api,queries,labels}.ts` | `CollectionPrivacy`, `getPrivacy`, `updatePrivacy` | R3, R4 |
| `features/collection/components/PrivacySection/` | "Privacidade", "Quem pode ver sua coleção.", a chave "Coleção pública", o texto de ajuda e o aviso de salvo | R3, R4, R12 |
| `features/auth/auth.{schemas,api,queries,labels}.ts` | `changePasswordSchema` igual ao do backend, `getPasswordStatus`, `changePassword` | R6, R8, R9, R11 |
| `features/auth/hooks/useChangePasswordForm.ts` | formulário, erro da senha atual no campo | R10, R11 |
| `features/auth/components/ChangePasswordDialog/` | modal "Alterar senha" com o medidor do cadastro (L9), "Cancelar"/"✕" | R6, R8–R12 |
| `features/auth/components/AccountSecuritySection/` | "Conta e segurança", linha "Senha" com "Alterar senha" ou "Conta vinculada ao Google" (L7), toast "Senha alterada" | R6, R9 |
| `features/notifications/pages/NotificationSettingsPage/` | monta os dois blocos entre o topo e "Canais de aviso" | R2 |

- **Reaproveitados:** `Switch`, `Modal`, `Button`, `Toast`, `PasswordField`, `NewPasswordField`/`PasswordStrength`.
- **Fora (decidido):** "Mostrar a cidade no perfil público" (L3), "Alterar e-mail" (L4), "Alterada há 3 meses" (L8).

## Testes

| Critério | O que o teste verifica | Onde |
|---|---|---|
| CA1 | desligar a chave grava `is_public = false` e confirma | `collection-privacy.service.spec.ts` · `collection-privacy.spec.ts` · `PrivacySection.spec.tsx` |
| CA2 | `isCollectionVisibleTo` falso para outra pessoa na coleção privada | `collection-privacy.service.spec.ts` |
| CA3 | hash trocado, outras sessões revogadas, toast "Senha alterada", login só com a nova | `auth.service.spec.ts` · `auth-password-change.spec.ts` · `AccountSecuritySection.spec.tsx` |
| CA4 | senha atual errada: `422` e o rótulo em vermelho | `auth.service.spec.ts` · `auth-password-change.spec.ts` · `ChangePasswordDialog.spec.tsx` |
| CA5 | "abc12345" ou confirmação diferente: `400` e o aviso da regra | `auth.validator.spec.ts` · `auth-password-change.spec.ts` · `auth.schemas.spec.ts` |
| CA6 | "Cancelar" e "✕" não chamam a API | `ChangePasswordDialog.spec.tsx` |
| CA7 | `401` nas rotas sem login | `auth-password-change.spec.ts` · `collection-privacy.spec.ts` |
| CA8 | as chaves de senha entram no redaction | `logger.spec.ts` |
| CA9–CA12 | print em 1280 px igual aos frames, sem quebra em 375/768/1024 px | revisão visual (`/cromocard-revisor`) |

## Decisões técnicas

- A privacidade fica no domínio `collection` (a coluna é de `collections`), e não em `/users/me/privacy`.
- `GET /auth/password` diz se a conta tem senha sem expor o hash nem mudar o `GET /users/me`.
- A troca de senha fica no domínio `auth`, ao lado de `/password/forgot` e `/password/reset`.
- Os blocos entram na página da CCD053, que já é a `/configuracoes`; cada bloco mora na feature do seu domínio
  (`auth` e `collection`) e é exportado pelo `index.ts`.

## Desvios na implementação

- O backend #113 manteve `profiles.portfolio_privacy` e o enum `privacy`: a migration `drop_profiles_portfolio_privacy` saiu
  no commit `6f57596`, que se apoiou na CCD012 (L5) e na CCD020 (L7), de 30/11. A L1 do PO (01/12) pede uma coluna só, e o
  ADR-097 e os `.dbml` tiram a coluna. Até a migration voltar (ou o PO decidir manter a coluna, com outro ADR), o banco tem
  uma coluna que o DER não tem, e a T1 fica aberta.
