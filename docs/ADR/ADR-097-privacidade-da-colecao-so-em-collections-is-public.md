# ADR-097 — Privacidade da coleção só em `collections.is_public`

- **Status:** Proposto
- **Data:** 2026-12-01
- **Decisores:** Felipe Consulim (PO, decisão L1 da CCD051), Gabriel Nascimento

## Contexto

O DER tinha duas colunas para a mesma escolha do cliente: `profiles.portfolio_privacy` (enum `privacy`, default
`PUBLIC`) e `collections.is_public` (default `false`). A chave "Coleção pública" da página Configurações (CCD051) e o
interruptor do modal de compartilhar (CCD012) mudam a mesma coisa. Duas colunas deixam a regra ambígua (qual vale
quando divergem?) e obrigam toda consulta pública a ler as duas. Nenhuma regra usava `portfolio_privacy` (só o seed gravava o campo).

## Decisão

- Guarde a privacidade da coleção só em `collections.is_public`, com o default `false` do DBML: a coleção nasce privada.
- Tire `profiles.portfolio_privacy` e o enum `privacy` dos três `.dbml` e do banco (migration
  `drop_profiles_portfolio_privacy` no backend).
- A chave grava na hora (`PATCH /api/v1/collections/me/privacy`), sem botão de salvar.
- Com `is_public = false`, as consultas públicas (perfil público, link de compartilhar) escondem os álbuns e as cartas
  do dono; o perfil continua na busca. Elas usam o helper `isCollectionVisibleTo(ownerId, viewerId)` do domínio
  `collection`, que responde `true` para o dono ou quando a coleção é pública.

## Alternativas consideradas

- **Só `profiles.portfolio_privacy`:** a privacidade ficaria longe da coleção, que é o que ela protege, e o
  `share_link` da CCD012 continuaria em outra tabela.
- **Manter as duas, uma sobrepondo a outra:** a regra ficaria implícita e fácil de quebrar.

## Consequências

- Uma coluna, uma regra; o modal de compartilhar e a página Configurações leem e gravam o mesmo valor.
- Contas sem linha em `collections` são tratadas como privadas; a linha é criada (`upsert`) quando a chave muda.
- O default `false` muda o comportamento esperado antes pelo `profiles` (`PUBLIC`): quem quiser aparecer liga a chave.
- O print `.png` do DER precisa ser regerado no dbdiagram.io.

## Referências

- `specs/CCD051-configurar-privacidade-e-senha/spec.md` (L1, L2, L5)
- `docs/Casos-De-Uso/51-configurar-privacidade-e-senha.md` · `docs/Casos-De-Uso/12-compartilhar-colecao.md`
- `docs/Diagramas/DER/03-der-completo.dbml`
