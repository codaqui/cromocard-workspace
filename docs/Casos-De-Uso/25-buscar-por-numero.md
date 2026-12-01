| Nome do Caso de Uso | Buscar por Número |
|---|---|
| Finalidade/Objetivo | Permitir que o cliente busque cartas pelo número para encontrar uma carta específica dentro de uma coleção. |
| Atores | Visitante, Cliente |
| Pré Condições | O usuário, com ou sem login, deve estar na aba "Cartas" da página Pesquisar, que lista as cartas do catálogo. |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O cliente informa o número da carta no campo de busca. |  |
|  | 2. O sistema pesquisa na base de dados as cartas cujo número corresponda ao valor informado. |
|  | 3. O sistema exibe a lista de cartas encontradas. |
| 4. O cliente seleciona a carta desejada na lista de resultados. |  |

### Fluxo Alternativo

| Ações do Ator | Ações do Sistema |
|---|---|
|  | 1. Se o sistema não encontrar nenhuma carta com o número informado, exibe a mensagem 'Nenhuma carta encontrada com os termos informados' e oferece 'Solicitar cadastro da carta →'. |
