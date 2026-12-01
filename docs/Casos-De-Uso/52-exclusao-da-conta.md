| Nome do Caso de Uso | Exclusão da Conta |
|---|---|
| Finalidade/Objetivo | Permitir que o usuário exclua a própria conta, que é desativada (soft delete, ADR-015) e some da plataforma, podendo ser reativada depois. |
| Atores | Cliente (inclusive o Vendedor, com as mesmas regras). O Administrador não exclui a própria conta. |
| Pré Condições | O usuário deve estar autenticado e possuir uma conta ativa. |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O usuário acessa as configurações da conta. |  |
|  | 2. O sistema apresenta a opção de exclusão da conta. |
| 3. O usuário seleciona "Excluir conta". |  |
|  | 4. O sistema apresenta uma mensagem de confirmação informando as consequências da exclusão. |
| 5. O usuário confirma a exclusão da conta. |  |
|  | 6. O sistema solicita a confirmação de segurança: a senha atual ou, na conta criada pelo Google (sem senha), digitar "EXCLUIR". |
| 7. O usuário realiza a confirmação. |  |
|  | 8. O sistema desativa a conta (soft delete), encerra os anúncios ativos, revoga todas as sessões, registra a exclusão no log de auditoria e leva o usuário à tela de login com um aviso. |

### Fluxo Alternativo

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O usuário cancela a exclusão. |  |
|  | 2. O sistema cancela a operação e mantém a conta ativa. |
| 3. O usuário não consegue realizar a confirmação de segurança. |  |
|  | 4. O sistema impede a exclusão da conta e informa que a confirmação é necessária. |
| 5. O usuário tem um pedido em andamento (pago, enviado ou entregue sem confirmação), como comprador ou vendedor. |  |
|  | 6. O sistema impede a exclusão e informa que os pedidos em andamento precisam ser concluídos antes. |
| 7. O usuário é o único administrador de um grupo com outros membros. |  |
|  | 8. O sistema impede a exclusão e informa que é preciso passar a administração do grupo antes. |
| 9. O usuário com a conta excluída entra de novo (login normal ou Google) e escolhe "Reativar conta". |  |
|  | 10. O sistema reativa a conta e o usuário já entra logado. |

### Regras de Negócio

- A exclusão é um soft delete (ADR-015): a conta, o perfil público, os anúncios e a coleção somem das consultas públicas, e nada é apagado de vez.
- As mensagens do usuário em conversas e grupos ficam com o autor "Usuário excluído".
- A conta de recebimento no Stripe do vendedor fica intocada.
- O Administrador não exclui a própria conta por aqui.
