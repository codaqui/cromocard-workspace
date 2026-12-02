| Nome do Caso de Uso | Criar e Administrar Grupo |
|---|---|
| Finalidade/Objetivo | Permitir que o usuário crie um novo grupo e gerencie seus membros, permissões, configurações e mensagens fixadas. |
| Atores | Cliente (Administrador do Grupo) |
| Pré Condições | O usuário deve estar autenticado no sistema; para administrar, deve ser administrador do grupo. |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O usuário acessa a tela Listagem de Grupos e seleciona a opção 'Criar Grupo'. |  |
| 2. O usuário preenche, num formulário único (as etapas "Identificação", "Privacidade" e "Diretrizes" são só guia visual), as informações do grupo: nome, descrição, imagem de capa (PNG, JPG ou WEBP até 4 MB) e tipo de acesso (aberto ou fechado, que já vem "aberto"). |  |
| 3. O usuário confirma a criação do grupo. |  |
|  | 4. O sistema cria o grupo, define o usuário como Administrador, mostra o aviso de sucesso e exibe a tela do grupo recém-criado. |
|  | 5. O sistema disponibiliza, na página de administração (com o total de membros, de administradores e a data de criação), as opções: aprovar ou recusar solicitações de entrada, buscar membros na lista paginada, remover membros, promover membros a administrador ou rebaixar administradores a membro, editar as informações do grupo, excluir o grupo e fixar ou desafixar a mensagem importante. |
|  | 6. O sistema avisa o solicitante quando a solicitação é aprovada ou recusada e o membro quando é removido. |

### Fluxo Alternativo

| Ações do Ator | Ações do Sistema |
|---|---|
|  | 1. Caso os campos obrigatórios (nome e tipo de acesso) não estejam preenchidos, o sistema exibe mensagens de validação e impede a criação até que sejam corrigidos. |
|  | 2. Caso o administrador tente excluir o grupo, o sistema solicita confirmação antes da exclusão, que é definitiva para os usuários: o grupo some para todos e não é restaurado pela tela. |
| 3. O administrador tenta remover o criador do grupo ou remover ou rebaixar o último administrador. |  |
|  | 4. O sistema recusa e explica que o grupo sempre mantém pelo menos um administrador e que o criador não é removido. |
| 5. O administrador fixa uma mensagem num grupo que já tem outra fixada. |  |
|  | 6. O sistema desafixa a anterior: cada grupo tem uma mensagem fixada por vez, com quem fixou e quando. |

### Observações

- Fora do MVP, por decisão do PO (01/12/2026): foto do grupo além da capa, cidade do grupo, regras do grupo, papel de moderador, banir membro, convidar membros, texto de apresentação do solicitante, presença online e contagem de denúncias por membro.
- Um membro removido pode pedir para entrar de novo.
