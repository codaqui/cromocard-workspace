# Plano — CCD106 Salvar Rascunho de Carta

- **Spec:** [spec.md](spec.md), aprovada em 2026-10-22 e reaprovada em 2026-11-12; de volta a `Rascunho` em 2026-11-30, com L7–L28 aguardando a validação do PO
- **Data:** 2026-10-22 · **Autor:** Daniel Andrade · revisto em 2026-11-26 (dependência da CCD030), 2026-11-28 (L7–L10), 2026-11-29 (L11–L13) e 2026-11-30 (revisão do código, L14–L28)

## Solução

Migration com o ano (o `status` vem da CCD030); o catálogo (CCD061) aceita rascunho com validação mínima, publica com a validação completa, esconde rascunhos das consultas públicas e ganha verso padrão, aviso de duplicata e tamanho mínimo da imagem.

## Dependências

- CCD061 (catálogo e formulário de carta) e a fundação (`/uploads`).
- **CCD030 (Visualizar Detalhes, PR codaqui/cromocard-backend#47):** começar só depois do merge dela no `develop`. Ela já cria
  `cards.status` e o enum `card_status` (`DRAFT`, `ACTIVE`, padrão `ACTIVE`) na migration `add_status_to_cards_table`, e o
  perfil público da carta (`GET /cards/:id` e `GET /cards/:id/listings`) já responde `404` para carta `DRAFT`.
- CCD066/CCD104: gravam `catalog.default_backs` e as categorias padrão que a prévia do verso consulta.

## Dados e migrations

Cada coluna entra com esta story, numa migration própria (ADR-053, item 10).

| Tabela | Migration | O que muda | Requisitos |
|---|---|---|---|
| `cards` | `add_release_year_to_cards_table` | `release_year`; o `status` e o enum `card_status` já existem (CCD030), sem migration nova | R2, R8 |
| `global_settings` | — | só lê `catalog.default_backs`, que a CCD066/CCD104 já grava | R9 |

## Contrato da API

| Método e caminho | Entrada | Sucesso | Erros | Requisitos |
|---|---|---|---|---|
| `POST /api/v1/admin/catalog/cards` (CCD061) | acrescenta `status: DRAFT \| ACTIVE` (padrão `ACTIVE`) e `releaseYear?`; `DRAFT` exige só o nome | `201` | `400`, `409 CARD_NUMBER_TAKEN` | R2, R5, R8, R12 |
| `PATCH /api/v1/admin/catalog/cards/:id` (CCD061) | aceita rascunho incompleto; carta `ACTIVE` revalida os obrigatórios e, com o verso vazio, grava o verso padrão da franquia final (L17) | `200` | `400`, `404`, `409 CARD_NUMBER_TAKEN` | R2, R9, R12 |
| `POST /api/v1/admin/catalog/cards/:id/publish` | campos do formulário, todos opcionais (L12) | `200` | `400`, `404`, `409 ALREADY_PUBLISHED` (já publicada ou perdeu a corrida, L19), `409 CARD_NUMBER_TAKEN` | R5, R6 |
| `GET /api/v1/admin/catalog/cards` (CCD061) | acrescenta `status` | — | — | R4 |
| `GET /api/v1/admin/catalog/cards/duplicates` | `name`, `albumId?`, `excludeId?` | `200` `{ data: [{ id, name, number, code, status }] }`, até 5 cartas | `400` | R10 |
| `GET /api/v1/admin/settings/default-categories` (CCD066) | — | `200` categorias padrão com o verso; o frontend usa para a prévia do verso | — | R9 |
| `POST /api/v1/uploads` (fundação) | na pasta `cards`, exige 1200×1600 px | `201` | `400 IMAGE_TOO_SMALL` | R11 |

O `409 CARD_NUMBER_TAKEN` traz `details: [{ field: "number", message: "A numeração <n> já existe neste álbum." }]`, com o
número como foi enviado; o frontend formata com três dígitos (L21).

## Backend

Caminhos a partir de `src/domains/`.

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `database/schema.prisma` + migration `20261128120000_add_release_year_to_cards_table` | `releaseYear`; `status`/`CardStatus` já vêm da CCD030 | R2, R8 |
| `catalog/catalog.validator.ts` | `status` e `releaseYear`; rascunho exige só o nome; query de duplicatas | R2, R6, R8, R10 |
| `catalog/card-publication.ts` | obrigatórios para publicar (`ensurePublishable`) | R5, R6 |
| `catalog/catalog.service.ts` | rascunho, publicar (L12, L19), verso padrão no publicar e no editar (L17, L18), duplicatas e auditoria (L16); limpa o cache da contagem depois do commit (ADR-083) | R2, R5, R6, R9, R10, R12 |
| `catalog/catalog-cards.repository.ts` | `publish` condicional (`status = DRAFT` e não excluída); `findDuplicates` sem maiúsculas e acentos; contagens do Dashboard só `ACTIVE` (L15) | R3, R5, R10 |
| `catalog/catalog.ports.ts` · `catalog.module.ts` | porta `DefaultBacksReader`; o módulo injeta o `defaultBacksReader` e o `runInTransaction` | R5, R9 |
| `catalog/catalog.errors.ts` | `CardAlreadyPublishedError` (`409 ALREADY_PUBLISHED`); `CardNumberTakenError` com `details` (L21) | R5, R12 |
| `catalog/catalog.controller.ts` · `catalog.routes.ts` · `catalog.swagger.ts` | rotas de publicar e de duplicatas | R1, R5, R10 |
| `catalog/card-options/visible-card.ts` · `active-card.ts` · `card-options.module.ts` | regra única de carta visível (`visibleCardWhere`, `visibleCardSql`) | R3 |
| `catalog/cards/cards.repository.ts` · `catalog/catalog-category-counts.repository.ts` · `collection/collection-cards.repository.ts` · `collection/collection.repository.ts` · `marketplace/listings/listing-detail.repository.ts` · `marketplace/listings/public-listings.repository.ts` · `notifications/favorites/favorites.repository.ts` | usam a regra de carta visível | R3 |
| `admin/settings/settings-store.module.ts` · `settings-default-backs.reader.ts` · `setting-schemas.ts` (`parseDefaultBacks`) · `settings.module.ts` · `settings-default-categories.service.ts` | leitor do verso padrão sobre o `SettingsStore` (L20, ADR-089) | R9 |
| `admin/audit-logs/audit-logs.validator.ts` | ação `CARD_PUBLISHED` | R5 |
| `uploads/image-dimensions.ts` · `uploads.service.ts` · `uploads.errors.ts` · `uploads.validator.ts` · `uploads.swagger.ts` | lê largura e altura do cabeçalho de PNG, JPEG e WEBP, sem dependência nova; a pasta `cards` exige 1200×1600 | R11 |

## Frontend

Caminhos a partir de `src/features/catalog/`, salvo indicação.

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `catalog.api.ts` · `catalog.queries.ts` (`useAllCategories`, categorias padrão) · `catalog.schemas.ts` · `catalog.types.ts` · `catalog.format.ts` · `catalog.labels.ts` | rascunho, publicar, duplicatas e verso padrão | R2–R6, R9, R10, R12 |
| `components/CardForm/` · `CardFormModal/` · `CatalogFormModal/` · `ImageUploadField/` | "Salvar como Rascunho" (botão comum) e "Cadastrar Carta no Catálogo" (botão padrão, L26), ano, verso padrão e tamanho mínimo | R2, R5, R6, R8, R9, R11 |
| `hooks/useCardForm.ts` · `hooks/useConfirmedSave.ts` · `src/hooks/useSingleFlight.ts` | `409` da numeração com três dígitos (L21); salvar e confirmar uma vez só (L28) | R2, R5, R12 |
| `hooks/useDefaultBack.ts` | prévia do verso padrão pela cadeia de categorias, com todas as páginas (L14, L18) | R9 |
| `components/DuplicateWarning/` · `hooks/useCardDuplicateWarning.ts` | aviso com a primeira carta (L24), link em nova aba (L25) e nota só depois da busca (L27) | R10 |
| `components/CardsTab/` · `hooks/useCatalogListFilters.ts` · `components/CatalogRowActions/catalogActionsColumn.tsx` · `components/DeleteCatalogItemDialog/` · `src/routes/paths.ts` | filtro Rascunhos, contador (L22), limpar filtros (L23), excluir rascunho e link para Rascunhos | R4, R7, R10 |
| `src/features/admin/audit-logs/` (labels, types) | ação `CARD_PUBLISHED` no log | R5 |

O `catalog.intent.ts` saiu: com o Enter caindo no botão padrão (L26), a intenção do botão vai como argumento.

## Testes

| Critério | Onde |
|---|---|
| CA1 | `catalog.service.spec.ts` · `tests/integration/admin-catalog-drafts.spec.ts` · `CardFormModal.spec.tsx` |
| CA2 | `admin-catalog-drafts.spec.ts` · `CardFormModal.spec.tsx` · `CatalogAdminPage.spec.tsx` |
| CA3 | `catalog.service.spec.ts` · `admin-catalog-drafts.spec.ts` · `CardFormModal.spec.tsx` (clique duplo) |
| CA4 | `card-publication.spec.ts` · `catalog.service.spec.ts` · `admin-catalog-drafts.spec.ts` · `CardFormModal.spec.tsx` |
| CA5 | `catalog.service.spec.ts` · `admin-catalog-drafts.spec.ts` · `useDefaultBack.spec.ts` · `CardFormModal.spec.tsx` |
| CA6 | `admin-catalog-drafts.spec.ts` · `CardFormModal.spec.tsx` |
| CA7 | `uploads.service.spec.ts` · `image-dimensions.spec.ts` · `tests/integration/uploads.spec.ts` |
| CA8 | `admin-catalog-drafts.spec.ts` · `tests/unit/admin-catalog-routes.spec.ts` |
| CA9 | `DeleteCatalogItemDialog.spec.tsx` · `catalog.service.spec.ts` |
| CA10 | `catalog.service.spec.ts` · `admin-catalog-drafts.spec.ts` · `CardFormModal.spec.tsx` |
| CA11 | `catalog.service.spec.ts` · `useDefaultBack.spec.ts` · `CardFormModal.spec.tsx` |
| CA12 | `CardFormModal.spec.tsx` · `CatalogAdminPage.spec.tsx` |
| CA13 | `catalog.service.spec.ts` · `admin-catalog-drafts.spec.ts` · `CardFormModal.spec.tsx` |
| CA14 | `catalog.service.spec.ts` (contagens do Dashboard) |
| CA15 | `catalog.service.spec.ts` · `admin-catalog-drafts.spec.ts` (log que falha) |
| CA16 | `catalog.service.spec.ts` |
| CA17 | `catalog.service.spec.ts` |
| CA18 | `CardFormModal.spec.tsx` |
| CA19 | `CardFormModal.spec.tsx` (Enter) |
| CA20–CA24 | revisão visual (`/cromocard-revisor`): prints em 1280 px lado a lado com os frames e em 375, 768 e 1024 px |
| R3 (consultas) | `admin-catalog-drafts.spec.ts` · `catalog-category-counts.repository.spec.ts` · `collection.repository.spec.ts` |
| R9 (leitor) | `settings-default-backs.reader.spec.ts` |

## Decisões técnicas

- A regra "carta visível = não excluída e `ACTIVE`" tem um ponto único, `catalog/card-options/visible-card.ts`
  (`visibleCardWhere` para o Prisma e `visibleCardSql('c' | 'card')` para o SQL), exportado pelo `card-options.module.ts`.
  Usam a regra: perfil público, opções de carta, coleção, contagem por categoria, total do álbum, Dashboard, favoritos,
  detalhe do anúncio e anúncios públicos.
- Publicação condicional na mesma transação do log e leitura do verso padrão pelo `SettingsStore`: ADR-089 (L19, L20).
- A publicação limpa o cache da contagem de cartas por categoria depois do commit (ADR-083); se a publicação não grava,
  o cache fica como estava.

## Revisão de 12/11/2026 (L5, L6)

- R5: publicar valida nome, franquia, raridade, idioma e imagem da frente (mesma regra da CCD061, L6).
- R4: o filtro de status da lista (`status=DRAFT`) mostra o selo "Rascunho" e esconde a ação duplicar.
- R7: excluir o rascunho passa pelo `DeleteCatalogItemDialog` da CCD061; CA9 no teste da página.
- R10: o aviso de duplicata tem o link "Ver carta existente".
- Telas novas: rascunhos `832-4379`, excluir rascunho `832-5330`, possível duplicata `832-7887` e erros de
  validação `832-7170`.

## Revisão de 28/11/2026 (L7–L10)

- R12/L7: a numeração repetida no álbum continua `409` (`CardNumberTakenError`), também para rascunho. O
  `GET /cards/duplicates?name&albumId?&excludeId?` devolve as cartas não excluídas, rascunhos inclusive, com o mesmo nome
  (comparação sem maiúsculas e acentos, `unaccent`/`lower` ou normalização em memória) no mesmo álbum, ou sem álbum
  quando `albumId` falta. A resposta traz `id`, `name`, `number`, `code` e `status`.
- R9/L8: o `catalog.service` lê `catalog.default_backs` pela porta `DefaultBacksReader` e grava em `back_image_url` a URL da
  própria categoria ou do ancestral mais próximo que tenha uma (L18, que corrige "da raiz") ao publicar (criar `ACTIVE` ou
  `POST /publish`) sem verso. O frontend mostra o verso "PADRÃO" a partir da mesma chave.
- R11/L9: a checagem é no `UploadsService`, só para a pasta `cards`; o frontend continua conferindo antes de enviar.
- L10: publicar valida os obrigatórios do rascunho salvo (nome, franquia, raridade, idioma e frente) e responde `400`
  com os campos que faltam; registra `CARD_PUBLISHED` em `audit_logs` só para rascunho publicado (criar já `ACTIVE` grava
  `CARD_CREATED`, L16). Carta `ACTIVE` em `/publish` responde `409 ALREADY_PUBLISHED`.
- As consultas que não são do admin (opções de carta, coleção, contagens por categoria e resumo) filtram `status = ACTIVE`.

## Revisão de 29/11/2026 (L11–L13, achados da revisão)

- L12: o `publish` recebe o mesmo corpo do `PATCH`, aplica as mudanças, valida os obrigatórios e publica numa
  transação. O frontend publica o rascunho editado com uma chamada só.
- L13: `admin/settings/settings-default-backs.reader.ts` lê a chave e implementa a porta `DefaultBacksReader` do catalog,
  sobre o `SettingsStore` (L20). No frontend, `catalog.api`/`catalog.queries` ganham `listDefaultCategories`.
- L11: o link da duplicata em rascunho usa a rota da Gestão com `status=DRAFT` e `q=<nome>` na URL.

## Revisão do código de 30/11/2026 (L14–L28)

Decisões das revisões dos PRs codaqui/cromocard-backend#59 e codaqui/cromocard-frontend#45, já no código.

- L15: `count()` e `countCreatedSince()` do `catalog-cards.repository` filtram por `visibleCardWhere`; "nova na semana" usa
  o `created_at` da carta.
- L16: `createCard` grava `CARD_CREATED` mesmo com `status = ACTIVE`; só o `publishCard` grava `CARD_PUBLISHED`.
- L17: o `updateCard` de carta `ACTIVE` passa pelo `publishableChanges`, que aplica o verso padrão da franquia final quando
  o verso fica vazio; o rascunho grava as mudanças como vieram.
- L19 (ADR-089): `cards.publish(id, changes, tx)` é um `updateMany` com `status = DRAFT` e `deleted_at IS NULL`; zero linhas
  vira `CardAlreadyPublishedError`. O `record` do log roda no mesmo `tx`, pelo `runInTransaction`. O
  `cardCountsCache.clear()` roda depois do commit.
- L20 (ADR-089): o `settings-store.module.ts` monta o `SettingsStore` (só `prisma` e `auditLogService`) e o
  `defaultBacksReader`; o `catalog.module` importa dali e o `settings.module` também, sem ciclo. O parse fica no
  `parseDefaultBacks` do `setting-schemas.ts`, usado pelo leitor e pelas categorias padrão.
- L21: `CardNumberTakenError(number)` monta o `details` com o número enviado; o `useCardForm` formata com
  `formatAlbumNumber`.
- L22 a L27: `CardsTab` troca o substantivo do contador no filtro Rascunhos; `useCatalogListFilters` separa o valor inicial
  (da URL) do valor de reset; `DuplicateWarning` mostra a primeira carta, abre o link em nova aba com o `aria-label`
  "Ver carta existente (abre em nova aba)"; o rascunho é `type="button"` e o botão padrão é o de cadastro; a nota de
  nenhuma duplicata depende da busca ter respondido.
- L28: `useSingleFlight` (`src/hooks/`) trava `saveNow` e `confirm` de forma síncrona.
- L14: `useAllCategories` (`catalog.queries`) busca todas as páginas de categorias para a prévia do verso; o
  `effectiveBackImageUrl` na API não foi feito porque mudaria o contrato.
