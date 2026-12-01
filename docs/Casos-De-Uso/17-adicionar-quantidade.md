| Nome do Caso de Uso | Adicionar Quantidade |
|---|---|
| Finalidade/Objetivo | Permitir que o cliente adicione a quantidade de uma carta para registrar quantas unidades possui. |
| Atores | Cliente |
| Pré Condições | O cliente deve estar autenticado e na tela de visualização de cartas de um álbum da sua coleção, com a carta marcada como possuída ou repetida. |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O cliente seleciona uma carta e clica no botão para aumentar a quantidade (+). |  |
|  | 2. O sistema atualiza a quantidade registrada no banco de dados para a carta específica; com 2 unidades ou mais, a carta passa a 'Repetida'. |
|  | 3. O sistema exibe o novo valor numérico na interface da carta. |

### Fluxo Alternativo

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O cliente clica no número e digita a quantidade manualmente. |  |
|  | 2. Se o valor não for um número inteiro de 1 a 999, o sistema bloqueia a entrada, não salva a alteração e exibe o alerta 'Informe um número inteiro de 1 a 999.'. |
|  | 3. O sistema mantém o botão (+) desabilitado se a carta estiver como faltante; o cliente marca 'Possuo' antes. |
