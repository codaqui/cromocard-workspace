| Nome do Caso de Uso | Solicitar Álbum |
|---|---|
| Finalidade/Objetivo | Permitir que o usuário envie uma sugestão de cadastro para um novo álbum que não foi localizado no catálogo global. |
| Atores | Cliente |
| Pré Condições | O usuário deve estar autenticado e abrir a página 'Solicitar álbum' a partir da área de álbuns. |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O usuário clica na opção 'Solicitar álbum'. |  |
|  | 2. O sistema exibe um formulário com nome do álbum, total de cartas, ano, editora (com sugestões das já cadastradas), franquia (entre as categorias cadastradas), link de referência, idioma e foto da capa opcional (JPG, PNG ou WEBP até 4 MB), com a prévia do álbum atualizada enquanto o usuário digita e as 3 últimas solicitações dele com o status. |
| 3. O usuário preenche os campos obrigatórios (nome, editora, ano e franquia) e confirma o envio. |  |
|  | 4. O sistema grava a requisição na tabela de pendências para auditoria do BackOffice, sem avisar os administradores, e exibe a confirmação 'Solicitação enviada' com a prévia do álbum, 'Solicitar outro álbum' e 'Acompanhar solicitações'. |

### Fluxo Alternativo

| Ações do Ator | Ações do Sistema |
|---|---|
|  | 1. Se um campo obrigatório estiver em branco, o sistema não envia, mantém o que já foi preenchido e mostra 'Informe o <campo>.' abaixo do campo. |
