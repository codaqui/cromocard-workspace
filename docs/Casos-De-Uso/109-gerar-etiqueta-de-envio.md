| Nome do Caso de Uso | Gerar Etiqueta de Envio |
|---|---|
| Finalidade/Objetivo | Permitir que o vendedor gere a etiqueta de envio de um pedido pago, para postar a carta com rastreio. |
| Atores | Vendedor |
| Pré Condições | O vendedor deve estar autenticado e ter um pedido Pago, ainda não enviado. |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O vendedor seleciona "Pedidos e envios" no grupo "Vendedor" do menu lateral. |  |
|  | 2. O sistema mostra os cartões "Aguardando envio" (com o prazo de até 48 h), "Em trânsito" (com as transportadoras dos pedidos em trânsito), "Entregues no mês" (com os entregues nos últimos 7 dias) e "Valor retido" (o valor da carta menos a taxa de 5% dos pedidos pagos, em trânsito e entregues, liberado após a entrega). Abaixo, mostra as vendas dos últimos 30 dias na aba "Aguardando envio", com as abas "Aguardando envio" (pedidos pagos), "Em trânsito" (enviados), "Entregues" (entregues e concluídos) e "Cancelados", cada uma com a quantidade. Cada pedido mostra o número, a data, a carta, o comprador (os nomes e a inicial do último sobrenome), a cidade dele, o valor e o status; o pedido aguardando envio mostra as horas que faltam do prazo de 48 h contado do pagamento ("Envie em até 47h"). |
| 3. O vendedor seleciona "Gerar etiqueta" em um pedido aguardando envio. |  |
|  | 4. O sistema mostra o número do pedido e as horas do prazo, a carta, o comprador e o valor, o selo "Pagamento retido", o endereço de entrega com o nome completo do comprador, o frete escolhido pelo comprador com o valor pago, o pacote padrão (envelope de 16 × 11 × 2 cm, 100 g, com o valor declarado igual ao preço da carta), o remetente (o endereço principal do vendedor) e o aviso de que o valor líquido (a carta menos a taxa de 5%) vai para a conta Stripe do vendedor quando o comprador confirmar o recebimento, ou na quantidade de dias após a entrega definida pela plataforma. |
| 5. O vendedor confirma "Gerar etiqueta". |  |
|  | 6. O sistema compra a etiqueta no Melhor Envio, no serviço escolhido no checkout, como envio não comercial com declaração de conteúdo, marca o pedido como Enviado com o código e o link de rastreio e avisa o comprador por e-mail. |
|  | 7. O sistema mostra "Etiqueta gerada", com o código de rastreio e o serviço, "Imprima a etiqueta, cole no envelope e poste até <fim do prazo de 48 h>. O comprador recebe o código por e-mail." e o botão "Imprimir etiqueta". |
| 8. O vendedor seleciona "Imprimir etiqueta". |  |
|  | 9. O sistema abre a etiqueta para impressão numa nova aba. |
|  | 10. Quando o Melhor Envio avisa que a transportadora registrou a postagem, o sistema grava a data da postagem como a data do envio e o código de rastreio da transportadora. |

### Fluxo Alternativo

| Ações do Ator | Ações do Sistema |
|---|---|
|  | 1. Caso o Melhor Envio recuse a etiqueta, o sistema informa o motivo e mantém o pedido como Pago, para tentar de novo. |
|  | 2. Caso o vendedor passe do prazo de 48 h sem gerar a etiqueta, o pedido ganha o selo "atrasado" para o administrador. |
|  | 3. Caso o frete escolhido seja da Jadlog, o sistema mostra no passo 4 a "Agência de postagem", com as agências da Jadlog da cidade do endereço principal do vendedor, e só aceita confirmar com uma agência escolhida. Sem agência na cidade, o sistema informa e mantém o pedido como Pago. |
|  | 4. Caso falte o CPF, o telefone ou o endereço principal do vendedor, exigidos pelo Melhor Envio para o remetente, o sistema informa no passo 4 o que falta, com o link para o Perfil, e não deixa confirmar. |
| 5. O vendedor seleciona "Acompanhar" em um pedido em trânsito. |  |
|  | 6. O sistema abre a página de rastreio da transportadora numa nova aba. |
| 7. O vendedor seleciona "Ver detalhes" em um pedido entregue ou concluído. |  |
|  | 8. O sistema mostra os dados do passo 4, só para leitura, com o código de rastreio e o botão "Imprimir etiqueta". O pedido concluído aparece como "Entregue", com "Pagamento liberado". |
| 9. O vendedor troca de aba ou de período (últimos 7, 30 ou 90 dias). |  |
|  | 10. O sistema atualiza a lista. Os cartões não mudam com o período. |
|  | 11. Caso o vendedor ainda não tenha vendas, o sistema mostra "Você ainda não tem vendas. Quando alguém comprar uma carta sua, o pedido aparece aqui." com o botão "Criar anúncio"; caso a aba não tenha pedidos no período, mostra "Nenhum pedido nesta aba nos últimos <7, 30 ou 90> dias." |
|  | 12. Caso falte o CPF ou o telefone do comprador, exigidos pelo Melhor Envio para o destinatário, o sistema informa o que falta, não compra a etiqueta e mantém o pedido como Pago. |
|  | 13. Caso um passo depois do pagamento da etiqueta falhe (a geração ou o rastreio), o sistema guarda a etiqueta já paga e mantém o pedido como Pago; na nova tentativa, retoma a mesma etiqueta, com a agência da primeira compra, sem pagar outra. Se o Melhor Envio recusar a geração, vale o passo 1, e a próxima tentativa compra uma etiqueta nova. |
|  | 14. Caso o Melhor Envio não devolva o código de rastreio na geração, o pedido fica Enviado sem o código e o link de rastreio, e o e-mail ao comprador sai sem o link; o código chega com o aviso da postagem (passo 10 do fluxo principal). |
