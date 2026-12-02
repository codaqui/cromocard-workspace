# Plano — CCD010 Solicitar Álbum

- **Spec:** [spec.md](spec.md), aprovada em 2026-12-01
- **Repositórios:** backend · frontend (lidos do `origin/develop` dos dois apps e das branches
  `feature/156-solicitar-cadastro-da-carta` da CCD023, em 01/12/2026)
- **Data:** 2026-12-01 · **Autor:** Daniel Andrade (refeito sobre o código atual; o plano de 22/11/2026 foi feito com a spec
  em Rascunho e antes da CCD064 e da CCD103 entrarem no `develop`)

## Solução

"Solicitar álbum" abre `/albuns/solicitar`, que a CCD023 deixou em construção e esta story troca pela página. A página
usa o que a CCD023 criou para a carta: as opções de `GET /catalog-requests/options` (que passam a trazer as editoras já
usadas e o código dos idiomas), as 3 últimas solicitações de `GET /me/catalog-requests`, a foto pelo `POST /uploads`
(pasta `requests`, ADR-087) e o envio em `POST /catalog-requests`, agora com `type = ALBUM`. A API grava em
`catalog_requests` uma solicitação `PENDING` com o cliente em `requester_id` e os dados nas chaves que a aprovação da
CCD064 lê (`createAlbumSchema`), e ela entra na aba de álbuns da fila do admin sem aviso (L13). A tela abre a
confirmação "Solicitação enviada" no layout da carta (L10), e "Solicitar outro álbum" volta ao formulário vazio.

## Dependências

- **CCD023** (branches `feature/156-solicitar-cadastro-da-carta`, PRs abertos) — o módulo do cliente
  `customer-catalog-requests.*` no backend, a pasta `requests` do upload e, no frontend, os componentes
  `RequestPageHeader`, `RequestSection`, `FranchisePicker`, `RequestPhotoField`, `RequestPreview`, `MyRequestsPanel`,
  `RequestHelpCard` e `RequestSentDialog`. As branches desta story saem das da CCD023, com PRs empilhados.
- **CCD064** (no `develop`) — `APPROVALS.ALBUM` lê `data` com o `createAlbumSchema` (`title`, `publisher`, `year`,
  `coverUrl`, `categoryId`).
- **CCD104** (no `develop`) — a ordem das categorias padrão, usada nas franquias (R10).
- **CCD008** (branch `feature/114-listar-album`, de outro agente) — a página "Meus álbuns" e o vazio, com os botões
  "Solicitar álbum" levando a `paths.albumRequest` (`/albuns/solicitar`, a mesma chave e o mesmo valor nas duas branches).

## Dados

| Tabela | Já no `schema.prisma`? | Migration | Observação |
|---|---|---|---|
| `catalog_requests` | sim | — | grava `type = ALBUM`, `status = PENDING`, `requester_id` e `data` (R5) |
| `categories` · `languages` · `albums` | sim | — | só leitura: franquias, idiomas (com o código) e `DISTINCT albums.publisher` (R3, R10) |

Chaves de `data` (L4): `title`, `publisher`, `year`, `categoryId`, `totalCards`, `referenceUrl`, `languageCode` e
`coverUrl` (opcional, L6). Nenhuma coluna nova: `data` é `jsonb` (ADR-051, item 3).

## Regras

- **Obrigatórios** (R4, L4): `title` (1 a 160), `publisher` (1 a 120), `year` (inteiro de 1 a 32767) e `categoryId`;
  opcionais `totalCards` (inteiro ≥ 1), `referenceUrl` (URL), `languageCode` e `coverUrl`. Falta de obrigatório →
  `400 VALIDATION_ERROR` com um `details` por campo e a mensagem "Informe o <campo>." (L11).
- **Referências** (R5): franquia ou idioma inexistente ou excluído → `422 INVALID_REFERENCE`, o mesmo erro da carta.
- **Sem bloqueio de duplicata** (L12) e **sem notificação ao admin** (L13).
- **Papel** (R1, L1): `CUSTOMER` e `SELLER`; `ADMIN` recebe `403`; sem token, `401`.

## Contrato da API

Convenções do ADR-011. Os endpoints são os da CCD023; esta story acrescenta o tipo `ALBUM` e duas listas às opções.

### `GET /api/v1/catalog-requests/options` — R3, R10 (muda)

- Acrescenta `publishers` (editoras distintas dos álbuns não excluídos, em ordem alfabética) e o `code` dos idiomas:

  ```json
  { "data": { "albums": [ … ], "categories": [ … ], "rarities": [ … ],
              "languages": [{ "id": "uuid", "name": "Português (Brasil)", "code": "pt-BR" }],
              "publishers": ["Copag", "Konami", "Panini"] } }
  ```

### `POST /api/v1/catalog-requests` — R1, R3–R6, R11 (muda)

- **Entrada** com `type = ALBUM`:

  ```json
  { "type": "ALBUM",
    "data": { "title": "Panini Brasileirão 2026", "publisher": "Panini", "year": 2026, "categoryId": "uuid",
              "totalCards": 520, "referenceUrl": "https://…", "languageCode": "pt-BR",
              "coverUrl": "https://…/requests/<user>/capa.webp" } }
  ```

- **Sucesso:** `201`, no formato de `GET /me/catalog-requests` (`name` = título, `imageUrl` = capa, `category` = nome da
  franquia, `number` e `album` nulos).
- **Erros:** `400 VALIDATION_ERROR` (R4), `401`/`403` (R1), `422 INVALID_REFERENCE` (franquia ou idioma, R5).

### `GET /api/v1/me/catalog-requests` — R13

- Sem mudança (CCD023): já lista as solicitações de álbum do cliente.

## Backend — `apps/cromocard-backend`

Domínio `src/domains/catalog/requests/`, módulo do cliente da CCD023.

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `customer-catalog-requests.validator.ts` | `albumRequestDataSchema` e o tipo `ALBUM` na união do `createCatalogRequestSchema` | R3, R4, R11 |
| `customer-catalog-requests.repository.ts` | editoras distintas, idiomas com o código, conferência de franquia e de idioma pelo código | R3, R5, R10 |
| `customer-catalog-requests.service.ts` + `.spec.ts` | `publishers` e `languages` com código nas opções; criar o álbum (Strategy por tipo, como o `APPROVALS` da CCD064) | R3–R6, R10 |
| `customer-catalog-requests.swagger.ts` | o corpo `ALBUM` e as opções novas | R1 |
| `tests/integration/customer-catalog-requests.spec.ts` | álbum `201`, aparece na fila `GET /admin/catalog-requests?type=ALBUM` e o admin aprova; `400`, `401`, `403`, `422` | CA1–CA4 |

## Frontend — `apps/cromocard-frontend`

Feature `src/features/catalog/requests/`, com os componentes da CCD023.

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `customer-requests.types.ts` · `.api.ts` · `.labels.ts` | `publishers`, `code` dos idiomas, `CreateAlbumRequestInput` e os textos da página e da confirmação do álbum | R3, R7, R10 |
| `album-request.schemas.ts` · `album-request.summary.ts` | Zod com "Informe o <campo>." (nome, editora, ano e franquia); prévia e resumo da confirmação | R3, R4, R7, R12 |
| `hooks/useAlbumRequestForm.ts` | React Hook Form + Zod, franquia e capa | R3, R4 |
| `components/AlbumRequestForm/` | "Nome do álbum", "Total de cartas", "Ano de lançamento", "Editora ou fabricante" (com as sugestões), franquias, "Link de referência (opcional)", "Idioma do álbum" e "02 Foto da capa (opcional)" — frame `1160-29609` | R3, R4, R9–R11 |
| `components/RequestSentDialog/` (CCD023) | o texto de "Acompanhar" vira propriedade, para o álbum mostrar "Acompanhar solicitações (n)" | R7 |
| `pages/AlbumRequestPage/` | caminho "Início › Álbuns › Solicitar Cadastro › Novo Álbum", prévia, minhas solicitações, envio, erro da API e confirmação — frames `1160-29609` e `1160-24932` | R2, R7–R9, R12, R13 |
| `requests.routes.ts` | `paths.albumRequest` passa da rota em construção para a página | R2 |
| "Meus álbuns" (CCD008) | sem mudança aqui: os botões "Solicitar álbum" da CCD008 já usam `paths.albumRequest` | R2 |

## Testes

| Critério | O que o teste verifica | Onde |
|---|---|---|
| CA1 | `201`, `ALBUM` `PENDING` com `data`, na fila do admin e aprovável; tela "Solicitação enviada" | service · `tests/integration/customer-catalog-requests.spec.ts` · `AlbumRequestPage.spec.tsx` |
| CA2 | sem os opcionais, gravada | service · integração · `album-request.schemas.spec.ts` |
| CA3 | sem o título: nada gravado, aviso no campo, `400 VALIDATION_ERROR` | `album-request.schemas.spec.ts` · `AlbumRequestForm.spec.tsx` · integração |
| CA4 | sem token `401` | integração |
| CA5 | API fora do ar: a mensagem de erro aparece | `AlbumRequestPage.spec.tsx` |
| CA6 | print em 1280 px igual ao frame `1160-29609`; sem quebra em 320/360/768/1024/1366/1920 px | navegador |
| CA7, CA8 | os botões de "Meus álbuns" (CCD008) | navegador, depois do merge da CCD008 |
| CA9 | sem a editora: "Informe a editora." e o que foi digitado continua | `AlbumRequestForm.spec.tsx` |
| CA10 | capa de 5 MB: `413` e o aviso de 4 MB | `RequestPhotoField.spec.tsx` (CCD023) · `uploads.spec.ts` |
| CA11 | as 3 mais recentes com o status | `MyRequestsPanel.spec.tsx` (CCD023) · `AlbumRequestPage.spec.tsx` |

## Decisões técnicas

- A solicitação de álbum usa os mesmos endpoints da carta (CCD023), com o tipo no corpo: uma regra por tipo na service,
  como o `APPROVALS` da CCD064.
- `data` usa os nomes do `createAlbumSchema`: a aprovação cria o álbum sem tradução de chaves. `totalCards`,
  `referenceUrl` e `languageCode` ficam em `data` só para o admin conferir.
- O idioma vai pelo código (`languageCode`, L4); a API confere que ele existe em `languages`.
