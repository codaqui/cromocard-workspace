| Nome do Caso de Uso | Denunciar Usuario |
|---|---|
| Finalidade/Objetivo | Como Vendedor preciso denunciar usuários para informar comportamentos inadequados à plataforma. |
| Atores | Vendedor (o Cliente denuncia pelos mesmos caminhos, nos casos de uso 47 e 50) |
| Pré Condições | O vendedor deve acessar o perfil ou o chat do usuário comprador. |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O vendedor acessa a conversa com o comprador e seleciona "Bloquear ou denunciar" › "Somente denunciar" (caso de uso 47, FP 5–11), ou acessa o perfil público do usuário e seleciona "Denunciar perfil" (caso de uso 50) |  |
|  | 2. O sistema solicita o motivo da denúncia, com as opções do caminho escolhido (casos de uso 47 e 50) |
| 3. O vendedor preenche os dados necessários e envia |  |
|  | 4. O sistema registra a denúncia como pendente, que entra na Fila de moderação da Gestão de Comunidade (caso de uso 62), e informa que a moderação vai analisar o caso |

### Fluxo Alternativo

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O vendedor tenta enviar sem preencher o que o caminho escolhido exige (pela conversa, o motivo e pelo menos um print; pelo perfil, o motivo) |  |
|  | 2. O sistema não registra nada e indica o que falta (caso de uso 47, FA 3–4; caso de uso 50) |
