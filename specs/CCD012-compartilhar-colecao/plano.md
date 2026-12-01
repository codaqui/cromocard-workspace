# Plano — CCD012 Compartilhar Coleção

- **Spec:** [spec.md](spec.md), aprovada em 2026-12-01 · **User story:** AB#118
- **Repositórios:** backend · frontend, lidos da branch `feature/114-listar-album` dos dois apps (backend `ebe40c7`,
  frontend `e4eb557`), a pilha da CCD007 (Início) e da CCD008 (Meus álbuns), que ainda não entrou no `develop`
- **Data:** 2026-12-01 · **Autor:** Daniel Andrade
- **Refeito em:** 01/12/2026, sobre o código atual e com a L12 decidida; substitui o plano de 22/11/2026, feito com a
  spec em Rascunho

## Solução

"Compartilhar coleção", no Início e em "Meus álbuns", deixa de levar ao "Em construção" e abre o modal do frame
`1160-9616`. O modal lê o resumo e o progresso dos álbuns dos endpoints que já existem (`/collections/me/summary` e
`/collections/me/albums`, CCD007 e CCD008) e o estado do compartilhamento de `GET /collections/me/sharing`; liga e desliga
a coleção pública com `PATCH /collections/me` e grava o link com `POST /collections/me/share-link`
(`share_link` = nome de usuário, L2). O cliente copia o link, abre WhatsApp, X ou Facebook numa nova aba ou baixa o PNG
do resumo, gerado no navegador.

Quem abre `/u/<nome de usuário>`, sem login, vê o perfil público (iniciais e nome de usuário) e, com a coleção pública,
os álbuns com o progresso e as cartas de cada um, com o que o dono tem (`GET /collections/shared/:username` e
`GET /collections/shared/:username/albums/:albumId/cards`). Com a coleção privada, vê o perfil sem os álbuns (L12); nome
de usuário que não existe mostra "Perfil não encontrado" (R15).

## Dependências

- **CCD007 e CCD008** (`feature/113-visualizar-resumo-da-colecao` → `feature/114-listar-album`, PRs empilhados): o domínio
  `collection`, o resumo da coleção, a lista de álbuns com o progresso e os botões "Compartilhar coleção" do Início e de
  "Meus álbuns". As branches desta story saem da `feature/114-listar-album` e os PRs dos apps são empilhados sobre ela.
- **CCD080 (EA-080-01)**: o plano dela usa `/usuarios/:id` e `GET /profiles/:userId`; a L2 desta story e o Figma usam
  `/u/<nome de usuário>`. Até a decisão da L13, esta story cria `/u/:username` com o cabeçalho mínimo e os álbuns, não mexe
  em `/usuarios/:id` (que segue "Em construção") e devolve o `id` do dono, para a CCD080 ligar os dois endereços ou
  acrescentar o bloco dela (selos, vendas, anúncios) nesta página.
- **CCD051**: o interruptor "Coleção pública" de Configurações grava o mesmo `collections.is_public` pelo mesmo
  `PATCH /collections/me` (L5). A tela de Configurações não existe ainda: a parte final do CA12 espera por ela.
- **CCD048**: o cliente ainda não troca o próprio nome de usuário (só o administrador, em `PATCH /users/:id`). O link se
  corrige sozinho: cada `POST /share-link` grava o nome atual (ver Decisões técnicas).
- Não depende do código da CCD013 (`feature/119-visualizar-cartas`): as cartas da página pública saem de uma consulta da
  própria coleção.

## Dados

| Tabela | Já no `schema.prisma`? | Migration | Observação |
|---|---|---|---|
| `collections` | sim (CCD007) | — | escreve `is_public` e `share_link`; a leitura pública nunca cria a coleção de outra pessoa |
| `users` | sim | — | lê `id`, `username`, `status` e `deleted_at` (R14, R15) |
| `user_albums`, `albums`, `collection_cards`, `cards` | sim | — | só leitura, com `notDeleted` e as cartas visíveis (R9, R12) |

Nenhuma coluna nova. `profiles.portfolio_privacy` não é lida: a coleção é governada por `collections.is_public` (L5). O
nome completo do dono nunca sai na resposta pública (EA-080-01).

## Regras

- **Link** (R3, L2): `share_link` = nome de usuário atual; gerar de novo devolve o mesmo (CA2). Sem nome de usuário,
  `422 USERNAME_REQUIRED` e o modal pede para defini-lo no Perfil (R14, L10). Coleção privada, `422 COLLECTION_PRIVATE`.
- **Coleção privada no modal** (R8, L4): interruptor desligado, link e redes desabilitados e o aviso "Ligue Coleção
  pública para compartilhar". Ligar o interruptor grava `is_public = true` e gera o link.
- **Página pública** (R9, R15, L3, L12): sem login. Usuário inexistente, excluído, suspenso ou bloqueado → `404
  PROFILE_NOT_FOUND` ("Perfil não encontrado"). Coleção privada, excluída ou ainda não criada → `200` com
  `isPublic: false` e sem álbuns. Coleção pública → os álbuns ativos (capa, título, progresso) e, por álbum, as cartas
  visíveis com a marcação do dono (`OWNED`, `DUPLICATE` ou `MISSING` sem marcação), sem preço.
- **Resumo do modal** (R12, L6): "<n> álbuns • <n> cartas • <n> repetidas" com as regras da CCD007 (L3: álbuns ativos,
  cartas possuídas, cópias além da primeira) e o progresso de cada álbum, arredondado.
- **Redes** (R6, L9): nova aba, sem SDK: `https://wa.me/?text=<link>`, `https://twitter.com/intent/tweet?url=<link>` e
  `https://www.facebook.com/sharer/sharer.php?u=<link>`. O link copiado e o enviado usam a origem real do site
  (`window.location.origin`), e o campo mostra o endereço sem o protocolo, como o Figma.
- **Confirmação** (R7, L8): "Copiar link" troca para "Link copiado" por 2 segundos.
- **Imagem** (R13, L7): PNG gerado com o `canvas` do navegador, com o resumo do modal (iniciais, "Coleção de @…", os três
  contadores e o progresso dos álbuns), baixado como `colecao-<nome de usuário>.png`.

## Contrato da API

Convenções do ADR-011: `/api/v1`, `{ data }` / `{ data, meta }`, JSON camelCase, erros `{ error, message, details? }`.
As rotas `/me` usam `authenticate` + `authorize('CUSTOMER', 'SELLER')` (R1, L1). As rotas `/shared` são públicas e
ficam no roteador da coleção **antes** do `router.use(authenticate, …)`.

### `GET /api/v1/collections/me/sharing` — R1, R3, R8, R14

- **Sucesso:** `200`

  ```json
  { "data": { "isPublic": false, "shareLink": null, "username": "ana.colecionadora" } }
  ```

  `shareLink: null` enquanto o link não foi gerado; `username: null` sem nome de usuário. A coleção nasce na primeira
  leitura, como no resumo da CCD007.

- **Erros:** `401 UNAUTHORIZED`, `403 FORBIDDEN` (R1), `404 COLLECTION_NOT_FOUND` (coleção excluída, como na CCD007).

### `PATCH /api/v1/collections/me` — R8

- **Entrada:** `{ "isPublic": true }`
- **Sucesso:** `200`, com o mesmo corpo do `GET /me/sharing`.
- **Erros:** `400 VALIDATION_ERROR` (sem `isPublic` booleano), `401`, `403` (R1), `404 COLLECTION_NOT_FOUND`.

### `POST /api/v1/collections/me/share-link` — R1, R3

- **Sucesso:** `200`, com o mesmo corpo do `GET /me/sharing` e `shareLink` = nome de usuário. Idempotente (CA2).
- **Erros:**

  | Status | `error` | Quando | Requisito |
  |---|---|---|---|
  | 401 | `UNAUTHORIZED` | sem token | R1 |
  | 403 | `FORBIDDEN` | papel `ADMIN` (L1) | R1 |
  | 404 | `COLLECTION_NOT_FOUND` | coleção excluída | R3 |
  | 422 | `COLLECTION_PRIVATE` | `is_public = false` | R8 |
  | 422 | `USERNAME_REQUIRED` | usuário sem `username` (L10) | R14 |

### `GET /api/v1/collections/shared/:username` — R9, R15

- **Acesso:** público. O `username` é normalizado como no cadastro (minúsculas, sem o `@`).
- **Sucesso:** `200`

  ```json
  { "data": {
      "owner": { "id": "uuid", "username": "ana.colecionadora" },
      "isPublic": true,
      "albums": [ { "albumId": "uuid", "title": "Copa do Mundo 2026", "coverUrl": "https://…",
                    "totalCards": 54, "ownedCards": 44, "progressPercentage": 81.48 } ] } }
  ```

  Coleção privada (ou sem coleção): `"isPublic": false, "albums": []` (L12). Álbuns na ordem de "Meus álbuns" (mais
  recentes primeiro).

- **Erros:** `404 PROFILE_NOT_FOUND` — usuário inexistente, excluído, suspenso ou bloqueado (R15).

### `GET /api/v1/collections/shared/:username/albums/:albumId/cards` — R9

- **Acesso:** público.
- **Entrada (query):** `page` (padrão 1), `pageSize` (padrão 24, até 48).
- **Sucesso:** `200`

  ```json
  { "data": [ { "cardId": "uuid", "name": "Lionel Messi", "frontImageUrl": "https://…",
                "status": "DUPLICATE", "quantity": 2 } ],
    "meta": { "page": 1, "pageSize": 24, "total": 54, "totalPages": 3 } }
  ```

  As cartas visíveis do álbum, com a marcação da coleção (sem marcação = `MISSING`, `quantity` 0), na ordem da grade do
  Início. Sem preço. Um álbum que não está na coleção devolve a lista vazia.

- **Erros:** `400 VALIDATION_ERROR` (`albumId` não é uuid, paginação inválida), `404 PROFILE_NOT_FOUND` (R15),
  `404 COLLECTION_NOT_FOUND` (coleção privada ou sem coleção, L12).

## Backend — `apps/cromocard-backend`

Domínio `src/domains/collection/`.

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `collection.errors.ts` | novo: `CollectionPrivateError`, `UsernameRequiredError`, `ProfileNotFoundError`, `SharedCollectionNotFoundError` | R8, R14, R15 |
| `collection.validator.ts` (+ `.spec.ts`) | `updateCollectionSchema`, `sharedCollectionParamsSchema`, `sharedAlbumCardsParamsSchema` e `sharedAlbumCardsQuerySchema` | R8, R9 |
| `collection-sharing.repository.ts` | novo: lê e grava `is_public` e `share_link` (liberando o mesmo valor velho de outra coleção) e acha o dono público pelo nome de usuário | R3, R8, R15 |
| `collection-cards.repository.ts` | filtro `albumId` no `findPage` que já existe | R9 |
| `collection-sharing.service.ts` (+ `.spec.ts`) | novo: estado, coleção pública e link do dono | R3, R8, R14 |
| `shared-collection.service.ts` (+ `.spec.ts`) | novo: página pública e cartas do álbum, reaproveitando `findAlbums`, `countMarksByAlbum` e `findPage` | R9, R15 |
| `collection-sharing.controller.ts` · `collection.routes.ts` · `collection.module.ts` | as 5 rotas; `/shared/*` antes do `authenticate` | R1, R9 |
| `collection-sharing.swagger.ts` · `collection.swagger.ts` | documenta as 5 rotas no `/docs` | R1, R3, R8, R9 |
| `tests/integration/collection-sharing.spec.ts` | rotas de ponta a ponta | CA1, CA2, CA5–CA7, CA13–CA15 |

## Frontend — `apps/cromocard-frontend`

Feature `src/features/collection/`, na subpasta `sharing/` (como a `card-search/` da CCD021).

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `sharing/sharing.types.ts` · `.api.ts` · `.queries.ts` | contrato, queries e mutations; a mutation grava a resposta no cache do estado | R3, R8, R9 |
| `sharing/sharing.links.ts` (+ `.spec.ts`) | link completo, link exibido e os links de WhatsApp, X e Facebook | R3, R5, R6 |
| `sharing/sharing.image.ts` (+ `.spec.ts`) | PNG do resumo com o `canvas` | R13 |
| `sharing/sharing.labels.ts` | textos do modal e da página pública | R4, R7, R8, R14, R15 |
| `sharing/sharing.snapshot.ts` (+ `.spec.ts`) | resumo do modal e da imagem: iniciais, "Coleção de @…", totais e o progresso de cada álbum | R12, R13 |
| `sharing/hooks/useCopyFeedback.ts` · `useShareCollection.ts` | "Copiar link" com o "Link copiado" por 2 s; junta o estado, o resumo, os álbuns e a mutation, e grava o link quando a coleção está pública | R3, R5, R7, R8 |
| `src/components/Switch/` · `src/components/Icon/icon-paths.ts` · `src/styles/tokens.css` | `Switch` com `size="sm"` (40 × 22 px, bolinha branca, do frame `1160-9616`); ícone `shareOutline` (contorno em ciano do botão de `1160-23080`); tokens de medida do modal e das grades | R11 |
| `sharing/components/ShareCollectionDialog/` | o modal do frame `1160-9616` com o `Modal` (`variant="search"`, 600 px, borda azul, 28 px): resumo com as iniciais, "LINK PÚBLICO", "Copiar link" / "Link copiado", "COMPARTILHAR EM" (WhatsApp, X, Facebook, "Baixar imagem"), o `Switch` "Coleção pública", o estado privado, o pedido de nome de usuário, o carregando, o erro da API e "Fechar" | R3–R8, R10–R14 |
| `sharing/components/ShareCollectionButton/` | botão "Compartilhar coleção" (mesma classe do `ButtonLink` de hoje) que abre o modal | R2, R11 |
| `pages/CollectionHomePage/` · `pages/MyAlbumsPage/` | trocam o `ButtonLink` para `paths.collectionShare` pelo `ShareCollectionButton` | R2 |
| `sharing/components/SharedAlbumsSection/` · `SharedAlbumCard/` · `SharedAlbumCards/` | álbuns da coleção pública com capa, título e progresso; "Ver cartas" abre as cartas do álbum com a marcação, 24 por página | R9 |
| `sharing/pages/SharedCollectionPage/` | página `/u/:username` no `PublicLayout`: cabeçalho com as iniciais e o nome de usuário, os álbuns, a coleção privada sem álbuns, "Perfil não encontrado", carregando e erro | R9, R15 |
| `collection.routes.ts` · `index.ts` · `src/routes/paths.ts` · `src/app/router.tsx` | sai `collectionShare` e o "Em construção"; entra `sharedCollection: '/u/:username'` em `collectionPublicRoutes`, no `PublicLayout`; o `index.ts` exporta a rota e a `SharedAlbumsSection` (L13) | R2, R9 |

- **Componentes reaproveitados:** `Modal`, `Button`, `ButtonLink`, `Switch`, `Icon`, `Badge`, `Pagination`,
  `LoadingState`, `ErrorState`, `EmptyState`; os rótulos de marcação (`statusLabelOf`, `statusTones`) e o
  `formatPercent` da coleção.

## Testes

| Critério | O que o teste verifica | Onde |
|---|---|---|
| CA1 | link e redes com a coleção pública; `share_link` gravado | `collection-sharing.service.spec.ts` · integração · `ShareCollectionDialog.spec.tsx` |
| CA2 | o mesmo link ao gerar de novo | `collection-sharing.service.spec.ts` · integração |
| CA3 | "Copiar link" grava a área de transferência e mostra "Link copiado" por 2 s | `ShareCollectionDialog.spec.tsx` |
| CA4 | "WhatsApp" abre `wa.me` com o link | `sharing.links.spec.ts` · `ShareCollectionDialog.spec.tsx` |
| CA5 | privada: aviso, link e redes desabilitados; `422 COLLECTION_PRIVATE` | `collection-sharing.service.spec.ts` · integração · `ShareCollectionDialog.spec.tsx` |
| CA6 | coleção pública com 4 álbuns: os 4 e as cartas; privada depois, sem álbuns | `shared-collection.service.spec.ts` · integração · `SharedCollectionPage.spec.tsx` |
| CA7 | `401` sem token nas rotas `/me` | integração |
| CA8 | API fora do ar: mensagem de erro no modal | `ShareCollectionDialog.spec.tsx` |
| CA12 | ligar "Coleção pública" habilita link e redes; `PATCH` grava `is_public` | `ShareCollectionDialog.spec.tsx` · integração |
| CA13 | sem nome de usuário: pedido com o link para o Perfil, sem link; `422 USERNAME_REQUIRED` | `collection-sharing.service.spec.ts` · integração · `ShareCollectionDialog.spec.tsx` |
| CA14 | visitante sem login vê os álbuns com o progresso | integração · `SharedCollectionPage.spec.tsx` |
| CA15 | privada: perfil sem álbuns; inexistente, suspenso ou excluído: "Perfil não encontrado" | `shared-collection.service.spec.ts` · integração · `SharedCollectionPage.spec.tsx` |
| R13 | "Baixar imagem" desenha o resumo e baixa o PNG | `sharing.image.spec.ts` · `ShareCollectionDialog.spec.tsx` |
| CA9–CA11 | prints em 1280 px iguais a `1160-9616`, `1122-17812` e `1160-23080`; 320 a 1920 px sem quebra | navegador, GIF "Figma × sistema" no PR |

## Decisões técnicas

- A página pública lê pelo **nome de usuário** (`users.username`), não pelo `share_link`: o endereço é o do perfil
  público (L2), e com a coleção privada, ou sem link gerado, o perfil continua aparecendo sem os álbuns (L12). A leitura
  pública nunca chama o `findOrCreateByUserId`, para um GET anônimo não criar a coleção de outra pessoa.
- `share_link` guarda o link gerado (CA1): cada `POST /share-link` grava o nome de usuário **atual**. Se o
  administrador trocar o nome de alguém, o próximo compartilhamento corrige o link; um `share_link` igual que tenha
  ficado em outra coleção é sempre velho (o nome de usuário é único) e é liberado na mesma transação, sem `409`.
- O resumo do modal não ganha endpoint novo: reaproveita `/me/summary` e `/me/albums`, já em cache no Início e em
  "Meus álbuns".
- As cartas do álbum na página pública reaproveitam o `findPage` da grade do Início com o filtro `albumId` (mesma
  marcação e mesma regra de carta visível), e a resposta pública tira os preços.
- Sem SDK de rede social nem biblioteca de imagem: links de compartilhamento e `canvas` do navegador.
- Nenhuma decisão de arquitetura nova: não há ADR.

## Desvios na implementação (01/12/2026)

- O frontend ganhou o `sharing.snapshot.ts` e os hooks `useCopyFeedback` e `useShareCollection`, separados do modal
  para os limites de tamanho de função do lint.
- A comparação com o Figma pediu duas mudanças em componentes comuns: o `Switch` com `size="sm"` (o `md` continua o
  padrão das outras telas) e o ícone `shareOutline`. O botão de "Meus álbuns" tem estilo próprio (fundo
  `--color-surface-raised`, peso 500, ícone em `--color-highlight-soft`), como no frame `1160-23080`; o do Início
  continua o `secondary`, como no `1122-17812`.
- No celular (até 48rem) as cartas da página pública ficam em 2 colunas e os botões das redes em 2 × 2; até 64rem o
  campo do link e "Fechar" têm 40 px de altura.
