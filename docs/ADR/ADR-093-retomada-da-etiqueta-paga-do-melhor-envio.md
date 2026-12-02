# ADR-093 — Retomada da etiqueta paga do Melhor Envio

- **Status:** Aceito (validado pelo PO, Felipe Consulim, em 2026-12-01, na revisão do backend#64)
- **Data:** 2026-12-01
- **Decisores:** Daniel Andrade (implementação), Felipe Consulim (PO, na revisão do backend#64), Lucas Lima
- **Complementa:** ADR-080 (itens 1 e 3)

## Contexto

O ADR-080 trava o pedido durante a compra da etiqueta (CCD109) e diz que, se o provider falhar, a transação é desfeita
e o pedido continua Pago, sem etiqueta (item 3), e que dentro da trava se confere que o pedido não tem
`shipping_label_id` (item 1).

No sandbox do Melhor Envio, a compra tem passos depois do pagamento: `/cart` e `/shipment/checkout` pagam a etiqueta, e
`/shipment/generate` e as consultas do rastreio vêm depois. Quando um desses passos falhava, o rollback apagava o id da
etiqueta já paga, e o novo clique do vendedor pagava uma segunda etiqueta. O Daniel mudou o código para guardar o id
(commits `44131ed` e `82caa86` do backend), e o PO aceitou a retomada na revisão do PR #64, em 01/12/2026.

## Decisão

1. Quando um passo depois do pagamento falha, guarde o `shipping_label_id` no pedido, que continua `PAID`, confirme a
   transação e devolva o erro ao vendedor depois do commit.
2. Na próxima tentativa, se o pedido Pago já tem `shipping_label_id`, retome a mesma etiqueta (`resumeLabel`: gerar e
   rastrear), sem pagar outra. A agência de postagem é a da primeira compra, e uma agência nova enviada na retomada é
   ignorada.
3. Se o Melhor Envio recusar a geração (`422 SHIPPING_LABEL_REJECTED`), apague o `shipping_label_id`: o pedido volta a
   Pago sem etiqueta, e a próxima tentativa compra uma nova. O id da etiqueta recusada vai para o log, para alguém
   cancelá-la no painel do Melhor Envio e receber o estorno na carteira.
4. O pedido Pago com etiqueta guardada continua atrasado depois de 48 h (R10 da CCD109): vale o status.
5. A impressão (`GET /sales/:id/shipping-label`) só vale para o pedido Enviado; o Pago com etiqueta guardada responde
   `404`.

## Alternativas consideradas

- **Manter o rollback do ADR-080:** cada falha depois do pagamento custa uma etiqueta paga a mais, e o vendedor não sabe.
- **Cancelar a etiqueta no Melhor Envio a cada falha:** devolve o dinheiro, mas a falha mais comum (o Melhor Envio fora
  do ar) também impede o cancelamento, e o cancelamento entra só com a CCD111.
- **Cancelar a etiqueta recusada pela API, na hora:** fica para quando o cancelamento da CCD111 estiver no `develop`;
  até lá, o log aponta a etiqueta para o cancelamento manual.

## Consequências

- Existe um estado novo, "Pago com etiqueta guardada", que o job de liberação (ADR-081) não toca, porque só olha pedidos
  Entregues.
- Uma etiqueta recusada fica paga na carteira do Melhor Envio até alguém cancelá-la no painel; o log traz o id.
- Os itens 1 e 3 do ADR-080 valem com esta exceção: o ADR-080 passa a ser lido junto com este.

## Referências

- [ADR-080](ADR-080-trava-do-pedido-na-compra-da-etiqueta.md) — trava do pedido na compra da etiqueta.
- `specs/CCD109-gerar-etiqueta-de-envio/spec.md`: R10, R27, CA25, CA27, L23 e L27.
- `apps/cromocard-backend/src/domains/marketplace/sales/shipping-label.service.ts` e
  `src/providers/shipping/melhor-envio.labels.ts`.
