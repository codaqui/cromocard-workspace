| Nome do Caso de Uso | Buscar Categoria do Card |
|---|---|
| Finalidade/Objetivo | Como Cliente preciso pesquisar e visualizar os cards através dos seus elementos específicos para encontrar Card exatos dentro da minha coleção. |
| Atores | Cliente (`CUSTOMER` e `SELLER`) |
| Pré Condições | O cliente deve estar autenticado e no detalhe de um álbum da sua coleção. |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O cliente informa os elementos da carta nos filtros do detalhe do álbum: nome ou número, número exato ("Nº"), idioma e raridade |  |
|  | 2. O sistema valida os parâmetros de busca informados |
|  | 3. O sistema restringe a lista do álbum (possuídas, faltantes e repetidas, junto com a aba e a seleção) às cartas que atendem a todos os elementos informados |

### Fluxo Alternativo

| Ações do Ator | Ações do Sistema |
|---|---|
|  | 1. Caso nenhum card corresponda aos elementos pesquisados, o sistema apresenta a mensagem 'Nenhum card encontrado com estes elementos' e o botão 'Limpar filtros', que volta a lista inteira |
