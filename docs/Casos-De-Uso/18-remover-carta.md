| Nome do Caso de Uso | Remover Carta |
|---|---|
| Finalidade/Objetivo | Permitir que o cliente remova uma carta da sua coleção para manter os registros atualizados. |
| Atores | Cliente |
| Pré Condições | O cliente deve estar autenticado e possuir a carta em sua coleção. |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O cliente seleciona uma carta e aciona o botão de diminuir quantidade (-) ou a lixeira 'Remover da coleção'. |  |
|  | 2. O sistema subtrai a quantidade: o botão (-) tira uma unidade; a lixeira pede confirmação ('Remover <carta> da sua coleção?', com 'Cancelar' e 'Remover carta') e tira todas. |
|  | 3. O sistema avalia a quantidade: com 1 unidade, a carta volta a 'Possuo'; com zero, o status passa a 'Faltante', sem excluir o registro. |
|  | 4. O sistema atualiza a interface e o progresso da coleção. |

### Fluxo Alternativo

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O cliente tenta remover uma carta cuja quantidade já é zero. |  |
|  | 2. O sistema mantém o botão (-) e a lixeira desabilitados. |
