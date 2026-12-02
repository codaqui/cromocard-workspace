# Tarefas — CCD039 Explorar e Entrar em Grupos

- **Plano:** [plano.md](plano.md) · **User story:** AB#142
- Ordem de execução de cima para baixo. `[P]` = pode ser feita em paralelo com a anterior.
- Tasks no Azure criadas em 22/11/2026 (Sprint 08), atribuídas a quem o plano final indica. Revisadas em 01/12/2026 com
  as decisões do PO.

## Backend — `apps/cromocard-backend`, branch `feature/142-explorar-e-entrar-em-grupos`

- [x] **T1** · Criar migration create_group_join_requests_table e o seed do grupo fechado — R9 · AB#1160
  - Pronto quando: a tabela existe igual ao DBML e o seed tem um grupo fechado com solicitação pendente.
- [x] **T2** · Criar listagem de grupos com busca, abas, ordem "Mais ativos" e paginação — R3–R6 · CA1, CA6 · AB#1161
  - Pronto quando: `groups.service.spec.ts` cobre a busca, as abas (L3), a ordem (L4), os campos do cartão e o filtro de
    suspenso e excluído.
- [x] **T3** · Criar entrada em grupo aberto e solicitação em grupo fechado — R7–R9 · CA2–CA4 · AB#1162
  - Pronto quando: os testes cobrem `MEMBER`, a linha restaurada, `PENDING`, os `409` e o aviso aos administradores.
- [x] **T4** · Criar GroupAccess e as rotas GET /groups, GET /groups/:id e POST /groups/:id/join — R1, R11 · CA7 · AB#1163
  - Pronto quando: as rotas aparecem no `/docs` e a integração responde `401` sem token e `403` como admin da plataforma.

## Frontend — `apps/cromocard-frontend`, branch `feature/142-explorar-e-entrar-em-grupos`

- [x] **T5** [P] · Criar api e queries de grupos — R3–R9 · AB#1164
  - Pronto quando: o typecheck passa e `groups.api.spec.ts` cobre os três endpoints.
- [x] **T6** · Criar página Comunidades com busca, abas, ordem, cartões, diretrizes e estados — R2–R7, R9, R10, R12 · CA1, CA2, CA4, CA5, CA9 · AB#1165
  - Pronto quando: `CommunitiesPage.spec.tsx` cobre CA1, CA2, CA4 e CA5; print em 1280 px igual ao frame `417-2915` e sem
    quebra em 375/768/1024 px.
  - Pendente: o frontend #91 diz que o print ainda não foi comparado com o frame e a responsividade não foi medida.
- [x] **T7** · Criar modal Compartilhar grupo — R11, R12 · CA8, CA10 · AB#1166
  - Pronto quando: `ShareGroupDialog.spec.tsx` cobre CA8; print em 1280 px igual ao frame `675-17336` e sem quebra em
    375/768/1024 px.
  - Pendente: o print ainda não foi comparado com o frame (frontend #91).
- [x] **T8** · Mover Comunidades para a área logada e esconder o item do visitante e do admin — R1, R2 · CA7 · AB#1167
  - Pronto quando: `/comunidades` sem login vai para o login e o menu do visitante e do `ADMIN` não mostra "Comunidades".
- [x] **T10** · Criar a página do grupo antes de entrar (`/comunidades/:id`) — R7, R9, R11 · CA2, CA4 · sem AB# (L11,
  decidida em 01/12/2026; a Task ainda não existe no Azure)
  - Pronto quando: `GroupPage.spec.tsx` cobre entrar, solicitar e o membro vendo a tela em construção (CCD044). O
    membro compartilha pelo cartão da lista: na página, ele já vê a tela do grupo (CCD044).

## Fechamento — workspace

- [ ] **T9** · Atualizar os ponteiros `apps/*` e marcar a spec como `Implementada` · AB#1168
  - Pronto quando: os PRs dos apps estão mergeados em `develop` e o índice de `specs/README.md` foi atualizado.

## Cobertura

| Requisito | Tarefas |
|---|---|
| R1 | T4, T8 |
| R2 | T6, T8 |
| R3, R4, R6 | T2, T5, T6 |
| R5 | T2, T6 |
| R7, R8 | T3, T5, T6, T10 |
| R9 | T1, T3, T5, T6, T10 |
| R10 | T6 |
| R11 | T4, T7, T10 |
| R12 | T6, T7 |
