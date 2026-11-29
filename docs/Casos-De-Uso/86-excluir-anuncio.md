| Nome do Caso de Uso | Excluir Anúncio |
|---|---|
| Finalidade/Objetivo | Como Vendedor preciso excluir um anúncio para retirar uma carta definitivamente do marketplace. |
| Atores | Vendedor |
| Pré Condições | O vendedor deve ter um anúncio criado (ativo ou pausado). |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O vendedor seleciona a opção 'Excluir' no anúncio correspondente |  |
|  | 2. O sistema exibe a caixa de diálogo "Excluir anúncio?", avisando que a ação é permanente, com a caixa "Entendo que esta ação não pode ser desfeita" |
| 3. O vendedor marca a caixa e seleciona "Excluir definitivamente" |  |
|  | 4. O sistema remove o anúncio do marketplace e do painel do vendedor e mostra o aviso "Anúncio excluído". O histórico de vendas já concluídas continua no painel |

### Fluxo Alternativo

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O vendedor seleciona 'Cancelar' na caixa de diálogo |  |
|  | 2. O sistema fecha o aviso e mantém o anúncio inalterado |
|  | 3. Enquanto a caixa "Entendo que esta ação não pode ser desfeita" não estiver marcada, "Excluir definitivamente" fica desabilitado |
|  | 4. Se o anúncio tiver pedido em andamento (aguardando pagamento, pago, enviado ou entregue), o sistema impede a exclusão e mostra "Este anúncio tem pedidos em andamento e não pode ser excluído" |
