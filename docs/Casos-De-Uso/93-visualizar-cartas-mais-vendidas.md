| Nome do Caso de Uso | Visualizar Cartas Mais Vendidas |
|---|---|
| Finalidade/Objetivo | Como Vendedor preciso visualizar as cartas mais vendidas para identificar quais produtos possuem maior procura. |
| Atores | Vendedor |
| Pré Condições | O vendedor deve acessar o painel de métricas/dashboard da sua conta. |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O vendedor acessa a Visão geral do seu painel, onde fica o bloco "Cartas mais vendidas" |  |
|  | 2. O sistema agrupa por carta as vendas do período selecionado (pedidos pagos e não cancelados) e ordena pelo faturamento total, de maior para menor |
|  | 3. O sistema exibe as 5 primeiras em formato de lista, com a posição, a carta (nome, número e coleção), a condição mais vendida, as vendas realizadas, o preço médio e o faturamento total |

### Fluxo Alternativo

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O vendedor muda "Ordenar por:" de "Volume Total (R$)" para "Unidades vendidas" |  |
|  | 2. O sistema ordena o ranking pelas unidades vendidas, de maior para menor |
|  | 3. Se o vendedor nunca vendeu, o sistema indica "Nenhuma carta vendida ainda." |
|  | 4. Se houver vendas, mas nenhuma no período selecionado (ex: último mês sem vendas), o sistema indica 'Não há dados suficientes para formar o ranking no período escolhido' |
