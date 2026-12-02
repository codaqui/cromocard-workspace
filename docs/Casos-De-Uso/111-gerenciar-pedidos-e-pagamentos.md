| Nome do Caso de Uso | Gerenciar Pedidos e Pagamentos |
|---|---|
| Finalidade/Objetivo | Permitir que o administrador acompanhe os pedidos do marketplace (pagamento, envio e repasse ao vendedor) e resolva as exceções: cancelar com reembolso antes da liberação ou liberar o pagamento na hora. |
| Atores | Administrador |
| Pré Condições | O administrador deve estar autenticado com permissão de administrador. |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O administrador seleciona "Pedidos e pagamentos" no menu do BackOffice. |  |
|  | 2. O sistema apresenta os totais: "Em custódia" (o valor pago, com carta e frete, e a quantidade dos pedidos Pagos, Enviados e Entregues, ainda não liberados), "A liberar em 7 dias" (o valor líquido, a carta menos a taxa de 5%, e a quantidade dos pedidos Entregues com a liberação nos próximos 7 dias, sem problema relatado), "Liberado no mês" (o valor líquido e a quantidade dos pedidos Concluídos com a liberação no mês corrente, no horário de Brasília) e "Repasses pendentes" (a quantidade de pedidos cujo repasse falhou na Stripe, sem problema relatado). Abaixo, mostra os pedidos criados nos últimos 30 dias, do mais recente para o mais antigo, 8 por página, com abas por status e uma aba "Problema relatado", cada uma com a quantidade. Cada pedido mostra o número (#PED-00001), a data, a carta, o comprador, o vendedor, o valor, o status (Aguardando pagamento, Pago, Enviado, Entregue, Concluído ou Cancelado) com uma linha de apoio ("Reserva até HH:MM", "Prazo até DD/MM", "Sem etiqueta há N dias", o serviço do frete, "Libera em DD/MM", "Falha na Stripe", "Liberado em DD/MM" ou "Reembolsado") e os selos "Atrasado", quando o pedido está Pago há mais de 2 dias sem etiqueta, "Repasse pendente", quando a transferência ao vendedor falhou na Stripe, e "Problema relatado", quando o comprador relatou um problema num pedido Enviado ou Entregue (Confirmar Entrega e Liberar Pagamento). |
| 3. O administrador filtra por status ou pelos pedidos com problema relatado, escolhe o período (últimos 7, 30 ou 90 dias, ou todos) ou busca pelo número do pedido (com ou sem "#PED-"), pelo nome de usuário ou pelo nome do comprador ou do vendedor, sem diferenciar maiúsculas de minúsculas. |  |
|  | 4. O sistema atualiza a lista e a quantidade de cada aba, pela data de criação do pedido no período escolhido. Os totais não mudam com os filtros. |
| 5. O administrador seleciona um pedido. |  |
|  | 6. O sistema apresenta o detalhe do pedido: a carta, com a categoria, o álbum e a condição; a linha do tempo (pago, enviado, entregue e concluído, com as datas, e a liberação prevista para a quantidade de dias após a entrega definida pela plataforma); o pagamento (valor da carta, frete, total pago pelo comprador, taxa de 5%, valor líquido do vendedor e os identificadores da cobrança e da transferência na Stripe); o envio (serviço, código de rastreio e link do rastreio); e o comprador e o vendedor (o nome e o nome de usuário, ou só o nome de quem não tem nome de usuário, e, do vendedor, se a conta Stripe está pronta para receber). Se o comprador relatou um problema, mostra a descrição e a data do relato. |

### Fluxo Alternativo

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O administrador seleciona "Cancelar e reembolsar" num pedido Pago, Enviado ou Entregue. |  |
|  | 2. O sistema pede o motivo do cancelamento, de 3 a 255 caracteres, e avisa que o comprador recebe de volta o valor total (carta e frete). |
| 3. O administrador informa o motivo e confirma. |  |
|  | 4. O sistema, num pedido Enviado, pergunta ao Melhor Envio se a etiqueta ainda pode ser cancelada e, se pode, cancela a etiqueta. Depois faz o reembolso do valor total pela Stripe, marca o pedido como Cancelado com o motivo, devolve a carta ao estoque do anúncio quando o pedido estava Pago ou teve a etiqueta cancelada, avisa o comprador e o vendedor por e-mail, registra a ação no log de auditoria e informa "Pedido #PED-… cancelado e reembolsado. O comprador e o vendedor foram avisados por e-mail.". |
| 5. O administrador confirma sem informar o motivo ou com menos de 3 caracteres. |  |
|  | 6. O sistema não cancela e informa "O motivo é obrigatório." (motivo vazio) ou "O motivo precisa ter pelo menos 3 caracteres." (1 ou 2 caracteres). |
| 7. O administrador seleciona "Liberar agora" num pedido Entregue (inclusive quando o repasse automático falhou ou quando o problema relatado foi resolvido a favor do vendedor). |  |
|  | 8. O sistema pede a confirmação, transfere ao vendedor como na liberação normal (Confirmar Entrega e Liberar Pagamento), marca o pedido como Concluído, avisa o vendedor por e-mail, registra a ação no log de auditoria e informa "Pagamento do pedido #PED-… liberado. O vendedor foi avisado por e-mail.". |
|  | 9. Num pedido Concluído ou Cancelado, o sistema não oferece as ações e informa "Pedido encerrado: não há ações disponíveis.". Num pedido Aguardando pagamento, não oferece ações nem aviso: a linha "Reserva até HH:MM" explica que o pedido se resolve sozinho. |
| 10. O administrador busca ou filtra e nenhum pedido corresponde. |  |
|  | 11. O sistema informa que nenhum pedido foi encontrado e oferece limpar os filtros. |
|  | 12. Caso a carta do pedido Enviado já tenha sido postada (a etiqueta não pode mais ser cancelada), o sistema reembolsa mesmo assim o valor total e não devolve a carta ao estoque. A CromoCard arca com a etiqueta, e a devolução da carta ao vendedor fica fora da plataforma. |
|  | 13. Caso a conta Stripe do vendedor não esteja pronta para receber quando o administrador confirma "Liberar agora", o sistema informa "A conta Stripe do vendedor não está pronta" e o pedido continua Entregue. |
|  | 14. Caso a Stripe recuse o reembolso ou a transferência, ou o Melhor Envio não responda, o sistema informa o erro e o pedido continua como estava, para o administrador tentar de novo. |
|  | 15. O problema relatado pelo comprador se resolve com as ações acima: "Liberar agora", a favor do vendedor, ou "Cancelar e reembolsar", a favor do comprador. O relato continua no pedido como histórico. |
