| Nome do Caso de Uso | Favoritar Grupo |
|---|---|
| Finalidade/Objetivo | Permitir que o usuário favorite um grupo para facilitar seu acesso e acompanhamento dentro da plataforma. |
| Atores | Cliente |
| Pré Condições | O usuário deve estar autenticado e ser membro do grupo, e o grupo deve estar disponível para visualização. |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O usuário acessa o chat do grupo que deseja favoritar. |  |
|  | 2. O sistema apresenta a opção "Favoritar" no topo do chat do grupo, ao lado do menu de opções do grupo, só para os membros do grupo. |
| 3. O usuário seleciona a opção "Favoritar". |  |
|  | 4. O sistema registra o grupo como favorito para o usuário. |
|  | 5. O sistema mostra a opção como "♥ Favoritado" e confirma a ação com "Grupo adicionado aos favoritos." |
| 6. O usuário acessa "Meus Favoritos" > "Grupos". |  |
|  | 7. O sistema lista os grupos favoritados dos quais o usuário é membro, dos mais recentes para os mais antigos, 20 por vez, com "Carregar mais" no fim, cada um com as iniciais e o nome do grupo, a quantidade de membros ("142 membros"), a situação das notificações do grupo para o usuário ("Notificações ativas" ou "Silenciado"), só para leitura, e a opção "Abrir chat". A opção "Abrir chat" e o próprio cartão abrem o chat do grupo. |

### Fluxo Alternativo

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O usuário seleciona novamente a opção de favorito em um grupo já favoritado, ou o ♥ do grupo em "Meus Favoritos". |  |
|  | 2. O sistema remove o grupo da lista de favoritos, atualiza o indicador visual e confirma com "Grupo removido dos favoritos." |
| 3. O usuário tenta favoritar um grupo indisponível: suspenso pela moderação, excluído ou inexistente. |  |
|  | 4. O sistema impede a operação e informa "Este grupo não está disponível para ser favoritado." Grupo ativo ou advertido continua disponível. |
| 5. Um usuário que não é membro do grupo tenta favoritá-lo. |  |
|  | 6. O sistema impede a operação, porque só os membros do grupo podem favoritá-lo. |
| 7. O usuário digita parte do nome em "Buscar nos favoritos...". |  |
|  | 8. O sistema mostra só os grupos favoritados cujo nome contém o texto digitado. Se nenhum corresponder, informa "Nenhum grupo favoritado corresponde à busca." |
|  | 9. Se o usuário não tem grupos favoritados, o sistema mostra "Você ainda não favoritou nenhum grupo." e o link "Explorar comunidades". |
|  | 10. Quando o usuário sai do grupo ou é removido dele, o sistema mantém o favorito, mas deixa de mostrá-lo em "Meus Favoritos" e na contagem de favoritos. Se o usuário voltar a ser membro, o grupo volta a aparecer. |
|  | 11. Quando o grupo é excluído, o sistema deixa de mostrá-lo em "Meus Favoritos" e na contagem. O grupo suspenso continua aparecendo para os membros, sem selo. |
