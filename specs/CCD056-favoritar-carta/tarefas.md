# Tarefas — CCD056 Favoritar Carta

- **Plano:** [plano.md](plano.md) · **User story:** AB#1325
- Ordem de execução de cima para baixo. `[P]` = pode ser feita em paralelo com a anterior.
- O frontend sai da branch da CCD053 com a da CCD072 (decisão de 28/11/2026).

## Backend — `apps/cromocard-backend`, branch `feature/1325-favoritar-carta`

- [x] **T1** · Criar a base de favoritos com o alvo carta — R1, R4–R9, R12–R14 · CA1–CA7, CA12–CA14 · AB#1326
  - Pronto quando: migration com os índices parciais e o `CHECK`; `favorites.service.spec.ts`, `favorites.repository.spec.ts` e `tests/integration/favorites.spec.ts` cobrem favoritar, repetir, remover, refavoritar, `DRAFT`, excluída (`404`), `401`, a corrida, a lista (ordem, preço, busca) e o resumo; o seed tem as cartas favoritas da Ana.
- [x] **T5** · Mover as rotas de favoritos para /me/favorites — R16 · CA16 · L9 · AB#1573
  - Pronto quando: o `basePath` e o Swagger usam `/me/favorites`; `tests/integration/favorites.spec.ts` chama `/api/v1/me/favorites`, o caminho antigo responde `404` e a segunda página da lista vem com `meta.page` 2.

## Frontend — `apps/cromocard-frontend`, branch `feature/1325-favoritar-carta`

- [x] **T2** · Montar o botão Favoritar no perfil da carta e no detalhe do anúncio — R1–R3, R5, R6, R8, R10, R11 · CA1, CA2, CA4, CA5, CA8, CA9, CA11, CA15 · AB#1327
  - Pronto quando: `FavoriteButton.spec.tsx` cobre favoritar, remover, indisponível e visitante; o anúncio favorita a carta; prints em 1280 px iguais aos frames `1112-4615`, `1112-5461` e `1112-5772` e sem quebra em 375/768/1024 px.
- [x] **T3** · Criar a aba Cartas de Meus Favoritos — R6, R9, R10, R12–R15 · CA2, CA6, CA7, CA10, CA12–CA14 · AB#1328
  - Pronto quando: `FavoritesPage.spec.tsx` e `FavoriteCardsList.spec.tsx` cobrem lista, abrir, Comprar, remover, contagens, busca, vazia, sem resultado, carregando e erro; print em 1280 px igual ao frame `675-10296` (fora as diferenças decididas) e sem quebra em 375/768/1024 px.
- [x] **T6** · Paginar a aba Cartas com Carregar mais e chamar /me/favorites — R16 · CA16 · L9 · AB#1574
  - Pronto quando: `favorites.api.spec.ts` confere os caminhos `/me/favorites` e o `page`; `FavoritesPage.spec.tsx` cobre "Carregar mais" somando a segunda página e sumindo na última; o botão segue o estilo da tela em 1280, 375, 768 e 1024 px.

## Fechamento — workspace

- [x] **T4** · Atualizar os ponteiros `apps/*` e marcar a spec como `Implementada` · AB#1329
  - **Feita em 30/11/2026:** codaqui/cromocard-backend#58 (`fa2355e`) e codaqui/cromocard-frontend#44 (`3499508`), mergeados no `develop` em 30/11/2026.
  - Pronto quando: os PRs dos apps estão mergeados em `develop` e o índice de `specs/README.md` foi atualizado.

## Cobertura

| Requisito | Tarefas |
|---|---|
| R1, R6, R8 | T1, T2 |
| R2, R3, R5, R11 | T2 |
| R4, R7 | T1 |
| R9, R12–R14 | T1, T3 |
| R15 | T3 |
| R10 | T2, T3 |
| R16 | T5, T6 |
| R17 | T1, T2 |
