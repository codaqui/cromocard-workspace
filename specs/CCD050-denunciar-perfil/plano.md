# Plano — CCD050 Denunciar Perfil

Plano feito com a spec em Rascunho, a pedido do Daniel (22/11/2026): revisar depois que o PO decidir as lacunas.

- **Spec:** [spec.md](spec.md), em `Rascunho` (feito sobre a spec em Rascunho)
- **Repositórios:** backend · frontend
- **Data:** 2026-11-22 · **Autor:** Daniel Andrade
- **Código lido:** branch `feature/336-remove-tipo-categoria` dos dois apps (`Report` e o enum `ReportTargetType` com
  `PROFILE` já estão no `schema.prisma`; não há rota pública de perfil nem a página `/u/<usuário>`)

## Solução

No perfil público (CCD080), "⚑ Denunciar perfil" abre o modal "Denunciar @<usuário>". O usuário logado escolhe uma
categoria, escreve um detalhe opcional e envia; a API grava `reports` com `target_type = PROFILE`, `target_user_id` do dono
do perfil e `status = PENDING`, e a tela confirma. O visitante sem login que seleciona o link recebe o "Entre para
continuar" (proposta da L1).

## Dependências

- **CCD080:** o módulo público `src/domains/users/public-profile/` (`GET /profiles/:userId`, `ProfileNotFoundError`).
- **CCD080 (EA-080-01), também:** a página pública `/u/<usuário>` (frame `1160-1396`), onde entra o link.
- **CCD004:** login e `authenticate`; o "Entre para continuar" da busca (frame `1160-2457`) para o visitante (L1).

## Dados

| Tabela | Já no `schema.prisma`? | Migration | Observação | Requisitos |
|---|---|---|---|---|
| `reports` | sim | — | `reporter_id`, `target_user_id`, `target_type = PROFILE`, `reason` (90), `description` (500), `status = PENDING` | R6 |
| `users` | sim | — | o dono do perfil pelo `id`, com `deleted_at` nulo (qualquer `status`, L11) | R9 |

Seed: nenhum novo (o tiago_trocas do seed da CCD049 serve aos CAs).

## Regras

- **Motivo:** um dos quatro textos ("Perfil falso ou bot", "Tentativa de golpe", "Conteúdo ofensivo no perfil", "Outro
  motivo"), gravado como está em `reports.reason`; "Outro motivo" não exige detalhe (L5).
- **Detalhe:** opcional, até 500 caracteres (R4).
- **Alvo:** sempre `PROFILE` nesta página, mesmo se o dono for vendedor (L8).
- **A si mesmo:** `400 CANNOT_REPORT_SELF`, e o link não aparece para o dono (L2).
- **Repetida:** com uma denúncia `PENDING` do mesmo usuário contra o perfil, `409 REPORT_ALREADY_PENDING`, igual à denúncia pelo chat; o par denunciante e alvo é travado na transação para duas chamadas juntas não gravarem duas (L3).
- **Perfil suspenso ou bloqueado:** pode ser denunciado; só conta excluída ou inexistente responde `404` (L11).
- **Sigilo:** a resposta e nenhuma rota pública mostram o denunciante (L4).
- **Papéis:** `CUSTOMER` e `SELLER`; `ADMIN` recebe `403` (L9).

## Contrato da API

### `POST /api/v1/profiles/:userId/reports` — R1, R3–R6, R9, R11–R13

- **Acesso:** `authenticate` + `authorize('CUSTOMER', 'SELLER')`; `:userId` é o UUID do dono do perfil (o mesmo do `GET /profiles/:userId`)
- **Entrada:** `{ "reason": "Tentativa de golpe", "description": "string até 500" }`
- **Sucesso:** `201` `{ "data": { "id": "uuid", "status": "PENDING" } }`
- **Erros:**

  | Status | `error` | Quando | Requisito |
  |---|---|---|---|
  | 400 | `VALIDATION_ERROR` | sem `reason`, motivo fora da lista ou `description` > 500 | R4, R5 |
  | 400 | `CANNOT_REPORT_SELF` | o `:userId` é o do próprio usuário (L2) | R12 |
  | 401 | `UNAUTHORIZED` | sem token | R1 |
  | 403 | `FORBIDDEN` | `ADMIN` (L9) | R13 |
  | 404 | `PROFILE_NOT_FOUND` | perfil inexistente ou conta excluída | R9 |
  | 409 | `REPORT_ALREADY_PENDING` | já há denúncia `PENDING` do usuário contra o perfil (L3) | R11 |

## Backend — `apps/cromocard-backend`

No módulo `src/domains/users/profile-reports/`, ao lado do `public-profile/` da CCD080 (as duas montadas em `/profiles`).

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `profile-reports.validator.ts` | `profileReportSchema` (motivos da L5, `description` até 500) e `profileReportParamsSchema` (`userId` UUID) | R3–R5 |
| `profile-reports.errors.ts` | `CannotReportSelfError` e `ProfileReportAlreadyPendingError` | R11, R12 |
| `profile-reports.repository.ts` | `profileExists` (dono não excluído, qualquer `status`), `createReport` (`target_type = PROFILE`, `status` default); o lock e a consulta de pendente vêm de `src/shared/reports/pending-report.ts` | R6, R9, R11 |
| `profile-reports.service.ts` + `profile-reports.service.spec.ts` | `report`: a si mesmo, dono existente, lock, denúncia pendente, grava | R6, R9, R11, R12 |
| `profile-reports.controller.ts` · `profile-reports.routes.ts` · `profile-reports.swagger.ts` · `profile-reports.module.ts` | `POST /:userId/reports` com `authenticate` e `authorize('CUSTOMER', 'SELLER')` | R1, R13 |
| `src/shared/reports/pending-report.ts` (+ spec) | `lockReportPair`, `hasPendingReport` e `ReportAlreadyPendingError`, também usados pela denúncia do chat (CCD047) | R11 |
| `tests/integration/marketplace/profile-reports.spec.ts` | a rota com Supertest | R1, R4–R6, R9, R11–R13 |

## Frontend — `apps/cromocard-frontend`

Direto em `src/features/users/`, com o prefixo do recurso (`profile-report.*`), como o `public-profile.*` da CCD080.

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `profile-report.schemas.ts` · `profile-report.labels.ts` | motivos, schema (motivo obrigatório, 500) e textos do aviso, da confirmação e do 409 (L6) | R3–R5, R7, R11 |
| `profile-report.api.ts` · `profile-report.queries.ts` | `POST /profiles/:userId/reports` (`profileReportApi.create`, `useReportProfile`) | R6 |
| `hooks/useProfileReportForm.ts` | formulário, envio e a mensagem do `REPORT_ALREADY_PENDING` | R5, R11 |
| `hooks/useReportProfileAction.ts` | abre o diálogo ou o "Entre para continuar", esconde o link do dono e controla o aviso de enviado | R1, R2, R12 |
| `components/ReportProfileDialog/` | "Denunciar @<usuário>" (variante `outlined` do `Modal`), motivos de escolha única, "DETALHES (OPCIONAL)" (`TextField`), "Cancelar", "✕" e "Enviar denúncia" (botão de envio do `<form>`) — frame `1160-17495`; só o sigilo, sem o prazo (L4) | R3–R5, R8 |
| `components/ReportProfileAction/` | "⚑ Denunciar perfil", o diálogo, o "Entre para continuar" (L1), escondido para o dono (L2) e o `Toast` "Denúncia enviada" (L6) — frame `1160-1396` | R1, R2, R7, R12 |
| `pages/PublicProfilePage/` | monta o `ReportProfileAction` no lugar do link para a tela em construção | R2 |
| `routes/paths.ts` · `users.routes.ts` | removem `paths.profileReport`, `profileReportPathFor` e a rota "em construção" | R2 |
| `components/OverlayDialog/` · `components/FormField/` · `styles/tokens.css` | variante `outlined` do modal (largura, painel, borda e título do frame), variáveis `--field-label-*` e `--field-gap` do campo e os tokens do frame (`--color-dialog-surface`, `--color-dialog-border`, `--color-danger-solid`, `--color-field-border-blue`, `--size-dialog-outlined`, `--size-choice-row`, `--space-7`) | R10 |

- **Reaproveitados:** `Modal`, `TextField`, `Button`, `Toast`, `FormError`, `VisuallyHidden` e o diálogo "Entre para continuar" (`LoginRequiredDialog`).
- **Responsividade (L12):** campo de detalhes e botões com 38 px e 13 px, como o frame; até `48rem`, 40 px e 16 px.

## Testes

| Critério | O que o teste verifica | Onde |
|---|---|---|
| CA1 | `reports` com `PROFILE`, o dono e `PENDING`; a confirmação na tela | `profile-reports.service.spec.ts` · `profile-reports.spec.ts` · `ReportProfileDialog.spec.tsx` |
| CA2 | sem motivo: nada enviado, a tela pede o motivo; a API responde `400` | `profile-reports.spec.ts` · `ReportProfileDialog.spec.tsx` |
| CA3 | detalhe > 500: `400`, nada gravado | `profile-reports.spec.ts` |
| CA4 | "Cancelar" e "✕" não chamam a API | `ReportProfileDialog.spec.tsx` |
| CA5 | `401` sem login | `profile-reports.spec.ts` · `PublicProfilePage.spec.tsx` |
| CA6 | conta excluída: `404`; suspenso e bloqueado: `201` | `profile-reports.service.spec.ts` · `profile-reports.spec.ts` |
| CA9 | denúncia repetida com outra `PENDING`: `409`, uma só gravada | `profile-reports.service.spec.ts` · `pending-report.spec.ts` · `profile-reports.spec.ts` |
| CA10 | o próprio id: `400 CANNOT_REPORT_SELF`, nada gravado | `profile-reports.service.spec.ts` · `profile-reports.spec.ts` |
| CA11 | `ADMIN`: `403` | `profile-reports.spec.ts` |
| CA7, CA8 | print em 1280 px igual aos frames `1160-1396` e `1160-17495`, sem quebra em 375/768/1024 px | revisão visual (`/cromocard-revisor`) |

## Dependências e riscos

- A tela depende da página pública da CCD080; o backend fecha sem ela.
- L7: nenhuma fila do BackOffice mostra denúncia de perfil (a CCD062 só trata `GROUP_MESSAGE`); a denúncia fica gravada
  até alguém planejar a análise.
- L1, L4 e L6 seguem pendentes e podem mudar textos da tela.

## Decisões técnicas

- A rota fica no recurso do perfil (`/profiles/:userId/reports`), igual ao `GET /profiles/:userId` da CCD080: a página pública já recebe o id do dono.
- O lock do par denunciante e alvo, a consulta de denúncia `PENDING` e o erro `REPORT_ALREADY_PENDING` ficam em `src/shared/reports/pending-report.ts`, para a denúncia do chat e a do perfil não divergirem.

## Desvios do plano original

Decididos pelo PO na revisão do backend#101 (01/12/2026): a rota usa `:userId` em vez de `:username`; o módulo é `profile-reports/` em vez de `profiles/`; denúncia repetida pendente responde `409` em vez de criar outra (L3); suspenso e bloqueado podem ser denunciados (L11); a resposta não traz `createdAt`; e o `403` do `ADMIN` e o `409` entram na tabela de erros.
