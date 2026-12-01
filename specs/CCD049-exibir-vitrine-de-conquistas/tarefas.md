# Tarefas — CCD049 Exibir Vitrine de Conquistas

- **Plano:** [plano.md](plano.md) · **User story:** AB#1254
- Ordem de execução de cima para baixo. `[P]` = pode ser feita em paralelo com a anterior.
- Base: `origin/develop`. A T8 espera a página "Perfil" da CCD048 e a T9 a página pública da CCD080 entrarem no `develop`.
- A T11 entrou na revisão de 01/12/2026 (L1, ADR-091), com a Task AB#1606.

## Backend — `apps/cromocard-backend`, branch `feature/1254-exibir-vitrine-de-conquistas`

- [x] **T1** · Criar migrations de achievements e user_achievements com o seed das conquistas — R2, R4, R7, R12 · AB#1255
  - Pronto quando: as tabelas existem como no DBML e o seed tem as 5 conquistas na ordem de R12, com emoji e critério, 3 obtidas pela ana.colecionadora e pela elisa.raras (com a coleção privada), uma excluída e o bruno sem nenhuma.
- [x] **T2** · Criar repository e service das conquistas e do detalhe — R2, R4, R6, R8, R11, R12 · CA1, CA3, CA5, CA6, CA11, CA16 · AB#1256
  - Pronto quando: `achievements.service.spec.ts` cobre CA1, CA3, CA5, CA6, CA11 e CA16.
- [x] **T11** · Criar job diário de concessão das conquistas — R13 · CA12, CA13, CA15 · AB#1606
  - Pronto quando: `achievement-grants.service.spec.ts` cobre CA12 e CA13, `achievements.spec.ts` cobre CA15, e o job registra início, fim, duração e conquistas concedidas.
- [x] **T3** · Criar endpoints GET /users/me/achievements e /:achievementId — R1, R3, R6, R11 · CA1, CA3, CA7, CA11 · AB#1257
  - Pronto quando: as rotas aparecem no `/docs` e respondem `401` sem login.
- [x] **T4** · Criar rotas públicas /profiles/:userId/achievements — R5, R6, R9, R14, R15 · CA2, CA5, CA8 · AB#1258
  - Pronto quando: `achievements.spec.ts` cobre CA2, CA5, CA7 e CA8 sem login nas rotas públicas.

## Frontend — `apps/cromocard-frontend`, branch `feature/1254-exibir-vitrine-de-conquistas`

- [x] **T5** [P] · Criar types, labels, api e queries das conquistas — R3–R8, R11 · AB#1259
  - Pronto quando: o typecheck passa.
- [x] **T6** · Criar cartão e vitrine de conquistas — R3–R5, R7, R11, R14 · CA1, CA2, CA4, CA11, CA14, CA16 · AB#1260
  - Pronto quando: `AchievementShowcase.spec.tsx` cobre as obtidas, as apagadas, o contador, o vazio e o público sem a seção.
- [x] **T7** · Criar janela de detalhes da conquista com o aviso de indisponível — R6, R8 · CA3, CA5 · AB#1261
  - Pronto quando: `AchievementDetailDialog.spec.tsx` cobre "Obtida em", "Ainda não obtida" e o `404`.
- [ ] **T8** · Montar a seção Conquistas na página Perfil — R3, R11 · CA1, CA9, CA11 · AB#1262
  - Pronto quando: print em 1280 px igual à seção "🏅 Conquistas" do frame `1160-37708` e sem quebra em 375/768/1024 px.
- [ ] **T9** · Montar a seção Conquistas no perfil público — R5, R9, R14 · CA2, CA8, CA10, CA14 · AB#1263
  - Pronto quando: print em 1280 px igual à seção "Conquistas" do frame `1160-1396` e sem quebra em 375/768/1024 px.

## Fechamento — workspace

- [ ] **T10** · Atualizar os ponteiros `apps/*` e marcar a spec como `Implementada` · AB#1264
  - Pronto quando: os PRs dos apps estão mergeados em `develop` e o índice de `specs/README.md` foi atualizado.

## Cobertura

| Requisito | Tarefas |
|---|---|
| R1 | T3 |
| R2 | T1, T2 |
| R3 | T3, T5, T6, T8 |
| R4 | T1, T2, T5, T6 |
| R5 | T4, T5, T6, T9 |
| R6 | T2, T3, T4, T5, T7 |
| R7 | T1, T5, T6 |
| R8 | T2, T5, T7 |
| R9 | T4, T9 |
| R10 | T8, T9 |
| R11 | T2, T3, T5, T6, T8 |
| R12 | T1, T2 |
| R13 | T11 |
| R14 | T4, T6, T9 |
| R15 | T4 |
