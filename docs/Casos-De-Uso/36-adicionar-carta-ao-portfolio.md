| Nome do Caso de Uso | Adicionar Carta ao Portfólio |
|---|---|
| Finalidade/Objetivo | Permitir que o usuário adicione uma carta à sua coleção pessoal, registrando-a como item que possui, com a quantidade de unidades. |
| Atores | Cliente |
| Pré Condições | O usuário deve estar autenticado no sistema. |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O usuário acessa o detalhe de um álbum e seleciona '+ Adicionar carta'. |  |
| 2. O usuário localiza a carta desejada no modal 'Adicionar carta' (por pesquisa, escaneamento de imagem ou código). |  |
|  | 3. O sistema exibe as informações da carta encontrada (nome, número, coleção, imagem) com um campo de quantidade, que começa em 1 e aceita de 1 a 999. |
| 4. O usuário informa a quantidade e seleciona 'Adicionar'. |  |
|  | 5. O sistema registra a carta na coleção do usuário com o status 'possuo' (ou 'repetida', com 2 unidades ou mais) e a quantidade informada; se o álbum da carta não estiver na coleção, o sistema o inclui também. |
|  | 6. O sistema atualiza o progresso do álbum correspondente e exibe o aviso 'Carta adicionada à sua coleção'. |

### Fluxo Alternativo

| Ações do Ator | Ações do Sistema |
|---|---|
|  | 1. Caso a carta já esteja registrada na coleção do usuário como possuída ou repetida, o sistema mostra o selo 'JÁ ESTÁ NA COLEÇÃO' e oferece a opção 'Atualizar quantidade'; ao salvar, exibe 'Quantidade atualizada para <n>'. |
|  | 2. O modal mostra sempre o link 'Solicitar cadastro da carta'; caso a carta não seja encontrada na base de dados, o sistema também o destaca junto da mensagem de que nada foi encontrado. |
