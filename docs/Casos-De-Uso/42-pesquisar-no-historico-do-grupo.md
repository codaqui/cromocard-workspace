| Nome do Caso de Uso | Pesquisar no Histórico do Grupo |
|---|---|
| Finalidade/Objetivo | Permitir que o usuário pesquise as mensagens de texto no histórico de conversas de um grupo. |
| Atores | Cliente |
| Pré Condições | O usuário deve estar autenticado no sistema e ser membro do grupo onde deseja realizar a pesquisa. |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O usuário acessa a tela do Grupo e seleciona a opção 'Pesquisar'. |  |
| 2. O usuário digita o termo de busca (a partir de 2 caracteres) e, se quiser, escolhe o autor. |  |
|  | 3. O sistema busca no texto das mensagens não excluídas do grupo, sem diferenciar maiúsculas nem acentos. |
|  | 4. O sistema exibe o total e os resultados, da mais recente à mais antiga, com o termo destacado, a data, o autor e o selo "Mensagem fixada" quando for o caso. |
| 5. O usuário seleciona um resultado ou navega entre eles com "↑" e "↓" ("Resultado 1 de 12"). |  |
|  | 6. O sistema carrega as mensagens ao redor do resultado, rola a conversa até ele e o destaca visualmente. |
| 7. O usuário fecha a busca pelo "✕". |  |
|  | 8. O sistema fecha o painel e tira o destaque da mensagem. |

### Fluxo Alternativo

| Ações do Ator | Ações do Sistema |
|---|---|
|  | 1. Caso a pesquisa não retorne resultados, o sistema exibe uma mensagem informando que nenhum conteúdo correspondente foi encontrado no histórico do grupo. |

### Observações

- Fora do MVP, por decisão do PO (01/12/2026): buscar em cartas, anúncios, links e fotos, a aba Links, o filtro por período e o selo "Carta compartilhada".
