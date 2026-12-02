| Nome do Caso de Uso | Denunciar Mensagem no Grupo |
|---|---|
| Finalidade/Objetivo | Permitir que o usuário denuncie uma mensagem considerada inadequada ou que viole as regras da comunidade dentro de um grupo. |
| Atores | Cliente |
| Pré Condições | O usuário deve estar autenticado no sistema e ser membro do grupo onde a mensagem foi enviada. |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O usuário acessa a tela do Grupo e localiza a mensagem que deseja denunciar. |  |
| 2. O usuário seleciona a opção 'Denunciar Mensagem' no menu de ações da mensagem (o mesmo menu de ações do chat pessoal). |  |
|  | 3. O sistema exibe um formulário com os motivos de denúncia: golpe ou pagamento fora da plataforma; spam ou divulgação repetida; ofensa, assédio ou discurso de ódio; carta falsificada ou réplica; outro motivo. |
| 4. O usuário seleciona o motivo da denúncia e, opcionalmente, adiciona uma descrição de até 500 caracteres (obrigatória em "outro motivo"). |  |
| 5. O usuário confirma o envio da denúncia. |  |
|  | 6. O sistema registra a denúncia com status 'Pendente', notifica os administradores do grupo e a coloca na fila de mensagens denunciadas da moderação da plataforma (CCD062). Quem enviou a mensagem não sabe quem a denunciou. |
|  | 7. O sistema exibe o aviso "Denúncia enviada". |

### Fluxo Alternativo

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O usuário cancela a denúncia antes de confirmar. |  |
|  | 2. O sistema descarta o formulário e retorna à tela do grupo sem registrar a denúncia. |
| 3. O usuário tenta denunciar a própria mensagem ou uma mensagem que ele já denunciou. |  |
|  | 4. O sistema recusa a denúncia e explica o motivo. Outros membros podem denunciar a mesma mensagem. |

### Observações

- Fora do MVP, por decisão do PO (01/12/2026): ocultar a mensagem só para si, a fila de denúncias do administrador do grupo e banir do grupo; a moderação fica com a CCD062.
