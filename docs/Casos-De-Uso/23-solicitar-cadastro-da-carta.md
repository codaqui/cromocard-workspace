| Nome do Caso de Uso | Solicitar Cadastro da Carta |
|---|---|
| Finalidade/Objetivo | Permitir que o cliente solicite o cadastro de uma carta que ainda não está disponível na base de dados da plataforma. |
| Atores | Cliente |
| Pré Condições | O cliente deve estar autenticado e ter pesquisado a carta sem encontrar o resultado desejado. |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O cliente seleciona a opção 'Solicitar cadastro da carta', no modal 'Adicionar carta' ou na busca do catálogo sem resultado. |  |
|  | 2. O sistema apresenta um formulário para o cliente informar os dados da carta: nome, número, álbum (ou 'Carta avulsa'), franquia (preenchida pelo álbum, ou escolhida entre as categorias cadastradas para a carta avulsa), raridade, idioma, ano de lançamento (opcional), a imagem da frente (obrigatória) e a do verso (opcional), JPG, PNG ou WEBP até 4 MB, com a prévia da carta, sem preço, e as 3 últimas solicitações do cliente com o status. |
| 3. O cliente preenche os dados solicitados e confirma o envio. |  |
|  | 4. O sistema registra a solicitação, encaminha para a fila de análise do administrador e exibe a confirmação 'Solicitação enviada'. |

### Fluxo Alternativo

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O cliente tenta enviar o formulário sem preencher os campos obrigatórios (nome, número, álbum, franquia, raridade, idioma e foto da frente). |  |
|  | 2. O sistema mostra 'Informe o <campo>.' abaixo de cada campo pendente e mantém o formulário aberto com o que já foi preenchido. |
