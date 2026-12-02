# Tarefas — CCD057 Favoritar Grupo

- **Plano:** [plano.md](plano.md) · **User story:** AB#1330
- Ordem de execução de cima para baixo. `[P]` = pode ser feita em paralelo com a anterior.
- Refeitas em 29/11/2026, depois das decisões: a base de favoritos veio com a CCD056 e a CCD055, e esta story acrescenta o
  alvo grupo. As tarefas reaproveitam os `AB#` antigos quando o assunto é o mesmo; os títulos das Tasks no Azure ainda são
  os de 22/11.
- Backend e frontend andam em paralelo a partir do contrato do plano. A T2 (botão no chat do grupo) está **bloqueada pela
  CCD044**: com as outras tarefas feitas, a spec fica `Em implementação` até a T2.

## Backend — `apps/cromocard-backend`, branch `feature/1330-favoritar-grupo` (sobre a `feature/1315-favoritar-album`)

- [x] **T1** · Acrescentar o alvo groups aos favoritos com a regra de membro — R1, R3, R6, R7, R10 · CA3, CA4, CA5, CA9 · AB#1331
  - Pronto quando: `community.errors.ts` tem o `GroupNotFoundError` (reexportado por `community-admin.errors.ts`, com os
    testes do admin verdes) e o `NotGroupMemberError`; `favorites.errors.ts` tem o `GroupUnavailableError`;
    `favorite-targets.ts` tem o alvo `groups` e o `reject` de cada alvo; `targetAvailability(userId, ref)` devolve
    `NOT_FOUND`, `NOT_MEMBER`, `UNAVAILABLE` ou `AVAILABLE` nessa ordem de verificação; `favorites.service.spec.ts` cobre
    favoritar, repetir, `WARNED`, suspenso (`422`), excluído e inexistente (`404`), não membro e quem saiu (`403`), e cartas e
    álbuns continuam com o `404` deles.
- [x] **T5** · Listar os grupos favoritos e contar os grupos no resumo pela regra de membro — R8, R11, R12, R14–R16, R18 · CA6, CA10–CA13, CA15 · AB#1577
  - Pronto quando: `findGroupsPage` traz só os grupos não excluídos de que o usuário é membro ativo (o suspenso entra), do
    mais recente ao mais antigo, com a busca pelo nome, `memberCount` só com membros ativos e `muted`; a service despacha
    `groups`; o `summary` conta `groups` com a mesma regra; `favorites.service.spec.ts` cobre a lista e o resumo.
- [x] **T6** · Criar o seed de grupos favoritos da Ana — R8, R12, R14 · AB#1578
  - Pronto quando: a Ana é membro de "Mestres Pokémon" (com `mutedDays`, que vira `muted_until` no futuro) e de
    "Veteranos do Magic"; o `favorites.json` tem os três grupos dela em dias diferentes; `favorites.seed.spec.ts` confere que
    ela é membro dos três, que um está silenciado e que um está suspenso.
- [x] **T7** · Expor o alvo groups em /me/favorites no Swagger e cobrir na integração — R1, R3, R5–R8, R10–R12, R14–R16, R18 · CA2–CA6, CA9–CA13, CA15 · AB#1579
  - Pronto quando: o Swagger mostra `groups` no `:type`, o `FavoriteGroupItem` e os erros `403`, `404` e `422` do `PUT`;
    `tests/integration/favorites.spec.ts` usa `listings` como tipo inválido e cobre `200`, `204`, `401`, `403`, `404`, `422`,
    `WARNED`, a corrida, favoritar de novo, quem sai e volta ao grupo, suspenso e excluído na lista, `muted`, a busca, a
    segunda página e o resumo.

## Frontend — `apps/cromocard-frontend`, branch `feature/1330-favoritar-grupo` (sobre a `feature/1315-favoritar-album`)

- [x] **T8** [P] · Acrescentar o alvo groups aos tipos, à api, às queries e aos textos de favoritos — R3–R8, R12–R14, R16–R18 · AB#1580
  - Pronto quando: o typecheck passa; `favorites.api.spec.ts` cobre a lista de `groups` em `/me/favorites/groups` com `q` e
    `page`; `favorites.format.spec.ts` cobre as iniciais e "1 membro" / "2.380 membros"; `useFavoriteToggle` mostra o
    indisponível no `404` e no `422` e a falha genérica no `403`; as abas Cartas e Álbuns continuam verdes.
- [x] **T9** [P] · Criar a rota em construção do chat do grupo — R13 · AB#1581
  - Pronto quando: `paths.ts` tem `groupChat` e `groupChatPathFor`, cobertos pelo `paths.spec.ts`; `/comunidades/:id` mostra o
    "Em construção" da CCD044; a rota foi combinada com o Gabriel.
- [x] **T3** · Criar a aba Grupos de Meus Favoritos — R5, R8, R9, R11–R18 · CA2, CA6–CA8, CA10–CA15 · AB#1333
  - Pronto quando: `/favoritos/grupos` abre a `FavoritesPage` na aba Grupos, com a aba ativa na barra e sem o "Em construção";
    `FavoritesPage.spec.tsx` e `FavoriteGroupsList.spec.tsx` cobrem lista, iniciais, "<n> membros", a chave só para leitura
    ("Silenciado" e "Notificações ativas"), "Abrir chat" e o nome levando a `/comunidades/:id`, remover com "Grupo removido
    dos favoritos.", contagens, busca, sem resultado, vazio com "Explorar comunidades", "Carregar mais", carregando e erro;
    print em 1280 px igual ao frame `675-11250` (fora as diferenças decididas) e sem quebra em 375/768/1024 px.
- [ ] **T2** · Montar o botão Favoritar no topo do chat do grupo — R2, R4, R5, R7, R9 · CA1, CA2, CA4, CA16 · AB#1332 · **bloqueada pela CCD044**
  - Pronto quando: o `GroupChatHeader` da CCD044 monta o `FavoriteButton` com o alvo `groups` ao lado do menu "⋯";
    `GroupChatHeader.spec.tsx` cobre favoritar, remover e indisponível; print em 1280 px igual ao frame `675-14037` já
    ajustado com o botão e sem quebra em 375/768/1024 px.

## Fechamento — workspace

- [ ] **T4** · Atualizar os ponteiros `apps/*` e marcar a spec como `Implementada` · AB#1334
  - Pronto quando: os PRs dos apps estão mergeados em `develop`, inclusive o da T2 depois da CCD044, e o índice de
    `specs/README.md` foi atualizado.
  - Figma ajustado em 30/11/2026 (backup na versão "Backup antes dos ajustes da CCD055, CCD057 e CCD111", resultado em "CCD055, CCD057 e CCD111 — textos ajustados às specs"): em `675-11250`, sem cidade ou alcance nas linhas de membros, os selos escondidos e "Recentes" sem a seta. Estados desenhados em 30/11/2026 (backup na versão "Backup antes de desenhar os estados das CCD055, CCD057 e CCD111", resultado em "CCD055, CCD057 e CCD111 — estados desenhados conforme as specs"), todos como clones dos frames existentes: no chat do grupo, o botão "Favoritar" `1489-5958`, "♥ Favoritado" com "Grupo adicionado aos favoritos." `1489-6296` e o aviso de grupo indisponível `1489-6638`; na aba Grupos de Meus Favoritos, o vazio com "Explorar comunidades" `1489-4918`, a busca sem resultado `1489-5266` e o "Carregar mais" `1489-5613`. O botão no chat é uma versão compacta (fonte de 12 px), porque o tamanho normal não cabe no cabeçalho.

## Cobertura

| Requisito | Tarefas |
|---|---|
| R1 | T1, T7 |
| R2 | T2 |
| R3 | T1, T7, T8 |
| R4 | T8, T2 |
| R5 | T7, T8, T3, T2 |
| R6 | T1, T7 |
| R7 | T1, T7, T8, T2 |
| R8 | T5, T6, T7, T8, T3 |
| R9 | T3, T2 |
| R10 | T1, T7 |
| R11 | T5, T7, T3 |
| R12 | T5, T6, T7, T8, T3 |
| R13 | T8, T9, T3 |
| R14 | T5, T6, T7, T8, T3 |
| R15 | T5, T7, T3 |
| R16 | T5, T7, T8, T3 |
| R17 | T8, T3 |
| R18 | T5, T7, T8, T3 |
