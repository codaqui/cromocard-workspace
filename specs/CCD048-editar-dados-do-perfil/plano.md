# Plano — CCD048 Editar Dados do Perfil

- **Spec:** [spec.md](spec.md), `Aprovada` em 30/11/2026 (Felipe Consulim)
- **Repositórios:** backend · frontend
- **Data:** 2026-11-22 · **Autor:** Daniel Andrade · **Refeito:** 2026-11-30, Gabriel Nascimento (spec aprovada, R19–R23)
- **Código lido:** `origin/develop` dos dois apps (backend `6cb6ec1`, frontend `eaa43f5`). Já existem:
  - backend: `GET/PATCH/DELETE /users/me` (o `PATCH` só aceita `name`, para qualquer papel), a tabela `profiles` e o seed
    da Ana (T1), o `UsernameTakenError` com o `USERS_UNIQUE_INDEXES`, o `usernameSchema` e o `phoneSchema` em
    `users.validator.ts`, o `UploadsService` com o `StorageProvider` e o `detectImageType`, e o domínio
    `src/domains/users/addresses/` da CCD072 com `GET` e `POST /api/v1/me/addresses` (o primeiro endereço já nasce
    principal); a pasta `src/providers/zip-code/` está vazia, reservada para o provider do ADR-009;
  - frontend: a `ProfilePage` (`ProfileDetails`, `EditNameForm`, `DeleteAccountSection`) nas rotas do `RequireAuth`, o
    `useMe` usado pelo `SiteShell`, o tipo `UserAddress` em `users.types.ts` e, no checkout, o `checkout.api.ts` com
    `POST /me/addresses` e o `AddressFormModal` (outro frame, da CCD072).

## Solução

A página "Perfil" (`/profile`) é refeita no frame `1160-37708`: cartão do usuário, "Informações pessoais" editáveis com
"Descartar" e "Salvar alterações" e "Endereços de entrega". O `PATCH /users/me` passa a aceitar nome, @, celular e bio e
devolve o perfil; a foto tem rotas próprias (`POST` e `DELETE /users/me/avatar`) que reaproveitam o `UploadsService`. Os
endereços ampliam o `/me/addresses` da CCD072 com editar, tornar principal e remover. O "Buscar CEP" usa um
`ZipCodeProvider` novo (ViaCEP, com o BrasilAPI de reserva, ADR-009) por `GET /zip-codes/:zipCode`.

## Dependências

- **CCD004:** login e `authenticate`. **CCD003:** as regras do @ e do celular, já no `users.validator.ts`.
- **CCD072:** o `GET` e o `POST /me/addresses` e a regra do endereço usado em pedido (L16), que esta story amplia.
- **ADR-050:** upload PNG, JPG ou WEBP até 4 MB pelo `StorageProvider`. **ADR-009:** o `ZipCodeProvider`.
- A seção "Conquistas" é da CCD049 e "Acessibilidade" da CCD038; esta story deixa o espaço delas na página.

## Dados

| Tabela | Já no `schema.prisma`? | Migration | Observação | Requisitos |
|---|---|---|---|---|
| `profiles` | sim (T1) | — | `bio` (300 na validação) e `avatar_url`; a linha é criada no primeiro `PATCH` ou upload (`upsert` por `user_id`) | R3, R4, R9, R19 |
| `users` | sim | — | `name`, `username`, `phone` editáveis; `email`, `email_verified`, `role`, `created_at` só leitura | R3, R4, R6, R18, R23 |
| `addresses` | sim | — | sem coluna nova: `label` é a identificação livre (L7) | R11–R16, R21, R22 |
| `orders` | sim | — | só leitura: `shipping_address_id` diz se o endereço já foi usado (R22) | R22 |

Seed (L14, L15, T1 já na `develop`, backend #46 e #50):
- Ana (`ana@cromocard.dev`), a conta dos CAs: perfil em `data/users.json` com bio, cidade e foto (a foto só no banco
  local, como o banner e o logo); endereços em `data/marketplace.json`: "Casa" (principal, já usado em pedidos, CA23) e
  "Studio Campinas" (secundário, "Sala 12", sem pedido, CA8);
- Elisa (`elisa.raras`, o @ do CA3) e Gabriela (portfólio `PRIVATE`) só como exemplo, sem CA (L15);
- Bruno sem @ e com o endereço "Casa" (CA12, CA25).

## Regras

- **Papéis (R1):** o `GET /users/me` continua aberto a qualquer usuário logado, porque o `SiteShell` e a sessão o usam;
  as rotas que esta story cria ou amplia (`PATCH /users/me`, foto, endereços e CEP) exigem `CUSTOMER` ou `SELLER` e
  respondem `403` ao `ADMIN`.
- **Validação (R4, R5, R18, R23):** `name` 2–120; `username` pelo `usernameSchema`, sem aceitar `null` nem vazio (o @
  definido não fica em branco); `phone` pelo `phoneSchema` ou `null`; `bio` até 300 ou `null`. @ repetido, também de
  conta excluída (o índice único vale para todas as linhas): `409 USERNAME_TAKEN` com o campo `username` (R6).
- **Foto (R9, R10, R19):** pasta `avatars/<userId>` no storage público; tipo pelo conteúdo (`detectImageType`), até 4 MB
  pelo `parseSingleFile`. Remover grava `avatar_url = null`. O arquivo antigo fica no storage.
- **Principal único (R14, R21):** criar com `isPrimary = true` e `make-primary` tiram o `is_primary` dos outros na mesma
  transação; o primeiro endereço nasce principal (já na CCD072). O `PATCH` não aceita `isPrimary = false`: o principal
  só muda escolhendo outro.
- **Editar endereço usado (R22, L16):** se algum `orders.shipping_address_id` aponta para o endereço, a edição cria um
  endereço novo com os dados alterados e o mesmo `is_primary` e preenche `deleted_at` no original, na mesma transação;
  sem pedido, atualiza o registro. A resposta traz o endereço que ficou na lista (o `id` pode mudar).
- **Remover (R15, R16):** soft delete (`deleted_at`). O principal responde `422 PRIMARY_ADDRESS_REQUIRED`; como o
  primeiro endereço é sempre o principal, o endereço único nunca é removido.
- **Dono (R1):** endereço de outra conta ou excluído responde `404 ADDRESS_NOT_FOUND` (o erro já existe).
- **CEP (R20):** `ZipCodeProvider.lookup(cep)` consulta o ViaCEP e, se ele falhar, o BrasilAPI (ADR-009). CEP sem
  resultado nos dois: `404 ZIP_CODE_NOT_FOUND`. Os dois fora do ar ou com timeout: `503 ZIP_CODE_UNAVAILABLE`. O
  cadastro do endereço não depende da busca.

## Contrato da API

Convenções do ADR-011. O perfil fica em `/users/me` (já existe), os endereços em `/me/addresses` (CCD072) e o CEP num
recurso próprio, `/zip-codes`.

```ts
MyProfile = { id, name, email, role, status, suspendedUntil, emailVerified, createdAt, username, phone, lastLoginAt,
  profile: { bio: string | null, avatarUrl: string | null } }
Address = { id, label, zipCode, street, number, complement, neighborhood, city, state, isPrimary }
ZipCodeLookup = { zipCode, street, neighborhood, city, state }
```

### `GET /api/v1/users/me` (já existe) — R3, R4

- **Acesso:** `authenticate` (qualquer papel; a sessão e o `SiteShell` usam)
- **Sucesso:** `200` `{ "data": MyProfile }` (ganha `profile`)
- **Erros:** `401`.

### `PATCH /api/v1/users/me` (já existe) — R1, R4–R7, R18, R23

- **Acesso:** `authenticate` + `authorize('CUSTOMER', 'SELLER')`
- **Entrada:** `{ "name": "Ana Colecionadora", "username": "ana.tcg", "phone": "(11) 91234-5678", "bio": "até 300" }` (todos opcionais; `phone` e `bio` aceitam `null`)
- **Sucesso:** `200` `{ "data": MyProfile }`
- **Erros:**

  | Status | `error` | Quando | Requisito |
  |---|---|---|---|
  | 400 | `VALIDATION_ERROR` | `name` vazio, `username` fora da regra, vazio ou `null`, celular inválido, `bio` > 300 (`details` por campo) | R5, R18, R23 |
  | 401 | `UNAUTHORIZED` | sem token | R1 |
  | 403 | `FORBIDDEN` | `ADMIN` | R1 |
  | 409 | `USERNAME_TAKEN` | @ usado por outra conta, também excluída | R6 |

### `POST /api/v1/users/me/avatar` — R9, R10

- **Acesso:** `authenticate` + `authorize('CUSTOMER', 'SELLER')`
- **Entrada:** `multipart/form-data` com `file`
- **Sucesso:** `200` `{ "data": MyProfile }`
- **Erros:** `400 VALIDATION_ERROR` com `details.file` (sem arquivo, GIF e outros tipos), `413 FILE_TOO_LARGE` (> 4 MB), `401`, `403` — R1, R10.

### `DELETE /api/v1/users/me/avatar` — R19

- **Acesso:** `authenticate` + `authorize('CUSTOMER', 'SELLER')`
- **Sucesso:** `200` `{ "data": MyProfile }` (com `profile.avatarUrl = null`)
- **Erros:** `401`, `403` — R1.

### `GET /api/v1/me/addresses` (já existe, CCD072) — R1, R11

- **Acesso:** `authenticate` + `authorize('CUSTOMER', 'SELLER')` (já assim)
- **Sucesso:** `200` `{ "data": Address[] }` (o principal primeiro, depois pela criação)
- **Erros:** `401`, `403`.

### `POST /api/v1/me/addresses` (já existe, CCD072) — R12, R14, R21

- **Acesso:** `authenticate` + `authorize('CUSTOMER', 'SELLER')`
- **Entrada:** `{ "label", "zipCode", "street", "number", "complement?", "neighborhood", "city", "state", "isPrimary?" }` (ganha `isPrimary`)
- **Sucesso:** `201` `{ "data": Address }`
- **Erros:** `400 VALIDATION_ERROR` (obrigatórias do DBML, `zipCode` `00000-000`, `state` UF de 2 letras, `label` até 60), `401`, `403` — R12.

### `PATCH /api/v1/me/addresses/:id` — R1, R13, R14, R22

- **Acesso:** `authenticate` + `authorize('CUSTOMER', 'SELLER')`
- **Entrada:** os mesmos campos, todos opcionais; `isPrimary` só aceita `true`
- **Sucesso:** `200` `{ "data": Address }` (o endereço que ficou na lista: o novo, quando o original já estava em pedido)
- **Erros:** `400 VALIDATION_ERROR`, `401`, `403`, `404 ADDRESS_NOT_FOUND` (de outra conta ou excluído) — R1, R13.

### `POST /api/v1/me/addresses/:id/make-primary` — R14

- **Acesso:** `authenticate` + `authorize('CUSTOMER', 'SELLER')`
- **Sucesso:** `200` `{ "data": Address[] }` (a lista atualizada)
- **Erros:** `401`, `403`, `404 ADDRESS_NOT_FOUND`.

### `DELETE /api/v1/me/addresses/:id` — R15, R16

- **Acesso:** `authenticate` + `authorize('CUSTOMER', 'SELLER')`
- **Sucesso:** `204`
- **Erros:** `401`, `403`, `404 ADDRESS_NOT_FOUND`, `422 PRIMARY_ADDRESS_REQUIRED` (é o principal) — R16.

### `GET /api/v1/zip-codes/:zipCode` — R20

- **Acesso:** `authenticate` + `authorize('CUSTOMER', 'SELLER')`
- **Entrada:** `zipCode` no caminho, `00000-000` ou 8 dígitos
- **Sucesso:** `200` `{ "data": ZipCodeLookup }`
- **Erros:** `400 VALIDATION_ERROR` (formato), `401`, `403`, `404 ZIP_CODE_NOT_FOUND`, `503 ZIP_CODE_UNAVAILABLE` — R20.

## Backend — `apps/cromocard-backend`

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `src/domains/users/profile/profile.validator.ts` + `.spec.ts` | `updateMeSchema` (`name`, `username` sem `null` nem vazio, `phone` e `bio` com `null`, `bio` até 300), reaproveitando o `usernameSchema` e o `phoneSchema` exportados do `users.validator.ts` | R4, R5, R18, R23 |
| `profile/profile.repository.ts` · `profile.service.ts` + `profile.service.spec.ts` | `findMe` com `profile`; `updateMe` (`users` e `upsert` de `profiles` na mesma transação, `409 USERNAME_TAKEN`); `uploadAvatar` e `removeAvatar`. Subpasta própria, como a `addresses/`: o `UsersService` e o `UsersController` já estão no limite de tamanho e de parâmetros | R3–R7, R9, R18, R19, R23 |
| `profile/profile.controller.ts` · `profile.swagger.ts` · `users.routes.ts` · `users.module.ts` | as rotas de `/me` continuam no `users.routes.ts`, antes do `/:id` do admin, ligadas ao `ProfileController`: `GET /me`; `PATCH /me` com `authorize('CUSTOMER', 'SELLER')`; `POST /me/avatar` com o `parseSingleFile`; `DELETE /me/avatar`. Saem o `getMe`/`updateMe` do `UsersController`, o `UsersService.update` e o `updateUserSchema`, que ficam sem uso | R1, R4, R9, R10, R19 |
| `src/domains/users/users.select.ts` | o `userProfileSelect`, que o `users.repository.ts` e o `profile.repository.ts` usam (o lint barra importar um `.repository` de outra pasta) | R3, R4 |
| `src/domains/uploads/uploads.service.ts` · `uploads.validator.ts` + `uploads.service.spec.ts` | `uploadAvatar(userId, content)` na pasta `avatars/<userId>`, sem abrir a rota genérica de upload | R9, R10 |
| `src/domains/users/addresses/addresses.validator.ts` | `isPrimary` no create; `updateAddressSchema` (parcial, `isPrimary` só `true`); `addressIdParamSchema` | R12, R13, R14 |
| `addresses.errors.ts` | `PrimaryAddressRequiredError` (`422`) | R16 |
| `addresses.repository.ts` | `update`, `replace` (cria o novo e faz soft delete do original), `setPrimary`, `softDelete`, `isUsedByOrder`, com transação | R13–R16, R22 |
| `addresses.service.ts` + `addresses.service.spec.ts` | `create` com `isPrimary`; `update` (substitui quando usado em pedido); `makePrimary`; `remove` com o `422` do principal | R13–R16, R21, R22 |
| `addresses.controller.ts` · `addresses.routes.ts` · `addresses.swagger.ts` | `PATCH /addresses/:id`, `POST /addresses/:id/make-primary`, `DELETE /addresses/:id` | R1, R13–R16 |
| `src/providers/zip-code/zip-code.provider.ts` · `viacep.zip-code-provider.ts` · `brasilapi.zip-code-provider.ts` · `fallback.zip-code-provider.ts` · `fake.zip-code-provider.ts` · `zip-code.factory.ts` · `zip-code.errors.ts` + `.spec.ts` de cada | interface `lookup`, os dois serviços com timeout, o ViaCEP com o BrasilAPI de reserva, o fake dos testes e os erros `404`/`503` | R20 |
| `src/config/env.ts` · `.env.example` | `ZIP_CODE_DRIVER` (`fake` \| `viacep`, padrão `viacep`; `fake` só no `.env.test`; `viacep` obrigatório em homolog e produção) (L25) | R20 |
| `src/domains/zip-codes/zip-codes.{validator,controller,routes,swagger,module}.ts` · `src/routes.ts` | `GET /zip-codes/:zipCode` e o registro do módulo | R20 |
| `tests/integration/users-profile.spec.ts` · `marketplace/addresses.spec.ts` (ampliado) · `zip-codes.spec.ts` | perfil, foto, endereços e CEP com Supertest | R1, R4–R7, R9–R16, R18–R23 |

## Frontend — `apps/cromocard-frontend`

Na feature `src/features/users/` (o modelo).

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `users.types.ts` · `users.schemas.ts` · `users.labels.ts` | `MyProfile`, `Address` (o `UserAddress` com `isPrimary`), `ZipCodeLookup`; schemas do perfil e do endereço (React Hook Form + Zod, ADR-042); textos da tela e o papel do "STATUS" | R3–R5, R12, R18, R23 |
| `users.api.ts` · `users.queries.ts` | `updateMe` ampliado, `uploadAvatar`, `removeAvatar`, `listAddresses`, `createAddress`, `updateAddress`, `makePrimary`, `removeAddress`, `lookupZipCode` | R7, R9, R11–R15, R19, R20 |
| `components/ProfileCard/` | foto ou iniciais, nome, @ e link (escondidos sem @), "Alterar Foto", "Recomendado 500x500px (PNG, JPG ou WEBP até 4MB)", lixeira, "STATUS" e "MEMBRO Desde <ano>" — frame `1160-37708` | R3, R19 |
| `components/PersonalInfoForm/` (substitui `EditNameForm/`) | campos, e-mail só leitura com "Verificado", contador "<n> / 300 caracteres", erro no rótulo, `409` no @, "Descartar" e "Salvar alterações" com o aviso "Perfil atualizado" — frames `1160-37708`, `1160-38269`, `1160-38711` | R4–R8, R18, R23 |
| `components/AvatarUploadDialog/` | "Alterar Foto do Perfil", área "Clique ou arraste…", "Remover Foto Atual", "Cancelar", "Aplicar e Salvar Foto", aviso de arquivo recusado — frame `1160-39158`, sem zoom e recorte | R9, R10, R19 |
| `components/AddressList/` · `AddressCard/` | "Endereços de entrega", selos, identificação, "Brasil", editar, remover (desabilitado no principal, com o aviso), "Tornar Padrão", "+ Adicionar Novo Endereço" — frame `1160-37708` | R11, R14, R16 |
| `components/AddressFormDialog/` | "Novo endereço" e "Editar Endereço" num formulário só, com "Buscar CEP", "Definir como Endereço Principal" e "Remover este Endereço" (desabilitado no principal) — frames `1160-39672`, `1160-40220` | R12–R14, R16, R20 |
| `components/RemoveAddressDialog/` | "Remover este endereço de entrega?" com "Remover endereço" desabilitado no principal e o aviso — frame `1160-40789` | R15, R16 |
| `pages/ProfilePage/` | topo "MINHA CONTA", "Perfil" e o subtítulo; monta as seções; tira o `ProfileDetails` e o `EditNameForm` — frame `1160-37708` | R2 |
| `users.routes.ts` · `app/router.tsx` | a rota `/profile` passa para o grupo `RequireRole(['CUSTOMER', 'SELLER'])` | R1 |

- **Reaproveitados:** `TextField`, `Textarea`, `FormField`, `FormError`, `Checkbox`, `Badge`, `Button`, `Modal`,
  `ConfirmDialog`, `FileUpload`, `Toast`, `LoadingState`, `ErrorState`, `PageIntro`.
- O `AddressFormModal` do checkout fica como está: é outro frame (CCD072).

## Testes

| Critério | O que o teste verifica | Onde |
|---|---|---|
| CA1 | `bio` gravada e o aviso "Perfil atualizado" | `profile.service.spec.ts` · `users-profile.spec.ts` · `PersonalInfoForm.spec.tsx` |
| CA2 | nome vazio: `400` com `name` e o rótulo em vermelho | `users-profile.spec.ts` · `PersonalInfoForm.spec.tsx` |
| CA3 | `409 USERNAME_TAKEN` e "Este nome de usuário já está em uso" | `profile.service.spec.ts` · `users-profile.spec.ts` · `PersonalInfoForm.spec.tsx` |
| CA4 | "Descartar" volta aos valores gravados | `PersonalInfoForm.spec.tsx` |
| CA5 | JPG de 2 MB grava `avatar_url`; GIF `400` e 6 MB `413` | `uploads.service.spec.ts` · `users-profile.spec.ts` · `AvatarUploadDialog.spec.tsx` |
| CA6, CA9 | principal novo tira o do anterior; "Tornar Padrão" troca os selos | `addresses.service.spec.ts` · `addresses.spec.ts` · `AddressList.spec.tsx` |
| CA7 | sem número: nada gravado e o campo com erro | `users.schemas.spec.ts` · `AddressFormDialog.spec.tsx` · `addresses.spec.ts` |
| CA8 | editar o complemento do "Studio Campinas" atualiza o próprio registro | `addresses.service.spec.ts` · `addresses.spec.ts` · `AddressFormDialog.spec.tsx` |
| CA10 | remover o secundário preenche `deleted_at`; "Cancelar" não chama a API | `addresses.service.spec.ts` · `RemoveAddressDialog.spec.tsx` |
| CA11 | principal: botão desabilitado com o aviso; a API responde `422` | `addresses.service.spec.ts` · `addresses.spec.ts` · `AddressCard.spec.tsx` · `RemoveAddressDialog.spec.tsx` |
| CA12 | `401` sem login; `403` do `ADMIN`; `404` no endereço do Bruno | `users-profile.spec.ts` · `addresses.spec.ts` |
| CA13–CA19 | print em 1280 px igual aos frames `1160-37708`, `1160-38269`, `1160-38711`, `1160-39158`, `1160-39672`, `1160-40220` e `1160-40789`, sem quebra em 375/768/1024 px | revisão visual (`/cromocard-revisor`) |
| CA20 | `Ana Colecionadora!` `400`; `ana.tcg` muda o @ e o link | `users-profile.spec.ts` · `PersonalInfoForm.spec.tsx` · `ProfileCard.spec.tsx` |
| CA21 | remover a foto zera `avatar_url` e mostra as iniciais | `profile.service.spec.ts` · `users-profile.spec.ts` · `ProfileCard.spec.tsx` · `AvatarUploadDialog.spec.tsx` |
| CA22 | CEP preenche os campos; CEP inexistente avisa; serviço fora do ar `503` e o endereço salva à mão | `fallback.zip-code-provider.spec.ts` · `zip-codes.spec.ts` · `AddressFormDialog.spec.tsx` |
| CA23 | editar a "Casa" da Ana cria um endereço novo, faz soft delete do original e o pedido continua nele | `addresses.service.spec.ts` · `addresses.spec.ts` |
| CA24 | o primeiro endereço nasce principal | `addresses.service.spec.ts` (já coberto pela CCD072, mantido) |
| CA25 | sem @ o cartão esconde o @ e o link; apagar o @ responde `400` | `ProfileCard.spec.tsx` · `users-profile.spec.ts` |

## Dependências e riscos

- **Figma:** os frames marcados com ⚠️ na spec mudam (texto da foto, zoom, tipo do endereço, estilo do "Editar
  Endereço", remover desabilitado). Os prints dos CA13–CA19 comparam com o frame já ajustado; até o ajuste, valem os
  requisitos.
- **Exclusão da conta:** a `DeleteAccountSection` fica no fim da página, fora do frame, até a CCD052 (em Rascunho) a
  levar para Configurações, para a exclusão não sumir. A revisão visual compara só as seções do frame.
- **`PATCH /users/me` passa a recusar o `ADMIN` (`403`):** hoje só a `ProfilePage` o chama; o BackOffice não usa.
- **O `id` do endereço muda** quando o original já estava em pedido (R22): o frontend troca o item da lista pelo que a
  API devolve e invalida a lista.
- **ViaCEP e BrasilAPI** são serviços externos gratuitos, sem SLA: nos testes vale o driver `fake`; no ambiente local,
  sem internet, o "Buscar CEP" responde `503` e o endereço continua sendo salvo à mão (R20).

## Decisões técnicas

- O perfil fica no `PATCH /users/me` que já existe, em vez de uma rota `/profiles/me`: o frontend salva `users` e
  `profiles` num envio só, como na tela.
- A foto tem rotas próprias em `/users/me/avatar`, para o cliente não usar a rota de upload genérica do admin e do
  vendedor.
- Os endereços continuam em `/me/addresses`, onde a CCD072 os criou, em vez de `/users/me/addresses`.
- O CEP é um recurso próprio (`/zip-codes`): o "Buscar CEP" não depende de um endereço existir.
- `ZIP_CODE_DRIVER` segue o ADR-009 (L25): `viacep` por padrão em todos os ambientes e `fake` só nos testes
  (`.env.test`), com o `viacep` obrigatório em homolog e produção, validado no `env.ts`. Nenhum ADR novo: o ADR-009 já
  decide o provider, o ViaCEP com o BrasilAPI de reserva e o `503`.
