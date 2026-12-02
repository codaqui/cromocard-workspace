# User Stories


> Legenda:
> - `**` = Futuro
> - `***` = Futuro Marketplace. Desde 18/11/2026, a fatia mínima do marketplace (explorar, ver anúncio, comprar com Stripe, enviar com Melhor Envio e liberar o pagamento) é MVP e perdeu a marca: CCD068, 069, 071, 072, 074, 075, 077, 078, 079 e 080, e as novas CCD108–111. Em 22/11/2026 a CCD034, a CCD067 e a CCD082 também viraram MVP (o Figma ganhou as telas), e a CCD033, a CCD070, a CCD081 e a CCD089 saíram do projeto (ADR-069); a CCD032, a CCD037, a CCD038, a CCD073, a CCD076 e a CCD083, que já tinham tela no Figma, também viraram MVP.
> - `++` = Escopo Adicional: veio do protótipo no Figma e não estava na documentação ([escopo-adicional.md](escopo-adicional.md))

## 1. Painel Público (Home, Login, Cadastro)

| User Story | Narrativa |
|---|---|
| Visualizar Destaques | Como visitante eu quero ver destaques, cartas mais procuradas, anúncios recentes e categorias na tela Home. |
| Buscar Global | Como visitante eu quero buscar cartas, usuários e grupos diretamente no painel público. |
| Criar Conta | Como visitante eu quero me cadastrar via e-mail informando nome de usuário e tipo de usuário, aceitando termos e confirmando o e-mail. |
| Realizar Login | Como visitante eu quero fazer login com e-mail/senha ou Google, com a opção de lembrar usuário. |
| Central de Ajuda /FAQ | Como visitante eu quero acessar uma página de dúvidas frequentes (FAQ) para entender como funcionam as compras, as vendas e os álbuns antes de criar minha conta. |
| Recuperar Senha | Como visitante eu quero solicitar a recuperação da minha senha caso eu a esqueça. |

## 2. Painel Cliente (Dashboard)

| User Story | Narrativa |
|---|---|
| Visualizar Resumo da Coleção | Como Cliente preciso visualizar um resumo da minha coleção para acompanhar de forma rápida a quantidade e os principais itens cadastrados. |
| Listar Álbuns | Como Cliente preciso listar meus álbuns para visualizar as coleções cadastradas em minha conta. |
| Buscar Álbum | Como Cliente preciso buscar álbuns para localizar rapidamente uma coleção específica. |
| Solicitar Álbum | Como Cliente preciso solicitar o cadastro de um novo álbum para expandir as opções da plataforma. |
| Remover Álbum | Como Cliente preciso remover álbuns da minha coleção para manter apenas as coleções que desejo acompanhar. |
| Compartilhar Coleção | Como Cliente preciso compartilhar minha coleção para permitir que outros usuários visualizem meus álbuns e itens cadastrados. |
| Visualizar Cartas | Como Cliente preciso visualizar as cartas de um álbum para acompanhar os itens que fazem parte da coleção. |
| Marcar Carta como Possuo | Como Cliente preciso marcar uma carta como possuo para registrar que o item faz parte da minha coleção. |
| Marcar Carta como Faltante | Como Cliente preciso marcar uma carta como faltante para identificar quais itens ainda preciso adquirir. |
| Marcar Carta Repetida | Como Cliente preciso marcar uma carta como repetida para identificar os itens duplicados da minha coleção. |
| Adicionar Quantidade | Como Cliente preciso adicionar a quantidade de uma carta para registrar quantas unidades possuo. |
| Remover Carta | Como Cliente preciso remover uma carta da minha coleção para manter meus registros atualizados. |
| Visualizar Progresso | Como Cliente preciso visualizar o progresso do álbum para acompanhar o percentual de figurinhas que já possuo. |
| Compartilhar Progresso | Como Cliente preciso compartilhar o progresso do meu álbum para mostrar a outras pessoas o andamento da minha coleção. |
| Pesquisar Carta | Como Cliente preciso pesquisar uma carta para localizar o item que desejo adicionar à minha coleção. |
| Adicionar Carta | Como Cliente preciso adicionar uma carta à minha coleção para registrar o item entre os meus itens. |
| Solicitar Cadastro da Carta | Como Cliente preciso solicitar o cadastro de uma carta para que itens ainda não disponíveis na plataforma possam ser adicionados posteriormente. |
| Buscar por Nome | Como Cliente preciso buscar cartas por nome para localizar um item específico. |
| Buscar por Número | Como Cliente preciso buscar cartas por número para encontrar uma carta específica dentro de uma coleção. |
| Buscar por Coleção | Como Cliente preciso buscar cartas por coleção para visualizar itens pertencentes a uma coleção específica. |
| Buscar por Categoria | Como Cliente preciso filtrar cartas por categoria para encontrar itens de um determinado tipo. |
| Buscar por Raridade | Como Cliente preciso filtrar cartas por raridade para encontrar itens com características específicas. |
| Buscar por Idioma | Como Cliente preciso filtrar cartas por idioma para encontrar cartas na língua desejada. |
| Visualizar Detalhes | Como Cliente preciso visualizar os detalhes de uma carta para conhecer suas características antes de realizar uma compra. |
| Visualizar Informações da Carta | Como Cliente preciso visualizar as informações da carta para conhecer suas características e identificação. |
| Buscar por Estado da Carta | Como Cliente preciso filtrar cartas por estado de conservação para encontrar itens de acordo com a condição desejada. |
| Buscar por Vendedor | Como Cliente preciso buscar cartas por vendedor para visualizar os anúncios disponibilizados por um usuário específico. |
| Ordenar por Menor Preço | Como Cliente preciso ordenar as cartas pelo menor preço para encontrar as opções mais econômicas. |
| Ordenar por Maior Preço | Como Cliente preciso ordenar as cartas pelo maior preço para comparar os itens de maior valor. |
| Ordenar por Mais Recentes | Como Cliente preciso ordenar as cartas pelas mais recentes para visualizar os novos anúncios publicados. |
| Comparar Preços | Como Cliente preciso comparar preços de uma carta para identificar a melhor opção de compra.** |
| Comprar | Como Cliente preciso comprar uma carta para adquirir o item disponibilizado no marketplace. |
| Entrar em Contato | Como Cliente preciso entrar em contato com o vendedor pelo chat para negociar e tirar dúvidas. |
| Visualizar Fotos | Como Cliente preciso visualizar fotos da carta para verificar visualmente o item antes da compra. |
| Ampliar Carta | Como Cliente preciso ampliar as imagens da carta para analisar seus detalhes e estado de conservação.** |
| Visualizar Histórico de Preços | Como Cliente preciso visualizar o histórico de preços para acompanhar a variação do valor da carta. |
| Visualizar Anúncios Ativos | Como Vendedor preciso visualizar meus anúncios ativos para acompanhar os itens que estão atualmente disponíveis para venda. |
| Visualizar Pedidos | Como Cliente preciso visualizar meus pedidos para acompanhar as compras realizadas na plataforma. |
| Confirmar Entrega e Liberar Pagamento | Como Cliente quero que o pagamento só seja liberado ao vendedor depois que a carta for entregue para comprar com segurança. |
| Escanear Carta por Imagem | Como Cliente preciso escanear uma carta por imagem para identificar o item de forma automática.** |
| Escanear Código | Como Cliente preciso escanear o código de uma carta para localizar suas informações de forma rápida.** |
| Mostrar Todas as Cartas | Como Cliente preciso visualizar todas as cartas disponíveis no marketplace para encontrar itens de meu interesse. |
| Visualizar Estado da Carta | Como Cliente preciso visualizar o estado da carta para avaliar sua condição de conservação antes da compra.** |
| Visualizar Quantidade Disponível | Como Cliente preciso visualizar a quantidade disponível para saber quantas unidades podem ser adquiridas. |
| Visualizar Dados do Vendedor | Como Cliente preciso visualizar os dados do vendedor para conhecer o responsável pelo anúncio. |
| Conversar com Vendedor | Como Cliente preciso conversar com o vendedor para esclarecer dúvidas sobre a carta antes da compra (atendida pela CCD073 Entrar em Contato, decisão de 27/11/2026).*** |
| Comprar Carta | Como Cliente preciso comprar a carta diretamente pelo anúncio para realizar a aquisição do item. |
| Compartilhar Anúncio | Como Cliente preciso compartilhar um anúncio para permitir que outras pessoas visualizem a carta disponível.** |
| Denunciar Anúncio | Como Cliente preciso denunciar um anúncio para informar à plataforma possíveis irregularidades. |
| Denunciar Vendedor | Como Cliente preciso denunciar um vendedor que tenha uma irregularidade dentro da plataforma. |

## 3. Minha Coleção (Álbuns e Cartas)

| User Story | Narrativa |
|---|---|
| Interagir com o Álbum | Como Cliente preciso marcar cartas da grade do álbum como possuo, faltante ou repetida, alterando quantidades. |
| Ordenar Coleção | Como Cliente preciso poder ordenar minhas cartas visualmente na tela por valor de mercado, data de adição ou ordem alfabética. |
| Visualizar Progresso do Álbum | Como Cliente preciso visualizar a porcentagem de completude do álbum e poder compartilhá-lo externamente. |
| Resetar Progresso do Álbum | Como Cliente preciso poder limpar todos os dados de um álbum caso decida recomeçar a coleção do zero. |
| Adicionar Carta ao Portfólio | Como Cliente preciso pesquisar e adicionar cartas soltas ao meu portfólio para controle pessoal. |
| Solicitar Cadastro de Carta | Como Cliente preciso solicitar ao sistema o cadastro de uma carta caso ela não exista na busca global. |
| Compartilhar Coleção | Como Cliente preciso gerar um link público ou exportar dados para compartilhar minha coleção nas redes sociais. |
| Escanear Carta ou Código | Como Cliente preciso usar a câmera para escanear a imagem da carta ou código de barras para acelerar a adição no catálogo.** |
| Votar em Solicitação de Catálogo | Como Cliente preciso votar a favor, neutro ou contra uma sugestão de nova categoria para ajudar o administrador a decidir o que entra no catálogo.++ |

## 4. Grupos da Comunidade

| User Story | Narrativa |
|---|---|
| Explorar e Entrar em Grupos | Como Cliente preciso buscar grupos, solicitar entrada ou compartilhar o link de um grupo existente. |
| Denunciar Mensagem no Grupo | Como Cliente preciso poder reportar uma mensagem ofensiva ou spam dentro do grupo para que os administradores a avaliem e excluam. |
| Silenciar Notificações de Grupo | Como Cliente preciso silenciar temporariamente um grupo muito ativo para não receber alertas dele a todo momento. |
| Pesquisar no Histórico do Grupo | Como Cliente preciso uma barra de busca dentro do grupo para localizar mensagens, links ou cartas enviadas em dias anteriores. |
| Criar e Administrar Grupo | Como Cliente preciso criar um grupo, administrar seus membros e fixar mensagens importantes. |
| Interagir no Chat do Grupo | Como Cliente preciso utilizar o chat de texto do grupo para conversar com outros membros, divulgar as cartas que procuro e combinar informalmente horários e locais para trocas presenciais. |
| Compartilhar Cartas | Como Cliente preciso compartilhar cartas no grupo para apresentar itens na minha coleção aos participantes.** |
| Compartilhar Imagens | Como Cliente preciso compartilhar imagens no grupo para enviar conteudos.** |

## 5. Chat Pessoal (Conversas)

| User Story | Narrativa |
|---|---|
| Responder Mensagem Específica | Como Cliente preciso poder dar "reply" diretamente em uma mensagem antiga no chat para manter o contexto da conversa. |
| Visualizar Mensagens | Como Cliente preciso visualizar minhas mensagens para acompanhar as conversas pessoais com outros colecionadores. |
| Moderar Contatos Privados | Como Cliente preciso ter a opção de bloquear ou denunciar usuários com comportamento inadequado no chat. |
| Visualizar Status de Leitura | Como Cliente preciso ver um indicador (ex: check azul) para saber se o colecionador já leu minha mensagem.** |
| Conversar com Colecionador | Como Cliente preciso conversar com outros colecionadores de forma privada via chat para alinhar trocas. Desde 27/11/2026 faz parte da CCD046 Visualizar Mensagens (nova conversa e envio). |
| Enviar Anexos e Localização | Como Cliente preciso enviar imagens, compartilhar minhas cartas e mandar minha localização no chat.** |

## 6. Perfil e Configurações

| User Story | Narrativa |
|---|---|
| Editar Dados do Perfil | Como Cliente ou Vendedor preciso editar minhas informações, alterar minha foto (avatar) e gerenciar meus endereços cadastrados. |
| Exibir Vitrine de Conquistas | Como Cliente preciso que as medalhas/badges que eu ganhei (ex: "Colecionador Veterano") fiquem em destaque na página pública do meu perfil. |
| Denunciar Perfil | Como Cliente preciso poder reportar um perfil inteiro na plataforma caso suspeite que seja um bot ou golpista. |
| Configurar Privacidade e Senha | Como Cliente preciso alterar minha senha e configurar as opções de privacidade do meu portfólio (público/privado). |
| Exclusão da Conta | Como Cliente preciso poder excluir a minha conta, que some da plataforma e pode ser reativada depois, para deixar de usar o CromoCard. |
| Compartilhar Conquista Externa | Como Cliente preciso um botão para compartilhar uma nova conquista alcançada (ex: "Álbum Completo!") diretamente nos meus stories do Instagram ou WhatsApp.** |
| Gerenciar Plano PRO | Como Cliente preciso acessar minhas configurações para assinar planos e cadastrar métodos de pagamento da assinatura premium.** |

## 7. Notificações e Favoritos

| User Story | Narrativa |
|---|---|
| Visualizar Notificações | Como Cliente preciso ser notificado sobre novas mensagens, convites para grupos e atualizações da plataforma. |
| Limpar Central de Notificações | Como Cliente preciso um botão de "Marcar todas como lidas" para zerar rapidamente o contador de avisos do sistema. |
| Favoritar Álbum | Como Cliente preciso favoritar álbuns para acessá-los rapidamente posteriormente. |
| Favoritar Carta | Como Cliente preciso favoritar uma carta para acessá-la posteriormente com facilidade. |
| Favoritar Grupo | Como Cliente preciso favoritar um grupo para acessá-lo posteriormente com facilidade. |
| Configurar Alertas de Preço | Como Cliente preciso configurar alertas para receber uma notificação na plataforma imediatamente quando um item da minha lista de favoritos baixar de preço no mercado agregado.** |

## 8. BackOffice (Administração)

| User Story | Narrativa |
|---|---|
| Visualizar Dashboard Gerencial | Como Administrador eu quero visualizar KPIs (total de usuários, cartas cadastradas, novos cadastros), relatórios no painel e cadastros dos vendedores. |
| Gestão de Usuários | Como Administrador eu quero criar, editar, suspender, excluir e alterar permissões de acesso de qualquer usuário da plataforma. |
| Disparar Notificação Global | Como Administrador eu quero ter um painel para criar e disparar notificações em massa para a base inteira de usuários informando novidades. |
| Gestão de Catálogo | Como Administrador eu quero cadastrar, editar, excluir ou importar em lote (CSV) as cartas e álbuns do sistema global. |
| Gestão de Comunidade (Grupos) | Como Administrador eu quero poder excluir, suspender grupos e moderar mensagens denunciadas na plataforma. |
| Exportar Relatórios Gerenciais | Como Administrador eu quero exportar os gráficos e tabelas da Dashboard (ex: novos cadastros do mês) para um arquivo CSV ou PDF. |
| Aprovar Solicitações | Como Administrador eu quero analisar e aprovar sugestões de novas cartas, álbuns e categorias feitas pelos usuários. |
| Log de Auditoria Administrativa | Como Administrador eu quero ver um log do sistema registrando qual moderador apagou um grupo ou baniu um usuário para ter controle de segurança das ações da minha equipe. |
| Configurações Globais | Como Administrador eu quero configurar o banner da Home, categorias padrão e templates de notificações da plataforma. |
| Validar Cadastro de Vendedor | Como Administrador eu quero analisar os dados e os documentos de um vendedor e aprovar ou reprovar o credenciamento dele para que só lojistas verificados vendam na plataforma.++ |
| Notificar Pendência Cadastral | Como Administrador eu quero avisar um vendedor, no site e por e-mail, sobre uma pendência no cadastro e o prazo para regularizar para que ele corrija os dados sem precisar recomeçar.++ |
| Acompanhar Evolução de Cadastros | Como Administrador eu quero ver no Dashboard um gráfico dos novos cadastros de colecionadores e de lojistas certificados por período, comparado com a meta mensal, para acompanhar o crescimento da plataforma.++ |
| Visualizar Indicadores Financeiros | Como Administrador eu quero ver no Dashboard o valor em custódia, o valor liquidado no dia e o valor retido em garantia para acompanhar o dinheiro que passa pelo marketplace.++ |
| Gerenciar Dados Complementares do Usuário | Como Administrador eu quero registrar e buscar usuários por nome de usuário (@), telefone e CPF e ver o último acesso de cada um para identificar a conta com rapidez.++ |
| Aplicar Sanção a Usuário | Como Administrador eu quero advertir, suspender por um prazo ou banir definitivamente um usuário, com justificativa, para punir quem descumpre as regras na medida da infração.++ |
| Agendar Notificação Global | Como Administrador eu quero agendar uma notificação global para uma data e hora futuras para comunicar novidades no momento certo.++ |
| Segmentar Notificação Global | Como Administrador eu quero enviar uma notificação global só para um público (colecionadores ativos ou vendedores) e escolher os canais para não incomodar quem não é o alvo.++ |
| Exportar Log de Auditoria | Como Administrador eu quero baixar em arquivo os registros filtrados do log de auditoria para guardar ou analisar fora da plataforma.++ |
| Ordenar Categorias Padrão | Como Administrador eu quero definir a ordem das categorias padrão e fixar uma no topo para controlar o que aparece primeiro no menu e na vitrine.++ |
| Duplicar Carta | Como Administrador eu quero criar uma carta a partir de outra já cadastrada para não digitar de novo os dados em comum.++ |
| Salvar Rascunho de Carta | Como Administrador eu quero salvar uma carta incompleta como rascunho, fora do catálogo, para terminar o cadastro depois.++ |
| Consultar Histórico de Relatórios | Como Administrador eu quero ver os relatórios exportados recentemente e baixar de novo um arquivo já gerado para não precisar exportar outra vez.++ |
| Gerenciar Pedidos e Pagamentos | Como Administrador eu quero acompanhar os pedidos e pagamentos do marketplace e cancelar com reembolso ou liberar o pagamento de um pedido para resolver problemas entre comprador e vendedor. |

## 9. Painel Vendedor

| User Story | Narrativa |
|---|---|
| Criar Anúncio | Como Vendedor preciso criar um anúncio para disponibilizar minhas cartas para venda no marketplace. |
| Editar Anuncio | Como Vendedor preciso editar meus anúncios para manter suas informações atualizadas. |
| Excluir Anuncio | Como Vendedor preciso excluir um anúncio para retirar uma carta definitivamente do marketplace. |
| Pausar Anúncio | Como Vendedor preciso pausar um anúncio para interromper temporariamente sua disponibilidade para venda. |
| Reativar Anúncio | Como Vendedor preciso reativar um anúncio para disponibilizar novamente uma carta para venda. |
| Denunciar Usuario | Como Vendedor preciso denunciar usuários para informar comportamentos inadequados à plataforma. |
| Editar Perfil | Como Vendedor preciso editar meu perfil para manter minhas informações atualizadas. |
| Visualizar Total de Vendas | Como Vendedor preciso visualizar o total de vendas para acompanhar a quantidade de negociações realizadas. |
| Visualizar Cartas Mais Vendidas | Como Vendedor preciso visualizar as cartas mais vendidas para identificar quais produtos possuem maior procura. |
| Conectar Conta de Recebimento | Como Vendedor preciso conectar minha conta de recebimento na Stripe para receber o valor das minhas vendas. |
| Gerar Etiqueta de Envio | Como Vendedor preciso gerar a etiqueta de envio de um pedido pago para despachar a carta com rastreio. |

## Observações

| User Story | Narrativa |
|---|---|
| ** - Futuro | Obs: Categoria do album, seleção, times.<br>Categoria card, elementos.<br>Acessibilidade narrador, daltonismo, alto contraste. Desde 22/11/2026 essas três (CCD034, CCD037 e CCD038) são MVP (ADR-069). |
| *** - Futuro Marketplace |  |
| ++ - Escopo Adicional | Veio do protótipo no Figma e não estava na documentação; entra só quando o PO puxar para uma sprint. Índice e telas em [escopo-adicional.md](escopo-adicional.md). |
