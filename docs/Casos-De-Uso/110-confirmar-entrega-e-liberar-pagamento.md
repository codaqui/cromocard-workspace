| Nome do Caso de Uso | Confirmar Entrega e Liberar Pagamento |
|---|---|
| Finalidade/Objetivo | Liberar ao vendedor o valor retido de um pedido depois que a carta é entregue, para que o comprador compre com segurança. |
| Atores | Cliente (comprador), Sistema |
| Pré Condições | O pedido deve estar Enviado, com etiqueta gerada pelo Melhor Envio. |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
|---|---|
|  | 1. O sistema recebe do Melhor Envio o aviso de que a encomenda foi entregue e marca o pedido como Entregue, com a data da entrega. A entrega chega só por esse aviso: não há consulta periódica do rastreio. |
|  | 2. O sistema avisa o comprador por e-mail ("Sua carta <carta> foi entregue — confira e confirme o recebimento", com o número do pedido, a data da liberação e o link para o pedido) e mostra no pedido a data da liberação: 7 dias depois da entrega (0 dias em homologação). |
| 3. O comprador confere a carta e seleciona "Confirmar recebimento" no detalhe do pedido. |  |
|  | 4. O sistema pede a confirmação e avisa que, depois dela, o valor (menos a taxa de 5%) é liberado ao vendedor e o pedido é concluído. Depois disso não é possível pedir reembolso pela CromoCard. |
| 5. O comprador confirma. |  |
|  | 6. O sistema transfere ao vendedor, pela Stripe, o valor da carta menos a taxa de 5% (arredondada para baixo, a favor do vendedor), marca o pedido como Concluído, fecha a confirmação, informa "Recebimento confirmado. O valor foi liberado ao vendedor." e atualiza o detalhe do pedido. |
|  | 7. O sistema avisa o vendedor por e-mail ("Pagamento liberado — pedido <número>", com a carta, o valor, a taxa de 5%, o valor líquido e o link para "Pedidos e envios"). |

### Fluxo Alternativo

| Ações do Ator | Ações do Sistema |
|---|---|
|  | 1. Caso o comprador não confirme nem relate um problema, o sistema libera o pagamento automaticamente quando passam os 7 dias depois da entrega, como nos passos 6 e 7 do fluxo principal. A verificação roda de hora em hora. |
|  | 2. Caso o administrador cancele e reembolse o pedido antes da liberação (Gerenciar Pedidos e Pagamentos), o pedido fica Cancelado e nada é transferido. |
|  | 3. Caso a transferência falhe na Stripe, ou não possa ser tentada porque a conta de recebimento do vendedor não está pronta ou porque falta a cobrança do pedido, o pedido continua Entregue, o sistema registra a falha, tenta de novo na verificação seguinte e o administrador vê o pedido como "Repasse pendente" (Gerenciar Pedidos e Pagamentos). Se a falha acontece na confirmação do comprador, a confirmação continua aberta e informa "Não foi possível confirmar agora. Tente de novo em instantes." ou o motivo (conta do vendedor não pronta ou cobrança não encontrada). |
| 4. O comprador seleciona "Relatar problema", no aviso "Se a carta chegou diferente do anúncio, não confirme: o suporte analisa e pode devolver seu dinheiro." do detalhe de um pedido Enviado ou Entregue, antes da liberação, porque a carta chegou errada, danificada ou não chegou. |  |
|  | 5. O sistema abre "Relatar problema", com o texto "Conte o que aconteceu: a carta chegou errada, danificada ou não chegou. O pagamento fica retido até o suporte analisar.", o campo "Descreva o problema" (obrigatório, até 500 caracteres, com contador) e os botões "Cancelar" e "Relatar problema". |
| 6. O comprador descreve o problema e seleciona "Relatar problema". |  |
|  | 7. O sistema grava a descrição e a data do relato, suspende a liberação automática, informa "Problema relatado. O pagamento fica retido até o suporte analisar." e mostra esse status no detalhe do pedido, com a data do relato. Ninguém recebe e-mail: o administrador vê o pedido com o selo "Problema relatado" (Gerenciar Pedidos e Pagamentos). |
| 8. O comprador seleciona "Relatar problema" sem descrever o problema (ou só com espaços). |  |
|  | 9. O sistema informa "Descreva o problema." e não grava o relato. |
|  | 10. O problema é relatado uma vez só: depois do relato, o pedido não oferece mais "Relatar problema" e a descrição não muda. |
|  | 11. Com o problema relatado, o comprador ainda pode selecionar "Confirmar recebimento" no pedido Entregue: ao confirmar, desiste do relato e o pagamento é liberado como nos passos 6 e 7 do fluxo principal. Enquanto isso não acontece, o pedido não é liberado sozinho, não entra na nova tentativa do passo 3 e não conta como "Repasse pendente". |
|  | 12. Caso o aviso de entrega do Melhor Envio chegue depois do relato, o sistema marca o pedido como Entregue normalmente, sem liberar o pagamento sozinho. |
|  | 13. Caso o Melhor Envio avise que a encomenda não foi entregue ou que a etiqueta foi cancelada, o sistema ignora o aviso e registra só o tipo do aviso e a etiqueta no log. |
