# Tarefas — CCD072 Comprar

- **Plano:** [plano.md](plano.md) · **User story:** AB#1352
- Ordem de execução de cima para baixo. `[P]` = pode ser feita em paralelo com a anterior.
- As tarefas novas (T14–T17), das decisões L16 e L17, ainda não têm Task no Azure e usam o `AB#` da user story.

## Docs — workspace

- [x] **T1** · Registrar no DBML o número do pedido — R14 · AB#1353
  - Pronto quando: a L1 está decidida e os `.dbml` têm a coluna `orders.code` (ADR-076), no PR `docs/1352-decisoes-ccd072`.

## Backend — `apps/cromocard-backend`, branch `feature/1352-comprar`

- [x] **T2** · Criar migration do número do pedido e seed de compra — R4, R7, R8, R10, R16 · AB#1354
  - Pronto quando: a migration `add_code_to_orders` roda, e o seed tem endereço principal de todo vendedor com anúncio, um cliente sem CPF e anúncios compráveis, pausado e esgotado.
- [x] **T3** [P] · Criar PaymentProvider com Stripe Checkout e versão falsa — R11–R13, R19, R22 · CA14 · AB#1355 · entrou no PR #43
- [x] **T4** [P] · Criar ShippingProvider com Melhor Envio e versão falsa — R8, R18, R22, R24 · CA10, CA14, CA23 · AB#1356 · entrou no PR #43
- [x] **T14** · Criar endpoint GET /listings/:id do detalhe do anúncio — R2, R16, R25 · CA7, CA8, CA29 · AB#1352
  - Pronto quando: `listing-detail.service.spec.ts` e a integração cobrem disponível, pausado, esgotado, dono, `404` (excluído e vendedor suspenso) e a `seller.location`, também no resumo da CCD030.
- [x] **T15** [P] · Criar endpoints GET e POST /me/addresses — R6, R26 · CA25 · AB#1352
  - Pronto quando: `addresses.service.spec.ts` e a integração cobrem a lista (principal primeiro), o cadastro, o primeiro endereço como principal e os erros de validação.
- [x] **T5** · Criar endpoints de checkout e cotação de frete — R1–R4, R6–R8, R18, R24, R28 · CA1, CA8, CA10, CA13, CA15, CA23, CA26 · AB#1357
  - Pronto quando: `checkout.service.spec.ts` e a integração cobrem `200`, `401`, `403`, `404`, `422` (próprio, pausado, esgotado, sem frete, vendedor sem endereço), `502` e `cpfRequired`.
- [x] **T6** · Criar endpoint POST /orders com reserva e sessão de pagamento — R1, R2, R5, R7, R9–R11, R17 · CA2, CA5, CA8, CA9, CA27 · AB#1358
  - Pronto quando: `orders.service.spec.ts` e a integração cobrem o pedido com `code`, o CPF (inválido, em uso, gravado), a corrida da última unidade e a falha da Stripe sem nada gravado.
- [x] **T7** · Criar webhook da Stripe para pagamento confirmado e expirado — R12, R13, R19, R21, R29 · CA3, CA4, CA11, CA12, CA28 · AB#1359
  - Pronto quando: os testes cobrem `PAID`/`APPROVED`, `CANCELED`/`REJECTED` com a unidade devolvida, evento repetido, `expired` depois de `completed`, assinatura inválida e um único e-mail ao vendedor.
- [x] **T8** · Criar endpoints GET /orders/:id e POST /orders/:id/cancel-checkout — R14, R19, R20, R27 · CA3, CA11, CA24 · AB#1360
  - Pronto quando: só o comprador lê o pedido (`404` para os outros) e a volta pelo `cancel_url` expira a sessão e cancela (L4).

## Frontend — `apps/cromocard-frontend`, branch `feature/1352-comprar`

- [x] **T9** [P] · Criar tipos, api, queries e schema do checkout — R4–R11, R17, R18, R26 · AB#1361
  - Pronto quando: o typecheck passa e `checkout.api.spec.ts` e `checkout.schemas.spec.ts` (CPF e endereço) passam.
- [x] **T16** · Criar página de detalhe do anúncio — R16, R25, R30 · CA7, CA29, CA16, CA17 · AB#1352
  - Pronto quando: `ListingDetailPage.spec.tsx` cobre disponível, indisponível, outros anúncios e as ações em "Em construção"; print em 1280 px igual aos frames `1112-5772` e `1112-6152` e sem quebra em 375/768/1024 px.
- [x] **T10** · Ligar o botão Comprar do detalhe do anúncio ao checkout — R3, R15, R16 · CA6, CA7, CA18 · AB#1362
  - Pronto quando: `ListingPurchasePanel.spec.tsx` cobre cliente, visitante com volta ao anúncio, dono e indisponível; print igual ao frame `1112-5461`.
- [x] **T17** [P] · Criar modal de cadastro de endereço do checkout — R6, R26 · CA25 · AB#1352
  - Pronto quando: `AddressFormModal.spec.tsx` cobre o cadastro, os erros e o endereço novo escolhido; sem quebra em 375/768/1024 px.
- [x] **T11** · Criar página de checkout com endereço, CPF e frete — R4–R9, R17, R18, R23, R24, R28 · CA1, CA5, CA9, CA10, CA15, CA19, CA20, CA23, CA26, CA27 · AB#1363
  - Pronto quando: `CheckoutPage.spec.tsx`, `ShippingOptions.spec.tsx` e `BuyerCpfField.spec.tsx` cobrem os estados; print em 1280 px igual aos frames `1112-7309` e `1112-7631` e sem quebra em 375/768/1024 px.
- [x] **T12** · Criar página de resultado do pagamento — R14, R19, R20, R23, R27 · CA3, CA11, CA21, CA22, CA24 · AB#1364
  - Pronto quando: `PaymentResultPage.spec.tsx` cobre confirmado, espera, tempo esgotado e não concluído com "Tentar de novo" e "Voltar ao anúncio"; print em 1280 px igual aos frames `1112-7935` e `1112-8190` e sem quebra em 375/768/1024 px.

## Fechamento — workspace

- [x] **T13** · Atualizar os ponteiros `apps/*` e marcar a spec como `Implementada` · AB#1365
  - **Feita em 30/11/2026:** codaqui/cromocard-backend#43 (`096a232`) e #57 (`03e04cb`) e codaqui/cromocard-frontend#43 (`49b7d1a`), mergeados no `develop` entre 27 e 30/11/2026.
  - Pronto quando: os PRs dos apps estão mergeados em `develop` e o índice de `specs/README.md` foi atualizado.

## Cobertura

| Requisito | Tarefas |
|---|---|
| R1 | T5, T6 |
| R2 | T14, T5, T6 |
| R3 | T10 |
| R4, R6 | T5, T9, T11 |
| R5, R9 | T6, T9, T11 |
| R7 | T5, T6, T9, T11 |
| R8 | T4, T5, T9, T11 |
| R10 | T2, T6, T9 |
| R11 | T3, T6, T9 |
| R12, R13 | T3, T7 |
| R14 | T1, T8, T12 |
| R15 | T10 |
| R16 | T14, T16, T10 |
| R17 | T6, T9, T11 |
| R18 | T4, T5, T9, T11 |
| R19 | T3, T7, T8, T12 |
| R20 | T8, T12 |
| R21 | T7 |
| R22 | T3, T4 |
| R23 | T16, T10, T11, T12 |
| R24 | T4, T5, T11 |
| R25 | T14, T16 |
| R26 | T15, T17, T9, T11 |
| R27 | T8, T12 |
| R28 | T5, T11 |
| R29 | T7 |
| R30 | T16 |
