# Tarefas — CCD109 Gerar Etiqueta de Envio

- **Plano:** [plano.md](plano.md) · **User story:** AB#921
- Ordem de execução de cima para baixo. `[P]` = pode ser feita em paralelo com a anterior.
- Tasks no Azure criadas em 22/11/2026, refeitas no texto em 29/11/2026 com as decisões L1–L21 (os `AB#` continuam).
- Branches dos apps empilhadas na CCD077: `feature/921-gerar-etiqueta-de-envio` a partir de `feature/1390-visualizar-pedidos`.

## Backend — `apps/cromocard-backend`

- [x] **T1** · Acrescentar compra de etiqueta, impressão, agências e webhook ao ShippingProvider — R5, R8, R9, R12, R19, R21 · CA21 · AB#1516
  - Pronto quando: Melhor Envio e provider falso têm `purchaseLabel`, `labelPrintUrl`, `agencies` e `parsePosting`, e os
    `.spec.ts` cobrem compra, recusa, falha de rede, agências e assinatura válida e inválida.
- [x] **T2** · Criar prazo de envio e atraso — R3, R10, R18 · CA1, CA6, CA18 · AB#1517
  - Pronto quando: `order-deadlines.spec.ts` cobre 47 h restantes, o fim do prazo e o atraso com 3 dias, e a CCD072 usa `shipByOf`.
- [x] **T3** · Acrescentar ao seed as vendas do vendedor em todos os status — R2, R3, R10, R14, R15 · AB#1518
  - Pronto quando: a Elisa tem `PAID` (um atrasado e um da Jadlog), `SHIPPED`, `DELIVERED`, `COMPLETED`, `CANCELED` e um de 40 dias.
- [x] **T4** · Criar service da lista de vendas e do detalhe do pedido — R2–R4, R14–R17, R20, R23 · CA1, CA2, CA14, CA15, CA17, CA22 · AB#1519
  - Pronto quando: `sales.service.spec.ts` e `sale.view.spec.ts` cobrem abas, contagens, período, cartões, nome do comprador,
    remetente que falta e o detalhe com pacote, líquido e dias.
- [x] **T5** · Criar compra da etiqueta com e-mail ao comprador e a postagem pelo webhook — R5–R9, R11, R19–R21, R25 · CA3, CA5, CA7, CA10, CA19–CA21 · AB#1520
  - Pronto quando: os services cobrem compra, recusa, status inválido, agência, remetente que falta, impressão, postagem
    repetida e desconhecida, e o e-mail `order-shipped.mail.ts` sai só depois do commit.
- [x] **T6** · Criar rotas GET /sales, GET /sales/:id, GET /sales/:id/agencies, POST e GET /sales/:id/shipping-label e POST /shipping/webhook — R1, R8, R21 · CA4, CA8 · AB#1521
  - Pronto quando: as rotas aparecem no `/docs`, o webhook recebe o corpo cru e os módulos estão em `src/routes.ts`.
- [x] **T7** · Criar testes de integração de pedidos e envios — R1–R11, R14–R21, R25 · CA3, CA4, CA7, CA8, CA10, CA15, CA19, CA21 · AB#1522
  - Pronto quando: `tests/integration/marketplace/sales.spec.ts` passa, inclusive as duas compras simultâneas e o webhook
    assinado, com 90% de cobertura nos arquivos alterados.

## Frontend — `apps/cromocard-frontend`

- [x] **T8** [P] · Criar tipos, api, queries, textos e formatação de pedidos e envios — R2–R9, R14–R23 · AB#1523
  - Pronto quando: o typecheck passa e o `.format.spec.ts` cobre o prazo em horas, "poste até", o número e as transportadoras.
- [x] **T9** · Criar página Pedidos e envios com o item do menu — R2, R3, R13–R16, R22–R24 · CA1, CA9, CA11, CA14–CA16, CA22, CA23 · AB#1524
  - Pronto quando: `SalesPage.spec.tsx` cobre CA1, CA9, CA14–CA16; print em 1280 px igual ao frame `675-7139` e sem quebra
    em 375/768/1024 px.
- [x] **T10** · Criar modal Gerar etiqueta — R4, R5, R9, R13, R16, R17, R19, R20 · CA2, CA3, CA5, CA10, CA12, CA16, CA17, CA19, CA20 · AB#1525
  - Pronto quando: `GenerateLabelModal.spec.tsx` cobre os CAs da tarefa; print em 1280 px igual ao frame `675-7788` e sem
    quebra em 375/768/1024 px.
- [x] **T11** · Criar estado Etiqueta gerada com impressão — R6, R8, R13, R18 · CA3, CA4, CA13, CA18 · AB#1526
  - Pronto quando: `LabelGeneratedView.spec.tsx` cobre CA4 e CA18; print em 1280 px igual ao frame `1112-9466` e sem quebra
    em 375/768/1024 px.

## Fechamento — workspace

- [ ] **T12** · Ajustar o Figma nas diferenças decididas, atualizar os ponteiros `apps/*` e marcar a spec como `Implementada` · AB#1527
  - Pronto quando: os frames `675-7139`, `675-7788`, `1112-9466` e `1160-2268` estão ajustados (L20), os PRs dos apps estão
    mergeados em `develop` e o índice de `specs/README.md` foi atualizado.
  - Figma ajustado em 29/11/2026 (backup na versão "Backup antes dos ajustes da CCD109", resultado em "CCD109 — Pedidos e
    envios ajustados à spec"): sem "Imprimir etiquetas" e "Exportar Fiscal/CSV", frete sem o prazo, "Pedro Henrique S.",
    menu do vendedor só com "Visão geral" e "Pedidos e envios", "Entregue" com "Pagamento liberado" em `675-7139` e
    "48 horas" em `1160-2268`. Falta: os ponteiros `apps/*` e o status `Implementada`, depois dos merges.

## Cobertura

| Requisito | Tarefas |
|---|---|
| R1 | T6, T7 |
| R2, R3 | T2, T3, T4, T8, T9 |
| R4 | T4, T10 |
| R5 | T1, T5, T10 |
| R6, R7 | T5, T7, T11 |
| R8 | T1, T5, T6, T11 |
| R9 | T1, T5, T10 |
| R10 | T2, T3 |
| R11 | T5, T7 |
| R12 | T1 |
| R13 | T9, T10, T11 |
| R14, R15 | T3, T4, T9 |
| R16 | T9, T10 |
| R17 | T4, T10 |
| R18 | T2, T11 |
| R19 | T1, T5, T10 |
| R20 | T4, T5, T10 |
| R21 | T1, T5, T6, T7 |
| R22 | T9 |
| R23 | T4, T9 |
| R24 | T9 |
| R25 | T5, T7 |
