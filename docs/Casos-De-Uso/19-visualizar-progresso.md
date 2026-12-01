| Nome do Caso de Uso | Visualizar Progresso |
|---|---|
| Finalidade/Objetivo | Permitir que o cliente visualize o progresso do álbum para acompanhar o percentual de cartas. |
| Atores | Cliente |
| Pré Condições | O cliente deve estar autenticado e possuir o álbum em sua coleção. |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O cliente acessa a tela de resumo da sua coleção ou do álbum. |  |
|  | 2. O sistema calcula a proporção entre as cartas possuídas (com status 'Possuo' ou 'Repetida', cada carta uma vez) e o total de cartas cadastrado no álbum, arredondada para baixo, de modo que 100% só aparece com o álbum completo. |
|  | 3. O sistema renderiza a barra de progresso, o percentual de conclusão e quantas cartas faltam (o total menos as possuídas). |
|  | 4. No detalhe do álbum, o sistema mostra também as cartas no álbum, as faltantes e as repetidas. |

### Fluxo Alternativo

| Ações do Ator | Ações do Sistema |
|---|---|
|  | 1. Caso o álbum não tenha um número total de cartas cadastrado no sistema, exibir 'Progresso indisponível'. |
|  | 2. Se o álbum estiver entre 90% e 99%, o cartão do álbum mostra o selo 'QUASE COMPLETO!'; se faltarem 5 cartas ou menos, mostra o aviso 'Apenas <n> cartas!'. |
