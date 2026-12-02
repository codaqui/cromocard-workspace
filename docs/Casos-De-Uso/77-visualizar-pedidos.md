| Nome do Caso de Uso | Visualizar Pedidos |
|---|---|
| Finalidade/Objetivo | Como Cliente preciso visualizar meus pedidos para acompanhar o pagamento, o envio e a entrega das compras realizadas na plataforma. |
| Atores | Cliente |
| Pré Condições | O cliente deve estar autenticado. |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O cliente acessa "Meus pedidos" no menu lateral. |  |
|  | 2. O sistema busca os pedidos do cliente e exibe a lista com número do pedido, carta, vendedor, data, total e status (Aguardando pagamento, Pago, Enviado, Entregue, Concluído ou Cancelado), com a aba "Todos" aberta primeiro e uma aba por status, cada uma com a quantidade de pedidos. Os pedidos aparecem dos mais recentes para os mais antigos, pela data da compra, 20 por página. |
| 3. O cliente seleciona "Ver pedido". |  |
|  | 4. O sistema exibe o detalhe do pedido: o número e a data, o status com a frase de orientação ("Status: Aguardando pagamento. Conclua o pagamento em até 30 minutos ou o pedido é cancelado.", "Status: Pago. O vendedor vai enviar a carta.", "Status: Enviado. Acompanhe a entrega pela transportadora.", "Status: Entregue. Confira a carta e confirme o recebimento.", "Status: Concluído. O valor foi liberado ao vendedor." ou "Status: Cancelado. Motivo: <motivo>."), a linha do tempo (pago, enviado, entregue e concluído, cada etapa com data e hora), a transportadora, o código e o link de rastreio ("Acompanhar entrega nos Correios →" ou "na Jadlog →"), o endereço de entrega, a carta com a coleção, o número e a condição, o vendedor com a cidade e os valores (carta, frete e total). |
|  | 5. Com o pedido entregue e ainda não concluído, o sistema mostra a data em que o valor será liberado ao vendedor e o botão "Confirmar recebimento" (Confirmar Entrega e Liberar Pagamento). Com o pedido enviado ou entregue, ainda não concluído e sem problema relatado, mostra o aviso "Se a carta chegou diferente do anúncio, não confirme: o suporte analisa e pode devolver seu dinheiro.", com o link "Relatar problema" (Confirmar Entrega e Liberar Pagamento, FA 4). |

### Fluxo Alternativo

| Ações do Ator | Ações do Sistema |
|---|---|
|  | 1. Caso o cliente ainda não possua pedidos, o sistema exibe a mensagem: “Você ainda não possui pedidos.” |
|  | 2. Caso o pedido tenha sido cancelado, o detalhe mostra o motivo ("pagamento não concluído" ou o motivo informado pelo administrador) e, se houve pagamento, que o valor foi reembolsado no cartão. |
|  | 3. Caso o pedido esteja aguardando pagamento, o detalhe mostra o estado, a linha do tempo ainda sem etapas concluídas e o resumo, sem ação: o pedido é cancelado sozinho se o pagamento não for concluído em 30 minutos (Comprar, FA 7). |
