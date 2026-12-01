| Nome do Caso de Uso | Buscar por Nome |
|---|---|
| Finalidade/Objetivo | Permitir que o cliente busque cartas pelo nome para localizar um item específico. |
| Atores | Visitante, Cliente |
| Pré Condições | O usuário, com ou sem login, deve estar na aba "Cartas" da página Pesquisar, que lista as cartas do catálogo. |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O cliente digita o nome da carta no campo de busca. |  |
|  | 2. O sistema pesquisa na base de dados as cartas cujo nome corresponda ao termo informado. |
|  | 3. O sistema exibe a lista de cartas encontradas. |
| 4. O cliente seleciona a carta desejada na lista de resultados. |  |

### Fluxo Alternativo

| Ações do Ator | Ações do Sistema |
|---|---|
|  | 1. Se o sistema não encontrar nenhuma carta correspondente ao nome informado, exibe a mensagem 'Nenhuma carta encontrada com os termos informados' e oferece 'Solicitar cadastro da carta →'. |
