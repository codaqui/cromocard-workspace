# Tarefas — CCD055 Favoritar Álbum

- **Plano:** [plano.md](plano.md) · **User story:** AB#1315
- Ordem de execução de cima para baixo. `[P]` = pode ser feita em paralelo com a anterior.
- Refeitas em 29/11/2026: a base de favoritos veio com a CCD056, e esta story só acrescenta o alvo álbum. As tarefas
  reaproveitam os `AB#` antigos quando o assunto é o mesmo; os títulos das Tasks no Azure ainda são os de 22/11.

## Docs — workspace

- ~~**T1** · Registrar no DBML e em ADR o índice único parcial de favorites · AB#1316~~ removida: o ADR-078 e o DER já
  vieram com a CCD056 (L2).

## Backend — `apps/cromocard-backend`, branch `feature/1315-favoritar-album` (sobre a `feature/1325-favoritar-carta`)

- [ ] **T2** · Acrescentar o alvo albums aos favoritos e o seed de álbuns favoritos — R3, R7, R8, R10 · CA4 · AB#1317
  - Pronto quando: `favorite-targets.ts` tem o alvo `albums` (`ALBUM`, `album_id`, `AlbumNotFoundError`); o mapa
    `availability` aceita só álbum `ACTIVE` e não excluído; o seed tem um álbum favorito na coleção do dono e um fora
    dela, coberto pelo `favorites.seed.spec.ts`.
- [ ] **T3** · Listar os álbuns favoritos com o progresso e contar os ativos no resumo — R6–R8, R10, R12, R13, R15 · CA3, CA4, CA6, CA11, CA12, CA14 · AB#1318
  - Pronto quando: `findAlbumsPage` traz só álbuns ativos, do mais recente ao mais antigo, com a busca pelo título e o
    `progress` (ou `null`); a service despacha a lista por tipo; o `summary` conta só álbuns ativos;
    `favorites.service.spec.ts` cobre favoritar, repetir, indisponível, a lista dos dois tipos e o resumo.
- [ ] **T4** · Expor o alvo albums em /me/favorites e cobrir na integração — R1, R3, R5–R8, R10–R15 · CA1–CA6, CA10–CA14 · AB#1319
  - Pronto quando: o Swagger mostra `albums` no `:type`, o `FavoriteAlbumItem` e o `404 ALBUM_NOT_FOUND`;
    `tests/integration/favorites.spec.ts` usa `groups` como tipo inválido e cobre `200`, `204`, `401`, `404` (inativo,
    excluído e inexistente), a corrida, favoritar de novo, a lista com progresso, a busca, a segunda página e o resumo.

## Frontend — `apps/cromocard-frontend`, branch `feature/1315-favoritar-album` (sobre a `feature/1308-limpar-central-de-notificacoes`)

- [ ] **T5** [P] · Generalizar os tipos, a api e as queries de favoritos por alvo — R3–R8, R11, R12, R15 · AB#1320
  - Pronto quando: o typecheck passa; `favorites.api.spec.ts` cobre estado, favoritar, remover e a lista de `cards` e
    `albums` em `/me/favorites`, com `page`; a aba Cartas continua verde.
- ~~**T6** · Criar ou reaproveitar o modal Entre para continuar da CCD030 · AB#1321~~ removida: o `LoginRequiredDialog` da
  CCD030 já existe, e o `FavoriteButton` da CCD056 já o abre para o visitante.
- [ ] **T7** · Tornar o FavoriteButton genérico, com alvo e id — R1, R2, R4, R5, R7, R9 · CA1, CA2, CA4, CA5, CA8 · AB#1322
  - Pronto quando: `FavoriteButton.spec.tsx` cobre favoritar, remover, indisponível e visitante para álbum e carta, com os
    textos de cada alvo; o perfil da carta e o detalhe do anúncio passam o alvo `cards` e os testes deles continuam verdes;
    o botão fica igual ao de `1160-1845` em 1280 px e sem quebra em 375/768/1024 px.
- [ ] **T11** [P] · Criar as rotas em construção da página pública do álbum e do álbum na coleção — R8, R10 · AB#1575
  - Pronto quando: `paths.ts` tem `catalogAlbum` e `albumDetail` com as funções de caminho, cobertas pelo `paths.spec.ts`;
    `/catalogo/albuns/:id` mostra o "Em construção" da CCD002 e `/albuns/:albumId`, o da CCD013.
- [ ] **T8** · Criar a aba Álbuns de Meus Favoritos — R8–R10, R12–R15 · CA6, CA7, CA9, CA11–CA14 · AB#1323
  - Pronto quando: `/favoritos/albuns` abre a `FavoritesPage` na aba Álbuns, com a aba ativa na barra; `FavoritesPage.spec.tsx`
    e `FavoriteAlbumsList.spec.tsx` cobrem lista, cartão com e sem progresso, "Abrir álbum", "Faltantes", contagens,
    busca, sem resultado, vazio com "Buscar álbuns", "Carregar mais", carregando e erro; print em 1280 px igual ao frame
    `675-10770` (fora as diferenças decididas) e sem quebra em 375/768/1024 px.
- [ ] **T10** · Remover pela aba Álbuns com o aviso Desfazer — R11 · CA2, CA10 · AB#1576
  - Pronto quando: o ♥ tira o álbum da lista e mostra "Álbum “<título>” removido dos favoritos" no `Toast` com a ação
    "Desfazer"; "Desfazer" favorita de novo e o álbum volta ao topo; `FavoritesPage.spec.tsx` cobre os dois passos e a
    falha.

## Fechamento — workspace

- [ ] **T9** · Atualizar os ponteiros `apps/*` e marcar a spec como `Implementada` · AB#1324
  - Pronto quando: os PRs dos apps estão mergeados em `develop` e o índice de `specs/README.md` foi atualizado.
  - Figma ajustado em 30/11/2026 (backup na versão "Backup antes dos ajustes da CCD055, CCD057 e CCD111", resultado em "CCD055, CCD057 e CCD111 — textos ajustados às specs"): em `675-10770`, os avisos com sino escondidos e "Recentes" sem a seta. Estados desenhados em 30/11/2026 (backup na versão "Backup antes de desenhar os estados das CCD055, CCD057 e CCD111", resultado em "CCD055, CCD057 e CCD111 — estados desenhados conforme as specs"), todos como clones dos frames existentes: "♥ Favoritado" com "Álbum adicionado aos favoritos." `1489-3400` e álbum indisponível `1489-3619`, na página pública do álbum; aba Álbuns vazia com "Buscar álbuns" `1489-3838`, busca sem resultado `1489-4200` e "Carregar mais" com o cartão fora da coleção (só "Abrir álbum") `1489-4561`, em Meus Favoritos.

## Cobertura

| Requisito | Tarefas |
|---|---|
| R1 | T4, T7 |
| R2 | T7 |
| R3 | T2, T4, T5 |
| R4 | T5, T7 |
| R5 | T4, T5, T7 |
| R6 | T3, T4, T5 |
| R7 | T2, T3, T4, T5, T7 |
| R8 | T2, T3, T4, T5, T8, T11 |
| R9 | T7, T8 |
| R10 | T2, T3, T4, T8, T11 |
| R11 | T4, T5, T10 |
| R12 | T3, T4, T5, T8 |
| R13 | T3, T4, T8 |
| R14 | T8 |
| R15 | T3, T4, T5, T8 |
