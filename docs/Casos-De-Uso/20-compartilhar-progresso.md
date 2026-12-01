| Nome do Caso de Uso | Compartilhar Progresso |
|---|---|
| Finalidade/Objetivo | Permitir que o cliente compartilhe o progresso do seu álbum para mostrar a outras pessoas o andamento da sua coleção. |
| Atores | Cliente |
| Pré Condições | O cliente deve estar autenticado, ter um nome de usuário e possuir um álbum com progresso registrado. |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O cliente acessa o resumo do álbum e clica na opção 'Compartilhar Progresso'. |  |
|  | 2. O sistema gera o cartão com as estatísticas e percentuais atuais do álbum (valor estimado, as três cartas possuídas de maior preço e a hora da última atualização), o link público do álbum ('/u/<nome de usuário>/albuns/<id do álbum>') e o QR Code do link. |
| 3. O cliente seleciona o meio de compartilhamento: copiar o link, WhatsApp, X, Facebook, o compartilhamento do próprio navegador ou baixar a imagem do cartão. |  |
|  | 4. O sistema processa o compartilhamento e confirma: o botão de copiar mostra 'Link copiado' por 2 segundos, e as redes abrem numa nova aba. |
|  | 5. Quem abre o link, mesmo sem login, vê a página pública do progresso do álbum e, se o cliente deixar ligada a opção de mostrar as faltantes, a lista das cartas que faltam. |

### Fluxo Alternativo

| Ações do Ator | Ações do Sistema |
|---|---|
|  | 1. Caso o álbum esteja com 0% de progresso, o sistema exibe alerta perguntando se o cliente deseja realmente compartilhar um álbum vazio. |
|  | 2. Se a coleção do cliente não estiver pública, o link e as opções de compartilhamento ficam desabilitados com o aviso 'Ligue Coleção pública para compartilhar', e quem abre o link vê que a página não foi encontrada. |
|  | 3. Se o cliente não tiver nome de usuário, o sistema pede para defini-lo no Perfil antes de compartilhar. |
