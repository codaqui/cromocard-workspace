# ADR-092 — Índice das contagens de cartas ativas do dashboard

- **Status:** Aceito (validado pelo PO, Felipe Consulim, em 2026-12-01)
- **Data:** 2026-12-01
- **Decisores:** Lucas Lima (infraestrutura); validação: Felipe Consulim (PO)
- **Complementa:** ADR-082 (índices do catálogo)

## Contexto

O teste de carga de 01/12/2026 ([teste-de-carga.md](../Infraestrutura/teste-de-carga.md), seção 13; ADR-065) mostrou
que as contagens do dashboard perderam o índice. O rascunho de carta (PR #59 do backend) passou a filtrar
`status = 'ACTIVE'` na contagem total e na de cartas novas (`catalog-cards.repository.ts`, `count` e
`countCreatedSince`). Cada uma passou a ler a tabela inteira, ~105 ms por chamada, duas vezes a cada abertura do
dashboard.

## Decisão

**Crie o índice B-tree `idx_cards_status_created_at` em `cards (status, created_at)`, parcial com `deleted_at IS NULL`**,
para a contagem de cartas ativas e a de cartas ativas criadas desde uma data. O `status` entra como coluna, e não no
`WHERE` do índice: o Prisma manda o status como parâmetro (`$1`), e no plano genérico de uma consulta preparada o
PostgreSQL não consegue provar que `$1 = 'ACTIVE'` atende o predicado de um índice parcial; medido na réplica, o índice
com `status = 'ACTIVE'` no predicado não era usado sob carga. Declare o índice no `schema.prisma` e registre-o nos dois
`.dbml` que guardam índices, com o mesmo nome.

## Alternativas consideradas

- **Índice parcial com `status = 'ACTIVE'` no predicado:** usado com valor literal, ignorado no plano genérico das
  consultas preparadas.
- **Guardar as contagens em cache, como a por categoria (ADR-083 e ADR-090):** esconde o custo, mas o dashboard
  mostraria números atrasados e a consulta continuaria lendo a tabela inteira a cada expiração.
- **Sem índice:** ~105 ms por contagem, cerca de 15% do tempo do banco no pico.

## Consequências

- Na réplica (seção 13), as duas contagens caíram de ~105 ms para ~27 ms com plano genérico (`EXPLAIN` com
  `force_generic_plan`).
- Cada escrita em `cards` atualiza mais um índice B-tree, barato perto dos GIN do ADR-082.

## Referências

- [ADR-082](ADR-082-indices-de-busca-do-catalogo-com-pg-trgm.md) — índices do catálogo.
- [ADR-090](ADR-090-cache-da-contagem-por-categoria-sem-limpeza-por-escrita.md) — o ajuste do cache, medido no mesmo teste.
- [ADR-065](ADR-065-teste-de-carga-com-k6.md) e a seção 13 de [teste-de-carga.md](../Infraestrutura/teste-de-carga.md).
- `apps/cromocard-backend/src/domains/catalog/catalog-cards.repository.ts` e `prisma/schema.prisma`.
