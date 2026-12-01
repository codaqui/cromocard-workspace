| Nome do Caso de Uso | Marcar Carta como Possuo |
|---|---|
| Finalidade/Objetivo | Permitir que o cliente marque uma carta como possuída para registrar que o item faz parte da coleção. |
| Atores | Cliente |
| Pré Condições | O cliente deve estar autenticado e na tela de visualização de cartas de um álbum da sua coleção. |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O cliente seleciona uma carta e marca a opção 'Possuo'. |  |
|  | 2. O sistema valida a solicitação de alteração de status. |
|  | 3. O sistema atualiza o status da carta para 'Possuo' na coleção do cliente, com 1 unidade, inclusive quando a carta estava repetida. |
|  | 4. O sistema recalcula o progresso do álbum, contando cada carta possuída ou repetida uma vez só. |
|  | 5. O sistema mostra a mudança na carta e no progresso na mesma hora, sem esperar a confirmação. |

### Fluxo Alternativo

| Ações do Ator | Ações do Sistema |
|---|---|
|  | 1. Caso haja instabilidade na conexão, o sistema devolve a carta ao status anterior e informa 'Não foi possível salvar. Verifique a conexão e tente novamente.'. |
|  | 2. O sistema mantém a opção 'Possuo' desabilitada se a carta já tiver o status 'Possuo'. |
|  | 3. Se a carta for de um álbum que não está na coleção do cliente, o sistema recusa a marcação e orienta adicionar o álbum antes. |
