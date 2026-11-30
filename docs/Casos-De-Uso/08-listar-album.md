| Nome do Caso de Uso | Listar Álbum |
|---|---|
| Finalidade/Objetivo | Exibir de forma organizada os álbuns que pertencem à coleção do usuário. |
| Atores | Cliente |
| Pré Condições | O usuário deve estar logado e selecionar a opção 'Álbuns' no menu de navegação. |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O usuário clica na opção 'Álbuns' do menu principal. |  |
|  | 2. O sistema consulta os álbuns da coleção do usuário, sem os excluídos do catálogo, do mais recente para o mais antigo. |
|  | 3. O sistema exibe a página 'Meus álbuns' com os indicadores de cartas (total, possuo, faltantes e marcadas como possuo nos últimos 7 dias) e a lista completa de álbuns, sem paginação, mostrando de cada um a capa, o título, a categoria, a editora e o ano, as cartas que possui sobre o total, o percentual concluído, as faltantes e as repetidas. |

### Fluxo Alternativo

| Ações do Ator | Ações do Sistema |
|---|---|
|  | 1. Se o usuário não tiver álbuns na coleção, o sistema apresenta uma mensagem convidando a procurar um álbum no catálogo, com os botões 'Ver catálogo' e 'Solicitar álbum'. |
| 2. O usuário escolhe outra ordenação: 'Mais recentes', 'Maior progresso' ou 'Nome'. |  |
|  | 3. O sistema reordena a lista conforme a opção escolhida. |
| 4. O usuário abre o menu de opções de um álbum. |  |
|  | 5. O sistema mostra as ações 'Resetar progresso' e 'Remover da minha coleção'. |
