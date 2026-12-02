| Nome do Caso de Uso | Interagir no Chat do Grupo |
|---|---|
| Finalidade/Objetivo | Permitir que o usuário participe das conversas do grupo, enviando mensagens de texto. |
| Atores | Cliente |
| Pré Condições | O usuário deve estar autenticado no sistema e ser membro do grupo. |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O usuário acessa a tela do Grupo. |  |
|  | 2. O sistema carrega e exibe o histórico de mensagens do grupo em ordem cronológica, 50 por vez, e a descrição do grupo. |
| 3. O usuário digita uma mensagem de texto (até 2.000 caracteres) no campo e envia. |  |
|  | 4. O sistema grava a mensagem e só então a exibe para todos os membros em tempo real. |
|  | 5. O sistema avisa os outros membros da mensagem nova com uma notificação por grupo, respeitando quem silenciou o grupo e as preferências de notificação. |
| 6. O usuário pode sair do grupo pelo menu "⋯" do topo, onde ficam também as opções de silenciar. |  |

### Fluxo Alternativo

| Ações do Ator | Ações do Sistema |
|---|---|
|  | 1. Caso o grupo possua uma mensagem fixada pelo administrador, o sistema exibe o indicador de mensagem fixada no topo do chat. |
|  | 2. Caso o usuário tente enviar conteúdo que viole as regras da plataforma (telefone, contato por aplicativo de mensagem ou pagamento fora da plataforma), o sistema bloqueia o envio e exibe uma mensagem informando a violação. |
|  | 3. Caso o grupo esteja suspenso, o sistema mostra o histórico e recusa o envio. |
|  | 4. Ao reconectar depois de uma queda, o sistema busca as mensagens enviadas desde a última recebida. |
|  | 5. Caso o último administrador tente sair do grupo, o sistema recusa e pede que ele promova outro administrador antes. |

### Observações

- Fora do MVP, por decisão do PO (01/12/2026): imagens, cartas, anúncios e enquetes no chat (ficam para story própria), reações, responder citando, avisos de sistema, confirmação de leitura, presença online e hashtags do grupo.
