# Tarefas — CCD106 Salvar Rascunho de Carta

- **Plano:** [plano.md](plano.md) · **User story:** AB#610
- Ordem de execução de cima para baixo. `[P]` = pode ser feita em paralelo com a anterior.
- T1 a T8 estão no código dos PRs codaqui/cromocard-backend#59 e codaqui/cromocard-frontend#45. Pela regra do SDD, o `[x]`
  delas entra na T9, junto com os ponteiros `apps/*`, depois do merge desses PRs.

## Backend — `apps/cromocard-backend`, branch `feature/610-salvar-rascunho-de-carta`

- [ ] **T1** · Criar migration do ano em cards — R2, R8 · AB#710
  - Só depois do merge da CCD030 (PR codaqui/cromocard-backend#47), que já cria `cards.status` e o enum `card_status`:
    esta tarefa cria só a migration `add_release_year_to_cards_table`; o verso padrão já existe em `global_settings`.
  - Pronto quando: `release_year` existe e `status` continua o da CCD030 (sem migration duplicada).
- [ ] **T2** · Criar rascunho e publicação de carta com auditoria — R2, R5, R6, R12 · CA1, CA3, CA4, CA10, CA13, CA15, CA16 · AB#711
  - Pronto quando: `catalog.service.spec.ts` e `admin-catalog-drafts.spec.ts` cobrem CA1, CA3, CA4, CA10, CA13, CA15 e CA16
    (publicação condicional na mesma transação do log, ADR-089).
- [ ] **T3** · Esconder rascunhos das consultas públicas do catálogo — R3 · CA1, CA14 · AB#712
  - O perfil público da carta (CCD030) já esconde rascunhos; falta a busca e as demais consultas públicas do catálogo.
  - Pronto quando: as consultas públicas e as contagens do Dashboard só consideram cartas `ACTIVE`, pela regra única de
    `catalog/card-options/visible-card.ts`.
- [ ] **T4** · Criar verso padrão, aviso de duplicata e tamanho mínimo da imagem — R9–R11 · CA5–CA7, CA11, CA17 · AB#713
  - Pronto quando: os testes cobrem CA5, CA7, CA11 e CA17, a rota de duplicatas responde e o verso padrão é lido pelo
    `SettingsStore` (ADR-089).
- [ ] **T5** · Criar rotas de publicar e de duplicatas — R1 · CA8 · AB#714
  - Pronto quando: as rotas aparecem no `/docs` e respondem `403` para quem não é ADMIN.

## Frontend — `apps/cromocard-frontend`, branch `feature/610-salvar-rascunho-de-carta`

- [ ] **T6** [P] · Criar api, queries e schemas do rascunho — R2–R6, R9, R10 · AB#715
  - Pronto quando: o typecheck passa.
- [ ] **T7** · Acrescentar Salvar como Rascunho, publicar, ano e verso padrão no formulário de carta — R2, R5, R6, R8, R9, R11, R12, R13 · CA1, CA3, CA4, CA5, CA10, CA11, CA13, CA19, CA20, CA21 · AB#716
  - Pronto quando: `CardFormModal.spec.tsx` cobre salvar rascunho, publicar com campo vazio, o `409` com três dígitos, o
    Enter e o clique duplo em "Confirmar", e o formulário bate com os frames `278-3246` e `832-7170`.
- [ ] **T8** · Acrescentar filtro de rascunhos, excluir rascunho e aviso de duplicata na lista — R4, R7, R10, R13 · CA2, CA6, CA9, CA12, CA18, CA22–CA24 · AB#717
  - Pronto quando: `CatalogAdminPage.spec.tsx`, `CardFormModal.spec.tsx` e `DeleteCatalogItemDialog.spec.tsx` cobrem CA2,
    CA6, CA9, CA12 e CA18, e as telas batem com os frames `832-7887`, `832-4379` e `832-5330`.

## Fechamento — workspace

- [ ] **T9** · Atualizar os ponteiros `apps/*`, marcar T1 a T8 e a spec como `Implementada` · AB#718
  - Pronto quando: os PRs dos apps estão mergeados em `develop`, o PO validou L7–L28 e o índice de `specs/README.md` foi
    atualizado.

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
| R9 | T1, T4, T6, T7 |
| R10 | T4, T6, T8 |
| R11 | T4, T7 |
| R12 | T2, T7 |
| R13 | T7, T8 |

## Fora desta spec (anotado nas revisões de 29 e 30/11/2026)

- `npm run db:migrate` falha ao recriar o banco sombra ("relation listings does not exist"): a ordem das migrations
  não fecha. A migration `add_release_year_to_cards_table` foi escrita no formato do Prisma e conferida com
  `prisma migrate diff`. Corrigir numa tarefa própria do backend.
- `tests/integration/global-notifications.spec.ts` falha às vezes quando todos os testes rodam juntos e passa sozinho.
  Corrigir numa tarefa própria do backend.
- ~~A cadeia de categorias do verso padrão no formulário usa a primeira página de 100 categorias~~: obsoleto, o formulário
  busca todas as páginas (L14). Um `effectiveBackImageUrl` vindo da API, sugerido na revisão, não foi feito porque mudaria
  o contrato.
- A importação CSV (`catalog-import.repository.ts`) cria carta `ACTIVE` sem a frente e sem o verso padrão, contra R5 e R9;
  já existia antes desta story. Corrigir numa tarefa própria do backend.
