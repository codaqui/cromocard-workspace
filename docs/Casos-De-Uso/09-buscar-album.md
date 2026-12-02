| Nome do Caso de Uso | Buscar Álbum |
|---|---|
| Finalidade/Objetivo | Permitir a filtragem e localização rápida de um álbum específico dentro da biblioteca do usuário através de texto. |
| Atores | Cliente |
| Pré Condições | O usuário deve estar na tela 'Meus álbuns' com a barra de pesquisa interna visível, à esquerda de 'Ordenar por'. |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O usuário digita o nome ou ano do álbum no campo de busca interno ('Buscar álbum pelo nome ou ano'). |  |
|  | 2. O sistema filtra dinamicamente a listagem de álbuns em tempo real conforme os caracteres são inseridos, comparando com um trecho do nome, sem diferenciar maiúsculas e acentos, ou com o ano exato de 4 dígitos. |
| 3. O usuário seleciona o álbum desejado nos resultados filtrados. |  |

### Fluxo Alternativo

| Ações do Ator | Ações do Sistema |
|---|---|
|  | 1. Se o usuário não tiver álbuns adicionados, o sistema apresenta a tela sem álbuns da Listar Álbum (CCD008), com a mensagem e os botões 'Ver catálogo' e 'Solicitar álbum'. |
|  | 2. Se nenhum álbum combinar com o texto, o sistema mostra 'Nenhum álbum encontrado para "<texto>"' e o bloco 'Não encontrou a coleção que você coleciona?' com o botão 'Solicitar álbum'. |
