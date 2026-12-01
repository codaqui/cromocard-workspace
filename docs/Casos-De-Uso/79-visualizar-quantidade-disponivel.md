| Nome do Caso de Uso | Visualizar Quantidade Disponível |
|---|---|
| Finalidade/Objetivo | Como Cliente preciso visualizar a quantidade disponível de uma carta para verificar se existe estoque suficiente antes de realizar uma compra. |
| Atores | Visitante, Cliente |
| Pré Condições | O ator deve estar visualizando o detalhe de um anúncio. |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O ator acessa o detalhe do anúncio. |  |
|  | 2. O sistema busca a quantidade disponível da carta no anúncio, já descontada a quantidade reservada por checkouts em andamento (a reserva baixa o estoque, CCD072). |
|  | 3. O sistema exibe a quantidade disponível, ao lado do preço e da condição, e a lista "Outros anúncios desta carta", com os anúncios ativos com estoque de outros vendedores, do menor preço para o maior, "Ordenar" e "Ver anúncio". Sem outros anúncios, a lista mostra "Não há outros anúncios desta carta.". Quando o ator é o dono do anúncio, a tela mostra a quantidade sem o botão "Comprar". |

### Fluxo Alternativo

| Ações do Ator | Ações do Sistema |
|---|---|
|  | 1. Caso a quantidade seja zero ou o anúncio esteja pausado ou encerrado, o sistema mostra "Indisponível" no lugar de "Comprar" e os outros anúncios da carta. |
|  | 2. Caso o anúncio tenha sido excluído, o sistema responde "Anúncio não encontrado". |
