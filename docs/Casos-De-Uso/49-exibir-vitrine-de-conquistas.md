| Nome do Caso de Uso | Exibir Vitrine de Conquistas |
|---|---|
| Finalidade/Objetivo | Permitir que o usuário visualize suas conquistas obtidas na plataforma, apresentando seu progresso e realizações de forma organizada em seu perfil. |
| Atores | Cliente; Visitante (só a vitrine do perfil público) |
| Pré Condições | O usuário deve estar autenticado e possuir um perfil cadastrado. |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O usuário acessa seu perfil. |  |
|  | 2. O sistema identifica as conquistas obtidas pelo usuário entre as conquistas da plataforma: "Primeiro álbum" (adicionou o primeiro álbum), "Álbum completo" (completou um álbum), "100 cartas" (marcou 100 cartas como possuo), "Primeiro grupo" (entrou num grupo da comunidade) e "Veterano" (1 ano na CromoCard). |
|  | 3. O sistema apresenta a vitrine de conquistas no perfil, com as conquistas ainda disponíveis na plataforma, na ordem acima: as obtidas em destaque, as ainda não obtidas apagadas e o contador "<obtidas> de <total> • aparecem no seu perfil público". |
| 4. O usuário seleciona uma conquista. |  |
|  | 5. O sistema exibe os detalhes da conquista selecionada numa janela: nome, descrição, critério e a data em que foi obtida, ou "Ainda não obtida". |

### Fluxo Alternativo

| Ações do Ator | Ações do Sistema |
|---|---|
|  | 1. Caso o usuário ainda não possua conquistas, o sistema exibe a mensagem "Nenhuma conquista obtida" no lugar do contador, e todas as conquistas continuam apagadas. |
|  | 2. Caso uma conquista não esteja mais disponível, o sistema informa "Os detalhes desta conquista não podem ser exibidos.". |
|  | 3. Uma vez por dia, o sistema confere os critérios das conquistas de cada usuário com a conta ativa (não suspensa, bloqueada nem excluída) e concede as que ele atingiu, contando só a coleção, os álbuns, as cartas e os grupos que ainda existem; "100 cartas" são 100 cartas diferentes marcadas como possuo ou repetida. A conquista concedida não é retirada depois, mesmo que o usuário deixe de atender ao critério. |
|  | 4. No perfil público do usuário, a vitrine mostra só as conquistas obtidas, na ordem do passo 2, sem o contador. Sem nenhuma conquista obtida, a seção de conquistas não aparece. A privacidade da coleção não esconde as conquistas. |
