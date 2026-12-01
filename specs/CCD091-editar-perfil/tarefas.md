# Tarefas — CCD091 Editar Perfil (do vendedor)

- **Plano:** [plano.md](plano.md) · **User story:** AB#350
- Ordem de execução de cima para baixo. `[P]` = pode ser feita em paralelo com a anterior.
- Tasks no Azure criadas em 22/11/2026 (Sprint 08), atribuídas a quem o plano final indica.

## Backend — `apps/cromocard-backend`, branch `feature/350-editar-perfil-vendedor`

- [x] **T1** · Criar o perfil da loja do vendedor no seed — R2 · AB#1484
  - Pronto quando: um vendedor credenciado do seed tem bio e logo (`profiles` já existe, sem migration).
- [x] **T2** · Criar service do perfil da loja — R2, R3, R5, R7 · CA1, CA4 · AB#1485
  - Pronto quando: `seller-profile.service.spec.ts` cobre gravar numa transação, vendedor sem credenciamento (`422`) e os limites da L7.
- [x] **T3** · Criar endpoints GET e PATCH /me/seller-profile e a pasta avatars do upload — R1, R5 · CA3, CA6 · AB#1486
  - Pronto quando: as rotas aparecem no `/docs`, estão em `src/routes.ts` e o upload aceita `avatars`.
- [x] **T4** · Criar testes de integração do perfil da loja — R1–R7 · CA1, CA3, CA4, CA6 · AB#1487
  - Pronto quando: `tests/integration/users/seller-profile.spec.ts` passa, com 90% de cobertura nos arquivos alterados.

## Frontend — `apps/cromocard-frontend`, branch `feature/350-editar-perfil-vendedor`

- [x] **T5** [P] · Criar tipos, schema, api e queries do perfil da loja — R3, R7 · CA4 · AB#1488
  - Pronto quando: `seller-profile.schemas.spec.ts` passa e o typecheck passa.
- [x] **T6** · Criar modal Editar Perfil do Vendedor — R2, R3, R5–R7 · CA1, CA3–CA5, CA7, CA8 · AB#1489
  - Pronto quando: `EditSellerProfileModal.spec.tsx` cobre CA1, CA3–CA5 e CA7; print em 1280 px igual ao frame `675-4627` e sem
    quebra em 375/768/1024 px.
- [x] **T7** · Ligar Editar perfil da loja na Visão geral do vendedor — R2 · CA1 · AB#1490
  - Pronto quando: o botão abre o modal e, salvo, aparece "Perfil da loja atualizado".

## Fechamento — workspace

- [ ] **T8** · Atualizar os ponteiros `apps/*` e marcar a spec como `Implementada` · AB#1491
  - Pronto quando: os PRs dos apps estão mergeados em `develop` e o índice de `specs/README.md` foi atualizado.

## Cobertura

| Requisito | Tarefas |
|---|---|
| R1 | T3, T4 |
| R2 | T1, T2, T6, T7 |
| R3 | T2, T4, T5, T6 |
| ~~R4~~ | removido (L1) |
| R5 | T2, T3, T4, T6 |
| R6 | T6 |
| R7 | T2, T4, T5, T6 |
