| Nome do Caso de Uso | Explorar e Entrar em Grupos |
|---|---|
| Finalidade/Objetivo | Permitir que o usuário busque, explore e entre em grupos (comunidades) de interesse relacionados a coleções de cartas, e compartilhe o link de um grupo. |
| Atores | Cliente (papéis `CUSTOMER` e `SELLER`; o administrador da plataforma modera grupos pela CCD062 e não usa esta tela) |
| Pré Condições | O usuário deve estar autenticado no sistema. |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O usuário acessa a tela Comunidades. |  |
|  | 2. O sistema exibe as abas "Todos os Grupos", "Meus Grupos" (grupos em que o usuário é membro e as solicitações dele aguardando aprovação) e "Grupos que Administro", ordenadas por "Mais ativos" (mais mensagens nos últimos 7 dias) ou por nome, e o quadro "Diretrizes de Segurança" com o link para os Termos de Uso. |
| 3. O usuário utiliza o campo de busca para pesquisar grupos por nome ou descrição. |  |
|  | 4. O sistema retorna a lista de grupos correspondentes à pesquisa, exibindo nome, descrição, quantidade de membros e tipo (aberto ou fechado). Grupos excluídos ou suspensos não aparecem; grupos advertidos aparecem sem selo. |
| 5. O usuário seleciona um grupo de interesse ("Entrar no grupo") ou abre a página do grupo para ver a descrição e os administradores antes de entrar. |  |
|  | 6. Se o grupo for aberto, o sistema adiciona o usuário ao grupo imediatamente, com o papel Membro, e exibe a tela do grupo. Quem já saiu do grupo volta a ser membro. |
| 7. O usuário passa a participar do grupo. |  |

### Fluxo Alternativo

| Ações do Ator | Ações do Sistema |
|---|---|
|  | 1. Caso o grupo seja fechado, o sistema envia uma solicitação de entrada, avisa cada administrador do grupo por notificação e informa ao usuário que a solicitação está "Aguardando aprovação". Enquanto houver uma solicitação aguardando, o usuário não pode enviar outra; se ela for recusada, pode pedir de novo. |
|  | 2. Caso a busca não retorne resultados, o sistema exibe uma mensagem informando que nenhum grupo foi encontrado e sugere a criação de um novo grupo. |
|  | 3. Caso o usuário já seja membro do grupo, o sistema informa isso e não cria nova entrada. |
| 4. O membro de um grupo seleciona "Compartilhar". |  |
|  | 5. O sistema exibe o link fixo do grupo e a opção "Copiar link", que copia o link para a área de transferência. |
