| Nome do Caso de Uso | Remover Álbum |
|---|---|
| Finalidade/Objetivo | Permitir a exclusão completa e a limpeza dos dados de progresso de um álbum específico da conta do usuário. |
| Atores | Cliente |
| Pré Condições | O usuário deve estar autenticado e abrir o menu de opções de um álbum da sua coleção, no detalhe do álbum ou no cartão em 'Meus álbuns'. |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O usuário clica no ícone de opções do álbum e seleciona 'Remover da minha coleção'. |  |
|  | 2. O sistema abre um modal de confirmação alertando que todo o progresso de marcação daquele checklist será perdido. |
| 3. O usuário clica no botão de confirmação definitiva 'Remover álbum'. |  |
|  | 4. O sistema exclui os vínculos lógicos do banco de dados, mostra o aviso 'Álbum removido da sua coleção' e abre 'Meus álbuns' com a listagem atualizada. |
|  | 5. O álbum removido deixa de contar no resumo, no compartilhamento e nas contagens da coleção; os anúncios do vendedor não mudam. |

### Fluxo Alternativo

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. Caso o usuário clique em 'Cancelar' ou no 'X' do modal de confirmação, o sistema fecha o pop-up sem realizar nenhuma alteração nos dados. |  |
|  | 2. Se o usuário adicionar o mesmo álbum de novo, o sistema o restaura com o progresso zerado, sem as marcações antigas. |
