# Plano — CCD049 Exibir Vitrine de Conquistas

Plano feito com a spec em Rascunho, a pedido do Daniel (22/11/2026), e revisto em 01/12/2026 com as decisões das lacunas
L1 a L9 (Gabriel). Continua sobre a spec em Rascunho até a aprovação do PO.

- **Spec:** [spec.md](spec.md), em `Rascunho`
- **Repositórios:** backend · frontend
- **Data:** 2026-11-22 · **Autor:** Daniel Andrade · **Revisão:** 2026-12-01, Gabriel Nascimento
- **Código lido:** branch `feature/1421-visualizar-dados-do-vendedor` dos dois apps (CCD080): `achievements` e
  `user_achievements` não estão no `schema.prisma`; o perfil público já existe em `GET /profiles/:userId`
  (`src/domains/users/public-profile/`) e na página `/usuarios/:id`

## Solução

O catálogo tem as cinco conquistas do seed (R12). Um job diário concede as que cada usuário atingiu (R13, ADR-091). A página
"Perfil" (CCD048) mostra a seção "🏅 Conquistas" com `GET /users/me/achievements`: as cinco, com as não obtidas apagadas e
o contador (R11). O perfil público mostra a seção "Conquistas" com `GET /profiles/:userId/achievements`, sem login, só
com as obtidas e escondida quando não há nenhuma (R5, R14). Selecionar uma conquista abre a janela de detalhes por
`GET /users/me/achievements/:achievementId` (próprio perfil) ou `GET /profiles/:userId/achievements/:achievementId`
(público), que respondem `404` quando a conquista deixou de existir (R8).

## Dependências

- **CCD048:** a página "Perfil" refeita, onde entra a seção.
- **CCD080 (EA-080-01):** a página pública `/usuarios/:id` (frame `1160-1396`), onde entra a seção pública, e a regra de
  perfil não encontrado (L10 da CCD080). Sem ela, a seção pública fica pronta como componente e entra quando a página existir.
- **ADR-091 (Proposto):** o job diário e o emoji em `icon_url`.

## Dados

| Tabela | Já no `schema.prisma`? | Migration | Observação | Requisitos |
|---|---|---|---|---|
| `achievements` | não | `create_achievements_table` | copiada do DBML (`name` único 90, `description` e `criteria` 255 obrigatórias, `icon_url` opcional) | R2, R4, R8, R12 |
| `user_achievements` | não | `create_user_achievements_table` | PK `(user_id, achievement_id)`; `created_at` = quando foi obtida | R2, R13 |

Seed (`database/seeds/achievements.seed.ts` + `data/achievements.json`): as 5 do Figma, na ordem de R12, com o emoji em
`icon_url` (🏁 🏆 🃏 👥 ⭐) e o critério em texto em `criteria`; Gabriel e tiago_trocas com 3 cada ("Primeiro álbum",
"Álbum completo", "100 cartas"), uma linha de `user_achievements` excluída (CA6) e um usuário sem conquistas (CA4, CA14).
A coleção de tiago_trocas fica privada (CA2).

## Regras

- **Obtidas:** `user_achievements.deleted_at` nulo e `achievements.deleted_at` nulo (R2).
- **Ordem:** a do seed, por `achievements.created_at` (R12). O seed grava as cinco em sequência.
- **Próprio perfil:** as cinco ativas, cada uma com `obtainedAt` (data ou `null`) (R11); o contador e o "Nenhuma conquista
  obtida" são calculados na tela a partir da lista (R7, R11).
- **Perfil público:** `users.id` existente, `users.deleted_at` nulo e `users.status = ACTIVE`; senão
  `404 PROFILE_NOT_FOUND` (R9). Só as obtidas (R5). Não olha `collections.is_public` (R15).
- **Detalhe:** nome, descrição, critério e `obtainedAt` (R6). Conquista excluída: `404 ACHIEVEMENT_NOT_FOUND` (R8). No
  público, conquista não obtida pelo usuário também responde `404 ACHIEVEMENT_NOT_FOUND`.
- **Concessão (job):** a service consulta, por critério, os usuários ativos que atingiram e ainda não têm a conquista, e
  grava com `createMany({ skipDuplicates: true })` (R13). Uma linha excluída (`deleted_at`) não é recriada nem
  reativada: a PK já existe, e a conquista retirada de um usuário continua retirada. Critérios no ADR-091, item 2.

## Contrato da API

Convenções do ADR-011.

```ts
Achievement = { id, name, description, iconUrl: string | null, obtainedAt: string | null }
AchievementDetail = Achievement & { criteria }
```

### `GET /api/v1/users/me/achievements` — R1–R4, R7, R11, R12

- **Acesso:** `authenticate`
- **Sucesso:** `200` `{ "data": Achievement[] }` (as cinco, na ordem de R12; `obtainedAt` nulo nas não obtidas; poucas
  linhas, sem paginação)
- **Erros:** `401 UNAUTHORIZED` (R1).

### `GET /api/v1/users/me/achievements/:achievementId` — R1, R6, R8

- **Acesso:** `authenticate`
- **Sucesso:** `200` `{ "data": AchievementDetail }` (com `obtainedAt` nulo quando ainda não obtida)
- **Erros:** `400 VALIDATION_ERROR` (`achievementId` não é UUID) · `401 UNAUTHORIZED` · `404 ACHIEVEMENT_NOT_FOUND`
  (conquista excluída) — R8.

### `GET /api/v1/profiles/:userId/achievements` — R1, R2, R4, R5, R9, R14, R15

- **Acesso:** público
- **Sucesso:** `200` `{ "data": Achievement[] }` (só as obtidas; lista vazia quando não há nenhuma, e a tela esconde a seção)
- **Erros:** `404 PROFILE_NOT_FOUND` (nome de usuário inexistente, conta excluída, suspensa ou bloqueada) — R9.

### `GET /api/v1/profiles/:userId/achievements/:achievementId` — R6, R8, R9

- **Acesso:** público
- **Sucesso:** `200` `{ "data": AchievementDetail }`
- **Erros:**

  | Status | `error` | Quando | Requisito |
  |---|---|---|---|
  | 400 | `VALIDATION_ERROR` | `achievementId` não é UUID | R6 |
  | 404 | `PROFILE_NOT_FOUND` | perfil inexistente, excluído, suspenso ou bloqueado | R9 |
  | 404 | `ACHIEVEMENT_NOT_FOUND` | conquista excluída ou não obtida | R8 |

## Backend — `apps/cromocard-backend`

Subpasta `src/domains/users/achievements/` e o módulo público `src/domains/users/public-profile/` (`/profiles`, da CCD080), no modelo de
`src/domains/users/`.

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `database/schema.prisma` + 2 migrations | modelos `Achievement` e `UserAchievement`, relação em `User` | R2 |
| `database/seeds/achievements.seed.ts` · `data/achievements.json` · `seeds/index.ts` | as 5 conquistas com emoji e critério, e as obtidas | R2, R4, R7, R12 |
| `achievements/achievements.{validator,errors,repository,service}.ts` + `achievements.service.spec.ts` | catálogo com `obtainedAt`, obtidas, detalhe, `AchievementNotFoundError` | R2, R4, R6, R8, R11, R12 |
| `achievements/achievements.criteria.ts` + `achievements.grant.spec.ts` | as cinco regras (nome → consulta) e `grantEarned()` | R13 |
| `src/infra/jobs/grant-achievements.job.ts` + registro dos jobs | agenda `grantEarned()` uma vez por dia, com o log do ADR-010 | R13 |
| `users.routes.ts` · `users.controller.ts` · `users.swagger.ts` | `GET /users/me/achievements` e `/:achievementId` | R1, R3, R6 |
| `public-profile/` (controller, routes, swagger, service e repository da CCD080) | as 2 rotas públicas de conquistas entram no módulo existente; o usuário ativo e o `ProfileNotFoundError` já vêm da CCD080 | R5, R6, R9, R14, R15 |
| `src/routes.ts` | sem mudança: o `public-profile` já está registrado | R5 |
| `tests/integration/achievements.spec.ts` | as 4 rotas e o job com Supertest e o banco de teste | R1, R2, R5, R8, R9, R13, R15 |

## Frontend — `apps/cromocard-frontend`

Subpasta `src/features/users/achievements/`, no modelo de `src/features/users/`.

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `achievements.types.ts` · `achievements.labels.ts` · `achievements.api.ts` · `achievements.queries.ts` | tipos, textos ("🏅 Conquistas", "Conquistas", "<n> de <total> • aparecem no seu perfil público", "Nenhuma conquista obtida", "Obtida em <data>", "Ainda não obtida", "Os detalhes desta conquista não podem ser exibidos.") e as 4 rotas | R3–R8, R11 |
| `components/AchievementCard/` | emoji, nome e descrição; variante apagada para a não obtida — frames `1160-37708` e `1160-1396` | R4, R11 |
| `components/AchievementShowcase/` | grade de cartões e, no próprio perfil, o contador ou "Nenhuma conquista obtida"; no público, não renderiza com a lista vazia | R3, R5, R7, R11, R14 |
| `components/AchievementDetailDialog/` | janela com nome, descrição, critério e "Obtida em"/"Ainda não obtida"; o aviso de indisponível no `404` | R6, R8 |
| `features/users/pages/ProfilePage/` (CCD048) | monta a seção com o próprio usuário | R3 |
| página pública da CCD080 | monta a seção com o `:id` da rota | R5, R9 |

## Testes

| Critério | O que o teste verifica | Onde |
|---|---|---|
| CA1 | 3 conquistas em destaque com emoji, nome e descrição no "Perfil" | `achievements.service.spec.ts` · `achievements.spec.ts` · `AchievementShowcase.spec.tsx` |
| CA2 | o perfil público de tiago_trocas, com a coleção privada, mostra só as 3 obtidas, sem contador e sem login | `achievements.spec.ts` · `AchievementShowcase.spec.tsx` |
| CA3 | a janela mostra o critério e "Obtida em"/"Ainda não obtida" | `achievements.spec.ts` · `AchievementDetailDialog.spec.tsx` |
| CA4 | sem conquistas, as cinco apagadas e "Nenhuma conquista obtida" | `AchievementShowcase.spec.tsx` |
| CA5 | conquista excluída: `404 ACHIEVEMENT_NOT_FOUND` e o aviso | `achievements.service.spec.ts` · `achievements.spec.ts` · `AchievementDetailDialog.spec.tsx` |
| CA6 | linha de `user_achievements` excluída: não obtida no próprio perfil, ausente no público | `achievements.service.spec.ts` · `achievements.spec.ts` |
| CA7 | `401` em `/users/me/achievements` sem login | `achievements.spec.ts` |
| CA8 | conta excluída, suspensa ou bloqueada: `404 PROFILE_NOT_FOUND` | `achievements.spec.ts` |
| CA9, CA10 | print em 1280 px igual às seções dos frames `1160-37708` e `1160-1396`, sem quebra em 375/768/1024 px | revisão visual (`/cromocard-revisor`) |
| CA11 | as cinco na ordem, duas apagadas e "3 de 5 • aparecem no seu perfil público" | `achievements.spec.ts` · `AchievementShowcase.spec.tsx` |
| CA12 | job rodado duas vezes grava uma linha; remover o álbum não retira a conquista | `achievements.grant.spec.ts` · `achievements.spec.ts` |
| CA13 | "Veterano", "100 cartas" e "Primeiro grupo" concedidas; usuário excluído não ganha | `achievements.grant.spec.ts` · `achievements.spec.ts` |
| CA14 | perfil público sem conquistas não mostra a seção | `AchievementShowcase.spec.tsx` |

## Dependências e riscos

- ADR-091 ainda `Proposto`: se o PO rejeitar o job, R13 e a T11 mudam antes do código.
- CA2, CA8, CA10 e CA14 no frontend dependem da página pública da CCD080; o backend fecha sem ela.
- O job lê tabelas de coleção e comunidade (`user_albums`, `collection_cards`, `group_members`) direto pelo repository de
  conquistas, só leitura (ADR-091, item 4).

## Decisões técnicas

- O módulo público `/profiles/:userId` é o `public-profile` da CCD080; as rotas de conquistas entram nele em vez de criar
  outro módulo.
- O detalhe é uma rota própria, e não só os dados da lista, para responder `404` quando a conquista foi excluída depois
  que a página abriu (R8, CA5).
- Concessão por job diário e emoji em `icon_url`: ADR-091.
