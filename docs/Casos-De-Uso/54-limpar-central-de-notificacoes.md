| Nome do Caso de Uso | Limpar Central de Notificações |
|---|---|
| Finalidade/Objetivo | Permitir que o usuário remova as notificações apresentadas em sua central de notificações e zere rapidamente o contador de não lidas. |
| Atores | Cliente, Vendedor |
| Pré Condições | O usuário deve estar autenticado como cliente ou vendedor e possuir notificações na central. |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O usuário acessa a central de notificações. |  |
|  | 2. O sistema apresenta as notificações disponíveis. |
| 3. O usuário seleciona a opção "Limpar notificações". |  |
|  | 4. O sistema solicita a confirmação da ação: "Limpar a central?", "Todas as notificações saem da central. Esta ação não pode ser desfeita.". |
| 5. O usuário confirma a limpeza. |  |
|  | 6. O sistema remove todas as notificações da central do usuário, mesmo com um filtro aplicado na tela. |
|  | 7. O sistema atualiza a interface e informa "Central de notificações limpa.". |

### Fluxo Alternativo

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O usuário cancela a operação. |  |
|  | 2. O sistema mantém as notificações sem alterações. |
|  | 3. Caso não existam notificações, o sistema informa "Sua central já está vazia.". |
| 4. O usuário seleciona "Marcar todas como lidas". |  |
|  | 5. O sistema marca como lidas todas as notificações não lidas da central, zera o contador de não lidas, mostra "Tudo em dia!" e o aviso "<n> notificações marcadas como lidas" com a opção "Desfazer". |
|  | 6. No grupo "HOJE", o sistema mostra só as notificações não lidas; o grupo "ANTERIORES" mostra todas. |
| 7. O usuário seleciona "Desfazer" no aviso. |  |
|  | 8. O sistema volta a marcar como não lidas exatamente as notificações que acabou de marcar. |
| 9. O usuário seleciona "Excluir notificação" no menu "⋮" de uma notificação. |  |
|  | 10. O sistema remove aquela notificação da central e informa "Notificação excluída.". |
