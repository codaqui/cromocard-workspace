| Nome do Caso de Uso | Silenciar Notificações de Grupo |
|---|---|
| Finalidade/Objetivo | Permitir que o usuário silencie as notificações de um grupo específico para não receber alertas de novas mensagens e atividades. |
| Atores | Cliente |
| Pré Condições | O usuário deve estar autenticado no sistema e ser membro do grupo que deseja silenciar. |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O usuário acessa a tela do Grupo e seleciona o sino no topo do chat do grupo. |  |
| 2. O usuário seleciona a opção 'Silenciar Notificações'. |  |
|  | 3. O sistema exibe as opções de período de silenciamento (1 hora, 8 horas, 1 semana, até eu reativar) num modal com "Cancelar" e "✕", que fecham sem mudar nada; o botão de confirmar acompanha o período ("Silenciar por 8 horas", "Silenciar por 1 semana", "Silenciar até eu reativar"). |
| 4. O usuário escolhe o período desejado. |  |
|  | 5. O sistema desativa as notificações do grupo pelo período selecionado e exibe um indicador visual de que o grupo está silenciado (o sino cortado). O silêncio pausa os avisos do sino e o e-mail daquele grupo; as mensagens continuam chegando no chat. "Até eu reativar" não tem prazo (ADR-096). |

### Fluxo Alternativo

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. Caso o usuário deseje reativar as notificações antes do período escolhido, ele seleciona o mesmo sino (cortado) e escolhe 'Reativar Notificações'. |  |
|  | 2. O sistema reativa as notificações imediatamente e remove o indicador de silenciamento. |

### Regras de Negócio

- RN1. Um aviso do grupo só é gerado para o membro se a preferência geral de avisos de grupos (CCD053) estiver ligada e o grupo não estiver silenciado para ele.
- RN2. Passado o período, os avisos voltam sozinhos, sem ação do membro.
- RN3. Quem sai do grupo e volta começa sem silêncio.
