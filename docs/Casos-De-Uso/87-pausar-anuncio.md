| Nome do Caso de Uso | Pausar Anúncio |
|---|---|
| Finalidade/Objetivo | Como Vendedor preciso pausar um anúncio para interromper temporariamente sua disponibilidade para venda. |
| Atores | Vendedor |
| Pré Condições | O vendedor deve ter um anúncio com o status 'Ativo'. |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O vendedor seleciona 'Pausar' no anúncio em "Meus Anúncios" |  |
|  | 2. O sistema abre a caixa de diálogo "Pausar anúncio", avisando que o anúncio sai do marketplace temporariamente e pode ser reativado quando ele quiser |
| 3. O vendedor confirma em "Pausar anúncio" |  |
|  | 4. O sistema atualiza o status do anúncio para 'Pausado' e mostra o aviso "Anúncio pausado" |
|  | 5. O sistema oculta imediatamente o anúncio das buscas e listagens públicas do marketplace |

### Fluxo Alternativo

| Ações do Ator | Ações do Sistema |
|---|---|
|  | 1. Caso o anúncio tenha um pedido aguardando pagamento (a reserva da compra), o sistema alerta "Este anúncio tem uma compra em andamento e não pode ser pausado agora" e o anúncio continua ativo |
| 2. O vendedor seleciona 'Cancelar' na caixa de diálogo |  |
|  | 3. O sistema fecha o aviso e mantém o anúncio ativo |
