# ADRs — Architecture Decision Records (CromoCard)

Um ADR registra **uma** decisão de arquitetura: o contexto, o que foi decidido, as
alternativas e as consequências. ADRs não são editados depois de aceitos. Se a
decisão mudar, cria-se um ADR novo que **substitui** o antigo, e o antigo passa a
ter o status `Substituído por ADR-XXX`.
A única exceção é corrigir um caminho de arquivo que mudou de lugar (nas Referências
ou no texto): isso não muda a decisão e mantém os links funcionando.

**Status possíveis:** `Proposto` (em discussão) · `Aceito` · `Substituído por ADR-XXX` · `Rejeitado`

- Um ADR `Proposto` aguarda validação do PO. Depois de validado, atualize o campo
  `Status` do arquivo e, se fizer sentido, replique o resultado no work item `#270`
  do Azure DevOps.
- O PO do projeto é o **Felipe Consulim**. Os ADRs aceitos antes de 11/11/2026 citam o
  Daniel Andrade como PO no campo `Decisores`; pela regra acima, eles não são editados,
  e esse registro fica como histórico. Daqui em diante, a validação é do Felipe.
- Ao criar um ADR novo, use o próximo número sequencial e o modelo abaixo.

## Índice

| # | Área | Decisão | Status |
|---|---|---|---|
| [001](ADR-001-monolito-modular.md) | Backend | Estilo arquitetural: monólito modular | Aceito |
| [002](ADR-002-stack-node-typescript-express.md) | Backend | Stack: Node.js 24 LTS + TypeScript + Express 5 | Aceito |
| [003](ADR-003-postgresql-prisma-schema-ingles.md) | Dados | Banco: PostgreSQL + Prisma, pasta `database/`, schema em inglês | Aceito (IDs: ver 014) |
| [004](ADR-004-estrutura-de-pastas-por-dominio.md) | Backend | Estrutura de pastas por domínio e camadas | Aceito (pasta `infra` substituída pelo 020) |
| [005](ADR-005-autenticacao-jwt-refresh-google.md) | Backend | Autenticação: JWT + refresh token + login Google (OIDC) | Aceito |
| [006](ADR-006-validacao-zod-swagger.md) | Backend | Validação com Zod e Swagger gerado a partir dos validators | Aceito |
| [007](ADR-007-tempo-real-websocket.md) | Backend | Tempo real: WebSocket no mesmo repositório | Aceito (biblioteca definida no ADR-012) |
| [008](ADR-008-qualidade-lint-tsc-testes.md) | Backend | Qualidade: ESLint, Prettier, `tsc` e testes `.spec` com Vitest + cobertura | Aceito (limite de cobertura: ver 060) |
| [009](ADR-009-integracoes-externas-providers.md) | Backend | Integrações externas via providers: CEP, e-mail, storage, pagamento | Aceito |
| [010](ADR-010-jobs-agendados-cron.md) | Backend | Jobs agendados com cron | Aceito |
| [011](ADR-011-convencoes-da-api-rest.md) | Backend | Convenções da API REST (`/api/v1`, envelope, paginação, status) | Aceito |
| [012](ADR-012-socket-io.md) | Backend | Biblioteca de tempo real: Socket.IO | Aceito |
| [013](ADR-013-git-flow.md) | Processo | Git Flow: main · homolog · development · feature + Conventional Commits | Aceito |
| [014](ADR-014-ids-uuid-v7.md) | Dados | Identificadores: UUID v7 (PostgreSQL 18) | Aceito |
| [015](ADR-015-soft-delete.md) | Dados | Exclusão de dados: soft delete com `deleted_at` | Aceito (ampliado pelo 016; exceção ao item 7 no 062; ao item 4, para `notifications`, no 079) |
| [016](ADR-016-colunas-de-tempo-timestamptz.md) | Dados | `created_at`/`updated_at`/`deleted_at` em todas as tabelas + `timestamptz` | Aceito |
| [017](ADR-017-convencoes-de-codigo.md) | Processo | Convenções de código e contribuição (pt-BR nos comentários, npm, alias `@/`, template de PR) | Aceito |
| [018](ADR-018-configuracao-e-ambientes.md) | Backend | Configuração e ambientes (local, test, homolog, produção; `.env`; segredos) | Proposto |
| [019](ADR-019-logs-e-observabilidade.md) | Backend | Logs e observabilidade (pino, `requestId`, redaction, health check) | Proposto |
| [020](ADR-020-estrutura-src-sem-infra.md) | Backend | Estrutura do `src` sem a pasta `infra` (pastas na raiz do `src`) | Aceito |
| [021](ADR-021-separacao-de-clientes-por-plataforma.md) | Frontend | Separação das aplicações cliente por plataforma (Web, Mobile, BackOffice) | Substituído por ADR-038 e ADR-058 |
| [022](ADR-022-stack-frontend-web-backoffice-react-vite.md) | Frontend | Stack de frontend para Web e BackOffice: React + Vite | Substituído por ADR-039 |
| [023](ADR-023-stack-mobile-react-native.md) | Frontend | Stack do aplicativo mobile: React Native | Substituído por ADR-058 |
| [024](ADR-024-integracao-gateway-pagamento.md) | Integrações | Integração com gateway de pagamento externo via HTTPS/Webhook | Proposto |
| [025](ADR-025-integracao-transportadora.md) | Integrações | Integração com transportadora terceirizada para entrega física | Proposto |
| [026](ADR-026-estrutura-multi-repositorio.md) | Processo | Estrutura multi-repositório (workspace para SDD e documentação; um repositório por aplicação) | Aceito |
| [027](ADR-027-escopo-marketplace-no-mvp.md) | Produto | Escopo do Marketplace no MVP | Aceito |
| [028](ADR-028-stack-backend-node-express-prisma.md) | Backend | Stack de backend: Node.js + Express + Prisma | Substituído por ADR-002 |
| [029](ADR-029-banco-de-dados-postgresql.md) | Dados | Banco de dados relacional: PostgreSQL via Prisma ORM | Substituído por ADR-003 e ADR-014 |
| [030](ADR-030-autenticacao-jwt-compartilhada.md) | Backend | Autenticação via JWT compartilhado entre API REST e serviço de tempo real | Substituído por ADR-005 |
| [031](ADR-031-servico-tempo-real-dedicado.md) | Backend | Serviço de mensageria em tempo real como container dedicado | Substituído por ADR-007 e ADR-012 |
| [032](ADR-032-modelagem-polimorfica-favorito-denuncia.md) | Dados | Modelagem polimórfica para alvos de `favorito` e `denuncia` | Aceito |
| [033](ADR-033-convencoes-modelagem-dados.md) | Dados | Convenções de modelagem de dados (nomenclatura, PK, associativas N:N) | Substituído por ADR-003 e ADR-014 |
| [034](ADR-034-trilha-auditoria-acoes-administrativas.md) | Backend | Trilha de auditoria obrigatória para ações administrativas | Aceito |
| [035](ADR-035-heranca-tipos-usuario-diagrama-classes.md) | Diagramas | Herança de tipos de usuário no diagrama de classes (Single Table Inheritance) | Aceito |
| [036](ADR-036-granularidade-diagrama-classes.md) | Diagramas | Granularidade do diagrama de classes (1:1 com as tabelas do DER) | Aceito |
| [037](ADR-037-notacao-relacionamento-diagrama-classes.md) | Diagramas | Notação de relacionamento no diagrama de classes (rótulo textual) | Aceito |
| [038](ADR-038-spa-unico-web-e-backoffice.md) | Frontend | Web e BackOffice num único SPA, separados por rota e papel | Aceito (mobile: ver 058) |
| [039](ADR-039-stack-frontend-react-typescript-vite.md) | Frontend | Stack do frontend web: React 19 + TypeScript + Vite + React Router | Aceito |
| [040](ADR-040-estrutura-frontend-por-feature.md) | Frontend | Estrutura de pastas do frontend por feature | Aceito |
| [041](ADR-041-comunicacao-api-estado-servidor.md) | Frontend | Comunicação com a API e estado do servidor: cliente HTTP único + TanStack Query | Aceito |
| [042](ADR-042-formularios-react-hook-form-zod.md) | Frontend | Formulários e validação: React Hook Form + Zod | Aceito |
| [043](ADR-043-sessao-e-controle-de-acesso-no-frontend.md) | Frontend | Sessão e controle de acesso no frontend (token em memória, guards por papel) | Aceito |
| [044](ADR-044-estilos-css-modules-e-tokens.md) | Frontend | Estilos: CSS Modules + design tokens, sem biblioteca de componentes | Aceito |
| [045](ADR-045-configuracao-runtime-e-imagem-docker-frontend.md) | Frontend | Configuração em runtime e imagem Docker do frontend (uma imagem para todos os ambientes) | Aceito |
| [046](ADR-046-qualidade-frontend-lint-testes.md) | Frontend | Qualidade do frontend: ESLint, Prettier, `tsc` e Vitest + Testing Library | Aceito (cobertura: ver 060) |
| [047](ADR-047-desenvolvimento-orientado-a-especificacao.md) | Processo | SDD: spec, plano e tarefas por user story em `specs/` | Proposto (regra do Figma e skills: ver 060) |
| [048](ADR-048-tokens-de-email-e-google-no-frontend.md) | Backend | Tokens de confirmação de e-mail e de redefinição de senha; client ID do Google no frontend | Aceito |
| [049](ADR-049-middlewares-http-da-autenticacao.md) | Backend | Middlewares HTTP da autenticação: `express-rate-limit` e `cookie-parser` | Aceito |
| [050](ADR-050-upload-e-arquivos-csv-e-pdf.md) | Backend | Upload de imagens e arquivos CSV e PDF: `multer`, `csv-parse` e `pdfkit` | Aceito |
| [051](ADR-051-convencoes-das-colunas-flexiveis-do-backoffice.md) | Dados | Convenções das colunas flexíveis do BackOffice (`global_settings`, `notifications.type`, `catalog_requests.data`, `audit_logs`) | Aceito (item 1 substituído parcialmente pelo 061) |
| [052](ADR-052-credenciamento-de-vendedor-no-modelo-de-dados.md) | Dados | Credenciamento de vendedor no modelo de dados (`seller_verifications`, documentos e notas) | Aceito |
| [053](ADR-053-colunas-e-tabelas-do-escopo-adicional-do-backoffice.md) | Dados | Colunas, enums e tabelas do escopo adicional do BackOffice | Aceito |
| [054](ADR-054-tabelas-do-marketplace-para-indicadores.md) | Dados | Tabelas do marketplace criadas (só leitura) para os indicadores financeiros | Aceito |
| [055](ADR-055-topologia-de-ambientes-e-implantacao.md) | Infraestrutura | Topologia de ambientes e implantação no servidor próprio (Compose, GHCR, runner self-hosted, Cloudflare Tunnel, Tailscale, backup) | Aceito |
| [056](ADR-056-runner-de-deploy-por-repositorio.md) | Infraestrutura | Um runner de deploy por repositório no servidor e deploy próprio do frontend (substitui parcialmente a decisão 8 do 055) | Proposto |
| [057](ADR-057-imagens-publicas-no-ghcr.md) | Infraestrutura | Imagens públicas no GHCR, sem segredo dentro da imagem (substitui parcialmente a decisão 7 do 055) | Proposto |
| [058](ADR-058-sem-aplicativo-mobile.md) | Frontend | Sem aplicativo mobile: o CromoCard é só web (substitui o 023) | Aceito |
| [059](ADR-059-provedor-de-email-por-ambiente.md) | Infraestrutura | Provedor de e-mail por ambiente: Ethereal em homologação e Resend (SMTP) em produção | Proposto |
| [060](ADR-060-fluxo-de-desenvolvimento-e-revisao-com-figma-e-cobertura.md) | Processo | Fluxo de desenvolvimento e revisão: decisão sobre o Figma, cobertura de 90% e skills únicas (substitui parcialmente 008, 046 e 047) | Aceito |
| [061](ADR-061-chaves-de-configuracao-das-metas-e-dos-versos.md) | Dados | Chaves de configuração das metas e dos versos padrão em `global_settings` (substitui parcialmente o item 1 do 051) | Aceito |
| [062](ADR-062-slug-de-categoria-unico-entre-as-ativas.md) | Dados | Slug de categoria único só entre as não excluídas, com índice parcial e sem restaurar (exceção ao item 7 do 015) | Aceito |
| [063](ADR-063-codigo-de-carta-unico-entre-as-ativas.md) | Dados | Código de carta único só entre as não excluídas, com índice parcial e sem restaurar (exceção ao item 7 do 015) | Aceito |
| [064](ADR-064-categoria-sem-tipo-e-franquia-da-carta-pelo-album.md) | Dados | Categoria sem tipo (`ALBUM`/`CARD`): a mesma franquia serve a álbuns e cartas, e a carta com álbum tem a franquia do álbum | Aceito |
| [065](ADR-065-teste-de-carga-com-k6.md) | Infraestrutura | Teste de carga e de estresse da API com k6: meta de 1 mi de escritas e 2 mi de leituras por dia (105 req/s no pico), réplica, hml e projeto descartável no servidor | Aceito |
| [066](ADR-066-pagamento-com-stripe-checkout-e-repasse-pelo-connect.md) | Backend | Pagamento com Stripe Checkout, valor retido na plataforma e repasse pelo Connect (decide o 024) | Aceito |
| [067](ADR-067-frete-e-rastreio-pelo-melhor-envio.md) | Backend | Frete, etiqueta e rastreio pelo Melhor Envio (decide o 025) | Aceito |
| [068](ADR-068-storage-privado-para-arquivos-sem-url-publica.md) | Backend | Storage privado para arquivos sem URL pública (complementa o 009) | Aceito |
| [069](ADR-069-remover-avaliacoes-e-propostas.md) | Escopo | Remover avaliações e propostas (CCD033, 070, 081, 089, `offers` e `reviews`) e puxar para o MVP as futuras com tela no Figma; substitui trechos dos 010, 015 e 054 | Proposto |
| [070](ADR-070-fidelidade-ao-figma-obrigatoria-na-spec.md) | Processo | Fidelidade ao Figma obrigatória na spec: requisito `Fidelidade` e critério de aceite por frame, em 1280 px lado a lado e adaptado em 375, 768 e 1024 px (complementa o 060) | Proposto |
| [071](ADR-071-webhook-da-conta-conectada-reconsulta-a-stripe.md) | Backend | O `account.updated` da Stripe reconsulta a conta conectada e grava o estado atual, sem tabela de eventos (complementa o 066) | Proposto |
| [072](ADR-072-token-fixo-do-melhor-envio-no-sandbox.md) | Backend | Token fixo do Melhor Envio no sandbox, renovado à mão antes de vencer (substitui parcialmente o item 2 do 067) | Proposto |
| [073](ADR-073-prints-como-evidencia-da-denuncia.md) | Backend | A denúncia do chat pessoal leva de 1 a 3 prints obrigatórios, na tabela `report_evidences`, com as regras de upload do ADR-050, no storage privado do ADR-068 (complementa o 032, o 050 e o 068) | Aceito |
| [074](ADR-074-preferencias-de-aviso-por-evento.md) | Backend | Preferências de aviso por evento na tabela `notification_preferences`; o `notify()` não grava nem emite com o site desligado (complementa o 051 e o 058) | Aceito |
| [075](ADR-075-ponte-da-api-com-o-websocket-pelo-postgresql.md) | Backend | A `api` emite eventos do Socket.IO para o `ws` pelo adapter do PostgreSQL (`LISTEN/NOTIFY`), com a tabela técnica `socket_io_attachments` (complementa o 012 e o 055) | Aceito |
| [076](ADR-076-numero-do-pedido-sequencial.md) | Dados | Número do pedido sequencial em `orders.code`, exibido como `#PED-00001` | Aceito |
| [077](ADR-077-reserva-e-webhook-do-pedido-por-update-condicional.md) | Backend | A reserva da carta baixa `available_quantity` num update condicional, e o webhook do pedido é idempotente pela transição de status (substitui parcialmente o item 6 do 066) | Aceito |
| [078](ADR-078-um-favorito-ativo-por-alvo.md) | Backend | Um favorito ativo por alvo: índices únicos parciais `(user_id, <alvo>)` com `deleted_at IS NULL`, `CHECK` de alvo único e favoritar idempotente; favoritar de novo cria outra linha; rotas em `/api/v1/me/favorites` com `PUT` para favoritar, exceção ao "`PUT` não é usado" do 011 (complementa o 011, o 015 e o 032) | Aceito |
| [079](ADR-079-notificacao-removida-pelo-usuario.md) | Backend | O usuário remove notificações da própria central (limpar tudo ou excluir uma) com soft delete, só as dele (substitui parcialmente o item 4 do 015) | Aceito |
| [080](ADR-080-trava-do-pedido-na-compra-da-etiqueta.md) | Backend | A compra da etiqueta trava a linha do pedido (`SELECT … FOR UPDATE`) até gravar o envio, para dois cliques não comprarem duas etiquetas (complementa o 077) | Aceito |
| [081](ADR-081-liberacao-do-pagamento-job-falha-e-trava.md) | Backend | A liberação do pagamento roda num job de hora em hora, grava a falha do repasse em `orders.release_failed_at`, não chama a Stripe sem conta pronta ou sem cobrança e trava a linha do pedido; a entrega chega só pelo webhook, sem job de rastreio (complementa o 010, o 066 e o 080; substitui parcialmente o item 5 do 067) | Aceito |
| [082](ADR-082-indices-de-busca-do-catalogo-com-pg-trgm.md) | Dados | Índices GIN com `pg_trgm` em `cards.name`, `number` e `code` e B-tree em `category_id` e `rarity_id`, todos parciais com `deleted_at IS NULL`, para a busca e os filtros do catálogo (resultado do teste de carga, 065) | Aceito |
| [083](ADR-083-contagem-de-cartas-por-categoria-em-cache.md) | Backend | Contagem de cartas por categoria em cache de 60 s na `api`, limpo a cada escrita do catálogo (resultado do teste de carga, 065) | Substituído parcialmente por 090 |
| [084](ADR-084-conta-conectada-da-stripe-no-brasil.md) | Backend | Conta conectada da Stripe pelo Accounts v1 com o "Accounts v1 support" ligado, pedindo `card_payments` junto de `transfers` (exigência no Brasil) e com a chave de idempotência pelo id do vendedor e um resumo dos dados (complementa o 066) | Aceito |
| [085](ADR-085-seguro-do-envio-nao-comercial-ate-mil-reais.md) | Backend | Seguro do envio não comercial do Melhor Envio limitado a R$ 1.000,00 na cotação e na etiqueta; o valor declarado continua o preço da carta (complementa o 067) | Aceito |
| [086](ADR-086-remover-carta-da-colecao-sem-exclusao-logica.md) | Dados | Remover carta da coleção (CCD018) grava `MISSING` com quantidade 0, sem `deleted_at`; o `deleted_at` de `collection_cards` fica para a remoção do álbum (CCD011) e o reset do progresso (CCD035) (complementa o 015) | Proposto |
| [087](ADR-087-upload-de-imagem-pelo-cliente.md) | Backend | O `POST /uploads` aceita também o `CUSTOMER`, com os limites do ADR-050 (4 MB), para as imagens das solicitações de carta e de álbum | Proposto |
| [088](ADR-088-mostrar-faltantes-no-link-do-album.md) | Dados | A opção "Mostrar as cartas faltantes na página do link" fica em `user_albums.show_missing_on_share` (`boolean`, default `true`), por álbum da coleção (CCD020) | Proposto |
| [089](ADR-089-publicacao-condicional-do-rascunho-e-verso-padrao-pelo-settings-store.md) | Backend | Publicar rascunho de carta é um update condicional (`status = DRAFT`, não excluída) com o `CARD_PUBLISHED` na mesma transação, e o verso padrão é lido pela porta `findValue` do `SettingsStore`, montado no `settings-store.module` (complementa o 004, o 034 e o 083) | Proposto |
| [090](ADR-090-cache-da-contagem-por-categoria-sem-limpeza-por-escrita.md) | Backend | Escrita do catálogo encurta para 5 s a validade do cache da contagem por categoria em vez de apagá-lo, e leituras simultâneas compartilham a consulta (resultado do teste de carga, 065; substitui parcialmente o 083) | Aceito |
| [091](ADR-091-concessao-de-conquistas-por-job-diario.md) | Backend | As conquistas são concedidas por um job diário (ADR-010) que confere os critérios das cinco conquistas e grava `user_achievements` sem retirar as já concedidas; o emoji do ícone vai em `achievements.icon_url` (CCD049) | Proposto |
| [092](ADR-092-indice-das-contagens-do-dashboard.md) | Dados | Índice `idx_cards_status_created_at` em `cards (status, created_at)`, parcial com `deleted_at IS NULL`, para as contagens de cartas ativas do dashboard, com o `status` como coluna para servir ao plano genérico (resultado do teste de carga, 065; complementa o 082) | Aceito |
| [093](ADR-093-retomada-da-etiqueta-paga-do-melhor-envio.md) | Backend | Etiqueta paga cujo passo seguinte falha fica guardada no pedido Pago e é retomada sem pagar outra; a recusa da geração solta a etiqueta e a registra em log (complementa os itens 1 e 3 do 080) | Aceito |
| [094](ADR-094-qr-code-do-link-gerado-no-navegador.md) | Frontend | O QR Code do link público do álbum é gerado no navegador pela biblioteca `qrcode`, embrulhada num componente só (`ShareQrCode`), sem serviço externo (CCD020, R13) | Proposto |
| [095](ADR-095-carta-do-album-aceita-subcategoria-da-franquia.md) | Dados | A carta com álbum aceita a franquia do álbum ou uma subcategoria dela (seleção, time), para o filtro por seleção da CCD034 (complementa o item 2 do 064) | Aceito |
| [096](ADR-096-silenciar-grupo-ate-reativar-com-data-distante.md) | Dados | "Até eu reativar" do silêncio de grupo grava a data fixa `9999-12-31T23:59:59Z` em `group_members.muted_until`, sem coluna nova; silenciado é `muted_until > now()` (CCD041) | Proposto |
| [097](ADR-097-privacidade-da-colecao-so-em-collections-is-public.md) | Dados | A privacidade da coleção fica só em `collections.is_public` (default `false`); saem `profiles.portfolio_privacy` e o enum `privacy`, e as consultas públicas usam `isCollectionVisibleTo` (CCD051, L1 e L2) | Proposto |
| [098](ADR-098-quem-fixou-a-mensagem-do-grupo-em-colunas-proprias.md) | Dados | Quem fixou a mensagem do grupo fica em `group_messages.pinned_by_id` (FK `users`) e `pinned_at`; uma fixada por grupo, trocada na mesma transação com o grupo travado (CCD043, L15 e L22) | Proposto |
| [099](ADR-099-carga-do-seed-de-demonstracao-por-workflow.md) | Infraestrutura | O seed de demonstração roda no servidor pelo workflow `seed.yml` (só `workflow_dispatch`, runner self-hosted, Environment com revisor em prod), num container na rede `data` com `NODE_ENV=development` só para a carga e a senha no secret `SEED_USER_PASSWORD` | Proposto |
## Modelo

```markdown
# ADR-XXX — Título

- **Status:** Proposto
- **Data:** AAAA-MM-DD
- **Decisores:** ...

## Contexto
O problema e as forças envolvidas.

## Decisão
O que foi decidido, no imperativo.

## Alternativas consideradas
O que mais foi avaliado e por que não foi escolhido.

## Consequências
O que fica mais fácil, o que fica mais difícil e o que precisa ser feito.

## Referências (opcional)
Diagramas, casos de uso e documentos que embasam a decisão.
```
