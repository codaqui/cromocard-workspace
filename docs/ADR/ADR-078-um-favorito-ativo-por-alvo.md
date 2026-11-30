# ADR-078 — Um favorito ativo por alvo, com índice único parcial, `CHECK` de alvo único e rotas em `/me/favorites`

- **Status:** Aceito (validado pelo PO, Felipe Consulim, em 2026-11-30)
- **Data:** 2026-11-28 (rotas e `PUT` acrescentados em 2026-11-29)
- **Decisores:** Daniel Andrade (proposta, na CCD056 Favoritar Carta, lacuna L1; rotas e `PUT` na CCD055 Favoritar Álbum, lacuna L8); validação: Felipe Consulim (PO), na revisão de codaqui/cromocard-workspace#78
- **Complementa:** ADR-015 (soft delete), ADR-032 (alvo polimórfico de `favorites`) e ADR-011 (exceção ao "`PUT` não é usado", item 6)

## Contexto

A tabela `favorites` guarda o favorito de álbum, carta ou grupo com a coluna `type` e três FKs opcionais
(`album_id`, `card_id`, `group_id`), das quais só uma é preenchida (ADR-032). Desfavoritar é soft delete
(`deleted_at = now()`, ADR-015). O DBML não tem índice único, e o ADR-032 deixou em aberto como garantir a regra
"exatamente um alvo".

Sem índice, duas chamadas de favoritar ao mesmo tempo gravam dois favoritos ativos da mesma carta (CCD056, CA3), e
favoritar de novo depois de desfavoritar não tem regra: restaurar a linha antiga ou criar outra. A mesma pergunta
está aberta na CCD055 (L2) e na CCD057 (L3).

O plano da CCD056 expôs o favorito em `/api/v1/favorites/:type/:id`, com `PUT` para favoritar. O ADR-011 põe os
recursos do usuário logado em `/me` e diz que o `PUT` não é usado.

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
6. **Exponha os favoritos em `/api/v1/me/favorites`**, porque são recursos do usuário logado (ADR-011, URLs), com o alvo
   no caminho (`:type` = `cards`, `albums` ou `groups`):
   - `GET /me/favorites/summary`: a contagem por tipo;
   - `GET /me/favorites/:type`: a lista de um tipo, paginada (`?q=&page=&pageSize=`);
   - `GET /me/favorites/:type/:id`: o estado (`{ favorited }`);
   - `PUT /me/favorites/:type/:id`: favoritar, respondendo `200` com `{ favorited: true }`;
   - `DELETE /me/favorites/:type/:id`: remover, respondendo `204`.

   O `PUT` é uma **exceção registrada ao "`PUT` não é usado" do ADR-011**: favoritar é idempotente (item 3), e o mesmo
   `PUT` repetido deixa o mesmo estado sem criar duplicata. Fora dos favoritos, a regra do ADR-011 continua valendo.

## Alternativas consideradas

- **Restaurar a mesma linha** (índice único sem filtro, refavoritar zera o `deleted_at`): uma linha por par para
  sempre, mas perde o histórico de quando o usuário favoritou e desfavoritou, e foge do padrão de soft delete dos
  outros índices parciais (ADR-062, ADR-063).
- **Só validar na aplicação** (consultar antes de gravar): não resiste a duas chamadas simultâneas.

## Consequências

- O DER ganha o bloco `indexes` em `favorites` (no `01-diagrama-entidades.dbml` e no `03-der-completo.dbml`, como os
  índices parciais do ADR-062 e do ADR-063) e a nota do `CHECK`. A contagem de tabelas e FKs não muda.
- `PUT /api/v1/me/favorites/:type/:id` pode ser chamado de novo sem efeito colateral; o frontend não precisa evitar
  clique duplo.
- A exceção ao ADR-011 vale só para os favoritos e fica registrada aqui; o ADR-011, aceito, não muda.
- O índice parcial e o `CHECK` são escritos em SQL na migration, porque o Prisma não declara índice com `WHERE` nem
  `CHECK` no `schema.prisma`.

## Referências

- `specs/CCD056-favoritar-carta/spec.md` (L1, R7, CA3)
- `specs/CCD055-favoritar-album/spec.md` (L2, L8)
- `docs/Diagramas/DER/03-der-completo.dbml` (tabela `favorites`)
- ADR-011, ADR-015, ADR-032, ADR-062
