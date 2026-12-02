# ADR-096 — "Até eu reativar" grava uma data distante fixa em `muted_until`

- **Status:** Proposto
- **Data:** 2026-12-01
- **Decisores:** Gabriel Nascimento; validação: Felipe Consulim (PO)
- **Relacionado:** CCD041 (L2 da spec), ADR-015 (soft delete e restauração)

## Contexto

A CCD041 deixa o membro silenciar um grupo por 1 hora, 8 horas, 1 semana ou "até eu reativar". O DBML guarda o
silêncio em `group_members.muted_until` (`timestamptz`, nulo = sem silêncio), e não tem coluna para "sem prazo". O PO
decidiu (01/12/2026) não criar coluna nova.

## Decisão

**"Até eu reativar" grava `muted_until = 9999-12-31T23:59:59.000Z`**, uma constante única do backend
(`MUTED_UNTIL_REACTIVATED`). O grupo está silenciado quando `muted_until > now()`; reativar volta a coluna para nulo. A
API devolve `mutedUntil` e `untilReactivated` (`true` quando o valor é a constante), para a tela não comparar datas.
Quem sai do grupo e volta tem `muted_until` zerado ao restaurar a linha (L11).

## Alternativas consideradas

- **Coluna booleana `muted_indefinitely`:** clara, mas muda o DBML e duplica o estado em duas colunas.
- **`infinity` do PostgreSQL:** o Prisma e o `Date` do JavaScript não representam `infinity`.
- **Silêncio sem prazo como `muted_until` nulo:** colide com "não silenciado".

## Consequências

- A regra "silenciado" é uma comparação só (`muted_until > now()`), igual para todos os períodos, sem job de expiração.
- Quem lê o banco direto vê o ano 9999; a constante e este ADR explicam o valor.

## Referências

- `specs/CCD041-silenciar-notificacoes-de-grupo/` (L2) e `docs/Casos-De-Uso/41-silenciar-notificacoes-de-grupo.md`.
- `apps/cromocard-backend/src/domains/community/groups/group-mute.ts`.
