| Nome do Caso de Uso | Reativar Anúncio |
|---|---|
| Finalidade/Objetivo | Como Vendedor preciso reativar um anúncio para disponibilizar novamente uma carta para venda. |
| Atores | Vendedor |
| Pré Condições | O vendedor deve ter um anúncio com o status 'Pausado'. |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O vendedor acessa seus anúncios pausados e clica em 'Reativar' |  |
|  | 2. O sistema atualiza o status de 'Pausado' para 'Ativo', sem caixa de confirmação, e mostra o aviso "Anúncio reativado" |
|  | 3. O sistema recoloca o anúncio nas listas de busca do marketplace; sem estoque, ele aparece como "Esgotado" até o vendedor repor o estoque |

### Fluxo Alternativo

| Ações do Ator | Ações do Sistema |
|---|---|
|  | 1. Se a conta de recebimento (Stripe) do vendedor não estiver pronta, o sistema impede a reativação e exibe a notificação de erro "Não foi possível reativar: sua conta está com restrição" |
