# Tarefas — CCD008 Listar Álbum

- **Plano:** [plano.md](plano.md) · **User story:** AB#114
- Ordem de execução de cima para baixo. `[P]` = pode ser feita em paralelo com a anterior.
- Tasks no Azure criadas em 22/11/2026 (Sprint 08) para T1–T9. As T10–T12 nasceram na revisão do plano de 30/11/2026
  e ainda não têm Task; os commits delas usam o `AB#114`.
- Em 01/12/2026 (Daniel Andrade, sobre o código de Lucca Rocha): a T10 entrou no PR do backend da CCD007
  (codaqui/cromocard-backend#86, T13 de lá), porque corrige aquela story; os dois apps desta story vão em PRs empilhados
  sobre as branches da CCD007. T1–T7, T11 e T12 marcadas com o código de Lucca Rocha, revisado e ajustado ao frame
  (a carta em rascunho fora do valor do álbum, a descrição nos álbuns do seed, o cartão, o cabeçalho e o vazio do Figma).
  A L20 (texto do indicador vazio) ficou pendente: até a decisão, vale a R10.

## Backend — `apps/cromocard-backend`, branch `feature/114-listar-album`

- [x] **T10** · Filtrar o preço médio da coleção pelas vendas — R5 · CA15 · AB#114
  - Feita no codaqui/cromocard-backend#86 (CCD007, T13), com o commit de Lucca Rocha.
  - Pronto quando: `averagePrices` e `averagePriceJoin` só usam `source = 'SALE'` e o teste de integração da CCD007
    continua verde com um preço `LISTING` que não entra na média.
- [x] **T1** · Criar repository dos álbuns da coleção com contadores e ordem — R1, R3, R11 · AB#983
  - Pronto quando: a consulta filtra `deleted_at` de `user_albums` e `albums` e traz categoria, editora, descrição e ano.
- [x] **T2** · Criar service da lista de álbuns com valor estimado — R3–R5, R11, R12 · CA1–CA3, CA11, CA15 · AB#984
  - Pronto quando: `collection-albums.service.spec.ts` cobre CA1, CA2, CA3, CA11 e CA15, e o valor por álbum sai de
    `averagePricesByAlbum`.
- [x] **T3** · Acrescentar as cartas possuídas na semana ao resumo da coleção — R10 · CA10 · AB#985
  - Pronto quando: `collection.service.spec.ts` cobre `ownedLast7Days` com marcações de 3 e de 10 dias atrás.
- [x] **T4** · Criar endpoint GET /collections/me/albums — R1, R12 · CA1–CA3, CA6, CA10, CA11, CA15 · AB#986
  - Pronto quando: a rota aparece no `/docs`, o seed tem editora e descrição nos álbuns, e
    `tests/integration/collection-albums.spec.ts` cobre os critérios da tarefa.

## Frontend — `apps/cromocard-frontend`, branch `feature/114-listar-album`

- [x] **T5** [P] · Criar types, api e queries da lista de álbuns — R3–R5, R10–R12 · AB#987
  - Pronto quando: o typecheck passa e `collection.api.spec.ts` cobre `listMyAlbums`.
- [x] **T11** · Criar abas por categoria, selo de quase completo e aviso de faltantes — R15, R16 · CA13, CA14 · AB#114
  - Pronto quando: `collection.albums.spec.ts` cobre as abas com contagem, o filtro e os limites de 90% e de 5 faltantes.
- [x] **T6** · Criar indicadores e cartão do álbum de Meus álbuns — R4–R6, R10, R11, R16 · CA1, CA3, CA4, CA10, CA14 · AB#988
  - Pronto quando: `AlbumsIndicators.spec.tsx` e `CollectionAlbumCard.spec.tsx` cobrem os campos, o selo e "Abrir álbum".
- [x] **T12** · Criar menu de opções do álbum com as ações em construção — R13 · CA12 · AB#114
  - Pronto quando: `AlbumOptionsMenu.spec.tsx` cobre abrir, fechar com Esc e os links das duas ações.
- [x] **T7** · Criar página Meus álbuns com abas, ordenação, vazio, carregando e erro — R2, R7–R9, R12, R14, R15 · CA1, CA5, CA7–CA9, CA11, CA13, CA16 · AB#989
  - Pronto quando: `/albuns` abre pelo menu, `MyAlbumsPage.spec.tsx` cobre os critérios da tarefa, e os prints em 1280 px
    batem com `1160-23080` e `1160-29088`, sem quebra na matriz de responsividade.

## Docs — workspace

- [x] **T8** · Tirar do caso de uso 08 o formulário copiado do Solicitar Álbum — R2 · AB#990
  - Feito no 08 reescrito (L2), no codaqui/cromocard-workspace#102.

## Fechamento — workspace

- [ ] **T9** · Atualizar os ponteiros `apps/*` e marcar a spec como `Implementada` · AB#991
  - Pronto quando: os PRs dos apps estão mergeados em `develop` e o índice de `specs/README.md` foi atualizado.

## Cobertura

| Requisito | Tarefas |
|---|---|
| R1 | T1, T4 |
| R2 | T7, T8 |
| R3 | T1, T2, T5 |
| R4 | T6 |
| R5 | T10, T2, T5, T6 |
| R6 | T6 |
| R7, R8 | T7 |
| R9 | T6, T7 |
| R10 | T3, T5, T6 |
| R11 | T1, T2, T5, T6 |
| R12 | T2, T4, T5, T7 |
| R13 | T12 |
| R14 | T7 |
| R15 | T11, T7 |
| R16 | T11, T6 |
