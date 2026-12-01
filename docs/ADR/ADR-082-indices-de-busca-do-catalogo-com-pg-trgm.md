# ADR-082 — Índices de busca e de filtro do catálogo com `pg_trgm`

- **Status:** Aceito (validado pelo PO em 01/12/2026)
- **Data:** 2026-11-30
- **Decisores:** Lucas Lima (infraestrutura); validação: Felipe Consulim (PO)

## Contexto

O teste de carga da fase 1 ([teste-de-carga.md](../Infraestrutura/teste-de-carga.md), seção 13; ADR-065) rodou a
réplica de produção com 180 mil cartas. A listagem do catálogo do BackOffice (`GET /api/v1/admin/catalog/cards`,
`src/domains/catalog/catalog-cards.repository.ts`) busca com `contains` + `mode: 'insensitive'` em `name`, `number` e
`code`, que o Prisma traduz em `ILIKE '%termo%'`. Esse filtro não usa índice B-tree, e a tabela `cards` só tem índices em
`id`, `code` (único parcial, ADR-063) e `(album_id, number)`. Também não há índice para os filtros por
`category_id` e `rarity_id`, nem para a contagem de cartas por categoria.

Resultado medido: cada busca faz *seq scan* nas 180 mil linhas (~250 ms de CPU), e a 34,7 req/s (a média da meta) o
PostgreSQL chegou a 200% de CPU, esgotou o pool de conexões e a API devolveu 16% de erros 500. Com os índices abaixo,
criados à mão na réplica, a mesma busca caiu para 13 ms e a carga média passou sem erro, com o p95 de leitura caindo de
6,25 s para 148 ms. Uma meta ainda reprovou: a fila, com 57 iterações descartadas (meta 0) e o p99 perto de 1 s.

## Decisão

1. Habilite a extensão `pg_trgm` do PostgreSQL numa migration do backend (`CREATE EXTENSION IF NOT EXISTS pg_trgm`).
   Ela já vem na imagem oficial `postgres:18-alpine`, sem instalar nada.
2. Crie índices GIN com `gin_trgm_ops` em `cards.name`, `cards.number` e `cards.code`, parciais com
   `WHERE deleted_at IS NULL`, como o resto das consultas (ADR-015).
3. Crie índices B-tree parciais (`WHERE deleted_at IS NULL`) em `cards.category_id` e `cards.rarity_id`.
4. Declare os índices e a extensão no `schema.prisma` (`@@index` com `type: Gin`, `ops: raw("gin_trgm_ops")` e
   `where: raw("deleted_at IS NULL")`, com os previews `partialIndexes` e `postgresqlExtensions`), para a migration sair
   do próprio Prisma e o próximo `prisma migrate dev` não gerar um `DROP INDEX` por drift. O `03-der-completo.dbml`
   e o `01-diagrama-entidades.dbml` registram cada um no bloco `indexes` da tabela `cards`, com o mesmo nome da
   migration (`idx_cards_name_trgm`, `idx_cards_number_trgm`, `idx_cards_code_trgm`, `idx_cards_category_id` e
   `idx_cards_rarity_id`) e a nota deste ADR.
5. A consulta da API não muda: o planejador do PostgreSQL passa a usar os índices sozinho para `ILIKE '%termo%'`.

## Alternativas consideradas

- **Busca textual completa (`tsvector` + índice GIN):** melhor para frases e relevância, mas não encontra pedaços de
  palavras ("Pika" em "Pikachu") nem de códigos ("SV01"), que é o que a tela de catálogo faz hoje; exigiria mudar a
  consulta e o contrato.
- **Busca só por prefixo (`LIKE 'termo%'` com `text_pattern_ops`):** índice B-tree mais barato, mas muda o
  comportamento da busca (deixa de achar no meio do nome).
- **Motor de busca externo (Meilisearch, Elasticsearch):** resolve busca e relevância, mas é mais um serviço para
  operar e sincronizar num servidor com 15 GiB e um HDD; desproporcional para o tamanho do catálogo.
- **Não fazer nada até haver usuários:** o teste mostra que o catálogo cai antes da média da meta, com um volume de
  dados próximo ao do protótipo.

## Consequências

- A busca e os filtros do catálogo deixam de fazer *seq scan* em `cards`, e o custo passa a acompanhar o número de
  resultados. O gargalo seguinte passa a ser a contagem por categoria (ADR-083) e a listagem com ordenação por álbum.
- Cada escrita em `cards` atualiza mais cinco índices; os GIN de trigramas são os mais caros. No teste, o p95 das
  escritas ficou em 132 ms na carga média; a confirmação no HDD do servidor fica para a fase 2b.
- Os índices ocupam disco (alguns MB com 180 mil cartas) e a migration precisa criar a extensão antes deles.
- O backend passa a depender de mais um recurso em preview do Prisma (`postgresqlExtensions`), além do
  `partialIndexes` que já usava; numa atualização do Prisma, conferir se os dois continuam iguais.
- A extensão é criada pela migration, que roda com o usuário dono do banco (superusuário na imagem oficial e no CI).

## Referências

- [ADR-065](ADR-065-teste-de-carga-com-k6.md) — teste de carga com k6; resultados na seção 13 de
  [teste-de-carga.md](../Infraestrutura/teste-de-carga.md).
- [ADR-015](ADR-015-soft-delete.md), [ADR-063](ADR-063-codigo-de-carta-unico-entre-as-ativas.md) — soft delete e
  índice parcial.
- `apps/cromocard-backend/src/domains/catalog/catalog-cards.repository.ts` (`buildSearchFilter`).
