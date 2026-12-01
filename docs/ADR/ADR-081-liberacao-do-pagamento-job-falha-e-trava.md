# ADR-081 — Liberação do pagamento: job de hora em hora, falha registrada no pedido e trava da linha

- **Status:** Aceito (validado pelo PO, Felipe Consulim, em 2026-12-01)
- **Data:** 2026-11-29
- **Decisores:** Daniel Andrade, na especificação da CCD110 (Confirmar Entrega e Liberar Pagamento); a trava e o serviço
  único foram decididos na especificação da CCD111 (Gerenciar Pedidos e Pagamentos)
- **Complementa:** ADR-010 (jobs), ADR-066 (item 4, repasse) e ADR-080 (trava da linha do pedido)
- **Substitui parcialmente:** ADR-067, item 5 (a consulta periódica do rastreio e o momento da resposta do webhook)

## Contexto

A CCD110 libera ao vendedor o valor retido de um pedido entregue: na hora, quando o comprador confirma o recebimento, ou
sozinha, quando passa o prazo de `PAYMENT_RELEASE_DAYS` dias depois da entrega (7; 0 em homologação). A CCD111 libera
pelo "Liberar agora" do administrador e cancela com reembolso enquanto o valor não foi liberado. Cinco perguntas ficaram
sem resposta nos ADRs existentes:

- O ADR-010 lista os jobs do sistema e não tem o da liberação automática nem o da nova tentativa do repasse que falhou.
- O ADR-067 (item 5) previa uma consulta periódica do rastreio para cobrir o aviso de entrega perdido, e a resposta `200`
  imediata do webhook. O time prefere o webhook do Melhor Envio a consultar o rastreio, e a CCD109 já grava a postagem
  antes de responder.
- O administrador precisa ver "Repasse pendente • Falha na Stripe" (CCD111), e o DBML não guardava a falha. Sem essa
  marca, uma confirmação que falha antes do prazo só voltaria a ser tentada quando o prazo vencesse.
- A transferência pode falhar por motivo da Stripe ou nem poder ser tentada: a conta conectada do vendedor deixou de
  estar pronta (`users.stripe_account_status` diferente de `READY`) ou o pedido não tem a cobrança (`payments.charge_id`),
  que é a origem obrigatória da transferência no Brasil (ADR-066, item 4).
- Quatro caminhos mexem no mesmo pedido e podem chegar juntos: o job, a confirmação do comprador, o "Liberar agora" e o
  cancelamento da CCD111. Uma transferência duplicada paga o vendedor duas vezes; uma transferência seguida de um
  reembolso paga as duas partes.

## Decisão

1. **Um job só, `release-payments`, de hora em hora** (`0 * * * *`), no padrão dos jobs do backend: `node-cron` em
   `src/jobs/` (ADR-020), ligado só com `JOBS_ENABLED=true` e no fuso `America/Sao_Paulo`. O job só agenda e chama o
   `PaymentReleaseService` (ADR-010), que faz a liberação automática e a nova tentativa no mesmo passo. O log registra o
   início, o fim, a duração e quantos pedidos foram liberados e quantos falharam.
2. **Não crie job de rastreio.** A entrega chega só pelo webhook `order.delivered` do Melhor Envio, no mesmo endpoint da
   postagem da CCD109 (`POST /api/v1/shipping/webhook`). O webhook grava a entrega num update condicional
   (`SHIPPED` → `DELIVERED`, com `delivered_at`, ADR-077) e só depois responde `200`; o e-mail ao comprador sai depois do
   commit, sem segurar a resposta. Os eventos `order.undelivered` e `order.cancelled` são ignorados, com o tipo e a
   etiqueta no log.
3. **Grave a falha do repasse em `orders.release_failed_at`** (`timestamptz`, nula). A coluna recebe a hora da falha
   quando a transferência falha na Stripe ou nem pode ser tentada (item 5). O motivo não vai para coluna: fica no log.
   Na liberação bem-sucedida, a coluna volta a nula. "Repasse pendente" é o pedido `DELIVERED` com `release_failed_at`
   preenchido e sem problema relatado (`problem_reported_at` nulo).
4. **O job escolhe** todo pedido `DELIVERED`, sem `stripe_transfer_id` e sem problema relatado, em que o prazo venceu
   (`delivered_at + PAYMENT_RELEASE_DAYS × 24 h ≤ agora`) ou que tem `release_failed_at`. Dentro da trava (item 7), ele
   confere de novo as mesmas condições, para não liberar um pedido que recebeu um relato de problema entre a busca e a
   trava.
5. **Sem conta pronta ou sem cobrança, não chame a Stripe.** Sem `users.stripe_account_id` com
   `stripe_account_status = READY`, ou sem `payments.charge_id`, o pedido fica `DELIVERED` com `release_failed_at`. Na
   confirmação do comprador, a API responde `422 STRIPE_ACCOUNT_NOT_READY` ou `422 PAYMENT_CHARGE_MISSING`.
6. **Confirme a transferência pela resposta do `transfers.create`, sem webhook.** A transferência leva o valor da carta
   menos 5% (arredondado para baixo), `destination` = conta conectada do vendedor, `source_transaction` =
   `payments.charge_id`, `transfer_group` = id do pedido e a chave de idempotência `release-<orderId>`. Com a resposta, o
   pedido fica `COMPLETED`, com `stripe_transfer_id`, `platform_fee` e `released_at`. Como a chave de idempotência da
   Stripe vale só 24 h, antes de criar a transferência o provider consulta `transfers.list({ transfer_group })` e
   reaproveita a que já existir (uma transferência feita na Stripe cuja gravação no banco falhou).
7. **Trave a linha do pedido em toda liberação e no cancelamento.** O job, a confirmação do comprador, o "Liberar
   agora" e o "Cancelar e reembolsar" da CCD111 abrem uma transação, leem o pedido com `SELECT … FOR UPDATE` (como o
   ADR-080 e o `lockForLabel` de `sales/shipping-labels.repository.ts`), conferem o estado dentro da trava e chamam a
   Stripe dentro dela, com chave de idempotência e com `runInTransaction(work, { timeout })` de 3 × `STRIPE_TIMEOUT_MS`,
   como a compra da CCD072. A segunda chamada espera a primeira e recebe `422 INVALID_ORDER_STATUS`; nas rotas do administrador (CCD111), recebe `422 ORDER_ALREADY_CLOSED` (L18 da CCD111). Diferente do item 3
   do ADR-080, a falha da Stripe não desfaz a transação: o serviço grava `release_failed_at`, deixa a transação terminar
   e só então devolve o erro (`502 PAYMENT_PROVIDER_ERROR`).
8. **Um serviço só faz o repasse:** `PaymentReleaseService.release(orderId)` calcula a taxa, cria a transferência,
   grava `COMPLETED`, avisa o vendedor por e-mail depois do commit, aplica a trava, grava `release_failed_at` e confere a
   conta. A confirmação do comprador, o job e o "Liberar agora" da CCD111 chamam esse serviço, e a regra
   `isReleasePending` fica exposta para o selo da CCD111.

## Alternativas consideradas

- **Manter a consulta periódica do rastreio (ADR-067, item 5):** cobre o aviso perdido, mas duplica o caminho da
  entrega e consulta o Melhor Envio a cada hora por pedido em trânsito. O time prefere o webhook, e o sandbox avisa a
  entrega sozinho.
- **Deduzir o repasse pendente sem coluna** (pedido `DELIVERED`, prazo vencido e sem `stripe_transfer_id`): dispensa
  mudar o DER, mas a confirmação que falha antes do prazo fica invisível para o administrador e só volta a ser tentada
  quando o prazo vence.
- **Guardar o motivo da falha numa coluna:** a tela da CCD111 só mostra "Falha na Stripe", e o motivo detalhado já fica
  no log.
- **Tentar a transferência mesmo sem a conta pronta:** a Stripe recusaria, e a chamada só gastaria tempo dentro da
  trava.
- **Confirmar a transferência pelo webhook da Stripe:** acrescenta um evento e um estado intermediário; a resposta do
  `transfers.create` já traz o id da transferência criada.
- **`pg_advisory_xact_lock` pelo id do pedido:** funciona igual, mas a trava fica fora da linha, pelo mesmo motivo do
  ADR-080.
- **Dois jobs, um para a liberação automática e outro para a nova tentativa:** as duas buscas olham o mesmo conjunto de
  pedidos e chamam o mesmo serviço; um job só basta.

## Consequências

- Se o Melhor Envio não avisar a entrega, o pedido fica `SHIPPED`: o comprador não consegue confirmar, mas pode relatar
  o problema, e o administrador resolve pela CCD111.
- Um pedido com falha permanente (conta do vendedor que nunca fica pronta) é tentado de novo a cada hora, sem chamar a
  Stripe, e continua como "Repasse pendente" até o administrador agir.
- Uma conexão do pool fica presa enquanto a Stripe responde, limitada pelo tempo-limite da transação.
- O backend ganha a migration de `orders.release_failed_at`, o `createTransfer` no `PaymentProvider` (Stripe, falso e
  doubles, com `transfers` no cliente da Stripe) e o job em `src/jobs/index.ts`. O `infra/docker-compose.yml` passa a
  levar `PAYMENT_RELEASE_DAYS` (0 em homologação) e `MELHOR_ENVIO_WEBHOOK_SECRET` (âncora `x-marketplace`).
- O teste de integração dispara duas liberações simultâneas do mesmo pedido e confere uma transferência só no provider
  falso.

## Referências

- `docs/Casos-De-Uso/110-confirmar-entrega-e-liberar-pagamento.md` (FP 1, 6 e 7; FA 1, 3, 11 a 13) e
  `docs/Casos-De-Uso/111-gerenciar-pedidos-e-pagamentos.md` (FP 2; FA 1 a 8)
- `specs/CCD110-confirmar-entrega-e-liberar-pagamento/spec.md` (L5, L6, L8, L11, L13, L15 a L17)
- `docs/Diagramas/DER/03-der-completo.dbml` (`orders.release_failed_at`)
- ADR-010, ADR-020, ADR-066 (item 4), ADR-067 (item 5), ADR-077, ADR-080
