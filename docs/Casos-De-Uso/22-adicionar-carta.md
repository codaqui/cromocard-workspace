| Nome do Caso de Uso | Adicionar Carta |
|---|---|
| Finalidade/Objetivo | Permitir que o cliente adicione uma carta à sua coleção para registrar o item entre os seus itens. |
| Atores | Cliente |
| Pré Condições | O cliente deve estar autenticado e ter localizado a carta na plataforma, no modal 'Adicionar carta' do álbum ou no perfil da carta. |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O cliente seleciona a opção de 'Adicionar' na carta desejada. |  |
|  | 2. O sistema inclui a carta na coleção do cliente com o status 'Possuo' e quantidade inicial de 1; se o álbum da carta ainda não estiver na coleção, o sistema o inclui também; a carta avulsa, sem álbum, entra sem progresso. |
|  | 3. O sistema atualiza o status visual da carta na interface, recalcula o progresso do álbum e mostra o aviso 'Carta adicionada à sua coleção'. |

### Fluxo Alternativo

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O cliente localiza uma carta que já consta em sua coleção como possuída ou repetida. |  |
|  | 2. O sistema mostra o selo 'JÁ ESTÁ NA COLEÇÃO' com a opção 'Atualizar quantidade', sem criar um registro duplicado; no perfil da carta, o botão aparece como 'Na coleção', desabilitado. |
|  | 3. Se a carta estiver na coleção como faltante, o sistema a trata como nova e a grava como 'Possuo'. |
