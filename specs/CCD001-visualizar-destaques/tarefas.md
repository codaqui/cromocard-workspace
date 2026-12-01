# Tarefas — CCD001 Visualizar Destaques

- **Plano:** [plano.md](plano.md) · **User story:** AB#88
- Ordem de execução de cima para baixo. `[P]` = pode ser feita em paralelo com a anterior.
- Tasks no Azure criadas em 22/11/2026 (Sprint 08), atribuídas a quem o plano final indica.
- Fatia da demo (L12–L14, 30/11/2026): o backend sai de `origin/develop` e entrega o `GET /listings` mínimo (T12); o frontend sai da branch do PR codaqui/cromocard-frontend#42. Os chips de categoria (parte do T8) ficam ⏳ CCD078.

## Backend — `apps/cromocard-backend`, branch `feature/88-visualizar-destaques`

- [x] **T1** · Criar migration de orders e o seed de vendas — R4, R5 · CA1, CA3 · AB#938
  - Pronto quando: o seed tem vendas nos últimos 30 dias e uma de 40 dias. `orders` já existe no `develop` (CCD097): nenhuma migration nova.
- [x] **T2** · Criar consulta e service das cartas mais procuradas — R4, R5, R11, R18 · CA1, CA3, CA9, CA15 · AB#939
  - Pronto quando: `listings.service.spec.ts` cobre top 4, ordem, `fromPrice`, os 30 dias e a lista vazia.
- [x] **T3** · Criar endpoint GET /listings/most-wanted — R1 · CA2, CA3, CA9 · AB#940
  - Pronto quando: a rota aparece no `/docs` e `tests/integration/listings-most-wanted.spec.ts` responde `200` sem token.

- [x] **T12** · Criar `GET /listings` mínimo (só `sort=-createdAt`, `page`, `pageSize`) no contrato da CCD078 — R1, R6, R12 · CA1, CA2, CA10 · AB#88
  - Pronto quando: a rota pública devolve os anúncios ativos (`available_quantity > 0`, vendedor `ACTIVE`, carta `ACTIVE`) do mais novo ao mais antigo, com `meta`, coberta por service e integração (L12).

- ~~**T11**~~ removida: `GET /categories/default` é da CCD078 (decisão do PO em 29/11/2026, na revisão de codaqui/cromocard-workspace#80). A Task AB#1564 fica com o PO.

## Frontend — `apps/cromocard-frontend`, branch `feature/88-visualizar-destaques`

- [x] **T4** [P] · Criar menu do visitante, topo e rodapé das telas públicas — R13–R15 · CA11, CA12 · AB#941
  - Pronto quando: `SiteShell.spec.tsx` e `SiteFooter.spec.tsx` cobrem os menus do visitante e do cliente, o rodapé e a barra; print em 1280 px igual ao topo, menu e rodapé do frame `1112-2169` e sem quebra em 375/768/1024 px.
- [x] **T5** [P] · Criar api, queries e textos da Home — R2, R4, R12 · AB#942
  - Pronto quando: o typecheck passa.
- [x] **T6** · Criar destaque principal e os três passos — R2, R3, R16, R17 · CA8, CA14 · AB#943
  - Pronto quando: `HomeHero.spec.tsx` cobre os atalhos e `HowItWorksSteps.spec.tsx` os três passos; print em 1280 px igual ao frame `1112-2169` e sem quebra em 375/768/1024 px.
- [x] **T7** · Criar seção Mais procuradas nos últimos 30 dias — R4, R8, R11, R16, R18, R19 · CA1, CA6, CA9, CA15, CA16 · AB#944
  - Pronto quando: `MostWantedSection.spec.tsx` cobre os cartões, o "A partir de" (CA15), o link da carta, o "Ver no marketplace →" e a seção escondida; print em 1280 px igual ao frame `1112-2169` e sem quebra em 375/768/1024 px.
- [x] **T8** (⏳ chips de categoria, CA4 e CA5, ficam para a CCD078, L13) · Criar seção Cartas recém-anunciadas com o filtro de categorias — R6, R7, R9, R10, R12, R16, R19 · CA1, CA4, CA5, CA7, CA10, CA16 · AB#945
  - Pronto quando: `RecentListingsSection.spec.tsx` cobre CA4, CA5, CA7, CA10 e o "Ver todas →" (CA16); print em 1280 px igual ao frame `1112-2169` e sem quebra em 375/768/1024 px.
- [x] **T9** · Criar página Home e registrar a rota índice — R1–R13, R16–R19 · CA1, CA9, CA11, CA13 · AB#946
  - Pronto quando: `HomePage.spec.tsx` cobre CA1 e CA9, a URL base abre a Home sem login e `/destaques` saiu; print em 1280 px igual ao frame `1112-2169` e sem quebra em 375/768/1024 px.

## Fechamento — workspace

- [ ] **T10** · Atualizar os ponteiros `apps/*` e marcar a spec como `Implementada` · AB#947
  - Pronto quando: os PRs dos apps estão mergeados em `develop` e o índice de `specs/README.md` foi atualizado.

## Cobertura

| Requisito | Tarefas |
|---|---|
| R1 | T3, T9 |
| R2 | T5, T6, T9 |
| R3 | T6 |
| R4 | T1, T2, T5, T7 |
| R5 | T1, T2 |
| R6, R9, R10 | T8, T9 |
| R7 | T8, T9 |
| R8 | T7 |
| R11 | T2, T7 |
| R12 | T5, T8 |
| R13 | T4, T9 |
| R14, R15 | T4 |
| R16 | T6, T7, T8, T9 |
| R17 | T6 |
| R18 | T2, T7 |
| R19 | T7, T8 |
