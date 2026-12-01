| Nome do Caso de Uso | Buscar por Coleção |
|---|---|
| Finalidade/Objetivo | Permitir que o cliente busque cartas pertencentes a uma coleção específica. |
| Atores | Visitante, Cliente |
| Pré Condições | O usuário, com ou sem login, deve estar na aba "Cartas" da página Pesquisar, que lista as cartas do catálogo. |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O cliente seleciona a coleção (o álbum do catálogo) desejada no filtro de busca. |  |
|  | 2. O sistema filtra as cartas pertencentes à coleção informada. |
|  | 3. O sistema exibe a lista de cartas encontradas. |
| 4. O cliente seleciona a carta desejada na lista de resultados. |  |

### Fluxo Alternativo

| Ações do Ator | Ações do Sistema |
|---|---|
|  | 1. Se a coleção selecionada não possuir cartas cadastradas, o sistema exibe a mensagem 'Nenhuma carta encontrada com os termos informados' e oferece 'Solicitar cadastro da carta →'. |
