# ADR-080 — Trava da linha do pedido na compra da etiqueta

- **Status:** Aceito (validado pelo PO, Felipe Consulim, em 2026-11-30)
- **Data:** 2026-11-29
- **Decisores:** Daniel Andrade, na especificação da CCD109 (Gerar Etiqueta de Envio)
- **Complementa:** ADR-077 (item 3) e ADR-067 (item 4)

## Contexto

Na CCD109, o vendedor confirma "Gerar etiqueta" e a API compra a etiqueta no Melhor Envio, que debita o valor do frete
do saldo da conta da plataforma. Dois cliques, duas abas ou um reenvio da requisição podem chegar juntos para o mesmo
pedido.

O ADR-077 torna as transições de pedido idempotentes com um `updateMany` condicionado ao status atual. Isso basta quando
a transição é só uma escrita no banco. Aqui a escrita vem depois de uma chamada externa que custa dinheiro: com o update
condicional, as duas requisições compram uma etiqueta cada e só a segunda perde no update, deixando uma etiqueta paga
sem pedido.

## Decisão

1. **Compre a etiqueta com a linha do pedido travada.** O service abre uma transação, lê o pedido com
   `SELECT … FOR UPDATE` e confere, dentro da trava, que ele é do vendedor, está `PAID` e não tem `shipping_label_id`.
   Só então chama o `ShippingProvider` e grava `SHIPPED`, a etiqueta, o rastreio e `shipped_at` na mesma transação.
2. **A segunda requisição espera e recebe `422 INVALID_ORDER_STATUS`.** Quando a primeira termina, a segunda lê o
   pedido já `SHIPPED` e não chama o provider.
3. **Recusa ou falha do provider desfaz a transação.** O pedido continua `PAID`, sem etiqueta, e a trava é solta.
4. **A transação tem tempo-limite.** O tempo-limite da chamada ao provider fica abaixo do tempo-limite da transação,
   para a trava nunca durar mais que a compra.
5. **O e-mail ao comprador sai depois do commit**, como os e-mails de pagamento da CCD072.

## Alternativas consideradas

- **Update condicional depois da compra (ADR-077):** dispensa ADR novo, mas compra duas etiquetas na corrida, e a
  segunda tem que ser cancelada no Melhor Envio.
- **`pg_advisory_xact_lock` pelo id do pedido:** funciona igual, mas a trava fica fora da linha e é mais difícil de ver
  em quem lê o código; o `FOR UPDATE` trava exatamente o registro que muda.
- **Status intermediário ("gerando etiqueta"):** muda o enum `order_status` e o DER, e um pedido parado nesse status
  depois de uma queda precisaria de rotina para voltar a `PAID`.

## Consequências

- Uma conexão do pool fica presa enquanto o Melhor Envio responde, limitada pelo tempo-limite da chamada.
- O teste de integração dispara duas compras simultâneas do mesmo pedido e confere uma etiqueta só no provider falso.
- Outras ações que chamem um provider pago antes de mudar o pedido seguem este ADR; as que só escrevem no banco
  continuam com o update condicional do ADR-077.

## Referências

- `docs/Casos-De-Uso/109-gerar-etiqueta-de-envio.md` (FP 5 e 6, FA 1)
- `specs/CCD109-gerar-etiqueta-de-envio/spec.md` (L14, CA10)
- ADR-067 (item 4), ADR-077
