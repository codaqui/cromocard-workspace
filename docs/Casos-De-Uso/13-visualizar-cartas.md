| Nome do Caso de Uso | Visualizar Cartas |
|---|---|
| Finalidade/Objetivo | Permitir que o cliente visualize as cartas de um álbum da sua coleção para acompanhar os itens que possui, que faltam e que estão repetidos. |
| Atores | Cliente |
| Pré Condições | O cliente deve estar autenticado e acessar os detalhes de um álbum da sua coleção. |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O cliente seleciona um álbum da sua coleção. |  |
|  | 2. O sistema busca as cartas publicadas do álbum selecionado e o status de cada uma na coleção do cliente; carta nunca marcada conta como faltante, sem gravar nada. |
|  | 3. O sistema exibe o cabeçalho do álbum (capa, título, editora, categoria e total de cartas, com o seletor para trocar entre os álbuns da coleção) e as cartas em grade, ordenadas pelo número, 24 por vez, com o botão 'Carregar mais'. |
|  | 4. O sistema mostra em cada carta a imagem, o número, o nome, o subtítulo, a variante, o preço médio dos últimos 30 dias e o status: 'NO ÁLBUM', '<n> REPETIDAS' ou 'FALTANDO'. |
|  | 5. O sistema exibe a dica 'Dica: marque cada carta do álbum' com o botão 'Comprar Faltantes'. |

### Fluxo Alternativo

| Ações do Ator | Ações do Sistema |
|---|---|
|  | 1. Se o álbum ainda não possuir cartas mapeadas, o sistema exibe a mensagem 'Nenhuma carta cadastrada para este álbum ainda'. |
| 2. O cliente escolhe a exibição em lista. |  |
|  | 3. O sistema exibe as mesmas cartas, com as mesmas informações, em formato de lista. |
| 4. O cliente escolhe uma aba de status: 'Todas', 'Possuo', 'Faltantes' ou 'Repetidas'. |  |
|  | 5. O sistema mostra só as cartas daquele status, com a contagem de cada aba e o texto 'Exibindo <n> de <total> itens'. |
|  | 6. Se o álbum não estiver na coleção do cliente, o sistema informa que o álbum não foi encontrado. |
