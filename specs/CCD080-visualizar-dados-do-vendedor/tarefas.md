# Tarefas — CCD080 Visualizar Dados do Vendedor

- **Plano:** [plano.md](plano.md) · **User story:** AB#1421
- Ordem de execução de cima para baixo. `[P]` = pode ser feita em paralelo com a anterior.
- Refeitas em 01/12/2026 para seguir o código atual (decisões L3, L7 e L12); os IDs e os `AB#` foram mantidos.

## Docs — workspace

- ~~**T1** · Acrescentar `profiles.state` ao DER~~ removida: a L3 manteve a cidade e a UF do endereço principal · AB#1422

## Backend — `apps/cromocard-backend`, branch `feature/1421-visualizar-dados-do-vendedor`

- ~~**T2** · Criar migration da tabela profiles~~ removida: `profiles` já existe no `schema.prisma` · AB#1423
- [x] **T3** · Incluir o vendedor no detalhe e na lista de anúncios da carta — R2, R3, R5 · CA1, CA2, CA3 · AB#1424
  - Atendida pelo código atual (CCD072 e CCD030): `seller` com `id`, `username` e a localização do endereço principal.
- [x] **T4** · Criar validator, erros e repository do perfil público — R7, R9 · AB#1425
  - Pronto quando: o repository só seleciona campos públicos, usa o `primaryAddressSelect`, conta os pedidos `COMPLETED` e os anúncios ativos pela mesma condição da listagem pública.
- [x] **T5** · Criar service do perfil público — R5, R7, R9 · CA4, CA5, CA6 · AB#1426
  - Pronto quando: `public-profile.service.spec.ts` cobre totais, selos, "desde", cliente sem selos, sem endereço e `PROFILE_NOT_FOUND` para inexistente, excluído, suspenso e bloqueado, com 90% de cobertura.
- [x] **T6** · Criar endpoint GET /profiles/:userId e o filtro sellerId em GET /listings — R1, R7, R8, R9 · CA4, CA5, CA6 · AB#1427
  - Pronto quando: as rotas aparecem no `/docs`; `tests/integration/marketplace/seller-public-profile.spec.ts` responde `200` sem token, `404` e `400`, sem `name`, `email`, `cpf` nem endereço; `public-listings.spec.ts` cobre o `sellerId` (ativo sim, pausado não).

## Frontend — `apps/cromocard-frontend`, branch `feature/1421-visualizar-dados-do-vendedor`

- [x] **T7** [P] · Criar tipos, api, queries e rótulos do perfil público — R7, R8 · AB#1428
  - Pronto quando: o typecheck passa e `public-profile.api.spec.ts` cobre o perfil e os anúncios por `sellerId`.
- [x] **T8** · Transformar o nome do vendedor em link para o perfil público — R6, R11 · CA4, CA8, CA9 · AB#1429
  - Pronto quando: `UserIdentity` aceita `href`, o cartão do vendedor usa `publicProfilePathFor`, e `UserIdentity.spec.tsx` e `ListingSellerCard.spec.tsx` cobrem o link; print em 1280 px igual aos frames `1112-5772` e `1112-6152`.
- [x] **T9** · Ligar o link do vendedor nas listas de anúncios da carta — R3, R6, R11 · CA2, CA8, CA10 · AB#1430
  - Pronto quando: `CardListingsList.spec.tsx` cobre o link de cada linha; print em 1280 px igual aos frames `1112-5772` e `1112-4615`.
- [x] **T10** · Criar a página do perfil público e as rotas /usuarios/:id e /usuarios/:id/denunciar — R1, R5, R7–R11 · CA4–CA7, CA11 · AB#1431
  - Pronto quando: `PublicProfilePage.spec.tsx` cobre totais, selos, "desde", lista "(n)", lista ausente sem anúncios, aviso de privacidade, carregando, erro e "Perfil não encontrado"; "⚑ Denunciar perfil" leva ao "Em construção"; print em 1280 px igual ao frame `1160-1396` (sem "Conquistas", L8) e sem quebra em 320 a 1920 px.

## Fechamento — workspace

- [ ] **T11** · Atualizar os ponteiros `apps/*` e marcar a spec como `Implementada` · AB#1432
  - Pronto quando: os PRs dos apps estão mergeados em `develop` e o índice de `specs/README.md` foi atualizado.

## Cobertura

| Requisito | Tarefas |
|---|---|
| R1 | T6, T10 |
| R2 | T3 (código atual), T8 |
| R3 | T3 (código atual), T9 |
| ~~R4~~ | removido (ADR-069) |
| R5 | T3 (código atual), T5, T10 |
| R6 | T8, T9, T10 |
| R7 | T4, T5, T6, T7, T10 |
| R8 | T6, T7, T10 |
| R9 | T4, T5, T6, T10 |
| R10 | T10 |
| R11 | T8, T9, T10 |
