# Tarefas — CCD090 Denunciar Usuário

- **Plano:** [plano.md](plano.md) · **User story:** #349 `CCD090-Denunciar Usuario` (Tasks: AB# a criar)
- **Fechada sem código (L2, 30/11/2026):** a denúncia pela conversa foi feita pela CCD047 e a pelo perfil fica na CCD050. As tarefas T1–T9 não são mais necessárias; a T10 é o PR desta decisão.
- Ordem de execução de cima para baixo. `[P]` = pode ser feita em paralelo com a anterior.
- Depende da CCD080 (perfil público); o caminho pela conversa depende da CCD047 e do chat pessoal.

## Docs — workspace

- [x] ~~**T1** · Registrar ADR do endpoint único de denúncias — R5 · AB#1474~~ não é mais necessária (L2): coberta pela CCD047 ou pela CCD050
  - Pronto quando: `docs/ADR/` tem o ADR `Proposto` de `POST /api/v1/reports` com estratégia por `targetType`, citado no plano.

## Backend — `apps/cromocard-backend`, branch `feature/349-denunciar-usuario`

- [x] ~~**T2** · Criar validator e erros das denúncias — R3, R4, R7, R8 · CA3, CA4 · AB#1475~~ não é mais necessária (L2): coberta pela CCD047 ou pela CCD050
  - Pronto quando: `createReportBody` exige `reason` e, para `USER`, `description` (depende da L4), com `moderation.validator.spec.ts`.
- [x] ~~**T3** · Criar repository e estratégia de alvo USER — R5 · CA6 · AB#1476~~ não é mais necessária (L2): coberta pela CCD047 ou pela CCD050
  - Pronto quando: a estratégia `USER` confere o usuário não excluído e o repository grava e procura denúncia aberta.
- [x] ~~**T4** · Criar service de denúncia — R1, R5 · CA1, CA5, CA6 · AB#1477~~ não é mais necessária (L2): coberta pela CCD047 ou pela CCD050
  - Pronto quando: `moderation.service.spec.ts` cobre gravação `PENDING`, papel `SELLER` (depende da L3), `404`, `409` e `422` (depende da L9), com 90% de cobertura.
- [x] ~~**T5** · Criar endpoint POST /reports — R1, R5, R7, R8 · CA1, CA3–CA6 · AB#1478~~ não é mais necessária (L2): coberta pela CCD047 ou pela CCD050
  - Pronto quando: a rota aparece no `/docs` e `tests/integration/reports.spec.ts` responde `201`, `400`, `401`, `403` e `404` sem gravar nos erros.

## Frontend — `apps/cromocard-frontend`, branch `feature/349-denunciar-usuario`

- [x] ~~**T6** [P] · Criar tipos, api e mutation de denúncia — R3–R6 · AB#1479~~ não é mais necessária (L2): coberta pela CCD047 ou pela CCD050
  - Pronto quando: o typecheck passa e `moderation.api.spec.ts` cobre o envio.
- [x] ~~**T7** · Criar modal de denúncia — R3, R4, R6–R9 · CA2–CA4, CA9 · AB#1480~~ não é mais necessária (L2): coberta pela CCD047 ou pela CCD050
  - Pronto quando: `ReportDialog.spec.tsx` cobre envio, sem categoria, sem observação, cancelar e confirmação; print em 1280 px igual ao frame `1160-17495` e sem quebra em 375/768/1024 px.
- [x] ~~**T8** · Incluir "Denunciar perfil" no perfil público — R2, R9 · CA2, CA8 · AB#1481~~ não é mais necessária (L2): coberta pela CCD047 ou pela CCD050
  - Pronto quando: `PublicProfilePage.spec.tsx` mostra o botão para o vendedor logado e abre o modal; print em 1280 px igual ao frame `1160-1396` e sem quebra em 375/768/1024 px.
- [x] ~~**T9** · Ligar "Somente denunciar" do modal da conversa à denúncia — R2–R6, R9 · CA1, CA7 · AB#1482~~ não é mais necessária (L2): coberta pela CCD047 ou pela CCD050
  - Pronto quando: o teste do modal da conversa (CCD047) envia `targetType = USER` e mostra a confirmação; print em 1280 px igual ao frame `1160-34298` e sem quebra em 375/768/1024 px.

## Fechamento — workspace

- [x] **T10** · Atualizar os ponteiros `apps/*` e marcar a spec como `Implementada` · AB#1483
  - Pronto quando: os PRs dos apps estão mergeados em `develop` e o índice de `specs/README.md` foi atualizado.

## Cobertura

| Requisito | Tarefas |
|---|---|
| R1 | T4, T5 |
| R2 | T8, T9 |
| R3, R4 | T2, T6, T7, T9 |
| R5 | T1, T3, T4, T5, T9 |
| R6 | T6, T7, T9 |
| R7, R8 | T2, T5, T7 |
| R9 | T7, T8, T9 |
