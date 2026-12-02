# Tarefas — CCD048 Editar Dados do Perfil

- **Plano:** [plano.md](plano.md) · **User story:** AB#1242
- Ordem de execução de cima para baixo. `[P]` = pode ser feita em paralelo com a anterior.
- Refeitas em 30/11/2026 com a spec aprovada: os títulos de T3, T4 e T5 mudaram (foto com remover; endereços ampliam o
  `/me/addresses` da CCD072) e a T12 (CEP) é nova, sem Task no Azure ainda.

## Backend — `apps/cromocard-backend`, branch `feature/1242-editar-dados-do-perfil`

- [x] **T1** · Criar migration create_profiles_table e o seed do perfil e dos endereços — R3, R4, R9, R11 · AB#1243
  - Pronto quando: a tabela existe como no DBML e o seed tem a bio, a foto (só no banco local) e os dois endereços da Ana (L14).
  - Entrou antes da aprovação da spec (L13): backend #46, com os ajustes da revisão no backend #50 (squash `ae038cb` na `develop`).
- [x] **T2** · Ampliar GET e PATCH /users/me com @, celular e bio — R1, R3–R7, R18, R23 · CA1–CA3, CA12, CA20, CA25 · AB#1244
  - Pronto quando: `profile.service.spec.ts` e `users-profile.spec.ts` cobrem CA1–CA3, CA20, o `400` do @ em branco (CA25), o `401` e o `403` do `ADMIN`.
  - Integração verde em 01/12/2026 (PostgreSQL 17 local, sem Docker).
- [x] **T3** · Criar endpoints POST e DELETE /users/me/avatar — R9, R10, R19 · CA5, CA21 · AB#1245
  - Pronto quando: `users-profile.spec.ts` grava o JPG de 2 MB, recusa o GIF (`400`) e o de 6 MB (`413`) e o `DELETE` deixa `avatarUrl` nulo.
  - Integração verde em 01/12/2026 (PostgreSQL 17 local, sem Docker).
- [x] **T4** · Ampliar validator, erros, repository e service de endereços — R1, R11–R16, R21, R22 · CA6, CA8–CA11, CA23, CA24 · AB#1246
  - Pronto quando: `addresses.service.spec.ts` cobre o principal único em transação, a edição no lugar e a substituição do endereço usado em pedido, a remoção do secundário e o `422` do principal.
  - Integração verde em 01/12/2026 (PostgreSQL 17 local, sem Docker).
- [x] **T5** · Criar endpoints PATCH, make-primary e DELETE em /me/addresses — R1, R11–R16, R22 · CA6–CA12, CA23 · AB#1247
  - Pronto quando: as rotas aparecem no `/docs` e `tests/integration/marketplace/addresses.spec.ts` cobre CA6–CA12 e CA23.
  - Integração verde em 01/12/2026 (PostgreSQL 17 local, sem Docker).
- [x] **T12** · Criar ZipCodeProvider e endpoint GET /zip-codes/:zipCode — R20 · CA22 · AB#1602
  - Pronto quando: os `.spec.ts` do provider cobrem o ViaCEP, a reserva no BrasilAPI e os erros `404`/`503`, e `zip-codes.spec.ts` cobre o `200`, o `404` e o `503` com o driver `fake`.
  - Integração verde em 01/12/2026 (PostgreSQL 17 local, sem Docker).

## Frontend — `apps/cromocard-frontend`, branch `feature/1242-editar-dados-do-perfil`

- [x] **T6** [P] · Criar types, schemas, labels, api e queries do perfil e dos endereços — R3–R5, R7, R9, R11–R15, R18–R20, R23 · CA7 · AB#1248
  - Pronto quando: o typecheck passa e `users.schemas.spec.ts` cobre nome vazio, @ fora da regra e em branco, bio > 300 e endereço sem número.
- [x] **T7** · Criar cartão do usuário e formulário Informações pessoais — R3–R8, R18, R23 · CA1–CA4, CA13–CA15, CA20, CA25 · AB#1249
  - Pronto quando: `ProfileCard.spec.tsx` e `PersonalInfoForm.spec.tsx` cobrem CA1–CA4, CA20 e CA25; print em 1280 px igual aos frames `1160-37708`, `1160-38269` e `1160-38711` e sem quebra em 375/768/1024 px.
- [x] **T8** · Criar modal Alterar Foto do Perfil — R9, R10, R19 · CA5, CA16, CA21 · AB#1250
  - Pronto quando: `AvatarUploadDialog.spec.tsx` cobre o envio, o arquivo recusado e o "Remover Foto Atual"; print em 1280 px igual ao frame `1160-39158` e sem quebra em 375/768/1024 px.
- [x] **T9** · Criar lista e modais de endereços de entrega — R11–R16, R20 · CA6–CA11, CA13, CA17–CA19, CA22, CA23 · AB#1251
  - Pronto quando: `AddressList.spec.tsx`, `AddressCard.spec.tsx`, `AddressFormDialog.spec.tsx` e `RemoveAddressDialog.spec.tsx` cobrem CA6–CA11 e o "Buscar CEP" (CA22); print em 1280 px igual aos frames `1160-37708`, `1160-39672`, `1160-40220` e `1160-40789` e sem quebra em 375/768/1024 px.
- [x] **T10** · Refazer a página Perfil com o topo e as seções — R1, R2, R17 · CA12, CA13 · AB#1252
  - Pronto quando: `ProfilePage.spec.tsx` monta as seções com os estados de carregando e erro, a rota `/profile` fica no `RequireRole(['CUSTOMER', 'SELLER'])`; print em 1280 px igual ao frame `1160-37708` e sem quebra em 375/768/1024 px.

## Fechamento — workspace

- [ ] **T11** · Atualizar os ponteiros `apps/*` e marcar a spec como `Implementada` · AB#1253
  - Pronto quando: os PRs dos apps estão mergeados em `develop` e o índice de `specs/README.md` foi atualizado.

## Cobertura

| Requisito | Tarefas |
|---|---|
| R1 | T2, T3, T4, T5, T10 |
| R2 | T10 |
| R3 | T1, T2, T6, T7 |
| R4 | T1, T2, T6, T7 |
| R5 | T2, T6, T7 |
| R6 | T2, T7 |
| R7 | T2, T6, T7 |
| R8 | T7 |
| R9 | T1, T3, T6, T8 |
| R10 | T3, T8 |
| R11 | T1, T4, T5, T6, T9 |
| R12–R15 | T4, T5, T6, T9 |
| R16 | T4, T5, T9 |
| R17 | T7, T8, T9, T10 |
| R18 | T2, T6, T7 |
| R19 | T3, T6, T7, T8 |
| R20 | T12, T6, T9 |
| R21 | T4 |
| R22 | T4, T5, T9 |
| R23 | T2, T6, T7 |
