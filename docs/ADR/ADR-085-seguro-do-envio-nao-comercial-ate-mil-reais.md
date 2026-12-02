# ADR-085 — Seguro do envio não comercial limitado a R$ 1.000,00

- **Status:** Aceito (validado pelo PO, Felipe Consulim, em 2026-11-30)
- **Data:** 2026-11-30
- **Decisores:** Daniel Andrade, no teste da CCD109 com o sandbox do Melhor Envio
- **Complementa:** ADR-067 (itens 3 e 4)

## Contexto

O ADR-067 manda cotar o frete com o valor declarado igual ao preço da carta (item 3) e comprar a etiqueta como envio
**não comercial**, com declaração de conteúdo e sem nota fiscal (item 4). O código mandava o preço inteiro da carta
como valor segurado (`insurance_value`) na cotação e no carrinho.

No primeiro teste com o sandbox do Melhor Envio, em 30/11/2026, a etiqueta de uma carta de R$ 1.250,00 foi recusada:
"E-CRT-0001: O valor segurado em envios não comerciais não pode ser maior que R$ 1.000,00". A cotação aceitou o mesmo
valor, então o comprador pagava o frete e o vendedor não conseguia gerar a etiqueta. O seed e o marketplace têm cartas
bem acima disso (R$ 1.980,00, R$ 4.800,00).

## Decisão

1. Mande como valor segurado o preço da carta **até R$ 1.000,00**, na cotação e na etiqueta, com o mesmo teto nas
   duas, para o frete cobrado do comprador ser o da etiqueta comprada.
2. Mantenha o preço inteiro da carta como valor declarado na declaração de conteúdo (`products[].unitary_value`).
3. A carta acima de R$ 1.000,00 viaja com seguro parcial, até esse teto.

## Alternativas consideradas

- **Bloquear a etiqueta pelo Melhor Envio acima de R$ 1.000,00:** deixaria o vendedor sem como enviar justamente as
  cartas mais caras, depois de o comprador ter pago.
- **Envio comercial, com nota fiscal:** cobre o valor inteiro, mas exige nota fiscal do vendedor, que no CromoCard
  costuma ser pessoa física sem CNPJ.
- **Não mandar seguro:** a carta viajaria sem cobertura nenhuma em caso de extravio.

## Consequências

- Em extravio de carta acima de R$ 1.000,00, a indenização do Melhor Envio cobre só até esse valor.
- O teto fica numa constante do provider (`NON_COMMERCIAL_INSURANCE_CAP_IN_CENTS`) e vale para a cotação e para a
  etiqueta.
- Código: `apps/cromocard-backend/src/providers/shipping/melhor-envio.insurance.ts`, usado por
  `melhor-envio.quote.ts` e `melhor-envio.labels.ts`.

## Referências

- ADR-067 (itens 3 e 4)
- `specs/CCD109-gerar-etiqueta-de-envio/spec.md`
- `docs/Casos-De-Uso/109-gerar-etiqueta-de-envio.md`
