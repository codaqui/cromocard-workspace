# Tarefas — CCD009 Buscar Álbum

- **Plano:** [plano.md](plano.md) · **User story:** AB#115
- Ordem de execução de cima para baixo. `[P]` = pode ser feita em paralelo com a anterior.
- Tasks no Azure criadas em 22/11/2026 (Sprint 08), atribuídas a quem o plano final indica.
- Em 01/12/2026 (Daniel Andrade): plano revisto sobre o código da CCD008 (branches `feature/114-listar-album`); os dois
  apps desta story vão em PRs empilhados sobre elas. A T4 já estava feita no `development` (o FA 2 entrou com as
  decisões de 30/11/2026).

## Backend — `apps/cromocard-backend`, branch `feature/115-buscar-album`

- [x] **T1** · Cobrir o isolamento da lista de álbuns entre clientes — R1 · CA6 · AB#992
  - Pronto quando: `tests/integration/collection-albums.spec.ts` mostra, num bloco `(CCD009)`, que o álbum só da
    coleção de outro cliente não volta e que sem token a resposta é `401`.

## Frontend — `apps/cromocard-frontend`, branch `feature/115-buscar-album`

- [x] **T2** [P] · Criar filtro de álbuns por nome e ano — R3, R4 · CA1–CA3, CA9 · AB#993
  - Pronto quando: `collection.albums.spec.ts` cobre trecho sem acento e maiúscula, ano exato de 4 dígitos, espaços nas
    pontas e texto vazio.
- [x] **T3** · Criar campo de busca e resultado vazio em Meus álbuns — R2, R4–R8 · CA1–CA5, CA7–CA10 · AB#994
  - Pronto quando: `MyAlbumsPage.spec.tsx` cobre CA1–CA5, CA9, CA10 e a busca com a aba (L4); print em 1280 px lado a
    lado com o frame `1160-23080` (com o campo no estilo da tela, L2) e com o `1160-29088`, e sem quebra em
    320/360/768/1024/1366/1920 px.

## Docs — workspace

- [x] **T4** · Acrescentar ao caso de uso 09 o resultado vazio da busca — R8 · AB#995
  - Pronto quando: `docs/Casos-De-Uso/09-buscar-album.md` tem o FA 2 do resultado vazio (L3, L5). Já estava no
    `development`.

## Fechamento — workspace

- [ ] **T5** · Atualizar os ponteiros `apps/*` e marcar a spec como `Implementada` · AB#996
  - Pronto quando: os PRs dos apps estão mergeados em `develop` e o índice de `specs/README.md` foi atualizado.

## Cobertura

| Requisito | Tarefas |
|---|---|
| R1 | T1 |
| R2 | T3 |
| R3 | T2 |
| R4 | T2, T3 |
| R5, R6, R7 | T3 |
| R8 | T3, T4 |
