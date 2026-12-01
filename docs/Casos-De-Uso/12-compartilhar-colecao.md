| Nome do Caso de Uso | Compartilhar Coleção |
|---|---|
| Finalidade/Objetivo | Permitir que o cliente compartilhe sua coleção para que outros visualizem seus álbuns e itens. |
| Atores | Cliente |
| Pré Condições | O cliente deve estar autenticado, ter um nome de usuário e possuir uma coleção cadastrada. |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O cliente seleciona 'Compartilhar coleção' no Início ou em 'Meus álbuns'. |  |
|  | 2. O sistema mostra o resumo da coleção (álbuns, cartas possuídas e o progresso de cada álbum), o interruptor 'Coleção pública', o link de compartilhamento ('/u/<nome de usuário>') e as opções WhatsApp, X, Facebook e 'Baixar imagem'. |
| 3. O cliente copia o link, escolhe a rede social desejada ou baixa a imagem do resumo. |  |
|  | 4. O sistema confirma: o botão de copiar mostra 'Link copiado' por 2 segundos, e as redes abrem numa nova aba. |
|  | 5. Quem abre o link, mesmo sem login, vê o perfil público e os álbuns da coleção, com capa, título, progresso e as cartas de cada um. |

### Fluxo Alternativo

| Ações do Ator | Ações do Sistema |
|---|---|
|  | 1. Caso a coleção do cliente esteja privada, o link e as redes ficam desabilitados com o aviso 'Ligue Coleção pública para compartilhar'; o cliente pode ligar o interruptor no próprio modal. |
|  | 2. Se o cliente não tiver nome de usuário, o sistema pede para defini-lo no Perfil antes de compartilhar. |
|  | 3. Se a coleção estiver privada, quem abre o link vê o perfil público sem os álbuns; se o nome de usuário não existir ou a conta estiver excluída, suspensa ou bloqueada, o sistema mostra 'Perfil não encontrado'. |
