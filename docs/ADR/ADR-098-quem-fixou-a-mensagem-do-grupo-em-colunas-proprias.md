# ADR-098 — Quem fixou a mensagem do grupo fica em `group_messages.pinned_by_id` e `pinned_at`

- **Status:** Proposto
- **Data:** 2026-12-02
- **Decisores:** Lucca Rocha; validação: Felipe Consulim (PO)
- **Relacionado:** CCD043 (L15 e L22 da spec), CCD044 (indicador da fixada), ADR-014 (UUID v7), ADR-016 (colunas de tempo)

## Contexto

A CCD043 deixa o administrador do grupo fixar e desafixar a mensagem importante. O PO decidiu (01/12/2026, L15) que
cada grupo tem uma mensagem fixada por vez e que o sistema guarda quem a fixou, porque o chat do Figma mostra "FIXADA
POR @ADMIN_SP". O DBML só tinha `group_messages.pinned` (`boolean`), sem onde guardar quem fixou nem quando.

## Decisão

**Acrescente duas colunas opcionais a `group_messages`: `pinned_by_id` (`uuid`, FK para `users.id`) e `pinned_at`
(`timestamptz`).** Fixar grava `pinned = true`, quem fixou e a hora; desafixar volta as três para `false`, nulo e
nulo. Fixar outra mensagem desafixa a anterior do grupo na mesma transação, com o grupo travado
(`SELECT … FOR UPDATE`), para nunca ficarem duas fixadas. Os três `.dbml`, o diagrama de classes e o README do DER
mudam juntos, e o backend ganha a migration `add_group_messages_pinned_by`.

## Alternativas consideradas

- **Tabela `group_pinned_messages`:** permitiria várias fixadas e o histórico, mas o PO quer uma por grupo; seria
  tabela e FK novas para um dado que cabe na própria mensagem.
- **Guardar quem fixou no `audit_logs`:** o log de auditoria é das ações administrativas da plataforma (ADR-034), e o
  chat precisaria consultá-lo a cada abertura.
- **Não guardar quem fixou:** o indicador do chat perderia o "fixada por", que o PO aprovou.

## Consequências

- O cabeçalho do chat (CCD044) e a resposta de fixar leem quem fixou sem consulta extra.
- `group_messages` passa a ter duas FKs para `users` (`author_id` e `pinned_by_id`): no Prisma, as relações ganham
  nome (`GroupMessageAuthor` e `GroupMessagePinnedBy`).
- O DER passa a ter 88 chaves estrangeiras; os prints `.png` do DER precisam ser tirados de novo no dbdiagram.io.

## Referências

- `specs/CCD043-criar-e-administrar-grupo/` (L15, L22) e `docs/Casos-De-Uso/43-criar-e-administrar-grupo.md` (FA 5–6).
- `docs/Diagramas/DER/03-der-completo.dbml` (`group_messages`).
- `apps/cromocard-backend/database/migrations/20261202090000_add_group_messages_pinned_by/migration.sql`.
