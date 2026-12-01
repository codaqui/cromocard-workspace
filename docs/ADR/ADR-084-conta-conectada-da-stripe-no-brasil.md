# ADR-084 — Conta conectada da Stripe no Brasil: Accounts v1, cartão junto das transferências e chave pelos dados

- **Status:** Aceito (validado pelo PO, Felipe Consulim, em 2026-11-30)
- **Data:** 2026-11-30
- **Decisores:** Daniel Andrade, no teste da CCD108 com a Stripe de verdade (modo de teste)
- **Complementa:** ADR-066 (item 4)

## Contexto

O ADR-066 manda criar uma conta conectada **Express** por vendedor (CCD108), e o código a cria com
`POST /v1/accounts` (`type: 'express'`, só a capacidade `transfers`), com a chave de idempotência
`connected-account-<id do vendedor>`. Até 30/11/2026 isso só tinha rodado com o provider falso. No primeiro teste
com a área restrita (sandbox) da Stripe, três respostas da Stripe barraram o fluxo:

1. A Stripe não aceita mais o Accounts v1 em integrações Connect novas: pede o Accounts v2 (`/v2/core/accounts`)
   ou que a plataforma ligue o **"Accounts v1 support"** nas políticas de API do Dashboard.
2. Com o v1 ligado, a Stripe recusa pedir `transfers` sem `card_payments` para conta do Brasil ("You cannot request
   the `transfers` capability without the `card_payments` capability for accounts in BR").
3. A Stripe guarda a primeira tentativa de cada chave de idempotência por 24 h e recusa a mesma chave com outros
   dados (`StripeIdempotencyError`). Como a chave só tinha o id do vendedor, quem tentou antes de uma correção ficava
   preso por até um dia.

## Decisão

1. Continue no **Accounts v1** (`POST /v1/accounts`, `type: 'express'`) com o "Accounts v1 support" ligado no
   Dashboard da Stripe, em cada conta ou área restrita usada (homologação hoje; produção quando houver).
2. Peça as capacidades `card_payments` e `transfers` juntas na criação da conta conectada. A conta continua só
   recebendo transferências da plataforma: a cobrança segue na conta da plataforma (ADR-066, item 3).
3. Monte a chave de idempotência com o id do vendedor e um resumo (SHA-256, 16 caracteres) dos dados enviados:
   `connected-account-<id do vendedor>-<resumo>`. A repetição do mesmo pedido continua idempotente, e um pedido com
   outros dados usa outra chave.

## Alternativas consideradas

- **Migrar para o Accounts v2 agora:** é o caminho que a Stripe recomenda, mas troca a criação da conta, o link de
  cadastro e a leitura do estado da conta, com spec, plano e testes novos, a dois dias da banca. Fica como evolução.
- **Continuar pedindo só `transfers`:** a Stripe recusou no teste, para conta conectada do Brasil.
- **Tirar a chave de idempotência:** dois cliques no "Conectar conta Stripe" poderiam criar duas contas conectadas.
- **Chave com um número de versão fixo:** resolve só a correção de hoje; a próxima mudança nos dados prende os
  vendedores de novo.

## Consequências

- O cadastro da conta Express pede os dados de pagamento com cartão além dos de repasse (no modo de teste, a Stripe
  oferece telefone, código e verificação de identidade simulados).
- Ligar o "Accounts v1 support" vira passo obrigatório da configuração da Stripe em cada ambiente
  (`docs/Infraestrutura/runbooks.md`).
- A migração para o Accounts v2 fica pendente e precisa de ADR próprio quando for feita.
- Código: `apps/cromocard-backend/src/providers/payment/stripe.payment-provider.ts`.

## Referências

- ADR-066 (itens 4 e 5) e ADR-009
- `specs/CCD108-conectar-conta-de-recebimento/spec.md`
- https://docs.stripe.com/connect/accounts-v2/account-creation
