# Plano — CCD080 Visualizar Dados do Vendedor

- **Spec:** [spec.md](spec.md) (Aprovada em 01/12/2026) · **User story:** AB#1421
- **Refeito em:** 01/12/2026, depois das decisões L1–L12, para reaproveitar o código que já existe e diminuir o
  retrabalho. Lido em `develop` nos dois apps (backend `1ec3de8`, frontend `59e6b01`).

## Solução

O detalhe do anúncio e as listas de anúncios da carta já mostram o vendedor como a spec pede (R2, R3 e R5): o backend
lê a cidade e a UF do endereço principal (`seller-location.ts`, L3) e o frontend usa o `UserIdentity` (iniciais, nome de
usuário ou "—", e "cidade - UF", L7 e L12). Isso foi feito na CCD072 e na CCD030 e não muda.

O que falta é o **perfil público** (`/usuarios/:id`, hoje "Em construção") e o **link** do nome do vendedor para ele:

1. **Backend:** um endpoint público `GET /profiles/:userId` com os dados públicos e os totais, e o filtro `sellerId` na
   listagem pública que já existe (`GET /listings`), para listar os anúncios ativos do vendedor com o mesmo formato do
   Explorar.
2. **Frontend:** o `UserIdentity` ganha um link opcional, ligado no cartão do vendedor e nas listas de anúncios da carta;
   a página do perfil público substitui o "Em construção" e reaproveita o `ListingCard` do Explorar.

## Dependências

- `profiles`, `addresses`, `listings`, `orders` e `users.stripe_account_status` já estão no `schema.prisma`: **nenhuma
  migration**.
- "Ver perfil" na busca (R6) é da tela de busca da CCD002, que ainda não existe. A CCD002 usa `publicProfilePathFor`
  quando for feita; esta story entrega a rota.
- "⚑ Denunciar perfil" leva ao "Em construção" até a CCD050 (L9).
- O filtro `sellerId` também serve à CCD067 (Buscar por Vendedor), que fica com a tela.

## Dados

| Tabela | No `schema.prisma` | Uso |
|---|---|---|
| `users` | ✅ `username`, `role`, `status`, `stripeAccountStatus`, `createdAt`, `deletedAt` | Nome de usuário, selos (L5), "desde" (L6), perfil indisponível (L10) |
| `addresses` | ✅ `city`, `state`, `isPrimary` | "cidade - UF" (L3), pelo `primaryAddressSelect` já existente |
| `listings` | ✅ | Anúncios ativos (R7, R8) |
| `orders` | ✅ `status`, `releasedAt` | Vendas concluídas: `COMPLETED` (L4) |

Nenhuma coluna nova. Nunca entram na resposta: `name`, `email`, `cpf`, `phone` e o resto do endereço (R9).

## Contrato da API

Convenções do ADR-011: `/api/v1`, `{ data }` / `{ data, meta }`, JSON camelCase, datas ISO UTC, erros
`{ error, message, details? }`.

### `GET /api/v1/listings/:id` e listas de anúncios da carta — R2, R3, R5 (sem mudança)

Já devolvem `seller: { id, username, location: { city, state } | null }` (detalhe) e `seller: { id, username }` com a
localização nas listas. O `id` é o que o link do R6 usa.

### `GET /api/v1/profiles/:userId` — R1, R7, R9, R10

- **Acesso:** público, sem `authenticate`.
- **Entrada:** `userId` (uuid) no caminho.
- **Sucesso:** `200`

  ```json
  { "data": {
      "id": "uuid", "username": "tiago_trocas",
      "location": { "city": "São Paulo", "state": "SP" },
      "memberSince": "2026-03-04T12:00:00.000Z",
      "isSeller": true, "payoutVerified": true,
      "completedSales": 312, "activeListings": 1 } }
  ```

  `location` é `null` sem endereço principal (R5). `isSeller` = papel `SELLER` (L5); `payoutVerified` =
  `stripeAccountStatus = READY` (L5); `completedSales` = pedidos do vendedor `COMPLETED` (L4); `activeListings` = anúncios
  `ACTIVE` com estoque, não excluídos, como a listagem pública.
- **Erros:**

  | Status | `error` | Quando | Requisito |
  |---|---|---|---|
  | 400 | `VALIDATION_ERROR` | `userId` não é uuid | R1 |
  | 404 | `PROFILE_NOT_FOUND` | Inexistente, excluído, suspenso ou bloqueado (L10) | R7 |

### `GET /api/v1/listings?sellerId=<uuid>` — R8

- Acrescenta o filtro opcional `sellerId` (uuid) à listagem pública que já existe. Resposta, paginação, ordem e regras
  de visibilidade iguais às do Explorar (CCD078). Um `sellerId` inexistente devolve a lista vazia.
- **Erros:** `400 VALIDATION_ERROR` com `sellerId` que não é uuid.

## Backend — `apps/cromocard-backend`

| Arquivo | Muda | Requisitos |
|---|---|---|
| `src/domains/users/public-profile/public-profile.validator.ts` | Novo: parâmetro `userId` (uuid) | R1 |
| `.../public-profile.errors.ts` | Novo: `ProfileNotFoundError` (`404 PROFILE_NOT_FOUND`) | R7 (L10) |
| `.../public-profile.repository.ts` | Novo: seleciona só campos públicos, o endereço principal pelo `primaryAddressSelect`, a contagem de pedidos `COMPLETED` e de anúncios ativos | R7, R9 |
| `.../public-profile.service.ts` (+ `.spec.ts`) | Novo: monta a resposta, `PROFILE_NOT_FOUND` para usuário indisponível | R7, R9 (L4–L6, L10) |
| `.../public-profile.controller.ts`, `.routes.ts`, `.swagger.ts`, `.module.ts` | Novo: `GET /profiles/:userId` público, registrado em `src/routes.ts` | R1 |
| `src/domains/marketplace/listings/public-listings.validator.ts` e `.repository.ts` | Filtro `sellerId` | R8 |
| `tests/integration/marketplace/seller-public-profile.spec.ts` | Novo | R1, R7–R9 |

O cálculo de "anúncio ativo" reaproveita a mesma condição da listagem pública (`publicListingWhere`), para o total e a
lista nunca divergirem.

## Frontend — `apps/cromocard-frontend`

| Arquivo | Muda | Requisitos |
|---|---|---|
| `src/components/UserIdentity/UserIdentity.tsx` | Prop opcional `href`: o nome vira link | R6 |
| `features/marketplace/listings/components/ListingSellerCard` e `CardListingsList` | Passam `publicProfilePathFor(seller.id)` | R6 |
| `features/users/public-profile.types.ts`, `.api.ts`, `.queries.ts`, `.labels.ts` | Novos: perfil público e anúncios do vendedor (`GET /listings?sellerId=`) | R7, R8 |
| `features/users/pages/PublicProfilePage` | Nova: cabeçalho (iniciais, nome, "cidade - UF • desde <mês> de <ano>", selos), "Vendas concluídas" e "Anúncios ativos", "⚑ Denunciar perfil", lista "Anúncios ativos de <nome> (<n>)" com o `ListingCard`, aviso de privacidade, carregando, erro e 404 | R1, R5, R7–R10 |
| `features/users/users.routes.ts` | `/usuarios/:id` deixa de ser "Em construção"; nova rota `/usuarios/:id/denunciar` em "Em construção" (CCD050) | R6, R7 |
| `routes/paths.ts` | `profileReport: '/usuarios/:id/denunciar'` | R7 (L9) |

Sem anúncios ativos, a lista não aparece; um cliente aparece sem selos e sem vendas (L10).

## Testes

| CA | Teste | Onde |
|---|---|---|
| CA1, CA2, CA3 | Já cobertos pelos testes do detalhe e das listas (CCD072, CCD030); acrescentar o link | `ListingSellerCard.spec.tsx`, `CardListingsList.spec.tsx`, `UserIdentity.spec.tsx` |
| CA4 | Clicar no nome abre `/usuarios/:id`; a página mostra nome, cidade e os totais | `UserIdentity.spec.tsx`, `PublicProfilePage.spec.tsx`; integração |
| CA5 | 1 ativo e 1 pausado: a lista tem "(1)" e só o ativo | `public-profile.service.spec.ts`, `public-listings.spec.ts` (filtro `sellerId`), `PublicProfilePage.spec.tsx` |
| CA6 | A resposta não traz `name`, `email`, `cpf` nem endereço; o aviso aparece | `tests/integration/marketplace/seller-public-profile.spec.ts`, `PublicProfilePage.spec.tsx` |
| CA7 | Carregando e erro da API | `PublicProfilePage.spec.tsx` |
| CA8–CA11 | Fidelidade e responsividade | Navegador, na validação da `/cromocard-desenvolver` |

## Decisões técnicas

- Os anúncios do perfil saem da listagem pública existente com `sellerId`, em vez de um endpoint novo: mesmo formato,
  mesmo componente (`ListingCard`) e mesma regra de visibilidade do Explorar.
- O perfil público fica em `src/domains/users/public-profile/`, na mesma organização de `users/addresses/`.
- Nenhuma decisão de arquitetura nova: não há ADR.
