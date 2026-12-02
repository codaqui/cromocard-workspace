# Tarefas — CCD051 Configurar Privacidade e Senha

- **Plano:** [plano.md](plano.md) · **User story:** AB#1273
- Ordem de execução de cima para baixo. `[P]` = pode ser feita em paralelo com a anterior.
- Revisadas em 01/12/2026 com as decisões do PO: a privacidade passou para `collections.is_public` (L1), o `Switch` já
  existia (T6 vira reaproveitamento) e a página `/configuracoes` já é a da CCD053 (T9 monta os blocos nela).

## Backend — `apps/cromocard-backend`, branch `feature/1273-configurar-privacidade-e-senha`

- [ ] **T1** · Criar service e endpoints GET/PATCH /collections/me/privacy com o helper de visibilidade e tirar `profiles.portfolio_privacy` — R1, R3–R5, R12 · CA1, CA2, CA7 · AB#1274
  - Pronto quando: `collection-privacy.service.spec.ts` cobre CA1 e CA2 e `collection-privacy.spec.ts` cobre CA1 e o `401`.
  - Aberta: o service, as rotas e os testes estão no backend #113, mas a migration `drop_profiles_portfolio_privacy` saiu dele
    (commit `6f57596`). A L1 e o ADR-097 pedem a coluna fora; a T1 fecha quando a migration voltar ou o PO decidir manter a coluna.
- [x] **T2** · Criar validator e erros da troca de senha — R7, R8, R10, R11 · CA5 · AB#1275
  - Pronto quando: `auth.validator.spec.ts` recusa "abc12345" e a confirmação diferente.
- [x] **T3** · Criar service de troca de senha (L6, L7, L10) — R7–R10 · CA3, CA4 · AB#1276
  - Pronto quando: `auth.service.spec.ts` cobre CA3, CA4, a nova igual à atual, a conta só Google e a revogação das outras sessões.
- [x] **T4** · Criar endpoints GET /auth/password e POST /auth/password/change e o redaction das senhas no log — R1, R6, R13 · CA3–CA5, CA7, CA8 · AB#1277
  - Pronto quando: as rotas aparecem no `/docs`, `auth-password-change.spec.ts` cobre CA3–CA5 e CA7 e `logger.spec.ts` cobre o CA8.

## Frontend — `apps/cromocard-frontend`, branch `feature/1273-configurar-privacidade-e-senha`

- [x] **T5** [P] · Criar types, schemas, labels, api e queries de privacidade e senha — R3, R4, R6, R8, R9, R11 · AB#1278
  - Pronto quando: o typecheck passa e `auth.schemas.spec.ts` cobre a regra da nova senha e a confirmação.
- [x] **T6** · Reaproveitar o componente Switch (já existia, da CCD053) — R3 · AB#1279
  - Pronto quando: a chave "Coleção pública" usa o `Switch` com `role="switch"`.
- [x] **T7** · Criar bloco Privacidade com a chave Coleção pública — R3, R4, R12 · CA1 · AB#1280
  - Pronto quando: `PrivacySection.spec.tsx` cobre gravar, confirmar e voltar ao valor anterior no erro; print em 1280 px igual ao bloco "Privacidade" do frame `1160-41305` e sem quebra em 375/768/1024 px.
  - Pendente: o frontend #89 diz que o Figma não foi comparado e a responsividade não foi medida (CA9).
- [x] **T8** · Criar modal Alterar senha com o medidor do cadastro — R6, R8–R12 · CA3–CA6, CA10–CA12 · AB#1281
  - Pronto quando: `ChangePasswordDialog.spec.tsx` cobre CA4–CA6 e `AccountSecuritySection.spec.tsx` cobre CA3 e a conta Google; print em 1280 px igual aos frames `1160-41859`, `1160-42338` e `1160-42817` e sem quebra em 375/768/1024 px.
  - Pendente: o print ainda não foi comparado com os frames (CA10–CA12, frontend #89).
- [x] **T9** · Montar Conta e segurança e Privacidade na página /configuracoes — R1, R2, R6 · CA9 · AB#1282
  - Pronto quando: `NotificationSettingsPage.spec.tsx` encontra os dois blocos; print em 1280 px igual ao frame `1160-41305` e sem quebra em 375/768/1024 px.
  - Pendente: o print ainda não foi comparado com o frame (CA9, frontend #89).

## Fechamento — workspace

- [ ] **T10** · Atualizar os ponteiros `apps/*` e marcar a spec como `Implementada` · AB#1283
  - Pronto quando: os PRs dos apps estão mergeados em `develop` e o índice de `specs/README.md` foi atualizado.

## Cobertura

| Requisito | Tarefas |
|---|---|
| R1 | T1, T4, T9 |
| R2 | T9 |
| R3 | T1, T5, T6, T7 |
| R4 | T1, T5, T7 |
| R5 | T1 |
| R6 | T4, T5, T8, T9 |
| R7 | T2, T3 |
| R8 | T2, T3, T5, T8 |
| R9 | T3, T5, T8 |
| R10 | T2, T3, T8 |
| R11 | T2, T5, T8 |
| R12 | T1, T7, T8 |
| R13 | T4 |
| R14 | T7, T8, T9 |
