# ADR-078 — Um favorito ativo por alvo, com índice único parcial e `CHECK` de alvo único

- **Status:** Proposto
- **Data:** 2026-11-28
- **Decisores:** Daniel Andrade (proposta, na CCD056 Favoritar Carta, lacuna L1)
- **Complementa:** ADR-015 (soft delete) e ADR-032 (alvo polimórfico de `favorites`)

## Contexto

A tabela `favorites` guarda o favorito de álbum, carta ou grupo com a coluna `type` e três FKs opcionais
(`album_id`, `card_id`, `group_id`), das quais só uma é preenchida (ADR-032). Desfavoritar é soft delete
(`deleted_at = now()`, ADR-015). O DBML não tem índice único, e o ADR-032 deixou em aberto como garantir a regra
"exatamente um alvo".

Sem índice, duas chamadas de favoritar ao mesmo tempo gravam dois favoritos ativos da mesma carta (CCD056, CA3), e
favoritar de novo depois de desfavoritar não tem regra: restaurar a linha antiga ou criar outra. A mesma pergunta
está aberta na CCD055 (L2) e na CCD057 (L3).

## Decisão

1. **Crie um índice único parcial por alvo**, só entre os favoritos ativos:
   `(user_id, album_id)`, `(user_id, card_id)` e `(user_id, group_id)`, todos com `WHERE deleted_at IS NULL`. Como as
   FKs vazias são `NULL`, cada índice só pesa nas linhas do seu tipo.
2. **Favoritar de novo cria outra linha.** A linha desfavoritada fica no histórico, com o `deleted_at` preenchido, e
   não é restaurada.
3. **Favoritar é idempotente.** A API grava com `INSERT … ON CONFLICT DO NOTHING` contra o índice parcial e
   responde o mesmo estado (`favorited: true`) quando o favorito já existe. Duas chamadas simultâneas terminam com um
   só favorito ativo.
4. **Garanta o alvo único no banco** com um `CHECK` na migration: `num_nonnulls(album_id, card_id, group_id) = 1` e o
   alvo preenchido conforme o `type` (`ALBUM` → `album_id`, `CARD` → `card_id`, `GROUP` → `group_id`).
5. **Crie a tabela inteira na primeira user story que a usa** (a CCD056), com os três índices e o `CHECK`. A CCD055 e
   a CCD057 só acrescentam os seus alvos na aplicação.

## Alternativas consideradas

- **Restaurar a mesma linha** (índice único sem filtro, refavoritar zera o `deleted_at`): uma linha por par para
  sempre, mas perde o histórico de quando o usuário favoritou e desfavoritou, e foge do padrão de soft delete dos
  outros índices parciais (ADR-062, ADR-063).
- **Só validar na aplicação** (consultar antes de gravar): não resiste a duas chamadas simultâneas.

## Consequências

- O DER ganha o bloco `indexes` em `favorites` (só no `03-der-completo.dbml`, como os outros índices) e a nota do
  `CHECK`. A contagem de tabelas e FKs não muda.
- `PUT /favorites/:type/:id` pode ser chamado de novo sem efeito colateral; o frontend não precisa evitar clique duplo.
- O índice parcial e o `CHECK` são escritos em SQL na migration, porque o Prisma não declara índice com `WHERE` nem
  `CHECK` no `schema.prisma`.

## Referências

- `specs/CCD056-favoritar-carta/spec.md` (L1, R7, CA3)
- `docs/Diagramas/DER/03-der-completo.dbml` (tabela `favorites`)
- ADR-015, ADR-032, ADR-062
