| Nome do Caso de Uso | Buscar Global |
|---|---|
| Finalidade/Objetivo | Permitir que o visitante busque cartas, usuários e grupos diretamente no painel público. |
| Atores | Visitante |
| Pré Condições | O visitante deve estar na tela Home ou ter a barra de busca visível. |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O visitante seleciona a barra de busca global. |  |
|  | 2. O sistema habilita o campo para digitação. |
| 3. O visitante informa o termo desejado (ex: nome da carta) e submete a busca. |  |
|  | 4. O sistema valida o termo (de 2 a 100 caracteres, sem contar os espaços das pontas) e procura por trecho, sem diferenciar maiúsculas: cartas pelo nome e pelo número, usuários pelo nome de usuário, grupos pelo nome e álbuns pelo título. |
|  | 5. O sistema apresenta "Resultados para “<termo>”", o resumo "<n> cartas, <n> usuários, <n> grupos e <n> álbuns" e as abas Tudo, Cartas, Usuários, Grupos e Álbuns. Na aba Tudo, mostra até 4 anúncios ativos das cartas encontradas, 2 usuários (clientes e vendedores ativos; o vendedor com "<n> vendas" concluídas) e, numa seção "Grupos e álbuns", 2 grupos ativos ou advertidos e 2 álbuns ativos do catálogo. A aba Cartas lista as cartas do catálogo com os filtros de pesquisa (casos 24 a 29), e as contagens de cartas contam essa lista; as outras abas mostram só o seu grupo, 8 itens por vez. Cada anúncio leva ao detalhe do anúncio, e cada carta do catálogo leva ao perfil da carta. |

### Fluxo Alternativo

| Ações do Ator | Ações do Sistema |
|---|---|
|  | 1. Caso a busca não retorne nenhum resultado, exibir a mensagem 'Nenhum resultado encontrado para o termo pesquisado' e o texto 'Confira a grafia ou busque pelo nome da coleção.'. |
|  | 2. Se o visitante sem login seleciona "Entrar no grupo" ou "Solicitar entrada", o sistema abre "Entre para continuar" e, depois do login, volta à busca. |
|  | 3. Se o termo tem menos de 2 caracteres, o sistema não busca e pede pelo menos 2; aberta pelo item "Pesquisar" do menu, sem termo, a página "BUSCA" fica sem resultados, com o campo do topo em foco. |
