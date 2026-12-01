| Nome do Caso de Uso | Pesquisar Carta |
|---|---|
| Finalidade/Objetivo | Permitir que o cliente pesquise uma carta para localizar o item que deseja adicionar à sua coleção. |
| Atores | Cliente |
| Pré Condições | O cliente deve estar autenticado e com o modal "Adicionar carta" aberto pelo "+ Adicionar carta" do detalhe do álbum. |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O cliente insere o nome ou o número da carta no campo de busca, com pelo menos 2 caracteres. |  |
|  | 2. O sistema procura o termo no nome e no número das cartas publicadas do catálogo inteiro, sem diferenciar maiúsculas de minúsculas; ficam de fora as cartas em rascunho, as excluídas e as de álbum inativo. |
|  | 3. O sistema lista até 20 resultados, com as cartas do álbum aberto primeiro e depois por nome; cada resultado mostra a imagem, o nome e a linha "<álbum> • Nº <número> • <variante>" (a carta avulsa mostra "Carta avulsa" no lugar do álbum, e o que não existir sai da linha). |
| 4. O cliente seleciona a carta desejada a partir dos resultados. |  |

### Fluxo Alternativo

| Ações do Ator | Ações do Sistema |
|---|---|
|  | 1. Se o sistema não encontrar nenhuma correspondência, exibe a mensagem 'Nenhuma carta encontrada com os termos informados'. |
