# ADR-086 — Remover carta da coleção grava faltante, sem exclusão lógica

- **Status:** Proposto (aguardando validação do PO)
- **Data:** 2026-11-30
- **Decisores:** Lucca Rocha (proposta, na CCD018, L6); validação: Felipe Consulim (PO)
- **Complementa:** ADR-015 (o Contexto dele cita a CCD018 entre as exclusões com `deleted_at`; remover a carta não exclui a linha)

## Contexto

O ADR-015 lista Remover Carta (CCD018) entre os casos de uso que excluem dados com `deleted_at`. O caso de uso 18,
porém, não tira a carta da coleção: ele subtrai a quantidade e, quando ela chega a zero, muda o status para
`Faltante` (FP 3). A CCD014 (L3, L4) também definiu que `collection_cards.quantity` é o número de unidades e que uma
carta sem linha conta como faltante.

Se "Remover" preenchesse `deleted_at`, a mesma carta faltante teria duas representações (linha `MISSING` com 0 ou
linha excluída), e a contagem de faltantes, o progresso do álbum (CCD019) e a trava de exclusão do catálogo (CCD061)
teriam de tratar os dois casos.

## Decisão

1. Remover a carta da coleção (a lixeira da CCD018, ou o "−" na última unidade) grava `status = MISSING` e
   `quantity = 0` na linha de `collection_cards`, sem preencher `deleted_at`.
2. O `deleted_at` de `collection_cards` fica para as exclusões em lote das marcações de um álbum: remover o álbum da
   coleção (CCD011, R4) e resetar o progresso (CCD035, R5). Marcar a carta de novo restaura a linha (ADR-015, item 7).
3. A citação da CCD018 no contexto do ADR-015 passa a ser lida à luz deste ADR. O ADR-015 não é editado.

## Alternativas consideradas

- **Preencher `deleted_at`, como cita o ADR-015.** Contraria o caso de uso 18 (FP 3) e cria duas formas de
  representar a mesma carta faltante.
- **Apagar a linha fisicamente.** Proibido pelo ADR-015, item 1.

## Consequências

- Uma carta faltante é sempre a linha `MISSING` com 0, ou a ausência de linha para carta nunca marcada (CCD014, L3).
- Contagens, progresso e a trava do catálogo não precisam olhar `deleted_at` para saber se a carta foi removida.
- A carta removida continua contando como "usada em coleções" na trava da CCD061 enquanto a linha existir, como já
  acontece com a carta marcada "Falta" (CCD014, R12); o PO confirma esse efeito ao validar este ADR.

## Referências

- `docs/Casos-De-Uso/18-remover-carta.md`, FP 3
- ADR-015 (soft delete), ADR-016
- `specs/CCD018-remover-carta/spec.md`, L6; `specs/CCD014-marcar-carta-como-possuo/spec.md`, L3 e L4
- `specs/CCD011-remover-album/spec.md`, R4; `specs/CCD035-resetar-progresso-do-album/spec.md`, R5
