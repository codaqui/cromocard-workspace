# ADR-079 — O usuário remove notificações da própria central com soft delete

- **Status:** Aceito (validado pelo PO, Felipe Consulim, em 2026-11-29)
- **Data:** 2026-11-29
- **Decisores:** Daniel Andrade (proposta, na CCD054 Limpar Central de Notificações, lacuna L2); validação: Felipe Consulim (PO), na revisão de codaqui/cromocard-workspace#83
- **Substitui parcialmente:** ADR-015, item 4, só para `notifications`

## Contexto

O ADR-015 (item 4) lista `notifications` entre as tabelas que nunca são excluídas e, por isso, não teriam `deleted_at`.
Depois dele, o ADR-016 pôs as colunas de tempo, `deleted_at` incluída, em todas as tabelas, e o DBML e o `schema.prisma`
têm `notifications.deleted_at`. A central da CCD053 já filtra `deleted_at` nulo.

A CCD054 pede que o cliente limpe a central ("Limpar notificações", caso 54) e exclua uma notificação pelo menu ⋮
(frame `675-12111`). Isso é uma exclusão feita pelo próprio dono do dado, que o item 4 do ADR-015 não previa.

## Decisão

1. **Remover uma notificação da central é soft delete:** `deleted_at = now()`. A linha continua no banco, e a central, o
   sino e as contagens deixam de mostrá-la.
2. **Só o dono remove**, e só as próprias notificações: o `user_id` do token entra no `where` de toda remoção.
3. **Duas formas de remover:** limpar a central inteira (todas as notificações do usuário com `deleted_at` nulo, com
   ou sem filtro na tela) e excluir uma notificação.
4. **Não há restauração** pela interface: a confirmação de "Limpar notificações" avisa que a ação não pode ser desfeita.
5. **As notificações globais** (`global_notifications`) seguem o ADR-015: não são removidas pelo cliente.

## Alternativas consideradas

- **Excluir as linhas de verdade** (`DELETE`): perde o histórico que o item 4 do ADR-015 quis manter e foge do padrão de
  soft delete do projeto.
- **Coluna própria de "arquivada"**: duplica o papel do `deleted_at`, que já existe e já é filtrado pela central.

## Consequências

- O DER não muda: `notifications.deleted_at` já existe.
- O item 4 do ADR-015 deixa de valer para `notifications`; as outras tabelas da lista continuam sem exclusão.
- A remoção em lote é um `updateMany` só, sem ler as linhas antes.

## Referências

- `specs/CCD054-limpar-central-de-notificacoes/spec.md` (L2, R4, R11)
- ADR-015 (item 4), ADR-016
