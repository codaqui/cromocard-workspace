| Nome do Caso de Uso | Comprar |
|---|---|
| Finalidade/Objetivo | Como Cliente preciso comprar uma carta anunciada no marketplace, com o pagamento retido pela plataforma até a carta ser entregue. |
| Atores | Cliente |
| Pré Condições | O cliente deve estar autenticado, com a conta ativa, e o anúncio deve estar ativo, com quantidade disponível, e não ser do próprio cliente. Vendedores também compram, como clientes. |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O cliente seleciona "Comprar" no detalhe do anúncio. |  |
|  | 2. O sistema apresenta o checkout com a carta, a condição, o vendedor, o endereço de entrega e as opções de frete. Cada pedido tem uma unidade de um anúncio. |
| 3. O cliente escolhe o endereço de entrega (o principal vem escolhido) ou cadastra um novo no próprio checkout, e informa o CPF, se o cadastro ainda não tiver. Com CPF no cadastro, o checkout não mostra o campo. |  |
|  | 4. O sistema calcula as opções de frete (Correios e Jadlog) a partir do CEP do endereço principal do vendedor, do CEP de entrega e do pacote padrão de uma carta, com o preço e o prazo de cada uma. |
| 5. O cliente escolhe o frete (nenhum vem escolhido) e seleciona "Ir para o pagamento". |  |
|  | 6. O sistema confere de novo a disponibilidade, cria o pedido como "Aguardando pagamento", com um número sequencial, o total (carta + frete) em reais e o frete escolhido, reserva a carta por 30 minutos (a quantidade disponível do anúncio baixa uma unidade) e leva o cliente à página de pagamento da Stripe. |
| 7. O cliente paga com cartão na página da Stripe. |  |
|  | 8. O sistema recebe a confirmação da Stripe, marca o pedido como "Pago", mantém o valor retido na plataforma e avisa o vendedor por e-mail que há uma venda paga para enviar. |
|  | 9. O sistema mostra ao cliente "Pagamento confirmado", com o número do pedido (`#PED-00001`), a carta, o total e o prazo de 2 dias para o vendedor enviar, com "Ver pedido" e "Continuar comprando", que leva ao Marketplace. |

### Fluxo Alternativo

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O visitante seleciona "Comprar". |  |
|  | 2. O sistema mostra "Entre para continuar"; depois do login, o usuário volta para o anúncio. |
|  | 3. Caso o anúncio esteja esgotado ou pausado, o sistema mostra "Indisponível" no lugar de "Comprar" e os outros anúncios da carta. No próprio anúncio, o botão "Comprar" não aparece. |
|  | 4. Caso a carta esgote antes do pagamento (passo 6), o sistema informa que ela não está mais disponível e volta ao anúncio. |
|  | 5. Caso não haja frete para o CEP de entrega, o sistema informa e pede outro endereço. |
| 6. O cliente cancela na página da Stripe ou não paga em 30 minutos. |  |
|  | 7. Ao voltar da página da Stripe sem pagar, ou passados os 30 minutos, o sistema marca o pedido como "Cancelado", com o motivo "pagamento não concluído", marca o pagamento como rejeitado, devolve a carta ao estoque e mostra "Pagamento não concluído", com "Tentar de novo" (abre o checkout do mesmo anúncio, que cria outro pedido) e "Voltar ao anúncio". O pedido continua em Meus pedidos. |
|  | 8. Caso o cartão seja recusado, a própria página da Stripe informa e permite usar outro cartão. |
|  | 9. Caso o cálculo do frete falhe (Melhor Envio fora do ar ou com erro), o sistema mostra "Não foi possível calcular o frete agora. Tente novamente em instantes.", diferente do aviso de "sem frete", e o cliente não segue para o pagamento. |
|  | 10. Caso o cliente volte da Stripe antes de a confirmação do pagamento chegar, o sistema mostra "Confirmando o pagamento…" e confere o pedido por alguns segundos; se a confirmação demorar, informa que ela pode levar alguns minutos e oferece "Ver pedido". |
|  | 11. Caso o CPF informado seja inválido, o sistema informa "CPF inválido."; caso já seja de outra conta, informa "Este CPF já está em uso em outra conta.". Em nenhum dos casos o pedido é criado. |
|  | 12. Caso o vendedor não tenha endereço principal cadastrado, o sistema informa no bloco do frete que o vendedor ainda não pode enviar cartas e o cliente não segue para o pagamento. |
|  | 13. Caso o anúncio tenha sido excluído ou o vendedor esteja suspenso, bloqueado ou excluído, o sistema trata o anúncio como inexistente e mostra a página de conteúdo não encontrado. |
