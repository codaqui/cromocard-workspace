| Nome do Caso de Uso | Editar Perfil |
|---|---|
| Finalidade/Objetivo | Como Vendedor preciso editar meu perfil para manter minhas informações atualizadas. |
| Atores | Vendedor |
| Pré Condições | O usuário deve estar autenticado como vendedor e na Visão geral do Painel do vendedor. |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O vendedor clica em 'Editar perfil da loja' |  |
|  | 2. O sistema abre o modal 'Editar Perfil do Vendedor' com o nome da loja (obrigatório, até 160 caracteres), o logo (PNG, JPG ou WEBP de até 4 MB), a bio da loja (opcional, até 300 caracteres) e o endereço da loja (cromocard.com.br/u/<usuário>), só para leitura |
| 3. O vendedor altera as informações e clica em 'Salvar Perfil' |  |
|  | 4. O sistema valida os dados, atualiza o perfil da loja, fecha o modal e exibe 'Perfil da loja atualizado' |

### Fluxo Alternativo

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O vendedor deixa o nome da loja vazio, passa do limite de um campo ou envia um logo fora do formato ou maior que 4 MB |  |
|  | 2. O sistema exibe o erro no campo e não salva |
| 3. O vendedor clica em 'Cancelar' |  |
|  | 4. O sistema fecha o modal sem alterar o perfil |

Dados pessoais, e-mail, CPF e nome de usuário são editados na CCD048. A conta de recebimento é a da CCD108. Decisões do PO em 01/12/2026 (spec da CCD091, L1–L8).
