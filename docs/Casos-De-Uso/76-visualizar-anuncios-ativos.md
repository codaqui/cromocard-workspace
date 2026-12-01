| Nome do Caso de Uso | Visualizar Anúncios Ativos |
|---|---|
| Finalidade/Objetivo | Como Vendedor preciso visualizar meus anúncios ativos para acompanhar as cartas que estão à venda no marketplace. |
| Atores | Vendedor |
| Pré Condições | O vendedor deve estar autenticado com o papel Vendedor. |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O vendedor seleciona "Meus anúncios" no grupo Vendedor do menu lateral, ou o indicador "Anúncios Ativos" da Visão geral do vendedor. |  |
|  | 2. O sistema exibe a tela "Meus Anúncios" com os cartões "Anúncios ativos", "Pausados" e "Esgotados", cada um com o total do vendedor. O cartão "Anúncios ativos" mostra também quantos foram criados nos últimos 7 dias ("+6 esta semana"). |
| 3. O vendedor seleciona a aba "Ativos". |  |
|  | 4. O sistema busca os anúncios do próprio vendedor que estão ativos e com estoque, e exibe a lista com a carta (imagem, nome e coleção), a condição, o preço, o estoque e o status, dos mais recentes para os mais antigos, 20 por página. |

### Fluxo Alternativo

| Ações do Ator | Ações do Sistema |
|---|---|
|  | 1. Caso não existam anúncios ativos, o sistema exibe a mensagem: “Não existem anúncios ativos no momento.” |
| 2. O vendedor digita um termo em "Buscar por carta ou coleção...". |  |
|  | 3. O sistema mostra só os anúncios cuja carta ou coleção contém o termo. |
| 4. O vendedor escolhe outra ordenação em "Mais recentes". |  |
|  | 5. O sistema reordena a lista por "Mais recentes", "Menor preço" ou "Maior preço". |
| 6. O vendedor seleciona as abas "Todos", "Pausados" ou "Esgotados". |  |
|  | 7. O sistema mostra todos os anúncios do vendedor, só os pausados ou só os ativos sem estoque, com o total de cada aba no rótulo. |

### Regras

- Um anúncio ativo tem o status Ativo e estoque maior que zero. Um anúncio Ativo com estoque zero aparece como "Esgotado"; um
  anúncio Pausado aparece como "Pausado". Anúncio excluído não aparece.
- Editar, pausar, reativar, repor estoque e excluir anúncio são os casos de uso 85 a 88.
