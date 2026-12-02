# Escopo adicional — o que o protótipo tem e a documentação não tinha

Itens que aparecem no protótipo do Figma (arquivo `43K7rTPJQNIOroQ4j09YTP`) e não estavam nos casos de uso nem nas
user stories. Foram levantados na conferência das telas de **Administração** e de **Login/Cadastro** em 22/10/2026,
partindo do que o PR #4 (cancelado) tinha documentado, conferido tela por tela no modo protótipo.

- **Marcador:** `++` no fim da narrativa da user story (legenda em [user-stories.md](user-stories.md)).
  **Tag no Azure:** `escopo-adicional`.
- **Fase:** o PO puxou o escopo adicional para a **Sprint 06** e aprovou as specs CCD094–CCD107 em 22/10/2026. Cada item segue o SDD como os outros
  (spec, plano, tarefas). A documentação continua sendo a fonte da verdade: onde o Figma contradiz um caso de uso,
  vale o caso de uso (as divergências estão nas specs, na seção "Telas").
- **Dados:** o DER já tem o que estes itens precisam (ADR-052 e ADR-053). Cada coluna entra com a user
  story que a usa, numa migration própria.

## 1. Casos de uso novos

| Código | Caso de uso | Ator | Telas (frame) | Depende de | Dados (DER) |
|---|---|---|---|---|---|
| CCD094 | [Validar Cadastro de Vendedor](94-validar-cadastro-de-vendedor.md) | Administrador | Dashboard `208-1240` (lista), Validar Cadastro `246-1201`, dossiê `252-1723` e `252-2837` | CCD003 (cadastro como Vendedor); o envio dos dados pelo vendedor **não existe** na documentação nem no Figma (dados de teste pelo seed) | `seller_verifications`, `seller_documents`, `seller_verification_notes` (ADR-052) |
| CCD095 | [Notificar Pendência Cadastral](95-notificar-pendencia-cadastral.md) | Administrador | Notificar lojista `246-2038`, confirmação `252-1375` | CCD094; provider de e-mail (ADR-009) | `seller_verifications.regularization_deadline`; modelos em `global_settings` |
| CCD096 | [Acompanhar Evolução de Cadastros](96-acompanhar-evolucao-de-cadastros.md) | Administrador | `208-1240`, Hoje `247-3539`, 7 dias `247-2499` | CCD058; a linha de lojistas certificados usa a CCD094 | meta mensal em `global_settings` |
| CCD097 | [Visualizar Indicadores Financeiros](97-visualizar-indicadores-financeiros.md) | Administrador | `208-1240`, `247-3539`, `247-2499`, painel `246-1201` | `orders` e `payments` do marketplace (`***`, ADR-027) | — (lê `orders` e `payments`) |
| CCD098 | [Gerenciar Dados Complementares do Usuário](98-gerenciar-dados-complementares-do-usuario.md) | Administrador | Gestão de usuários `208-1793`, novo usuário `276-1202`, remover `276-1735` | CCD059, CCD004 | `users.username`, `phone`, `cpf`, `last_login_at`, `last_login_ip` (ADR-053) |
| CCD099 | [Aplicar Sanção a Usuário](99-aplicar-sancao-a-usuario.md) | Administrador | `208-1793`, comunidade `220-3524`, logs `228-2395` | CCD059, CCD062 | `users.suspended_until`, `user_status.BLOCKED`, `group_status.WARNED`, `user_warnings` (ADR-053) |
| CCD100 | [Agendar Notificação Global](100-agendar-notificacao-global.md) | Administrador | Notificação `208-2380`, agendamento `277-2689`, confirmação `277-2982` | CCD060; job agendado (ADR-010) | `global_notifications.status`, `scheduled_at`, `sent_at`, `reference_link` (ADR-053) |
| CCD101 | [Segmentar Notificação Global](101-segmentar-notificacao-global.md) | Administrador | `208-2380` (histórico: público e canal), `277-2982` (público-alvo) | CCD060, CCD100 | `global_notifications.audience`, `channels` (ADR-053) |
| CCD102 | [Exportar Log de Auditoria](102-exportar-log-de-auditoria.md) | Administrador | Logs `228-2395` ("Extrair Logs") | CCD065 | `audit_logs.ip_address` (ADR-053) |
| CCD103 | [Votar em Solicitação de Catálogo](103-votar-em-solicitacao-de-catalogo.md) | Cliente, Administrador | Fila de solicitações `228-1804` (lado do admin); "Sugestões da comunidade" `1038-1750`, votação encerrada `1038-2242` e sem sugestões `1038-2740` (lado do cliente, desenhados em 17/11/2026) | CCD064 | `catalog_request_votes`; meta em `global_settings` (ADR-053) |
| CCD104 | [Ordenar Categorias Padrão](104-ordenar-categorias-padrao.md) | Administrador | Configurações `228-3048` (Módulo 2) | CCD066, CCD061 | `categories.slug`, `display_order`, `is_pinned`, `badge` (ADR-053) |
| CCD105 | [Duplicar Carta](105-duplicar-carta.md) | Administrador | Catálogo `208-2895` | CCD061 | `cards.code`, `variants` (ADR-053) |
| CCD106 | [Salvar Rascunho de Carta](106-salvar-rascunho-de-carta.md) | Administrador | Cadastrar carta `278-3246` | CCD061 | `cards.status`, `release_year` (ADR-053) |
| CCD107 | [Consultar Histórico de Relatórios](107-consultar-historico-de-relatorios.md) | Administrador | Relatórios `228-1236` | CCD063; storage (ADR-009) e job de limpeza (ADR-010) | `report_exports` (ADR-053) |

**A especificar:** a tela "Financeiro e extrato" do vendedor (`675-8493`: "Liberado no mês", "Em custódia", "Vendas no mês",
"Taxas da plataforma" e o "Extrato de movimentações" com Tudo, Vendas, Repasses e Taxas) vira um caso de uso novo; até lá, o
item "Financeiro" do menu fica "Em construção" (decisão de 01/12/2026, L6 da CCD092).

A recusa de solicitação (botão "Recusar" do frame `228-1804`) entrou no MVP pela CCD064 (lacuna L1 aprovada) e não é
escopo adicional.

## 2. Complementos de casos de uso existentes

Detalhes do protótipo pequenos demais para um caso de uso próprio. Cada um entra como requisito na spec indicada na
coluna "Entra em", citando o código `EA-…` como origem. Os marcados **MVP** já foram cobertos pelas decisões das specs
aprovadas.

| Código | Item do protótipo | Tela | Entra em | Observação |
|---|---|---|---|---|
| EA-004-01 | Entrar com "e-mail ou ID colecionador" | `152-2587` | CCD098 | O "ID colecionador" é o nome de usuário (@) da CCD098. O Figma passou a dizer "E-mail ou nome de usuário" na revisão da Área Pública (18/11/2026). |
| EA-058-01 | Intervalo de datas personalizado | `208-1240` | **MVP** (CCD058, L4) | |
| EA-058-02 | Variação do Total de usuários em relação ao período anterior | `208-1240` | CCD096 | Só o Total de usuários tem o selo de variação no protótipo (CCD096, L4). |
| EA-058-03 | Total de usuários separado em colecionadores e lojistas | `208-1240` | CCD096 | |
| EA-058-04 | Novas cartas cadastradas na semana | `208-1240` | CCD096 | |
| EA-058-05 | Colunas extras na lista de vendedores (CNPJ/CPF, reputação, volume, status da análise), filtro de status e "Atualizar Fila" | `208-1240` | CCD094 | O volume vem da CCD097; a reputação saiu em 22/11/2026 com as avaliações (ADR-069). |
| EA-058-06 | Card "Lojistas & Credenciamento" (homologados, pendentes, "Analisar Fila") | `208-1240`, `247-2499` | CCD094 | |
| EA-058-07 | Taxa de autenticação e conversão KYC | `208-1240` | CCD094 | Conversão = cadastros aprovados ÷ cadastros analisados, contando os decididos no período pela data da decisão. A taxa de autenticação não entra: não tem origem de dado. |
| EA-059-01 | Confirmação reforçada ao excluir (digitar o texto e marcar "Estou ciente") | `276-1735` | CCD098 | O texto "irreversível" contraria o soft delete (ADR-015). Texto de confirmação: `EXCLUIR-` + o primeiro nome em maiúsculas. O texto "irreversível" muda: a conta pode ser restaurada (ADR-015). |
| EA-059-02 | Total de usuários no cabeçalho | `208-1793` | CCD098 | |
| EA-059-03 | "Clique na linha para inspecionar": detalhe do usuário | `208-1793`, `649-1164`, `649-796` | CCD098 | Página do usuário, um layout só para qualquer papel (decisão do PO em 11/11/2026, no lugar da gaveta lateral): dados pessoais, contato, endereços, ações (editar, aplicar sanção, reativar, excluir), advertências e as ações administrativas sobre o usuário lidas do `audit_logs`. O frame `649-796` mostra a própria conta do admin, com as ações bloqueadas (CCD059 FA 7–8). |
| EA-059-04 | Status "Em análise" (vendedor aguardando credenciamento) | `208-1793` | CCD094 | Selo "Em análise" ao lado do papel Vendedor; a coluna Status mostra só Ativo, Suspenso e Bloqueado (decisão do PO em 11/11/2026). |
| EA-060-01 | Link de destino da notificação | `208-2380` | **MVP** (CCD060, L4) | |
| EA-060-02 | Pré-visualização da notificação num celular | `208-2380` | **MVP** (plano da CCD060) | Não há app mobile nem push (ADR-058): a prévia mostra como a notificação aparece na central de notificações da plataforma, com o ícone do CromoCard no lugar da miniatura (a notificação não tem imagem; decisão do PO em 16/11/2026). |
| EA-060-03 | Contadores de caracteres (título 80, corpo 240) | `208-2380` | **MVP** (CCD060) | Vale o DER: 120 e 500. |
| EA-060-04 | Botão com o número de destinatários e aviso de envio | `208-2380` | **MVP** (CCD060, R18) | O aviso e o botão com o total são a confirmação do envio, sem diálogo extra (decisão do PO em 16/11/2026). |
| EA-060-05 | Histórico com público, canal e status | `208-2380` | CCD101 (público e canal), CCD100 (status) | O histórico em si é MVP (CCD060, L5). Paginado, sem o recorte de 30 dias; status "Na fila", "Entregue" e "Cancelado" (decisão do PO em 11/11/2026). A CCD100 e a CCD101 são entregues junto com a CCD060 (decisão do PO em 16/11/2026). |
| EA-061-01 | Indicadores: total de álbuns, álbuns licenciados e pendentes de revisão | `208-2895` | CCD105 | Total = álbuns não excluídos (`ACTIVE` e `INACTIVE`); licenciado = álbum `ACTIVE`; pendente de revisão = solicitação de álbum `PENDING`, mostrada embaixo dos licenciados (CCD105, L8). |
| EA-061-02 | Código da carta e etiquetas de variante | `208-2895` | CCD105 | Código digitado, opcional e único; não é copiado ao duplicar. O código de uma carta excluída pode ser usado de novo (CCD105, L7; ADR-063). Código repetido: "Este código já está em uso por <nome da carta>." (CCD105, L10). A busca da lista encontra a carta pelo código (`61`, FP 2; CCD105, L9). |
| EA-061-03 | Filtros por álbum e por ano e chips de filtros ativos | `208-2895` | CCD105 | O filtro "Edição / Ano" do Figma virou dois filtros, Álbum e Ano, como no contrato da CCD061 (decisão do PO em 12/11/2026). |
| EA-061-04 | Seleção de várias cartas | `208-2895`, `832-4908` | CCD105 | Ação em lote: excluir as selecionadas, com motivo obrigatório; as cartas usadas em coleções não são excluídas e o sistema avisa quais (decisão do PO em 12/11/2026). Depois de excluir, o aviso mostra quantas cartas saíram e o nome e o número das que ficaram (CCD105, L13). Enquanto `collection_cards` não existia, nenhuma carta era pulada; a CCD007, que cria a tabela, ligou a consulta real (CCD105, L14). |
| EA-061-05 | População e preço médio por carta | `208-2895` | CCD097 | Depende de `price_history` e das vendas. População = soma das quantidades em coleções `OWNED` e `DUPLICATE`; preço médio = média de `price_history` com `source = SALE` nos últimos 30 dias (L2 da CCD030, 23/11/2026). Sem graduação PSA/BGS e sem variação do preço (retiradas do Figma em 12/11/2026). |
| EA-061-06 | Ano de lançamento da carta | `278-3246` | CCD106 | |
| EA-061-07 | Verso padrão da franquia aplicado automaticamente | `278-3246` | CCD106 | Verso padrão por categoria na chave `catalog.default_backs` de `global_settings`. Com ele, o verso é opcional no formulário. Ao publicar sem verso, a API grava em `back_image_url` o verso padrão da própria categoria da carta ou, se ela não tiver, o do ancestral mais próximo que tenha um; trocar o padrão depois não muda as cartas já publicadas (L8 da CCD106, 28/11/2026, corrigida pela L18 em 30/11/2026). Editar uma carta publicada deixando o verso vazio grava o verso padrão da franquia final, também quando a franquia muda na mesma edição; o rascunho não é afetado (L17 da CCD106, 30/11/2026). |
| EA-061-08 | Checagem de duplicidade antes de cadastrar | `278-3246`, `832-7887` | CCD106 | Duplicata = mesmo nome no mesmo álbum, ou mesmo nome sem álbum, sem diferenciar maiúsculas e acentos, contando rascunhos e ignorando excluídas; só aviso, sem bloquear, com o link "Ver carta existente" (para rascunho, abre a Gestão de Catálogo no filtro Rascunhos com a busca pelo nome; L11 da CCD106, 29/11/2026). A mesma numeração no mesmo álbum não é duplicata: é bloqueada (`409`), pelo índice único `(album_id, number)` e como no frame `832-7170`, com "A numeração 004 já existe neste álbum." no campo (o número com três dígitos; L7 da CCD106, 28/11/2026, e L21, 30/11/2026). O aviso mostra só a primeira carta parecida que a API devolve (L24): "Já existe uma carta com este nome neste álbum: <nome> #<numeração> (<código>). Você pode cadastrar mesmo assim." (numeração e código só quando a carta tem), com "sem álbum" no lugar de "neste álbum" quando a carta não tem álbum e ", salva como rascunho" depois da identificação quando a parecida é um rascunho. "Ver carta existente" abre em nova aba o perfil público da carta publicada, ou a Gestão no filtro Rascunhos para o rascunho, com o nome acessível "Ver carta existente (abre em nova aba)" (L25). A nota "Nenhuma carta parecida encontrada no catálogo." só aparece depois que a busca pelo nome (2 letras ou mais) responde sem cartas (L27; L24, L25 e L27 da CCD106, 30/11/2026). |
| EA-061-09 | Imagem com mínimo de 1200×1600 px | `278-3246` | CCD106 | Vale para a frente e o verso, no rascunho e na publicação; a API recusa no upload (L9 da CCD106, 28/11/2026). |
| EA-061-10 | Slug, selo e quantidade de cartas na aba de categorias, com busca por nome ou slug | `833-10832` (fundo) | CCD104 | `61`, FP 2. Decisão de 17/11/2026 (L15 da CCD104). |
| EA-062-01 | Indicadores da comunidade | `220-3524` | **MVP** (CCD062, L5) | |
| EA-062-02 | Status "Advertido" para grupo | `220-3524`, `841-2435` | CCD099 | Só o selo "Advertido"; reativar volta a `ACTIVE`. Ação "Advertir", com motivo, na linha do grupo ativo e nos detalhes (decisão do PO em 12/11/2026). |
| EA-062-03 | Volume custodiado e negociações ativas por grupo | `220-3524` | CCD097 | Volume = soma dos anúncios ativos compartilhados no grupo (mensagens `LISTING`). |
| EA-062-04 | Categoria da denúncia e filtro da fila por gravidade | `220-3524` | CCD099 | Críticas: "Spam/Golpe" e "Discurso de ódio/Ameaça"; filtros "Críticos" e "Spam". O Figma usa esses nomes desde 12/11/2026. |
| EA-062-05 | Denúncia criada por detecção automática de conteúdo | `220-3524` | CCD099 | Exige detecção automática; lacuna na spec. Não entra: não há caso de uso de detecção automática (decisão do PO em 22/10/2026). Retirada do Figma em 12/11/2026. |
| EA-062-06 | Idade da conta do autor, advertências anteriores e quantos denunciaram | `220-3524` | CCD099 | Em todas as denúncias da fila. |
| EA-063-01 | Pré-visualização antes de exportar | `228-1236` | **MVP** (CCD063, R7) | Primeiras linhas e total de registros, sem gráficos (decisão do PO em 12/11/2026). |
| EA-063-02 | Relatório "Auditoria de Lojistas" | `228-1236` | CCD094 | Cadastros criados no período, com loja, CNPJ, e-mail do vendedor, status e data do cadastro (decisões de 17/11/2026, L9 e L10 da CCD094). |
| EA-063-03 | Relatório "Volume Transacionado & Custódia" | `228-1236` | CCD097 | No seletor de tipo desde 12/11/2026. |
| EA-064-01 | Abas por tipo com contagem | `228-1804` | **MVP** (CCD064, CA1) | |
| EA-064-02 | Campos da sugestão de carta (ilustrador, população, justificativa, fontes) | `228-1804` | CCD103 | Ficam em `catalog_requests.data`. Lidos de `catalog_requests.data` quando existirem. A raridade usa os nomes do seed (decisão do PO em 12/11/2026). Frente, verso, raridade, franquia e idioma passaram para o MVP (CCD064, L8), porque a carta aprovada entra publicada (decisão do PO em 16/11/2026). |
| EA-064-03 | Checklist das cartas do álbum sugerido, com "Baixar Planilha .CSV", e a capa sugerida | `228-1804` | CCD103 | Colunas Nº, código, nome, raridade e variantes. Resumo com o total e as três raridades mais altas do seed presentes no checklist (decisão do PO em 17/11/2026). Capa sugerida com "Volume Total: <n> Cartas no Checklist", lida de `catalog_requests.data` quando existir (decisão do PO em 17/11/2026). |
| EA-064-04 | Subcategorias a criar junto com a categoria sugerida e o logo enviado | `228-1804` | CCD103 | Aprovar cria a categoria e as subcategorias, do mesmo tipo. Logo lido de `catalog_requests.data` quando existir (decisão do PO em 17/11/2026). |
| EA-065-01 | Justificativa obrigatória em toda ação administrativa | `228-2395` | CCD102 | O MVP já exige motivo em suspender, excluir e moderar. Obrigatória nas ações que mudam status ou excluem; opcional nas demais. |
| EA-065-02 | Total de ações em 30 dias, com variação e média diária | `228-2395` | CCD102 | Variação em relação aos 30 dias anteriores, acrescentada ao Figma em 12/11/2026. |
| EA-065-03 | Filtros rápidos | `228-2395` | CCD102 | Banimentos, Remoção de grupos e Mudança de papel. |
| EA-065-04 | Busca por IP | `228-2395`, `749-624` | CCD102 | Campo "IP" nos filtros, IP na linha (embaixo do responsável) e no painel de detalhes (decisão do PO em 12/11/2026). |
| EA-065-05 | Cargo do responsável | `228-2395` | CCD102 | O DER só tem o papel ADMIN; lacuna na spec. Não entra: o DER só tem o papel ADMIN (decisão do PO em 22/10/2026). |
| EA-066-01 | Quantidade de cartas e selo de cada categoria padrão | `228-3048` | CCD104 | O admin define o selo no formulário de categoria. Selos em português ("Padrão", "Em alta") desde 12/11/2026. O selo é opcional ("Nenhum" = sem selo), e a quantidade soma as cartas da categoria e das subcategorias, direto ou pelos álbuns (decisões de 17/11/2026, L13 e L15 da CCD104). |
| EA-001-01 | Menu lateral do visitante: Início, Marketplace, Pesquisar, Como funciona e Central de ajuda; logado, o menu é o da Área do Cliente | `1112-2169` e as demais telas públicas | CCD001 | Revisão da Área Pública (18 e 20/11/2026). Saem "Recursos", "Categorias" (as categorias viram filtro no Explorar e abas na Home) e "Comunidades" (entrar em grupo exige login; os grupos aparecem na busca). |
| EA-001-05 | Bloco "1 Encontre a carta / 2 Pague com proteção / 3 Receba e confirme" abaixo do destaque da Home | `1112-2169` | CCD001 | Estático (decisão de 29/11/2026, L1 da CCD001). |
| EA-001-06 | "A partir de" com o menor preço entre os anúncios ativos da carta, em "Mais procuradas" | `1112-2169` | CCD001 | Carta sem anúncio ativo não mostra preço (29/11/2026, L2 da CCD001). |
| EA-001-07 | Links "Ver no marketplace →" e "Ver todas →" na Home | `1112-2169` | CCD001 | Abrem o Explorar marketplace; "Ver todas" na ordem "Mais recentes" (29/11/2026, L4 da CCD001). |
| EA-001-02 | Página "Como funciona": abas "Quero comprar" (4 passos da compra e garantias) e "Quero vender" (conta de vendedor, conta Stripe, anúncio e envio, recebimento), com a taxa de 5% por venda | `1112-6532`, `1160-2268` | CCD005 | Página estática, sem dados (18/11/2026; aba do vendedor em 20/11/2026). |
| EA-001-03 | Rodapé do site com Como funciona, Central de ajuda e Termos de Uso e Privacidade | Todas as telas públicas | CCD001 | Revisão da Área Pública (20/11/2026). |
| EA-001-04 | Página "Termos de Uso e Política de Privacidade", com abas para cada documento | `1160-1033` | CCD003 | Aberta pelo cadastro, pelo aviso do Google no login, pelo "Entre para continuar" e pelo rodapé. Página estática; o texto final é do PO (20/11/2026). |
| EA-002-01 | Página pública do álbum do catálogo: capa, descrição, total de cartas e lista das cartas, com "Adicionar à minha coleção" e "Favoritar", que pedem login | `1160-1845` | CCD002 | Aberta por "Ver álbum" na busca; cada carta leva ao perfil da carta (20/11/2026). A lista tem "Buscar carta no álbum" (nome ou número) e mostra 8 cartas por vez, com "Carregar mais cartas" (CCD002, L9) (30/11/2026). |
| EA-003-01 | Medidor de força da senha no cadastro | `238-1204` | CCD003 | Só visual; a regra continua a do caso de uso (20/11/2026). |
| EA-005-01 | Busca dentro da Central de ajuda e os tópicos Primeiros passos, Pagamentos, Envio e entrega, Álbuns digitais, Vender na CromoCard e Segurança e denúncias | `1112-6843` | CCD005 | O tópico "Trocas" saiu (fora do MVP) (20/11/2026). A busca procura em todos os tópicos, sem diferenciar maiúsculas e acentos; o cartão do suporte promete resposta "em até 24h úteis", "Seg. a sex., 9h às 18h" (28/11/2026). |
| EA-007-01 | Valor estimado da coleção e do álbum, com a variação em 30 dias | `1122-17812`, `1160-23080`, `1160-23696` | CCD007 | Soma do preço médio (`price_history`) das cartas marcadas como possuo (20/11/2026). |
| EA-008-01 | Indicadores "Álbuns", "Cartas que possuo" (com "+<n> esta semana"), "Cartas faltantes" e "Repetidas" no topo de "Meus álbuns" | `1160-23080`, `1160-29088` | CCD008 | Mesmas contagens da CCD007; "+<n> esta semana" são as cartas marcadas como possuo nos últimos 7 dias (CCD008, L5) (30/11/2026). |
| EA-008-02 | Ordenação da lista de álbuns: "Mais recentes", "Maior progresso" e "Nome" | `1160-23080` | CCD008 | Abre em "Mais recentes" (CCD008, L8 e L10) (30/11/2026). |
| EA-008-03 | Menu "⋮" no cartão do álbum | `1160-23080` | CCD008 | Abre "Resetar progresso" (CCD035) e "Remover da minha coleção" (CCD011); a lupa ao lado de "Abrir álbum" não entra (CCD008, L9) (30/11/2026). |
| EA-008-04 | Abas por categoria na lista de "Meus álbuns" ("Todos (<n>)" e uma aba por categoria, com a contagem) | `1160-23080` | CCD008 | Filtram a lista já carregada, no navegador; não ficam com a CCD034, que filtra cartas (CCD008, L13) (30/11/2026). |
| EA-038-01 | "Ajuste de Escala Tipográfica" (Pequeno 85%, Padrão 100%, Grande 115%, Extra Grande 130%) no bloco Acessibilidade | `1160-37708` | **MVP** (CCD038, L7, L14) | Vale para a área pública e a do cliente, não para o BackOffice (01/12/2026). |
| EA-038-02 | "Redução de Animações" no bloco Acessibilidade | `1160-37708` | **MVP** (CCD038, L8, L11) | Sem escolha salva, começa igual ao prefers-reduced-motion do sistema (01/12/2026). |
| EA-020-01 | Opção "Mostrar as cartas faltantes na página do link" ao compartilhar o progresso | `1160-6346` | CCD020 | Ligada, quem abre o link vê a lista das faltantes (20/11/2026). |
| EA-053-01 | Escolher, por evento, receber no site e por e-mail | `1160-41305` | CCD053 | Duas chaves gerais, "In-App (Central & Sino)" e "E-mail", e seis eventos em três grupos: "Pedidos e marketplace" (pedido pago, enviado ou entregue; repasse liberado), "Comunidades" (convite para entrar em grupo; mensagem direta ou menção) e "Plataforma e coleção" (novo álbum oficial ou checklist atualizado; status de solicitação ao catálogo). "Restaurar Padrões" volta tudo a ligado. Gravado em `notification_preferences` (ADR-074). Sem WhatsApp nem push (ADR-058) (20/11/2026; eventos do Figma desde 28/11/2026). |
| EA-077-01 | Aba "Todos" na lista de pedidos, aberta primeiro | `1112-8445` | CCD077 | Antes das abas por status, com a quantidade de todos os pedidos (CCD077, L2) (29/11/2026). |
| EA-077-02 | Aviso "Se a carta chegou diferente do anúncio, não confirme: o suporte analisa e pode devolver seu dinheiro." e o link "Falar com o suporte" no detalhe do pedido entregue | `1112-8820` | CCD077 | O link abre a Central de ajuda; a CCD110 pode trocar o destino pelo "Relatar problema" (CCD077, L4) (29/11/2026). Trocado pela CCD110 (L1): o link se chama "Relatar problema" e abre o relato do problema (Confirmar Entrega e Liberar Pagamento, FA 4), e o aviso aparece também no pedido enviado; no Figma, muda só o texto do link (29/11/2026). |
| EA-077-03 | Coleção • número e condição da carta, e iniciais e cidade do vendedor, no Resumo do detalhe do pedido | `1112-8820` | CCD077 | A cidade é a do endereço principal do vendedor, como no anúncio (CCD077, L12) (29/11/2026). |
| EA-109-01 | Cartões "Aguardando envio", "Em trânsito", "Entregues no mês" e "Valor retido" e o filtro de período (últimos 7, 30 ou 90 dias) em "Pedidos e envios" | `675-7139` | CCD109 | Os cartões não seguem o filtro, que vale só para a lista. "Imprimir etiquetas" (em lote) e "Exportar Fiscal/CSV" não entram (CCD109, L1 e L17) (29/11/2026). |
| EA-109-02 | "Acompanhar" no pedido em trânsito e "Ver detalhes" no entregue ou concluído | `675-7139` | CCD109 | "Acompanhar" abre o rastreio da transportadora; "Ver detalhes" abre o modal da etiqueta só para leitura (CCD109, L2) (29/11/2026). |
| EA-109-03 | Selo "Pagamento retido" e o aviso do valor líquido no modal "Gerar etiqueta" | `675-7788`, `1112-9466` | CCD109 | O líquido é a carta menos a taxa de 5%, e os dias depois da entrega vêm da configuração da plataforma (CCD109, L7) (29/11/2026). |
| EA-109-04 | "poste até <data>" em "Etiqueta gerada" | `1112-9466` | CCD109 | A data é o fim do prazo de 48 h contado do pagamento (CCD109, L8) (29/11/2026). |
| EA-111-01 | Filtro "Período" (últimos 7, 30 ou 90 dias, ou todos) e a quantidade em cada aba, em "Pedidos e pagamentos" | `1157-29979` | CCD111 | Abre em 30 dias e filtra pela data de criação do pedido. Vale para a lista e para as quantidades das abas; os 4 totais não mudam (CCD111, L2) (29/11/2026). |
| EA-111-02 | Selo "Repasse pendente" e a linha de apoio do status ("Reserva até HH:MM", "Prazo até DD/MM", "Sem etiqueta há N dias", o serviço do frete no Enviado, "Libera em DD/MM", "Falha na Stripe", "Liberado em DD/MM", "Reembolsado") na lista de "Pedidos e pagamentos" | `1157-29979` | CCD111 | O selo e "Falha na Stripe" vêm da falha do repasse registrada pela CCD110; "Libera em" usa os dias após a entrega da configuração da plataforma (CCD111, L4) (29/11/2026). |
| EA-111-03 | Bloco "Comprador e vendedor" (nome, @usuário e "conta Stripe pronta" do vendedor) e a linha "<categoria> • <álbum> • <condição>" da carta no detalhe do pedido do BackOffice | `1157-30793` | CCD111 | Quem não tem nome de usuário aparece só com o nome, como na CCD077 (CCD111, L6) (29/11/2026). |
| EA-080-01 | Perfil público do usuário: nome de usuário, "cidade - UF", vendas concluídas e anúncios ativos | `1160-1396` | CCD080 | Aberto por "Ver perfil" na busca e pelo nome do vendedor no anúncio e no perfil da carta. Não mostra nome completo, e-mail, CPF nem endereço: só a cidade e a UF do endereço principal são públicas (decisão de 01/12/2026, L3 da CCD080). Vendas concluídas são os pedidos `COMPLETED`, com o pagamento liberado (L4). Mostra também o avatar com as iniciais do nome de usuário, "desde <mês> de <ano>" da criação da conta e os selos "Vendedor" (papel `SELLER`) e "Conta de recebimento verificada" (conta Stripe `READY`) (L5–L7). "⚑ Denunciar perfil" aparece e leva ao "Em construção" até a CCD050 (L9); o bloco "Conquistas" fica para a CCD049 (L8). Sem anúncios ativos, a lista não aparece; usuário inexistente, excluído, suspenso ou bloqueado responde "Perfil não encontrado" (L10). É o "perfil público do vendedor" citado na CCD083 (20/11/2026). Sem nota de avaliação: as avaliações saíram do projeto (ADR-069). |
| EA-054-01 | "Desfazer" no aviso "<n> notificações marcadas como lidas" | `675-11716` | CCD054 | Volta a não lidas exatamente as notificações que "Marcar todas como lidas" acabou de marcar (decisão de 29/11/2026, L4 da CCD054). |
| EA-054-02 | "Excluir notificação" no menu "⋮" | `675-12111` | CCD054 | Soft delete, como limpar a central (ADR-079). A seleção de várias notificações ("2 notificações selecionadas", "Marcar como lidas", "Excluir", "Cancelar") fica fora: o Figma não desenha como selecionar (decisão de 29/11/2026, L5 da CCD054). |
| EA-054-03 | Grupo "HOJE" só com as não lidas | `675-11716` | CCD054 | Depois de marcar como lida, a notificação de hoje sai do grupo "HOJE"; "ANTERIORES" mostra todas. Nada muda no banco (decisão de 29/11/2026, L6 da CCD054; ajusta o R3 da CCD053 e o FP 3 do `53` para o grupo "HOJE"). |
| EA-055-01 | Cartão do álbum favoritado com o progresso e "Faltantes" quando o álbum está na coleção | `675-10770` | CCD055 | O cartão tem capa, título, editora • total de cartas, ♥ e "Abrir álbum", que abre a página pública do álbum (CCD002). Com o álbum na coleção do usuário, também "<possuídas> / <total> cartas", o percentual e "Faltantes", que abre o álbum na coleção (CCD013). Os avisos com sino ("Atualizado: 18 novas cartas", "Checklist oficial atualizado", "Faltam só 11 cartas!") ficam fora (decisão de 29/11/2026, L5 da CCD055). |
| EA-055-02 | "Desfazer" no aviso "Álbum “<título>” removido dos favoritos" da aba Álbuns | `675-10770` | CCD055 | "Desfazer" favorita o álbum de novo: pelo ADR-078 grava outra linha, e o álbum volta ao topo de "Recentes". A aba Cartas não tem "Desfazer" (decisão de 29/11/2026, L3 da CCD055). |
| EA-056-01 | Página "Meus Favoritos" com as abas "Cartas", "Álbuns" e "Grupos", a contagem de cada aba, o total "Itens Salvos" no topo da central e a busca "Buscar nos favoritos..." pelo nome, sem diferenciar maiúsculas e acentos, com "Nenhuma carta favoritada encontrada." quando nada corresponde | `675-10296`, `675-10770`, `675-11250` | CCD056 (aba Cartas); CCD055 (aba Álbuns); CCD057 (aba Grupos) | Ordem fixa, mais recentes primeiro: "Recentes" aparece sem menu de ordenação (decisão de 28/11/2026, L6 da CCD056). As abas Cartas, Álbuns e Grupos trazem 20 itens por vez, com "Carregar mais" (decisão de 29/11/2026, L12 da CCD055). A aba Álbuns é da CCD055, com a busca pelo título (decisão de 29/11/2026, L6 da CCD055); a aba Grupos é da CCD057, com a busca pelo nome e só os grupos de que o usuário é membro (decisão de 29/11/2026, L6 da CCD057). |
| EA-056-02 | Cartão da carta favoritada: imagem, nome, coleção • número, menor preço entre os anúncios ativos (com estoque e de vendedor ativo) e "Comprar" | `675-10296` | CCD056 | Sem anúncio, "Sem anúncios" e sem "Comprar". "Comprar" abre os anúncios no perfil da carta. Ficam fora a graduação PSA/BGS (fora do escopo), a variação do preço e o "🔔 Avisar abaixo de R$ …" (fase Futuro) (decisão de 28/11/2026, L4 da CCD056). O menor preço só considera anúncios com estoque e de vendedor ativo (decisão do PO, 30/11/2026). |
| EA-056-03 | "Favoritar" no detalhe do anúncio, que favorita a carta do anúncio | `1112-5772`, `1112-6152` | CCD056 | `favorites` não guarda o anúncio, só a carta (decisão de 28/11/2026, L3 da CCD056). |
| EA-057-01 | Cartão do grupo favoritado: iniciais e nome do grupo, "<n> membros", "Abrir chat" e ♥ para remover | `675-11250` | CCD057 | Conta só os membros ativos. "Abrir chat" e o próprio cartão levam ao chat do grupo (CCD044) pela rota `/comunidades/:id`, a combinar com o Gabriel, que fica "Em construção" até a CCD044. Ficam fora a cidade ou o alcance do grupo ("São Paulo - SP", "Nacional", "Online"), que o DER não tem, e os selos de novidade ("12 mensagens novas", "3 menções a você", "Sem novidades"); "Encontro sábado, 14h" já estava fora (seção 3) (decisão de 29/11/2026, L5 da CCD057). |
| EA-057-02 | Situação das notificações do grupo no cartão: "Notificações ativas" ou "Silenciado" | `675-11250` | CCD057 (leitura); CCD041 (trocar) | Só leitura, com o estado real do usuário no grupo: "Silenciado" quando `group_members.muted_until` está no futuro. Silenciar e reativar continuam no caso de uso 41 (decisão de 29/11/2026, L5 da CCD057). |
| EA-092-01 | Cartão "Liberado no mês" com "A liberar: R$ …" na Visão geral do vendedor | `492-2007` | CCD092 | Liberado = pedidos `COMPLETED` com `released_at` no período; a liberar = pedidos pagos ainda não liberados. O cartão "Visualizações" sai, por não haver dado no DER (decisão de 01/12/2026, L3 da CCD092). |
| EA-092-02 | Variação do total contra o período anterior, "Melhor Dia do Mês" com o balão no gráfico e "Vendas Realizadas Hoje" | `492-2007` | CCD092 | A "Taxa de Liquidez" sai, sem definição nem dado (decisão de 01/12/2026, L4 da CCD092). |

## 3. O que não vira requisito

Textos e selos de efeito visual, sem regra por trás: "SHA-256", "assinado criptograficamente", "Assinatura HSM",
"Ledger imutável", "Bloco atual", "Smart Contract", "Cluster Alpha 100% operacional", "SLA & Gateway", "Latência
média", "Tempo real", "Live Sync", "rede neural anti-fraude", "API GraphQL e Banco Central", "Superusuário Vault",
"pré-validado via OCR", "protocolo de auditoria" e os prazos "Padrão Bacen". Se algum deles precisar virar
funcionalidade, vira caso de uso novo.

Também não entram, por decisão do PO em 11/11/2026 na revisão do Figma de Administração: no Dashboard, a taxa de
autenticação, a taxa de conformidade anti-fraude, os botões "Logs" e "Notificar Lojista" na linha do vendedor, o
status com motivo ("Pendente Doc Pix"), "leilões" e os nomes de eventos no eixo do gráfico; em Usuários, cargos,
equipes, departamentos e permissões por módulo do administrador (o DER só tem o papel ADMIN), 2FA, sessões e
dispositivos, observações internas sobre o usuário, nível "Ouro", reputação e pedidos do cliente na página do
usuário, data de nascimento, "tipo de conta", coleções favoritas e preferências de entrega e pagamento. Em Notificação: push e
pré-visualização num celular (não há app, ADR-058), canais "Push", público "Com Saldo", "telemetria", "Fila de
Envio Operante", "Deeplink Validado", "Status Geral", certificado de operação, ID de transmissão, taxa de entrega
projetada, SLA, assinatura SHA-256 e "Ver Fila de Disparos / Logs". Em Catálogo (12/11/2026): graduação PSA/BGS ("PSA 10", "BGS 9.5",
"PSA GEM MT"), "Ultra Escasso", "Alta Demanda", população "no Brasil", variação do preço médio, "Código Vault", "Nome
canônico", "Padrão TCG Oficial", hash SHA-256 da imagem, "Checksum de Metadados", espaço de cor da imagem, "+420 esta
semana" e, no fundo do cadastro de carta, os indicadores "Total indexado", "Novas este mês", "Cartas raras/slabs" e
"Aguardando homologação" e a busca global ⌘K. Em Comunidade (12/11/2026): franquia do grupo (o DER não liga grupo a
categoria), "guilda", "Líder" (vira o criador, `groups.creator_id`), "99.2% em conformidade", "SLA 4ms", "AÇÃO
IMEDIATA REQUERIDA", "Custódia congelada", "slabs vintage", "leilões", "Algoritmo Heurístico VaultShield", "Link
Malicioso Detectado", "rede neural anti-fraude", o hash da mensagem e os botões de banir direto na fila (a fila abre o
modal de sanção do caso de uso 99). Em Relatórios (12/11/2026): "Taxa de atualização: Tempo Real", "Digest SHA-256",
"Assinatura HSM", "Assinado HSM", gráficos na prévia e no PDF, "retenção de cohort", "funil de conversão", "Conselho
Administrativo", "Data Warehouse e BI" e a granularidade ("Consol. Mensal", "Diária") no período. Em Solicitações (12/11/2026): "Registro de Ativo Físico
Histórico", "Hub de Franquia Raiz & Taxonomia", "Hi-Res / 1200DPI", "Inspecionar Raw", "PSA Spec", "SHA-256 Hash
Verificado", "arquivos criptográficos", "API GraphQL e Banco Central", "slots de binder", "Fórum de Curadoria",
"Projeção de novos álbuns", "Transações estimadas/mês", a comunidade do solicitante e as raridades "Secret Promo", "L",
"SR" e "SEC" (fora do seed). Em Logs (12/11/2026): "Registro de alta integridade", "Filtros de Investigação", "Registros de
Execução de Segurança", "Timestamp: ISO 8601", os milissegundos de cada linha, as barras coloridas do total, o cargo
("staff") e o botão "Sair" só nesta tela. Em Configurações (12/11/2026): "BackOffice Engine • Sistema Central",
"mensageria com custódia transacional", "showcase", "canvas", "Banner ativo no ar", "Imagem Master", "cards indexados",
"Status: Exibição Primária/Normal", o botão global "Salvar Todas as Alterações" e "Adicionar Nova Categoria" (criar
categoria fica no Catálogo). Na Área Pública (18/11/2026): as telas Categoria `675-22400`, Em alta e rankings `675-22920`, Notícias
`675-24385` e Lojas em destaque `675-24792` (sem caso de uso; Notícias também não tem tabela no DER), que foram
para o Arquivo do Figma; "notícias" na Home; "tokenize", "autenticação espectral", "carteira física com seguro
nominal", "liquidação instantânea", "cofre de cartas" (o vendedor envia direto ao comprador), "Garantia 100%",
"Validação com seguro" e "saldo"; os selos "Aceita troca", "Envio imediato", "Frete grátis", "1º dono", "Vendedor
Gold", "Vendedor PRO" e "Lojista verificado"; graduação PSA/BGS/CGC; produtos lacrados e lotes; filtro de
localização e "somente verificados"; "estado de referência" da carta do catálogo; as colunas Idioma e Negociação
nos anúncios; "Alerta de preço" (futuro) e "Compartilhar" no perfil da carta; "Quero trocar" e o chat do suporte. Na Área do Cliente (20/11/2026): propostas recebidas, responder proposta, denunciar usuário pela proposta e avaliações
recebidas do vendedor (fora do MVP pelo ADR-027; telas no Arquivo e itens fora do menu); agendar encontro de troca
presencial e o card "Próximo encontro" (sem caso de uso nem tabela); enviar carta, localização e anexo no chat e no grupo
(`**`); alerta de preço (futuro); WhatsApp e push nas notificações; reativação automática do anúncio pausado; "Advertir
usuário" na fila do grupo (a advertência é da plataforma, CCD099); seguidores e "amigos que participam"; categoria do
grupo; graduação PSA/BGS como condição; "guilda", "sindicato", "escrow", "vault", "saldo", "XP", "chat ao vivo", "KYC",
"2FA" e "custódia" nos textos.

## 4. Telas conferidas

Administração: `208-1240`, `247-2499`, `247-3539`, `649-796`, `649-1164`, `246-1201`, `246-2038`, `252-1375`, `252-1723`, `252-2837`,
`208-1793`, `276-1202`, `276-1735`, `208-2380`, `277-2689`, `277-2982`, `208-2895`, `278-3246`, `220-3524`,
`228-1236`, `228-1804`, `228-2395`, `228-3048`. Login: `152-2587`, `238-1204`. Painel do vendedor `281-3729` e
perfil `229-3585` só para procurar o envio dos documentos do vendedor (não existe).

- O frame `208-2895` (Catálogo) estava cortado à direita; foi alargado na revisão de 12/11/2026.
- Os frames `252-1723`, `252-2837` e `278-3246` aparecem como "Html → Body" no Figma: são o dossiê do vendedor (dois
  estados) e o cadastro de carta.
- Revisão de 11/11/2026: o Dashboard e Usuários foram ajustados no Figma para ficarem iguais à documentação, e
  ganharam os estados que faltavam. Dashboard: sem dados `795-1174`, filtro sem dados `795-1704`, meta não
  configurada `795-2234`, Livro Razão de Hoje `795-2761`, intervalo de datas `795-3417`, filtro de status `795-3961`.
  Usuários: erros de validação `804-1188`, editar `804-1682`, aplicar sanção `804-2174` e com a justificativa
  obrigatória `804-2531`, reativar `804-2889`, operação concluída `804-3283`.
  Notificação (12/11/2026): agendamento `277-2689` refeito, notificação enviada `277-2982`, agendada `821-1118`,
  erros de validação `827-1523`, cancelar agendamento `827-2006`.
  Catálogo (12/11/2026): cadastro de carta `278-3246` refeito, operação concluída `832-1149`, rascunhos `832-4379`,
  excluir em lote `832-4908`, excluir rascunho `832-5330`, erros de validação `832-7170`, possível duplicata
  `832-7887`, editar carta `832-5744`, duplicar carta `832-6457`, exclusão bloqueada `832-2217`, importar CSV
  `832-3295`, importação com erro `832-3837`, importação concluída `832-1683`, álbuns `832-8603`, novo álbum
  `833-9661`, categorias `833-9132`, nova categoria `833-10832`.
  Comunidade (12/11/2026): detalhes do grupo `841-4451`, advertir `841-2435`, suspender `841-418` e com o motivo
  obrigatório `841-922`, excluir `841-1427`, reativar `841-1931`, remover mensagem `841-2939`, remover e advertir
  `841-3443`, dispensar denúncia `841-3947`, aplicar sanção ao autor `841-4977`, operação concluída `841-5508`.
  Relatórios (12/11/2026): confirmar exportação `843-442`, relatório exportado `843-1246`, sem dados `843-1674`,
  arquivo expirado `843-844`, histórico vazio `843-2068`.
  Solicitações (12/11/2026): aprovar `847-390`, recusar `847-883` e com o motivo obrigatório `847-1380`, solicitação
  aprovada `847-2864`, já processada `847-1878`, erro ao aprovar `847-2371`. A tela de votação do cliente (CCD103)
  foi desenhada em 17/11/2026: `1038-1750`, `1038-2242` e `1038-2740`.
  Logs (12/11/2026): nenhum registro encontrado `849-383`, logs extraídos `849-852`, nada para exportar `849-2265`,
  limite de exportação `849-1794`; o painel de detalhes `749-624` ganhou o IP.
  Configurações (12/11/2026): `228-3048` com os módulos de templates e metas e o verso padrão por franquia; link
  inválido `859-661`, banner atualizado `859-1068`, editar template `859-1479`.
- Revisão da Área Pública (18/11/2026): Login `152-2587` e Criar conta `238-1204` (tipo de conta, sem Google no
  cadastro) ajustados; telas novas de autenticação: erro ao entrar `1067-823`, confirme seu e-mail `1067-897`, esqueci
  minha senha `1067-969`, link enviado `1067-1041`, redefinir senha `1067-1115`. Home `178-1214` (seção "Mais
  procuradas"), Explorar marketplace `675-20577`, Busca `675-21216`, Perfil da carta `675-25998` e variações,
  Entre para continuar `675-30471`, Como funciona `675-23513` e FAQ `675-23950` ajustados; telas novas: Detalhe do
  anúncio `1067-1272`, anúncio indisponível `1067-1761`, marketplace sem resultados `1067-2277`, busca sem resultados
  `1067-2699`. A Home logada com notificações (`478-2859`) foi para a seção de Notificações.
- Refatoração visual da Área Pública (20/11/2026): as telas públicas foram refeitas em 1280 px no padrão da Área do
  Cliente (menu lateral, busca no topo, painéis e tipografia) e substituem as de 18/11, que foram para o Arquivo:
  Home `1112-2169`, Explorar marketplace `1112-3281` e sem resultados `1112-3674`, Busca `1112-3970` e sem resultados
  `1112-4356`, Perfil da carta `1112-4615` e com o período de 1 ano `1112-5038` (as outras 4 variações saíram), Entre
  para continuar `1112-5461`, Detalhe do anúncio `1112-5772` e indisponível `1112-6152`, Como funciona `1112-6532` e
  Central de ajuda `1112-6843`. Login e autenticação ficaram como estavam. No Figma, as áreas viraram um bloco só,
  "Site: público, cliente e vendedor", com as subseções numeradas na ordem de uso (1. Login e cadastro … 8. Vendedor).
- Área do Cliente, marketplace (20/11/2026): Compras, com Checkout `1112-7309` e sem frete `1112-7631`, Pagamento
  confirmado `1112-7935`, Pagamento não concluído `1112-8190`, Meus pedidos `1112-8445`, Detalhe do pedido `1112-8820` e
  Confirmar recebimento `1112-9136` (CCD072, CCD077, CCD110). Vendedor: Gerar etiqueta `675-7788` (era "Informar
  rastreio") e Etiqueta gerada `1112-9466` (CCD109), Conectar conta de recebimento `1112-9866` e em verificação
  `1112-10347` (CCD108), Criar anúncio bloqueado `1112-10828` (CCD084); Pedidos e envios `675-7139`, Financeiro e
  extrato `675-8493`, Criar anúncio `282-4482` e Editar anúncio `675-4218` ajustados. Não entram: saque via Pix (a tela
  `675-9076` foi para o Arquivo; o repasse cai na conta Stripe do vendedor), chave Pix, "Aceitar propostas",
  graduação PSA/BGS como condição e "Obrigatório p/ Escrow".
- Menu lateral único (20/11/2026): todas as telas da Área do Cliente e do Vendedor usam o mesmo menu, com Início,
  Pesquisar, Marketplace, Álbuns, Comunidades, Mensagens, Meus pedidos e Sugestões; Perfil, Configurações e Central de
  ajuda; e, nas telas do vendedor, uma divisória com o grupo "Vendedor" (Visão geral, Meus anúncios, Pedidos e envios,
  Propostas, Financeiro e Avaliações); no Figma, a coluna 3.9 segue a mesma ordem. Saem "Categorias", "Em alta", "Notícias" e "Recursos" (sem caso
  de uso ou sem tela), o seletor "Colecionador / Vendedor" e o menu interno do Perfil ("Visão Geral / Hub").
  A tela inicial do cliente (resumo da coleção, CCD007) foi refeita no padrão novo: `1122-17812`. As duas versões
  antigas, `108-1423` e `284-5290` ("Painel Publico - Perfil"), foram para o Arquivo.
- Organização do Figma (20/11/2026): a Área do Cliente virou "3. Área do Cliente", com uma coluna por item do menu, da
  esquerda para a direita (3.1 Início … 3.12 Central de ajuda, mais 3.13 Notificações, que abre pelo sino do topo).
  Pesquisar, Marketplace e Central de ajuda têm uma tela de referência (`1122-18396`, `1122-18861` e a da Central de
  ajuda), com o menu do cliente, a miniatura da tela pública e o link para ela, em vez de repetir a tela.
- Notificações (20/11/2026): a Home logada com o popup (`478-2859`) e o popup avulso (`480-805`) foram para o Arquivo e
  deram lugar a "Início com notificações abertas" `1124-22490`, no padrão do cliente, com o popup abaixo do sino. Nas
  notificações (`490-796`, `675-12111` e `675-13070`), o aviso de proposta de troca virou "Seu pedido foi enviado"
  (propostas e trocas estão fora do MVP).
- BackOffice, pedidos e pagamentos (20/11/2026, CCD111): item "Pedidos e pagamentos" no menu do admin, logo abaixo de
  Catálogo, em todas as telas; Pedidos e pagamentos `1157-29979`, nenhum pedido encontrado `1157-35305`, detalhe do
  pedido `1157-30793`, cancelar e reembolsar `1157-31707` e motivo obrigatório `1157-32634`, liberar agora `1157-33562`
  e operação concluída `1157-34488`.
- Revisão profunda da Área Pública (20/11/2026): cadastro com nome de usuário `238-1204`; aviso dos termos junto do Google
  no login `152-2587`; estados novos de login e cadastro: e-mail não confirmado `1160-411`, conta suspensa `1160-486`,
  conta excluída `1160-561`, e-mail confirmado `1160-636`, senha alterada `1160-711`, erros do cadastro `1160-786`, link
  de confirmação expirado `1160-888` e link de redefinição expirado `1160-960`. Telas públicas novas: Termos de Uso e
  Política de Privacidade `1160-1033`, perfil público do usuário `1160-1396`, álbum do catálogo `1160-1845`, Como
  funciona para quem vende `1160-2268` e "Entre para continuar" na busca `1160-2457`. Ajustes: as cartas da Home ("Mais
  procuradas") e da busca abrem o perfil da carta; grupos, Favoritar e Adicionar à coleção pedem login; "Anunciar esta
  carta" não aparece para o visitante; rodapé em todas as telas públicas.
- Revisão profunda da Área do Cliente (20/11/2026): Álbuns, Mensagens, Perfil e Configurações voltaram ao design
  original do protótipo, adaptados aos 1280 px com o menu e o topo novos e com os textos fora do escopo tirados (custódia,
  propostas de troca, graduação, 2FA, WhatsApp). As versões redesenhadas e as telas de origem estão no Arquivo. Álbuns:
  Meus álbuns `1160-23080`, sem álbuns `1160-29088`, detalhe do álbum `1160-23696`, menu do álbum `1160-26090`,
  compartilhar progresso `1160-25301` (modal original de `477-2419` com fundo escuro), compartilhar álbum vazio
  `1160-26693`, resetar progresso `1160-27304`, remover álbum `1160-27915`, adicionar carta `1160-28449`, solicitar álbum
  `1160-29609`, solicitar carta `1160-24389`, solicitação enviada `1160-24932`; compartilhar coleção na Início
  `1160-9616`. Mensagens: conversas, com a resposta em andamento, `1160-32980`, sem conversas `1160-36236`, ações da
  mensagem `1160-33616`, bloquear ou denunciar `1160-34298`, contato bloqueado `1160-37184`, nova conversa `1160-34999`.
  Perfil: meu perfil com conquistas e acessibilidade `1160-37708`, erros `1160-38269`, salvo `1160-38711`, alterar foto
  `1160-39158`, novo endereço `1160-39672`, editar endereço `1160-40220`, remover endereço `1160-40789`. Configurações
  (conta e segurança, privacidade, canais e eventos de aviso, excluir conta) `1160-41305`, alterar senha `1160-41859`,
  senha atual incorreta `1160-42338`, senha alterada `1160-42817`, excluir conta `1160-43273`. Perfil público com conquistas e "Denunciar perfil" `1160-1396` e denunciar perfil `1160-17495`. Vendedor:
  o conteúdo deixou de ficar atrás do menu; criar, editar e bloqueado e editar perfil ganharam o fundo novo; Propostas e
  Avaliações saíram do menu. Comunidades: topo no padrão e textos limpos. Uma pessoa só no cliente (Gabriel, @gabriel12)
  e no vendedor (Rodrigo). Menu lateral e fluxos principais ligados no protótipo.
