| Nome do Caso de Uso | Favoritar Álbum |
|---|---|
| Finalidade/Objetivo | Permitir que o usuário favorite um álbum para facilitar seu acesso e acompanhamento dentro da plataforma. |
| Atores | Cliente |
| Pré Condições | O usuário deve estar autenticado como cliente ou vendedor e o álbum deve estar disponível para visualização. O administrador não vê a opção "Favoritar". |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O usuário acessa a página pública do álbum que deseja favoritar. |  |
|  | 2. O sistema apresenta a opção "Favoritar". |
| 3. O usuário seleciona a opção "Favoritar". |  |
|  | 4. O sistema registra o álbum como favorito para o usuário. |
|  | 5. O sistema mostra a opção como "♥ Favoritado" e confirma a ação com "Álbum adicionado aos favoritos." |
| 6. O usuário acessa "Meus Favoritos" > "Álbuns". |  |
|  | 7. O sistema lista os álbuns favoritados, dos mais recentes para os mais antigos, 20 por vez, com "Carregar mais" no fim, cada um com capa, título, editora e total de cartas, o ♥ e a opção "Abrir álbum", que abre a página pública do álbum. Se o álbum está na coleção do usuário, o cartão mostra também o progresso ("<possuídas> / <total> cartas" e o percentual) e a opção "Faltantes", que abre o álbum na coleção. |

### Fluxo Alternativo

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O usuário seleciona novamente a opção de favorito em um álbum já favoritado. |  |
|  | 2. O sistema remove o álbum da lista de favoritos, atualiza o indicador visual e confirma com "Álbum removido dos favoritos." |
| 3. O usuário tenta favoritar um álbum indisponível (inativo ou excluído do catálogo). |  |
|  | 4. O sistema impede a operação e informa "Este álbum não está disponível para ser favoritado." |
| 5. O usuário seleciona o ♥ de um álbum em "Meus Favoritos" > "Álbuns". |  |
|  | 6. O sistema remove o álbum da lista e mostra o aviso "Álbum “<título>” removido dos favoritos" com a opção "Desfazer". |
| 7. O usuário seleciona "Desfazer". |  |
|  | 8. O sistema favorita o álbum de novo, e ele volta ao topo da lista. |
| 9. O usuário digita parte do título em "Buscar nos favoritos...". |  |
|  | 10. O sistema mostra só os álbuns favoritados cujo título contém o texto digitado, sem diferenciar maiúsculas e acentos. Se nenhum corresponde, mostra "Nenhum álbum favoritado corresponde à busca." |
|  | 11. Se o usuário não tem álbuns favoritados, o sistema mostra "Você ainda não favoritou nenhum álbum." e o link "Buscar álbuns", que abre a busca. |
