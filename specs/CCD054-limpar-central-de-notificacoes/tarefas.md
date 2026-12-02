# Tarefas — CCD054 Limpar Central de Notificações

- **Plano:** [plano.md](plano.md) · **User story:** AB#1308
- Ordem de execução de cima para baixo. `[P]` = pode ser feita em paralelo com a anterior.
- O backend sai da branch da CCD053 e o frontend da branch da CCD056 (decisão de 29/11/2026).

## Backend — `apps/cromocard-backend`, branch `feature/1308-limpar-central-de-notificacoes`

- [x] **T1** · Criar service de marcar todas, desfazer, limpar e excluir — R1, R4, R7, R8, R10, R11 · CA1, CA3–CA5, CA10, CA11, CA13 · AB#1309
  - Pronto quando: `notifications.service.spec.ts` cobre as quatro ações, a central vazia e que as de outro usuário não mudam.
- [x] **T2** · Criar os endpoints read-all, mark-unread, DELETE /me/notifications e DELETE /me/notifications/:id — R1, R4, R8, R10, R11 · CA1, CA4, CA5, CA10, CA11, CA13 · AB#1310
  - Pronto quando: as rotas aparecem no `/docs` e `tests/integration/notifications.spec.ts` cobre sucesso, `401`, `404` e o isolamento.

## Frontend — `apps/cromocard-frontend`, branch `feature/1308-limpar-central-de-notificacoes`

- [x] **T3** [P] · Criar as chamadas e mutations de marcar todas, desfazer, limpar e excluir — R4, R8, R10, R11 · AB#1311
  - Pronto quando: `notifications.api.spec.ts` cobre as quatro chamadas.
- [x] **T4** · Ligar Marcar todas como lidas com o aviso, o Desfazer e o grupo HOJE só com não lidas — R8–R10, R12 · CA4, CA6, CA7, CA8, CA10, CA12 · AB#1312
  - Pronto quando: os testes da página e da lista cobrem sucesso, desfazer e erro; prints iguais a `490-796` e `675-11716`.
- [x] **T5** · Criar Limpar notificações com confirmação — R2, R3, R5–R7, R9 · CA1–CA3, CA6, CA13 · AB#1313
  - Pronto quando: os testes cobrem confirmar, cancelar, central vazia e erro; sem quebra em 320–1920 px.
- [x] **T6** · Criar Excluir notificação no menu ⋮ — R11, R9 · CA6, CA9, CA11 · AB#1308
  - Pronto quando: `NotificationMenu.spec.tsx` e a página cobrem excluir e erro; print do menu igual a `675-12111`, fora a barra de seleção.

## Fechamento — workspace

- [x] **T7** · Atualizar os ponteiros `apps/*` e marcar a spec como `Implementada` · AB#1314
  - **Feita em 30/11/2026:** codaqui/cromocard-backend#61 (`ba10a2d`) e codaqui/cromocard-frontend#46 (`4421c8a`), mergeados no `develop` em 29 e 30/11/2026.
  - Pronto quando: os PRs dos apps estão mergeados em `develop` e o índice de `specs/README.md` foi atualizado.

## Cobertura

| Requisito | Tarefas |
|---|---|
| R1 | T1, T2 |
| R2, R3, R5–R7 | T5 |
| R4 | T1, T2, T3, T5 |
| R8, R10 | T1–T4 |
| R9 | T4–T6 |
| R11 | T1–T3, T6 |
| R12 | T4 |
