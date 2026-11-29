# Tarefas — CCD106 Salvar Rascunho de Carta

- **Plano:** [plano.md](plano.md) · **User story:** AB#610
- Ordem de execução de cima para baixo. `[P]` = pode ser feita em paralelo com a anterior.

## Backend — `apps/cromocard-backend`, branch `feature/610-salvar-rascunho-de-carta`

- [x] **T1** · Criar migration do ano em cards — R2, R8 · AB#710
  - Só depois do merge da CCD030 (PR codaqui/cromocard-backend#47), que já cria `cards.status` e o enum `card_status`:
    esta tarefa cria só a migration `add_release_year_to_cards_table`; o verso padrão já existe em `global_settings`.
  - Pronto quando: `release_year` existe e `status` continua o da CCD030 (sem migration duplicada).
- [x] **T2** · Criar rascunho e publicação de carta com auditoria — R2, R5, R6, R12 · CA1, CA3, CA4, CA10 · AB#711
  - Pronto quando: `catalog.service.spec.ts` cobre CA1, CA3 e CA4.
- [x] **T3** · Esconder rascunhos das consultas públicas do catálogo — R3 · CA1 · AB#712
  - O perfil público da carta (CCD030) já esconde rascunhos; falta a busca e as demais consultas públicas do catálogo.
  - Pronto quando: as consultas públicas só devolvem cartas `ACTIVE`.
- [x] **T4** · Criar verso padrão, aviso de duplicata e tamanho mínimo da imagem — R9–R11 · CA5–CA7, CA11 · AB#713
  - Pronto quando: os testes cobrem CA5 e CA7 e a rota de duplicatas responde.
- [x] **T5** · Criar rotas de publicar e de duplicatas — R1 · CA8 · AB#714
  - Pronto quando: as rotas aparecem no `/docs` e respondem `403` para quem não é ADMIN.

## Frontend — `apps/cromocard-frontend`, branch `feature/610-salvar-rascunho-de-carta`

- [x] **T6** [P] · Criar api, queries e schemas do rascunho — R2–R6, R10 · AB#715
  - Pronto quando: o typecheck passa.
- [x] **T7** · Acrescentar Salvar como Rascunho, publicar, ano e verso padrão no formulário de carta — R2, R5, R6, R8, R9, R11 · CA1, CA4, CA5 · AB#716
  - Pronto quando: `CardForm.spec.tsx` cobre salvar rascunho e publicar com campo vazio.
- [x] **T8** · Acrescentar filtro de rascunhos, excluir rascunho e aviso de duplicata na lista — R4, R7, R10 · CA2, CA6 · AB#717
  - Pronto quando: `CatalogPage.spec.tsx` cobre CA2 e CA6.

## Fechamento — workspace

- [ ] **T9** · Atualizar os ponteiros `apps/*` e marcar a spec como `Implementada` · AB#718
  - Pronto quando: os PRs dos apps estão mergeados em `develop` e o índice de `specs/README.md` foi atualizado.

## Cobertura

| Requisito | Tarefas |
|---|---|
| R1 | T5 |
| R2 | T1, T2, T6, T7 |
| R3 | T3, T6 |
| R4 | T6, T8 |
| R5, R6 | T2, T6, T7 |
| R7 | T8 |
| R8 | T1, T7 |
| R9 | T1, T4, T7 |
| R10 | T4, T6, T8 |
| R11 | T4, T7 |
| R12 | T2, T7 |

## Fora desta spec (anotado na revisão de 29/11/2026)

- `npm run db:migrate` falha ao recriar o banco sombra ("relation listings does not exist"): a ordem das migrations
  não fecha. A migration `add_release_year_to_cards_table` foi escrita no formato do Prisma e conferida com
  `prisma migrate diff`. Corrigir numa tarefa própria do backend.
- `tests/integration/global-notifications.spec.ts` falha às vezes quando todos os testes rodam juntos e passa sozinho.
  Corrigir numa tarefa própria do backend.
- A cadeia de categorias do verso padrão no formulário usa a primeira página de 100 categorias, o mesmo limite da API
  (`pageSize` máximo 100) e do seletor de franquia. A API grava o verso certo ao publicar mesmo acima disso.
