# Plano — CCD023 Solicitar Cadastro da Carta

- **Spec:** [spec.md](spec.md), aprovada em 2026-12-01
- **Repositórios:** backend · frontend (lidos do `origin/develop` dos dois apps, em 01/12/2026)
- **Data:** 2026-12-01 · **Autor:** Daniel Andrade (refeito sobre o código atual; o plano de 22/11/2026 foi feito com a spec
  em Rascunho e antes da CCD064, da CCD103 e da CCD021 entrarem no `develop`)

## Solução

Os links "Solicitar cadastro da carta →" do modal "Adicionar carta" (CCD021) e da aba Cartas sem resultado da página
Pesquisar (CCD024) já levam a `/cartas/solicitar`, hoje em construção: a rota passa a abrir a página de verdade. A página
carrega as opções do formulário (álbuns ativos com a franquia, franquias na ordem da CCD104, raridades e idiomas) de
`GET /catalog-requests/options` e as 3 últimas solicitações do cliente de `GET /me/catalog-requests`. As fotos sobem por
`POST /uploads` (pasta `requests`, ADR-087) e o envio vai em `POST /catalog-requests` com `type = CARD`. A API grava em
`catalog_requests` uma solicitação `PENDING` com o cliente em `requester_id` e os dados nas chaves que a aprovação da
CCD064 lê (`createCardSchema`). A tela abre a confirmação "Solicitação enviada" sobre o formulário desfocado, e
"Solicitar Outra Carta" volta ao formulário vazio.

## Dependências

- **CCD064** (no `develop`) — fila do admin em `src/domains/catalog/requests/`; `APPROVALS.CARD` lê `data` com o
  `createCardSchema`, e `ensureSameCategoryAsAlbum` exige a franquia exata do álbum (ADR-064, item 2).
- **CCD103** (no `develop`) — módulo do cliente em `/catalog-requests` (`catalog-request-votes.module.ts`), com
  `authenticate` + `authorize('CUSTOMER', 'SELLER')`; esta story cria um módulo irmão no mesmo caminho.
- **CCD021 e CCD024** (no `develop`) — `paths.cardRequest = '/cartas/solicitar'`, os links do `AddCardModal` e do
  `CatalogCardsTab` e a rota em construção em `collection.routes.ts`.
- **ADR-050 / ADR-087** — `POST /api/v1/uploads`, hoje `ADMIN` e `SELLER` (só `listings`).
- **CCD010** — usa o mesmo `POST /catalog-requests` (`type = ALBUM`), o mesmo `GET /me/catalog-requests` e os mesmos
  componentes (foto, prévia, "Minhas solicitações", confirmação): as branches dela saem das desta story.

## Dados

| Tabela | Já no `schema.prisma`? | Migration | Observação |
|---|---|---|---|
| `catalog_requests` | sim | — | grava `type = CARD`, `status = PENDING`, `requester_id` e `data` (R7); lê as do cliente filtrando `deleted_at` (R14) |
| `albums` · `categories` · `rarities` · `languages` | sim | — | só leitura: opções (R5, R12) e nomes de "Minhas solicitações" (R14) |

Nenhuma coluna nova. O "Ano de lançamento" vai em `data.releaseYear`, a chave que a aprovação grava em
`cards.release_year` (L2).

## Regras

- **Obrigatórios** (R4, R10): nome (1–160), número (1–20), álbum (`albumId` uuid ou `null` para "Carta avulsa (sem
  álbum)"; a chave ausente é erro), franquia, raridade, idioma e a foto da frente. Opcionais: ano (inteiro de 1 a 32767) e
  verso. Falta de obrigatório → `400 VALIDATION_ERROR` com um `details` por campo.
- **Franquia** (R12, ADR-064): álbum com franquia → a API grava a franquia **do álbum** (`albums.category_id`, que pode
  ser uma subcategoria) no lugar da enviada; carta avulsa ou álbum sem franquia → a franquia enviada é obrigatória.
- **Referências** (R5): álbum inexistente, excluído ou não `ACTIVE`, franquia, raridade ou idioma inexistente ou excluído
  → `422 INVALID_REFERENCE`, com o campo em `details`.
- **Fotos** (R6, ADR-087): JPG, PNG ou WEBP até 4 MB, pela pasta `requests` do `POST /uploads`, aberta a `CUSTOMER` e
  `SELLER`, sem o mínimo de 1200×1600 px das cartas do catálogo (L21).
- **Duplicadas** (L11): não bloqueia; o admin recusa na CCD064.
- **Quem solicita** (R1, L13): `CUSTOMER` e `SELLER`; `ADMIN` recebe `403`; sem token, `401`.
- **Minhas solicitações** (R14, L6, L19): as do cliente, de qualquer tipo, da mais nova à mais antiga; o total vai em
  `meta.total` para os contadores "(<n>)".

## Contrato da API

Convenções do ADR-011: `/api/v1`, `{ data }` / `{ data, meta }`, JSON camelCase, erros `{ error, message, details? }`.

### `GET /api/v1/catalog-requests/options` — R5, R12

- **Acesso:** `authenticate` + `authorize('CUSTOMER', 'SELLER')`
- **Sucesso:** `200` — álbuns `ACTIVE` por título, com a franquia raiz (`franchise`, para mostrar e travar, CA12);
  `categories` = categorias padrão na ordem da CCD104; raridades e idiomas cadastrados.

  ```json
  { "data": {
      "albums": [{ "id": "uuid", "title": "Copa do Mundo 2026", "publisher": "Panini",
                   "franchise": { "id": "uuid", "name": "Futebol" } }],
      "categories": [{ "id": "uuid", "name": "Futebol" }],
      "rarities": [{ "id": "uuid", "name": "Lendária" }],
      "languages": [{ "id": "uuid", "name": "Português (Brasil)" }] } }
  ```

### `POST /api/v1/catalog-requests` — R1, R4–R8, R10, R12

- **Acesso:** o mesmo.
- **Entrada:**

  ```json
  { "type": "CARD",
    "data": { "name": "Lionel Messi - Golden Ball", "number": "GB-10", "albumId": "uuid", "categoryId": "uuid",
              "rarityId": "uuid", "languageId": "uuid", "releaseYear": 2026,
              "frontImageUrl": "https://…/requests/<user>/x.webp", "backImageUrl": null } }
  ```

- **Sucesso:** `201` — a solicitação no formato de `GET /me/catalog-requests`.

  ```json
  { "data": { "id": "uuid", "code": "#SOL-1A2B", "type": "CARD", "status": "PENDING",
              "name": "Lionel Messi - Golden Ball", "number": "GB-10", "imageUrl": "https://…",
              "album": "Copa do Mundo 2026", "category": "Copa do Mundo", "createdAt": "2026-12-01T12:00:00.000Z" } }
  ```

- **Erros:**

  | Status | `error` | Quando | Requisito |
  |---|---|---|---|
  | 400 | `VALIDATION_ERROR` | obrigatório ausente (nome, número, álbum, franquia sem álbum que a defina, raridade, idioma, frente), tipo errado ou URL inválida; um `details` por campo | R4, R6, R10 |
  | 401 | `UNAUTHORIZED` | sem token | R1 |
  | 403 | `FORBIDDEN` | papel `ADMIN` | R1 |
  | 422 | `INVALID_REFERENCE` | álbum inexistente, excluído ou inativo; franquia, raridade ou idioma inexistente ou excluído | R5 |

### `GET /api/v1/me/catalog-requests` — R8, R14

- **Acesso:** o mesmo. **Entrada:** `?page=1&pageSize=3` (paginação offset do ADR-011).
- **Sucesso:** `200` — itens no formato acima (`name` = nome da carta ou título do álbum; `number` só na carta;
  `imageUrl` = frente da carta ou capa do álbum; `album` e `category` = nomes), do mais novo ao mais antigo.

  ```json
  { "data": [{ "id": "uuid", "code": "#SOL-1A2B", "type": "CARD", "status": "APPROVED", "name": "…", "number": "07",
               "imageUrl": null, "album": "Copa do Mundo 2026", "category": "Futebol", "createdAt": "…" }],
    "meta": { "page": 1, "pageSize": 3, "total": 5, "totalPages": 2 } }
  ```

### `POST /api/v1/uploads` (ADR-050) — R6

- **Muda:** `authorize('ADMIN', 'SELLER', 'CUSTOMER')`; pasta nova `requests` (`requests/<id do usuário>/`), aceita para
  `CUSTOMER` e `SELLER`, sem tamanho mínimo; as outras pastas continuam como estão (`403 UPLOAD_FOLDER_FORBIDDEN`). Erros
  já existentes: `400 INVALID_IMAGE_TYPE` e `413` acima de 4 MB.

## Backend — `apps/cromocard-backend`

Domínio `src/domains/catalog/requests/` (CCD064 e CCD103), num módulo novo do lado do cliente.

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `customer-catalog-requests.validator.ts` | `createCatalogRequestSchema` (união por `type`, só `CARD` nesta story), com os limites do `catalog.validator.ts`; `listMyCatalogRequestsQuerySchema` | R4, R6, R10 |
| `customer-catalog-requests.errors.ts` | `InvalidReferenceError` (`422 INVALID_REFERENCE`) | R5 |
| `customer-catalog-requests.repository.ts` | álbuns ativos com editora e franquia; álbum ativo por id; conferência de franquia, raridade e idioma; `create`; página das solicitações do cliente | R5, R7, R12, R14 |
| `customer-catalog-requests.view.ts` | monta o item de "Minhas solicitações" (`codeOf`, `itemNameOf` e `referenceIdsOf` da CCD064) | R8, R14 |
| `customer-catalog-requests.service.ts` + `.spec.ts` | opções (com `CategoryRootsReader`, `DefaultCategoriesService` e as raridades/idiomas do `catalogService`), criar (referências, franquia do álbum, `PENDING`) e listar as do cliente (nomes pelo `findReferenceNames` da CCD064) | R5–R8, R10, R12, R14 |
| `customer-catalog-requests.controller.ts` · `.routes.ts` · `.swagger.ts` · `.module.ts` | `customerCatalogRequestsModule` (`/catalog-requests`: `GET /options`, `POST /`) e `myCatalogRequestsModule` (`/me/catalog-requests`: `GET /`) | R1 |
| `src/routes.ts` | registra os dois módulos | R1 |
| `src/domains/uploads/uploads.validator.ts` · `.service.ts` · `.routes.ts` · `.swagger.ts` | pasta `requests` por usuário, papéis por pasta e `CUSTOMER` no `authorize` | R6 |

## Frontend — `apps/cromocard-frontend`

Feature `src/features/catalog/requests/` (CCD064 e CCD103), rota do cliente no `CustomerLayout` (`RequireAuth`).

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `customer-requests.types.ts` · `.api.ts` · `.queries.ts` · `.labels.ts` · `.format.ts` | contrato, `useRequestOptions`, `useMyCatalogRequests`, `useCreateCatalogRequest`, `useUploadRequestImage` (pasta `requests`), textos da página, dos erros "Informe o <campo>." (L10), da confirmação e dos status ("Em análise", "Aprovado", "Recusado") | R4–R8, R10, R14 |
| `card-request.schemas.ts` | Zod espelhando o validator (obrigatórios, `albumId` = id ou "avulsa", ano opcional) | R4, R10 |
| `hooks/useCardRequestForm.ts` | React Hook Form + Zod; escolher o álbum preenche e trava a franquia raiz (R12); envio com a franquia | R4, R10, R12 |
| `components/RequestPhotoField/` | foto com prévia, "Pronto para conferência", "Alterar Foto", arrastar e soltar, "Procurar Arquivo", recusa de tipo e de 4 MB antes do envio e mensagem da API (`400`/`413`) | R6 |
| `components/FranchisePicker/` | franquias em botões (radiogroup), travadas pelo álbum | R12 |
| `components/CardRequestForm/` | seções "01 Identificação Básica da Carta" e "02 Fotos e Comprovante Visual", com os rótulos e as ajudas do Figma (L9), erros por campo e "Enviar solicitação" — frame `1160-24389` | R4–R6, R10, R11 |
| `components/RequestPreview/` | "Prévia no catálogo", sem preço, atualizada ao digitar (L5, L14) | R13 |
| `components/MyRequestsPanel/` | "Minhas solicitações" com as 3 últimas, o status e "Ver todas" (L19) | R14 |
| `components/RequestPageHeader/` | caminho, "Minhas Solicitações Anteriores (<n>)", "Voltar aos álbuns", título e texto de apoio | R3, R14 |
| `components/RequestSentDialog/` | "Solicitação enviada" sobre o formulário desfocado, com o resumo (L15, L16), "Solicitar Outra Carta", "Acompanhar Solicitações (<n>)" e "Ficou com dúvida? Central de ajuda" — frame `1160-24932` | R8, R9, R11 |
| `pages/CardRequestPage/` | junta tudo, carregando/erro das opções e a troca entre formulário e confirmação | R3, R8, R9, R11 |
| `requests.routes.ts` · `catalog.routes.ts` | `paths.cardRequest` em `catalogCustomerRoutes`; `/solicitacoes` (L18) e `/albuns/solicitar` (L17) em construção | R1, R3, R14 |
| `src/routes/paths.ts` · `src/features/collection/collection.routes.ts` | `myCatalogRequests: '/solicitacoes'` e `albumRequest: '/albuns/solicitar'`; sai só a linha em construção de `cardRequest` (outros agentes mexem nesses arquivos) | R1, R3 |
| `AddCardModal` (CCD021) · `CatalogCardsTab` (CCD024) | sem mudança de código: os testes de CA7 e CA14 confirmam o link | R2 |

- **Estados:** carregando e erro das opções com `LoadingState` e `ErrorState`; envio com o botão desabilitado; erro da API
  com `FormError`.
- **Componentes reaproveitados:** `TextField`, `Select`, `FormField`, `FormError`, `Button`, `ButtonLink`, `Badge`,
  `Icon`, `OverlayDialog` (ou o mesmo padrão de sobreposição) e `catalogApi.uploadImage`.

## Testes

| Critério | O que o teste verifica | Onde |
|---|---|---|
| CA1 | completo: `201`, `CARD` `PENDING` com `requester_id`, e o admin consegue aprovar pela rota da CCD064; tela "Solicitação enviada" e "Em análise" | `customer-catalog-requests.service.spec.ts` · `tests/integration/customer-catalog-requests.spec.ts` · `CardRequestPage.spec.tsx` |
| CA2 | sem a frente: campo pendente, dados mantidos, nada gravado; API `400` | `CardRequestForm.spec.tsx` · integração |
| CA3 | sem um obrigatório: "Informe o <campo>." e `400 VALIDATION_ERROR` | `card-request.schemas.spec.ts` · `CardRequestForm.spec.tsx` · integração |
| CA4 | sem o verso: gravada | service · integração |
| CA5 | PDF ou maior que 4 MB: tela recusa, API `400`/`413` | `RequestPhotoField.spec.tsx` · `tests/integration/uploads.spec.ts` (cliente) |
| CA6 | "Solicitar Outra Carta" mostra o formulário vazio | `CardRequestPage.spec.tsx` |
| CA7 | o link do modal abre a página | `AddCardModal.spec.tsx` |
| CA8 | sem token `401`; `ADMIN` `403` | integração |
| CA9–CA11 | print em 1280 px igual aos frames `1160-28449`, `1160-24389` e `1160-24932`; sem quebra em 320/360/768/1024/1366/1920 px | navegador (ADR-060, item 5) |
| CA12 | álbum com franquia trava a franquia raiz; avulsa escolhe; a API grava a franquia do álbum | `useCardRequestForm`/`CardRequestForm.spec.tsx` · service · integração |
| CA13 | foto de 5 MB: `413` e aviso do limite de 4 MB | `RequestPhotoField.spec.tsx` · `uploads.spec.ts` |
| CA14 | busca sem resultado mostra o link para o formulário | `CatalogCardsTab.spec.tsx` |

## Decisões técnicas

- A falta de obrigatório responde `400 VALIDATION_ERROR` (CA3), pelo Zod; a franquia, que depende do álbum, é conferida
  na service com a mesma resposta.
- A franquia gravada é a do álbum (ADR-064, item 2), mesmo que o cliente mande a raiz que a tela mostra: assim toda
  solicitação aceita pode ser aprovada pela CCD064, que exige a franquia exata do álbum.
- As opções vêm de um endpoint só, no módulo do cliente, com todos os álbuns ativos (o `GET /albums` público pagina até
  100) e a franquia raiz de cada um.
- `GET /me/catalog-requests` segue o padrão `/me/<recurso>` (`/me/listings`, `/me/addresses`) e serve à CCD010.
- As fotos do cliente vão para a pasta `requests` (ADR-087, item 4, Proposto).
