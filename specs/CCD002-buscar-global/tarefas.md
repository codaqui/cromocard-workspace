# Tarefas — CCD002 Buscar Global

- **Plano:** [plano.md](plano.md) · **User story:** AB#107
- Ordem de execução de cima para baixo. `[P]` = pode ser feita em paralelo com a anterior.
- Revisado em 30/11/2026 com a spec aprovada: as tarefas mantêm os IDs e os `AB#`; a T1 e a T2 foram canceladas (L2, sem
  `unaccent`). Feita junto com a [CCD024](../CCD024-buscar-por-nome/tarefas.md): o backend da CCD024 (T1–T4 de lá) entra
  depois da T5 daqui, e o frontend dela (T5–T8 de lá) depois da T11.

## Backend — `apps/cromocard-backend`, branch `feature/107-buscar-global`

- ~~**T1**~~ · Registrar o ADR da busca textual sem acentos · AB#948 — cancelada: a busca não ignora acento (L2).
- ~~**T2**~~ · Criar migration da extensão unaccent e o seed da busca · AB#949 — cancelada pela L2; os dados de teste ficam nos
  testes de integração.
- [x] **T3** · Criar validator da busca global — R4 · CA9 · AB#950
  - Pronto quando: `search.validator.spec.ts` cobre `q` com `trim`, 1, 2, 100 e 101 caracteres e a paginação padrão 8.
- [x] **T4** · Criar buscas públicas de usuários, grupos e álbuns nos domínios — R9–R11, R16 · CA10, CA11 · AB#951
  - Pronto quando: `users`, `community/groups-search` e `catalog/public-albums` têm `searchPublic` e `countPublic` com os
    filtros das Regras (papéis, status, `salesCount`, `membersCount`, categoria raiz), exportados pelos módulos.
- [x] **T5** · Criar service da busca global com abas e contagens — R5–R11, R15, R16 · CA1, CA7 · AB#952
  - Pronto quando: `search.service.spec.ts` cobre a aba "Tudo" (4, 2, 2 e 2, com os anúncios do `GET /listings`), as contagens
    (cartas do catálogo) e o vazio.
- [x] **T6** · Criar rotas GET /search e /search/<grupo>, swagger e module — R1, R6 · CA1, CA2, CA7–CA10 · AB#953
  - Pronto quando: as rotas aparecem no `/docs`, estão em `src/routes.ts` e `tests/integration/search.spec.ts` cobre `200` sem
    token, `400`, os limites, "Carregar mais" e o que fica de fora (CA10).
- [x] **T7** · Criar endpoints públicos do álbum e das cartas do álbum — R12, R13 · CA5 · AB#954
  - Pronto quando: `GET /albums/:id` e `/albums/:id/cards` (busca e 8 por vez) passam em `tests/integration/public-albums.spec.ts`,
    com `404 ALBUM_NOT_FOUND` para o `INACTIVE`.

## Frontend — `apps/cromocard-frontend`, branch `feature/107-buscar-global`

- [x] **T8** [P] · Criar types, api, queries e parâmetros de URL da busca — R5, R6 · AB#955
  - Pronto quando: o typecheck passa e `search.search-params.spec.ts` lê e grava `q` e `tipo`.
- [x] **T9** · Ajustar a barra de busca do topo com validação do termo — R2–R4 · CA1, CA9 · AB#956
  - Pronto quando: `SearchBar.spec.tsx` cobre sem escopos, o aviso com 1 caractere e a navegação para `/pesquisar?q=`.
- [x] **T10** · Criar cabeçalho, abas e cartões de usuário, grupo e álbum — R5, R6, R9–R11 · CA2, CA4, CA11 · AB#957
  - Pronto quando: os `.spec.tsx` de `SearchHeader`, `SearchTabs`, `UserResultCard`, `GroupResultCard` e `AlbumResultCard`
    cobrem os textos, os selos e os destinos.
- [x] **T11** · Criar página de resultados da busca com vazio e carregar mais — R1, R3, R5–R8, R15, R17 · CA1–CA3, CA7, CA8, CA12, CA13, CA17 · AB#958
  - Pronto quando: `SearchPage.spec.tsx` cobre a aba "Tudo", uma aba de grupo, o vazio e a página sem termo; print em 1280 px igual
    a `1112-3970` e `1112-4356` e matriz de responsividade aprovada.
- [x] **T12** · Usar o Entre para continuar com o texto de cada ação — R14, R17 · CA6, CA14 · AB#959
  - Pronto quando: "Entrar no grupo", "Solicitar entrada", "Adicionar à minha coleção" e "Favoritar" do visitante abrem o
    `LoginRequiredDialog` com o texto da ação, sem gravar nada; print igual a `1160-2457`.
- [x] **T13** · Criar página pública do álbum do catálogo — R12–R14, R17 · CA5, CA6, CA15 · AB#960
  - Pronto quando: `CatalogAlbumPage.spec.tsx` cobre trilha, dados, busca no álbum, "Carregar mais cartas" e "Ver carta"; print
    igual a `1160-1845` e matriz aprovada.
- [x] **T14** · Registrar as rotas /pesquisar e /catalogo/albuns/:id — R1, R3 · CA8 · AB#961
  - Pronto quando: as duas rotas abrem no `PublicLayout` sem login e o item "Pesquisar" fica destacado também para o cliente.

## Fechamento — workspace

- [x] **T15** · Atualizar os ponteiros `apps/*` e marcar a spec como `Implementada` · AB#962
  - Pronto quando: os PRs dos apps estão mergeados em `develop` e o índice de `specs/README.md` foi atualizado.

## Cobertura

| Requisito | Tarefas |
|---|---|
| R1 | T6, T11, T14 |
| R2, R3 | T9, T11, T14 |
| R4 | T3, T9 |
| R5, R6 | T5, T6, T8, T10, T11 |
| R7, R8 | T5, T11 |
| R9–R11 | T4, T5, T10 |
| R12, R13 | T7, T13 |
| R14 | T12, T13 |
| R15 | T5, T11 |
| R16 | T4, T5 |
| R17 | T11–T13 |
| R18 | T11 e a CCD024 (T5–T8) |
