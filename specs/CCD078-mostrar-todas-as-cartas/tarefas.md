# Tarefas — CCD078 Mostrar Todas as Cartas

- **Plano:** [plano.md](plano.md) · **User story:** AB#1397
- Ordem de cima para baixo. Tasks no Azure criadas em 22/11/2026; refeitas no plano de 2026-11-30 com os mesmos `AB#`.

## Backend — `apps/cromocard-backend`, branch `feature/1397-mostrar-todas-as-cartas`

- [x] **T1** · Ampliar o seed do marketplace para 20 anúncios ativos — R5 · AB#1398
  - Pronto quando: o seed tem 20 ativos, um pausado e um encerrado, com o teste do seed verde.
- [x] **T2** · Tornar públicos `GET /categories/default` e `GET /card-conditions` — R7, R8 · CA9 · AB#1399
  - Pronto quando: os dois respondem `200` sem token, na ordem do plano, cobertos na integração.
- [x] **T3** · Validar a query da listagem pública e a subárvore de categorias — R7–R10, R16 · CA5 · AB#1400
  - Pronto quando: o validator cobre uuids, preços, `minPrice > maxPrice`, `sort` e `q`; `subtreeOf` tem teste.
- [x] **T4** · Filtrar e ordenar a listagem pública no repository e no service — R4–R11, R16 · CA1–CA6, CA14, CA16 · AB#1401
  - Pronto quando: `public-listings.service.spec.ts` cobre os filtros e as ordens.
- [x] **T5** · Documentar a query no swagger e cobrir na integração — R1 · CA1–CA6, CA9, CA10, CA14, CA16, CA17 · AB#1402
  - Pronto quando: `/docs` mostra os parâmetros e `tests/integration/marketplace/public-listings.spec.ts` cobre os CAs.

## Frontend — `apps/cromocard-frontend`, branch `feature/1397-mostrar-todas-as-cartas`

- [x] **T6** · Criar types, api, queries e parâmetros de URL do Explorar — R4–R6, R11, R12 · AB#1403
- [x] **T7** · Criar as queries de categorias padrão e condições — R7, R8 · AB#1404
- [x] **T8** · Criar as etiquetas com "✕" e o link "Limpar filtros" — R12, R17 · CA3, CA15 · AB#1405
- [x] **T9** · Mover o cartão do anúncio para `src/components` — R4, R13 · CA7 · AB#1406
- [x] **T10** · Criar os filtros: busca, categoria, condição, preço e ordenação — R7–R10, R16 · CA3–CA6, CA14, CA16 · AB#1407
- [x] **T11** · Criar a página Explorar marketplace — R1–R6, R11, R14, R15 · CA1, CA2, CA8, CA11, CA12 · AB#1408
- [x] **T12** · Ligar a rota `/marketplace` à página — R1, R2 · CA1, CA9 · AB#1409

## Ajustes da validação — 2026-11-30 (L13, L14)

- [ ] **T14** · Dar nome de usuário a todo vendedor do seed — R4 · L13 · AB#1398 (backend)
  - Pronto quando: todo anúncio ativo do seed tem `seller.username`, com o teste do seed verde.
- [ ] **T15** · Menu público com 18rem, como no frame — R15 · L14 · AB#1409 (frontend)
  - Pronto quando: o menu do `PublicLayout` mede 288 px no desktop e o do chat continua com 160 px.
- [ ] **T16** · Cobrir o cartão sem @ quando o vendedor não tem nome de usuário — R4 · CA18 · AB#1406 (frontend)

## Fechamento — workspace

- [ ] **T13** · Atualizar os ponteiros `apps/*` e marcar a spec como `Implementada` · AB#1410
