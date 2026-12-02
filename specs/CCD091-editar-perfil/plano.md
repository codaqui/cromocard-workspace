# Plano — CCD091 Editar Perfil (do vendedor)

- **Spec:** [spec.md](spec.md), Aprovada em 01/12/2026 (decisões L1–L8)
- **Repositórios:** backend · frontend (lidos do `develop` dos dois apps, em 01/12/2026)
- **Data:** 2026-11-22, revisto em 2026-12-01 · **Autor:** Daniel Andrade; revisão Felipe Consulim

## Solução

"Editar perfil da loja", no cabeçalho da Visão geral do vendedor (L5), abre o modal do frame `675-4627`. Ele carrega
`GET /api/v1/me/seller-profile` e salva com `PATCH /api/v1/me/seller-profile`: nome da loja em
`seller_verifications.trade_name`, bio em `profiles.bio` e logo em `profiles.avatar_url`, enviado antes pelo
`POST /api/v1/uploads` na pasta `avatars` (L2). O endereço da loja (`cromocard.com.br/u/<username>`) só aparece (L8).
Salvo, o modal fecha e mostra "Perfil da loja atualizado" (L6). Dados pessoais, e-mail, CPF e nome de usuário ficam na
CCD048 (L1); a conta de recebimento, na CCD108 (L3).

## Dependências

- **CCD108 / CCD092 (Implementadas):** a `SellerOverviewPage` onde entra o botão, ao lado de "Ver Loja Pública".
- **CCD048:** dona dos dados pessoais. A tabela `profiles` já existe no `develop` (`bio`, `avatar_url`): esta story não cria
  migration.
- **CCD094 (Implementada):** `seller_verifications` com `trade_name` (varchar 160). Nem todo `SELLER` tem essa linha (no seed,
  5 vendedores e 4 credenciamentos): ver **Decisões técnicas**.
- **CCD084:** o `POST /api/v1/uploads` já aceita `SELLER` na pasta `listings`; aqui entra a pasta `avatars`.

## Dados

| Tabela | Já no `schema.prisma`? | Migration | Observação |
|---|---|---|---|
| `profiles` | sim | — | `bio` (até 300, L7) e `avatar_url`; upsert, porque o usuário pode ainda não ter perfil |
| `seller_verifications` | sim | — | `trade_name` (até 160, L7); só atualiza a linha que já existe |
| `users` | sim | — | `username` só leitura (L8); `name` é o nome mostrado quando não há credenciamento |

Banner, especialidades, WhatsApp e o selo de recebimento saem do frame (L2–L4). Nenhuma coluna nova.

## Contrato da API

Convenções do ADR-011: `/api/v1`, `{ data }`, JSON camelCase, erros `{ error, message, details? }`. As duas rotas usam
`authenticate` + `authorize('SELLER')`, com `401 UNAUTHORIZED` e `403 FORBIDDEN` (R1); o vendedor só lê e grava o próprio
perfil, pelo id do token.

### `GET /api/v1/me/seller-profile` — R2

- **Sucesso:** `200`

  ```json
  { "data": { "storeName": "Rodrigo Slabs", "storeNameEditable": true, "username": "rodrigo_slabs",
    "bio": "Colecionador desde 2008…", "avatarUrl": "https://…" } }
  ```

  Sem credenciamento: `storeName` = `users.name` e `storeNameEditable: false`.

### `PATCH /api/v1/me/seller-profile` — R2, R3, R5, R7

- **Entrada:** `{ "storeName"?: "string 1–160, sem espaços nas pontas", "bio"?: "string até 300 ou null", "avatarUrl"?: "url do storage ou null" }`
- **Sucesso:** `200`, o mesmo corpo do `GET`.
- **Erros:**

  | Status | `error` | Quando | Requisito |
  |---|---|---|---|
  | 400 | `VALIDATION_ERROR` | nome vazio ou acima de 160, bio acima de 300, URL fora do storage (L7) | R7, R5 |
  | 422 | `STORE_NAME_NOT_EDITABLE` | `storeName` enviado por vendedor sem credenciamento | R3 |

### `POST /api/v1/uploads` (existente) — R5

- Nova pasta `avatars`, liberada para `SELLER` e com escopo do dono, como `listings`; PNG, JPG ou WEBP até 4 MB, como já
  está no `uploads.validator.ts`.

## Backend — `apps/cromocard-backend`

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `database/seeds/` | bio e logo no perfil de um vendedor credenciado do seed | R2 |
| `src/domains/users/seller-profile.{validator,errors,repository,service}.ts` + `.service.spec.ts` | leitura; gravação numa transação de `profiles` (upsert) e `seller_verifications` (update) | R2, R3, R5, R7 |
| `src/domains/users/seller-profile.{controller,routes,swagger,module}.ts` (`basePath: '/me/seller-profile'`) | rotas, Swagger e composição | R1 |
| `src/domains/uploads/uploads.validator.ts` | pasta `avatars` em `UPLOAD_FOLDERS`, `SELLER_UPLOAD_FOLDERS` e `OWNER_SCOPED_FOLDERS` | R5 |
| `src/routes.ts` | registra o módulo | R1 |
| `tests/integration/users/seller-profile.spec.ts` | CAs com o banco | R1–R7 |

## Frontend — `apps/cromocard-frontend`

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `src/features/marketplace/seller-profile/seller-profile.{types,schemas,api,queries,labels}.ts` | perfil da loja, schema Zod espelhando o validator (L7), textos e "Perfil da loja atualizado" (L6) | R2, R3, R7 |
| `components/EditSellerProfileModal/` | modal do frame `675-4627`: "Editar Perfil do Vendedor", "Atualize as informações da sua loja pública.", "Nome da loja" (só leitura sem credenciamento) com "Endereço da loja: cromocard.com.br/u/…", "Logo (1:1)", "Bio da loja", "Cancelar" e "Salvar Perfil" em carregamento (CA7); sem banner, especialidades, WhatsApp e selo (L2–L4) | R2, R3, R5, R6, R7 |
| `seller-account/pages/SellerOverviewPage/` | botão "Editar perfil da loja" ao lado de "Ver Loja Pública" (L5) e o toast de sucesso | R2 |

- **Componentes reaproveitados:** `Modal`, `TextField`, `Textarea`, `FileUpload`, `FormField`, `FormError`, `Button`, `Toast`.
- O subtítulo do frame cita "dados de recebimento"; sai essa parte (L3).

## Testes

| Critério | O que o teste verifica | Onde |
|---|---|---|
| CA1 | salvar grava nome da loja, bio e logo, fecha o modal e mostra "Perfil da loja atualizado" | `seller-profile.service.spec.ts` · `tests/integration/users/seller-profile.spec.ts` · `EditSellerProfileModal.spec.tsx` |
| CA3 | PNG de 1 MB gravado em `avatars`; PDF e 5 MB recusados | integração do upload · `EditSellerProfileModal.spec.tsx` |
| CA4 | nome vazio ou acima de 160 e bio acima de 300 mostram o erro; a API responde `400` | `seller-profile.schemas.spec.ts` · integração |
| CA5 | "Cancelar" fecha sem gravar | `EditSellerProfileModal.spec.tsx` |
| CA6 | `401` sem token; `403` para `CUSTOMER` e `ADMIN` | integração |
| CA7 | botão em carregamento; erro mantém os campos | `EditSellerProfileModal.spec.tsx` |
| CA8 | print em 1280 px igual ao frame `675-4627` com as diferenças decididas, sem quebra em 375/768/1024 px | validação no navegador (`/cromocard-desenvolver`, fases 6 e 7) |
| — | vendedor sem credenciamento: nome só leitura e `422` se enviar `storeName` | `seller-profile.service.spec.ts` · integração |

## Decisões técnicas

- O perfil da loja junta `profiles` e `seller_verifications` num endpoint só de `/me`, para o modal salvar tudo numa transação.
- O logo da loja é o `profiles.avatar_url` do usuário (L2): trocar aqui troca a foto do Perfil.
- **Vendedor sem credenciamento:** não há linha em `seller_verifications`, e criá-la exigiria CNPJ (único e obrigatório,
  ADR-052). Por isso o nome da loja aparece como `users.name`, só leitura, e a API recusa `storeName` com `422`. Bio e logo
  seguem editáveis.
