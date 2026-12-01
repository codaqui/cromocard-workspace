
| Nome do Caso de Uso | Editar Dados do Perfil |
|---|---|
| Finalidade/Objetivo | Permitir que o usuário altere e atualize seus dados pessoais e informações apresentadas em seu perfil. |
| Atores | Cliente, Vendedor |
| Pré Condições | O usuário deve estar autenticado e possuir um perfil cadastrado. |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O usuário acessa seu perfil. |  |
|  | 2. O sistema apresenta os dados atuais do perfil já em modo de edição: nome, nome de usuário, celular com DDD e a apresentação (até 300 caracteres), o e-mail só para leitura, a foto e os endereços de entrega. |
| 3. O usuário altera as informações desejadas. |  |
|  | 4. O sistema valida os dados informados. |
| 5. O usuário seleciona a opção "Salvar". |  |
|  | 6. O sistema atualiza os dados do perfil. |
|  | 7. O sistema exibe uma mensagem confirmando a atualização. |

### Fluxo Alternativo

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O usuário informa dados inválidos ou incompletos. |  |
|  | 2. O sistema impede o salvamento e informa quais campos precisam ser corrigidos. |
| 3. O usuário cancela a edição. |  |
|  | 4. O sistema descarta as alterações e mantém os dados anteriores. |
| 5. O usuário tenta remover o endereço principal. |  |
|  | 6. O sistema não remove e pede que outro endereço seja escolhido como principal antes; com um endereço só, ele não pode ser removido. |
|  | 7. Caso o endereço editado ou removido já tenha sido usado como entrega de um pedido, o sistema não altera esse registro: a edição grava um endereço novo no lugar dele e a remoção só o esconde da lista, para o pedido manter o endereço com que foi feito. |
| 8. O usuário troca o nome de usuário. |  |
|  | 9. O sistema aceita o nome se nenhuma conta o usa, nem uma conta excluída, e o link público antigo deixa de funcionar. O nome de usuário já definido não pode ficar em branco. |
| 10. O usuário envia uma foto nova ou remove a foto atual. |  |
|  | 11. O sistema grava a foto (PNG, JPG ou WEBP até 4 MB) ou, ao remover, volta a mostrar as iniciais; outro arquivo é recusado com aviso. |
| 12. O usuário cadastra um endereço e informa o CEP. |  |
|  | 13. O sistema busca o CEP e preenche logradouro, bairro, cidade e UF; o primeiro endereço da conta vira o principal. |
| 14. O usuário escolhe outro endereço como principal. |  |
|  | 15. O sistema marca o novo principal e tira a marcação do anterior; pedidos e envios já gerados continuam com o endereço deles. |
