| Nome do Caso de Uso | Salvar Rascunho de Carta |
|---|---|
| Finalidade/Objetivo | Permitir que o administrador salve o cadastro de uma carta incompleto, como rascunho que não aparece no catálogo, para terminar depois. |
| Atores | Administrador |
| Pré Condições | O administrador deve estar autenticado com permissão para gerenciar o catálogo. |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O administrador preenche parte do formulário "Cadastrar Nova Carta no Catálogo". |  |
| 2. O administrador seleciona "Salvar como Rascunho". |  |
|  | 3. O sistema grava a carta como rascunho exigindo só o nome. |
|  | 4. O sistema não exibe a carta no catálogo público, nas buscas nem nas coleções. |
| 5. O administrador abre o rascunho mais tarde pelo filtro de status "Rascunhos" da Gestão de Catálogo, onde a carta aparece com o selo "Rascunho" e só as ações editar e excluir. |  |
|  | 6. O sistema apresenta o formulário com os dados salvos. |
| 7. O administrador completa os dados e seleciona "Cadastrar Carta no Catálogo". |  |
|  | 8. O sistema valida os campos obrigatórios (nome, franquia, raridade, idioma e imagem da frente), publica a carta no catálogo e registra a ação no log de auditoria. |

### Fluxo Alternativo

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O administrador tenta publicar o rascunho com campos obrigatórios vazios. |  |
|  | 2. O sistema indica os campos que faltam e mantém a carta como rascunho. |
| 3. O administrador exclui o rascunho. |  |
|  | 4. O sistema pede a confirmação, remove o rascunho e registra a ação no log de auditoria. |

### Regras

- O rascunho pode ser editado e salvo de novo quantas vezes for preciso, até ser publicado ou excluído.
- O rascunho não entra nas contagens do painel do administrador: o total de cartas e as cartas novas na semana contam só
  as cartas publicadas, e "nova na semana" vale pela data em que a carta foi criada, então um rascunho antigo publicado
  hoje não entra nas novas da semana.
- Publicar um rascunho registra no log de auditoria a publicação; cadastrar a carta direto, já publicada, registra o
  cadastro.
- Verso padrão, aviso de duplicata, numeração repetida e tamanho mínimo das imagens seguem os complementos EA-061-07,
  EA-061-08 e EA-061-09 do [escopo adicional](escopo-adicional.md). Ao editar uma carta já publicada e deixar o verso
  vazio, o sistema grava o verso padrão da franquia que a carta tem ao fim da edição (a da própria categoria ou do
  ancestral mais próximo que tenha um), também quando a franquia muda na mesma edição; o rascunho não é afetado.
