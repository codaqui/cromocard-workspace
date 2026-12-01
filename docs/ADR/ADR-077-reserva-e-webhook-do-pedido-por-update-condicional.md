# ADR-077 — Reserva da carta e webhook do pedido por update condicional

- **Status:** Aceito (validado pelo PO, Felipe Consulim, em 2026-11-30)
- **Data:** 2026-11-28
- **Decisores:** Daniel Andrade (proposta, na especificação da CCD072 Comprar); validação: Felipe Consulim (PO), na revisão de codaqui/cromocard-workspace#77
- **Substitui parcialmente:** ADR-066, item 6 (a idempotência do webhook do pedido passa a ser pela transição de status, e não pelo id do evento)
- **Complementa:** ADR-071

## Contexto

O caso de uso 72 reserva a carta por 30 minutos ao criar o pedido (FP 6) e a devolve ao estoque quando o pagamento não
é concluído (FA 7). O DBML não tem coluna de reserva. "Esgotado" não é status: pela CCD030 (L12), é o anúncio `ACTIVE`
com `available_quantity = 0`. Duas pessoas podem tentar comprar a última unidade ao mesmo tempo.

O item 6 do ADR-066 manda processar cada webhook da Stripe uma vez só, pelo id do evento. O DBML não tem tabela de
eventos processados. O ADR-071 já resolveu o `account.updated` reconsultando a Stripe, sem tabela.

## Decisão

1. **Reservar é baixar a quantidade.** Criar o pedido roda, na mesma transação, um `UPDATE listings SET
   available_quantity = available_quantity - 1` condicionado a `status = 'ACTIVE'`, `available_quantity > 0` e
   `deleted_at IS NULL`. Zero linhas afetadas = a carta não está mais disponível (`422 LISTING_UNAVAILABLE`), e nada é
   gravado.
2. **Devolver é somar.** Cancelar o pedido por pagamento não concluído soma 1 à `available_quantity` na mesma transação
   que muda o pedido.
3. **Webhook idempotente pela transição.** Cada evento de pedido é um `updateMany` condicionado ao status atual:
   `checkout.session.completed` só leva a `PAID` um pedido `AWAITING_PAYMENT`, e `checkout.session.expired` só leva a
   `CANCELED` um pedido `AWAITING_PAYMENT`. O mesmo evento repetido, ou um `expired` depois de um `completed`, não
   encontra a linha e não muda nada, nem devolve a unidade duas vezes. A resposta é sempre `200`.
4. **O id do evento vai para o log**, com o tipo e o pedido, para auditoria.

## Alternativas consideradas

- **Coluna de reserva** (`listings.reserved_until` ou contagem de reservas): a quantidade só baixaria no pagamento, mas
  cada leitura de disponibilidade teria que descontar as reservas vencidas, e a corrida da última unidade continuaria.
- **Tabela de eventos processados** (`processed_webhook_events`): segue o item 6 do ADR-066 ao pé da letra, mas muda o
  DER e não evita a corrida entre um `completed` e um `expired` diferentes do mesmo pedido, que a transição condicionada
  evita.
- **Lock explícito** (`SELECT … FOR UPDATE`): funciona, mas o update condicional resolve com uma instrução só.

## Consequências

- Enquanto o pedido espera o pagamento, a carta aparece com a quantidade já baixada. Com 0, o anúncio fica
  "Indisponível" (R16 da CCD072) e sai da lista de outros anúncios (CCD030).
- Um evento de tipo novo precisa da sua própria transição condicionada. Sem isso, ele não é idempotente.
- Pausar o anúncio com um pedido `AWAITING_PAYMENT` continua bloqueado pela CCD085 (R12), que lê os pedidos, não a
  quantidade.

## Referências

- `docs/Casos-De-Uso/72-comprar.md` (FP 6, FA 4 e FA 7)
- `specs/CCD072-comprar/spec.md` (L2, L4, L14, R13)
- ADR-066 (item 6), ADR-071; spec CCD030 (L12)
