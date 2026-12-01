| Nome do Caso de Uso | Visualizar Total de Vendas |
|---|---|
| Finalidade/Objetivo | Como Vendedor preciso visualizar o total de vendas para acompanhar a quantidade de negociações realizadas. |
| Atores | Vendedor |
| Pré Condições | O vendedor deve acessar o painel de métricas/dashboard da sua conta. |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O vendedor acessa a Visão geral do seu painel e escolhe o período ("Hoje", "Últimos 7 dias", "Este Mês", "1 Ano" ou "Personalizado"; o padrão é "Este Mês") |  |
|  | 2. O sistema calcula a soma das vendas do período, isto é, dos pedidos pagos e não cancelados, pela data do pagamento |
|  | 3. O sistema exibe o cartão "Total de Vendas" com o total, a quantidade de vendas concluídas e a variação contra o período anterior, o cartão "Liberado no mês" com o valor "A liberar", o cartão "Anúncios Ativos" e o gráfico "Vendas e faturamento por dia", que alterna entre "Faturamento (R$)" e "Unidades Vendidas" |
|  | 4. O sistema exibe os destaques "Melhor Dia do Mês" e "Vendas Realizadas Hoje" |

### Fluxo Alternativo

| Ações do Ator | Ações do Sistema |
|---|---|
|  | 1. Se for um vendedor iniciante sem vendas, o painel exibirá as métricas zeradas com incentivos para realizar a primeira venda: sem a conta de recebimento pronta, o aviso para conectar ou aguardar a Stripe; com a conta pronta, "Nenhuma venda no período. Crie seu primeiro anúncio para começar a vender." com o botão "Criar Novo Anúncio" |
