# Plano — CCD020 Compartilhar Progresso

> Refeito em 01/12/2026 sobre o código atual, com a spec aprovada (decisões de Lucca Rocha, L1–L11). Substitui o plano
> de 22/11/2026, feito com a spec em Rascunho, que não tinha as redes, a imagem, o QR, os destaques nem a coluna da
> opção das faltantes.

- **Spec:** [spec.md](spec.md), Aprovada e agora Planejada (L1–L11 decididas; L12–L14 abertas neste plano, com a proposta
  que vale até a revisão do PR)
- **Repositórios:** backend e frontend lidos da branch `feature/125-visualizar-progresso` (CCD019, empilhada sobre a
  `feature/120-marcar-carta-como-possuo` da CCD014 e a `feature/119-visualizar-cartas` da CCD013); a CCD012 ganhou
  branch durante o código (`feature/118-compartilhar-colecao`, PRs backend #109 e frontend #85, sobre a
  `feature/114-listar-album`), lida para alinhar os nomes, sem empilhar sobre ela
- **Data:** 2026-12-01 · **Autor:** Daniel Andrade

## Solução

O botão "Compartilhar progresso" do cabeçalho do detalhe do álbum já existe, desabilitado, no `AlbumDetailHeader` da
CCD013 (L12 de lá: "sem ação até a CCD020"). Esta story liga o botão: com o álbum em 0% ele abre antes o alerta de
álbum vazio (R7), e depois o modal "COMPARTILHAR PROGRESSO DO ÁLBUM" (R2).

O modal lê `GET /collections/me/albums/:albumId/share`, que devolve o cartão do álbum montado pelas mesmas funções do
cabeçalho da CCD019 (`countAlbumCards` e o valor estimado da CCD007), mais o que só o compartilhar tem: o nome de
usuário, a privacidade da coleção (`collections.is_public`, R16), a opção das faltantes (`user_albums.show_missing_on_share`,
R8), as três cartas em destaque (R14) e o "Atualizado <quando>" (R15). O percentual inteiro, a barra e o "Faltam" saem
do `albumProgressOf` da CCD019 no frontend: o modal, a página pública e a imagem mostram os mesmos números do cabeçalho.

O link (`/u/<nome de usuário>/albuns/<id do álbum>`, L6) é montado no navegador. Dele saem "Copiar Link", as redes
(WhatsApp, X e Facebook por URL, L2), o compartilhamento nativo (`navigator.share`, sem suporte copia), o QR (R13) e a
imagem PNG do cartão (R12). A opção das faltantes grava por `PATCH` ao mudar. Quem abre o link, sem login, vê a página
pública, que lê `GET /collections/shared/:username/albums/:albumId`.

## Dependências

- **CCD019** (branch `feature/125-visualizar-progresso` nos dois apps; backend #104 e frontend #80, abertos sobre a
  `feature/120-marcar-carta-como-possuo`):
  `counts.extraCopies` e `estimatedValue` no detalhe, `findOwnedCardIds`, `albumProgressOf` e os textos do progresso.
  É a base dos números do cartão.
- **CCD013** (backend #92, frontend #68, `feature/119-visualizar-cartas`): `GET /collections/me/albums/:albumId`,
  `CollectionAlbumNotFoundError` (`404 COLLECTION_ALBUM_NOT_FOUND`), `findCardsPage` (lista as faltantes por número),
  `AlbumDetailHeader` com o botão desabilitado e a `AlbumDetailPage`.
- **CCD014** (backend #97, frontend #73): a marcação grava `user_albums.progress_percentage` em `saveProgress`, o que
  move o `user_albums.updated_at` do "Atualizado <quando>" (R15, L14).
- **CCD007** (backend no `develop`): `CollectionPrices.averagePrices`, a média de venda numa janela (valor estimado e
  destaques, R14).
- **CCD012** (`feature/118-compartilhar-colecao`, outra pilha): dona do interruptor "Coleção pública" do modal da coleção, da rota
  pública `/u/:username` e das rotas públicas `/collections/shared/*`. Esta story só **lê** `collections.is_public`.
  O que fazer quando ela entrar está em **Quando a CCD012 entrar**.
- **Branch dos apps:** `feature/126-compartilhar-progresso` a partir da `feature/125-visualizar-progresso` nos dois
  apps, com PR empilhado (`--base feature/125-visualizar-progresso`). Quando a CCD019 entrar no `develop`, o PR passa a
  ter `develop` como base.

## Dados

| Tabela | Já no `schema.prisma`? | Migration | Observação |
|---|---|---|---|
| `user_albums` | sim, **sem** `show_missing_on_share` | `add_show_missing_on_share_to_user_albums` | coluna `boolean not null default true` (L8, ADR-088, já nos `.dbml` 01 e 03 e no diagrama de classes); `updated_at` dá o "Atualizado" (R15) |
| `collections` | sim (`isPublic`, default `false`) | — | só leitura: governa o link (R16, L7) |
| `users` | sim (`username`, opcional) | — | "Colecionador: @<nome de usuário>" e o caminho do link; sem nome, o modal pede para defini-lo (R16) |
| `albums` | sim (`title`, `coverUrl`, `totalCards`) | — | título, capa e total do cartão |
| `collection_cards`, `cards` | sim | — | só leitura: possuídas, cópias extras, faltantes e os destaques (`name`, `number`, `frontImageUrl`) |
| `price_history` | sim | — | média de venda dos últimos 30 dias (CCD007), pela `CollectionPrices.averagePrices` |

Uma migration. O seed não liga nenhuma coleção (`isPublic` fica `false`): veja a T11.

## Regras

- **Números do cartão** (R3): os do cabeçalho da CCD019, sem fórmula nova. Possuídas = `counts.owned`; total =
  `albums.total_cards`; percentual = `floor(possuídas × 100 ÷ total)` e "Faltam" = `total − possuídas`, pelo
  `albumProgressOf` do frontend; "repetidas" = `counts.extraCopies` (cópias além da primeira, CCD014 L4); "faltantes" =
  `total − possuídas`.
- **Valor estimado** (R14, CCD019 L10): soma da média de venda dos últimos 30 dias das cartas possuídas, cada uma uma
  vez; carta sem venda não soma. A conta sai do `CollectionAlbumDetailService` para uma função compartilhada (T3).
- **Destaques** (R14, L4): as três cartas possuídas de maior média de venda na mesma janela; empate pelo número da
  carta; carta sem venda não entra. Com menos de três, mostra as que houver (estado sem nenhuma: L13).
- **Atualizado** (R15, L5): `user_albums.updated_at`. A marcação da CCD014 move a coluna ao gravar o progresso; o
  `PATCH` da opção e o favoritar também movem (ADR-088, Consequências). Proposta de mudança em L14.
- **Link** (R4, L6): `${window.location.origin}/u/<username>/albuns/<albumId>`, montado no frontend por
  `sharedAlbumPathFor`; nada é gravado. Sem `username`, não há link e o modal pede para defini-lo no Perfil (R16,
  CCD012 L10).
- **Coleção privada** (R16, L7): `collections.is_public = false` desabilita o link, o QR, as redes, a imagem e o
  compartilhamento nativo, com "Ligue Coleção pública para compartilhar"; a rota pública responde `404` (L12).
- **Álbum vazio** (R7): o alerta abre quando o álbum tem total e nenhuma possuída (`counts.owned = 0`), com os dados do
  detalhe que a página já tem, antes de chamar a rota do compartilhar. A condição é `counts.owned = 0`, não o
  percentual: 1 de 200 aparece como 0% (arredondado para baixo) e não abre o alerta. Total 0: L13.
- **Faltantes na página pública** (R8, R9): com a opção ligada, as cartas cadastradas do álbum sem `OWNED`/`DUPLICATE`,
  ordenadas por número (a mesma consulta da aba "Faltantes" da CCD013); desligada, `missingCards = null`.
- **Quem compartilha** (R1, L11): `CUSTOMER` e `SELLER`; o `ADMIN` recebe `403`; álbum fora da coleção, `404`.

## Contrato da API

Convenções do ADR-011: `/api/v1`, `{ data }`, JSON camelCase, erros `{ error, message, details? }`.

```ts
AlbumShareCard = {
  albumId: string; title: string; coverUrl: string | null; totalCards: number;
  username: string | null;                       // R3, R16
  counts: AlbumCardCounts;                       // o mesmo tipo do detalhe (CCD013/CCD019): all, owned, missing, duplicateCards, extraCopies
  estimatedValue: string;                        // reais, 2 casas, "0.00" sem venda (R14)
  highlights: { cardId: string; name: string; number: string | null; frontImageUrl: string | null; averagePrice: string }[]; // até 3 (R14)
  updatedAt: string;                             // ISO 8601 (R15)
}
AlbumShare = AlbumShareCard & { collectionPublic: boolean; showMissingOnShare: boolean } // R8, R16
SharedAlbum = AlbumShareCard & { missingCards: { cardId: string; name: string; number: string | null; frontImageUrl: string | null }[] | null } // R9
```

### `GET /api/v1/collections/me/albums/:albumId/share` — R1, R3, R8, R14–R16

- **Acesso:** `authenticate` + `authorize('CUSTOMER', 'SELLER')`.
- **Sucesso:** `200` `{ "data": AlbumShare }`
- **Erros:**

  | Status | `error` | Quando | Requisito |
  |---|---|---|---|
  | 400 | `VALIDATION_ERROR` | `albumId` não é uuid (`albumIdParamSchema` da CCD013) | R1 |
  | 401 | `UNAUTHORIZED` | sem token | R1 (CA9) |
  | 403 | `FORBIDDEN` | papel `ADMIN` | R1 (L11) |
  | 404 | `COLLECTION_ALBUM_NOT_FOUND` | álbum inexistente, excluído ou fora da coleção do cliente | R1 (CA9) |

### `PATCH /api/v1/collections/me/albums/:albumId/share` — R8

- **Acesso:** o mesmo do `GET`.
- **Entrada:** `{ "showMissingOnShare": false }` (booleano obrigatório; campo a mais é recusado).
- **Sucesso:** `200` `{ "data": AlbumShare }`, com a opção gravada.
- **Erros:** `400 VALIDATION_ERROR` (campo ausente ou não booleano), `401`, `403`, `404 COLLECTION_ALBUM_NOT_FOUND` —
  R1, R8.

### `GET /api/v1/collections/shared/:username/albums/:albumId` — R9, R16

- **Acesso:** público, sem `authenticate`.
- **Sucesso:** `200` `{ "data": SharedAlbum }` — `missingCards` só vem com a opção ligada.
- **Erros:**

  | Status | `error` | Quando | Requisito |
  |---|---|---|---|
  | 400 | `VALIDATION_ERROR` | `albumId` não é uuid ou `username` fora do formato de `@/shared/validators/username` | R9 |
  | 404 | `SHARED_ALBUM_NOT_FOUND` | usuário sem esse nome, álbum excluído ou fora da coleção dele, ou coleção privada (proposta para conta suspensa ou bloqueada: L12) | R9, R16 (CA13) |

## Backend — `apps/cromocard-backend`

Domínio `src/domains/collection/`, no modelo de `src/domains/users/` (ADR-004).

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `database/schema.prisma` + `database/migrations/<data>_add_show_missing_on_share_to_user_albums/` | `UserAlbum.showMissingOnShare Boolean @default(true) @map("show_missing_on_share")` | R8 |
| `database/seeds/data/collection.json` · `collection.seed.ts` (+ `.spec.ts`) | liga `isPublic` na coleção do seed (a da Elisa, a única com álbuns) para a demonstração e as evidências (T11) | R16 |
| `collection-album-prices.ts` + `.spec.ts` | novo: `ownedCardPrices(scope)` (cartas possuídas → média na janela de 30 dias), `estimatedValueOf` e `topHighlights` (3 maiores, empate pelo número); o `CollectionAlbumDetailService` passa a usá-lo no lugar do `estimateValue` privado | R14 |
| `collection.errors.ts` | `SharedAlbumNotFoundError` (`404 SHARED_ALBUM_NOT_FOUND`) | R9, R16 |
| `collection-album-share.validator.ts` + `.spec.ts` | `updateAlbumShareBodySchema` (`.strict()`), `sharedAlbumParamsSchema` (`username` + `albumId`); reusa `albumIdParamSchema` | R1, R8, R9 |
| `collection-album-share.repository.ts` | `findOwnAlbum(userId, albumId)` e `findSharedAlbum(username, albumId)` (álbum, `username`, `isPublic`, `showMissingOnShare`, `updatedAt`, sem excluídos); `saveShowMissing(scope, value)`; `findCardSummaries(cardIds)`; as contagens e as faltantes reusam `countAlbumCards` e `findCardsPage(scope, 'MISSING', …)` da CCD013 | R3, R8, R9, R14–R16 |
| `collection-album-share.service.ts` + `.spec.ts` | `getShare`, `updateShare` e `getSharedAlbum` sobre um `buildCard(scope)` comum; `404` da coleção privada | R1, R3, R8, R9, R14–R16 |
| `collection-album-share.controller.ts` · `.routes.ts` (+ `.routes.spec.ts`) · `.swagger.ts` · `.module.ts` | `collectionAlbumShareModule` (`/collections/me/albums`, `GET`/`PATCH /:albumId/share`, com `authenticate` + `authorize`) e `sharedAlbumsModule` (`/collections/shared`, `GET /:username/albums/:albumId`, sem `authenticate`) | R1, R8, R9 |
| `src/routes.ts` | registra os dois módulos; o `sharedAlbumsModule` **antes** do `collectionModule`, porque o router de `/collections` faz `router.use(authenticate)` e responderia `401` à rota pública | R9 |
| `tests/integration/collection-album-share.spec.ts` | rotas de ponta a ponta com o PostgreSQL | CA1, CA6, CA7, CA9, CA13–CA15 |

## Frontend — `apps/cromocard-frontend`

Pasta nova `src/features/collection/album-share/`, irmã da `album-detail/` (CCD013/CCD019), no modelo de
`src/features/users/` (ADR-040).

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `album-share.types.ts` · `album-share.api.ts` · `album-share.keys.ts` · `album-share.queries.ts` (+ specs) | contrato; `useAlbumShare`, `useUpdateAlbumShare` (otimista, "Salvo automaticamente"), `useSharedAlbum` | R3, R8, R9 |
| `album-share.labels.ts` (+ `.spec.ts`) | textos do modal, do alerta, do cartão, da coleção privada, do pedido de nome de usuário, "Link copiado" e da página pública, com singular | R2–R7, R13–R16 |
| `album-share.links.ts` (+ `.spec.ts`) | `sharedAlbumUrl(origin, username, albumId)` e as URLs de WhatsApp, X e Facebook | R4, R5 |
| `album-share.image.ts` (+ `.spec.ts`) | PNG do cartão desenhado no `canvas` (sem lib), baixado como `progresso-<título>.png` | R12 |
| `hooks/useCopyFeedback.ts` | copia na área de transferência e devolve "Link copiado" por 2 s | R5, R6 |
| `components/ShareProgressCard/` | o cartão: título, "Colecionador: @…", percentual, barra, "(x de total cartas)", "Faltam y…", os três totais, "VALOR ESTIMADO", "DESTAQUES DA COLEÇÃO NO CARD" e "Atualizado …" — frame `1160-25301`; usado no modal e na página pública | R3, R11, R14, R15 |
| `components/ShareQrCode/` | "QR Code Rápido", "Escaneamento em encontros e ligas.", "Ampliar QR" (abre o `Modal` com o código maior); única peça que importa a `qrcode` (ADR-094), por import dinâmico | R13 |
| `components/EmptyAlbumShareDialog/` | "Compartilhar um álbum vazio?", com o título, "Cancelar", "✕" e "Compartilhar mesmo assim", sobre o `ConfirmDialog` — frame `1160-26693` | R7, R11 |
| `components/ShareProgressModal/` | "COMPARTILHAR PROGRESSO DO ÁLBUM", subtítulos, cartão, link com "Copiar Link", aviso do link, redes, "Baixar imagem", "Compartilhar Link Público", QR, opção das faltantes (`Switch`/`Checkbox` do frame) com "Salvo automaticamente", estado da coleção privada e do nome de usuário, carregando e erro, "Fechar" e "✕" — frame `1160-25301` | R2–R6, R8, R10–R16 |
| `components/ShareProgressButton/` | liga o botão do cabeçalho: com total e 0 possuídas abre o alerta, senão o modal — frame `1160-23696` | R2, R7, R11 |
| `album-detail/components/AlbumDetailHeader/` | troca o `Button` desabilitado de "Compartilhar progresso" pelo `ShareProgressButton` (o "⋯" continua desabilitado) | R2 |
| `pages/SharedAlbumPage/` | página pública com o `ShareProgressCard` e, com a opção ligada, a grade das faltantes; `NotFoundPage` no `404`; sem frame, no estilo do cartão (L10) | R9, R16 |
| `collection.routes.ts` · `src/routes/paths.ts` · `app/router.tsx` · `index.ts` | `sharedAlbum: '/u/:username/albuns/:albumId'` e `sharedAlbumPathFor`; rotas públicas da coleção (`collectionPublicRoutes`) no `PublicLayout` | R9 |

- **Estados:** carregando e erro do modal com `LoadingState` e `ErrorState` (ADR-041); a página pública com
  `LoadingState`, `ErrorState` e `NotFoundPage`.
- **Componentes reaproveitados de `src/components/`:** `Modal`, `ConfirmDialog`, `Button`, `Switch`, `Checkbox`, `Icon`,
  `CardThumb`, `LoadingState`, `ErrorState`, `NotFoundPage`; do `album-detail/`, `albumProgressOf` e os formatos de
  moeda de `album-detail.format.ts`.
- **Tokens:** medidas do frame que o `tokens.css` não tem entram como `--size-share-*`.

## Testes

| Critério | O que o teste verifica | Onde |
|---|---|---|
| CA1 | 44 de 54: cartão com título, "@ana.colecionadora", "81% Concluído", "(44 de 54 cartas)", "Faltam 10 cartas para completar", os três totais e o link | `collection-album-share.service.spec.ts` · `ShareProgressModal.spec.tsx` · integração |
| CA2 | "Copiar Link" grava na área de transferência e mostra "Link copiado" por 2 s (timers falsos) | `ShareProgressModal.spec.tsx` · `useCopyFeedback.spec.ts` |
| CA3 | "Compartilhar Link Público" chama `navigator.share`; sem suporte, copia com "Link copiado"; WhatsApp, X e Facebook abrem `window.open` com a URL de cada rede | `ShareProgressModal.spec.tsx` · `album-share.links.spec.ts` |
| CA4, CA5 | total 54 e 0 possuídas: alerta com o título; "Cancelar" e "✕" fecham sem abrir o modal; "Compartilhar mesmo assim" abre com 0% | `ShareProgressButton.spec.tsx` · `EmptyAlbumShareDialog.spec.tsx` |
| CA6, CA14 | rota pública sem token com a lista das faltantes (opção ligada) e sem ela (desligada); a página mostra e esconde a lista | `collection-album-share.service.spec.ts` · integração · `SharedAlbumPage.spec.tsx` |
| CA7 | `PATCH false`, depois `GET`: continua `false`; no modal, desligar, fechar e abrir mantém desligada | integração · `ShareProgressModal.spec.tsx` |
| CA8 | "Fechar" e "✕" fecham o modal e a página do álbum continua igual | `ShareProgressModal.spec.tsx` |
| CA9 | sem token `401`; `ADMIN` `403`; álbum de outro cliente `404 COLLECTION_ALBUM_NOT_FOUND` | integração · `collection-album-share.routes.spec.ts` |
| CA10–CA12 | print em 1280 px igual aos frames `1160-23696`, `1160-25301` e `1160-26693`; sem quebra em 320, 360, 768, 1024, 1366 e 1920 px | validação no navegador (ADR-060, item 5) e GIF Figma × sistema no PR |
| CA13 | coleção privada: modal com link, QR, redes e imagem desabilitados e "Ligue Coleção pública para compartilhar"; rota pública `404 SHARED_ALBUM_NOT_FOUND` e a página mostra "não encontrado" | `ShareProgressModal.spec.tsx` · integração · `SharedAlbumPage.spec.tsx` |
| CA15 | cartas possuídas com médias 10, 50, 30 e 20: destaques na ordem 50, 30, 20; empate pelo número; carta sem venda fora | `collection-album-prices.spec.ts` · integração |
| R12, R13 | "Baixar imagem" gera um `blob` PNG e dispara o download; o QR codifica o link e "Ampliar QR" abre o código maior | `album-share.image.spec.ts` · `ShareQrCode.spec.tsx` |

## Quando a CCD012 entrar

A CCD012 foi feita em paralelo, noutra pilha (`feature/118-compartilhar-colecao`, sobre a `feature/114-listar-album`).
Esta story não depende dela para compilar: só lê `collections.is_public`. Na hora do código (01/12), a CCD012 já tinha
as rotas `GET /collections/shared/:username` e `GET /collections/shared/:username/albums/:albumId/cards` no router de
`/collections`, antes do `authenticate`, a página `/u/:username` em `collectionPublicRoutes` e as peças em
`src/features/collection/sharing/` (`sharing.links.ts`, `hooks/useCopyFeedback.ts`, `sharing.image.ts`), mais o
`Switch size="sm"`. Ao juntar as duas (rebase da `feature/126` sobre o `develop` com a CCD012, ou o contrário):

1. **Rotas públicas do backend:** as duas usam `/collections/shared`, sem caminho repetido (a da CCD020 é
   `/:username/albums/:albumId`; a da CCD012, `/:username` e `/:username/albums/:albumId/cards`). Depois do merge, o
   `sharedAlbumsModule` pode virar duas linhas no router da CCD012, antes do `authenticate`.
   O nome de usuário difere: a CCD012 só normaliza, e a CCD020 responde `400` fora do formato; fica uma regra só.
2. **Privacidade:** a leitura de `is_public` e do `username` passa a usar a consulta da CCD012 (busca da coleção pública
   pelo nome de usuário), sem duas consultas para a mesma regra. O `collectionPublic` do `GET .../share` continua igual
   ao `isPublic` do `GET /collections/me/sharing` da CCD012.
3. **Rotas do frontend:** `/u/:username` (CCD012) e `/u/:username/albuns/:albumId` (CCD020) ficam no mesmo
   `collectionPublicRoutes`. A página do álbum pode ganhar um link "Ver coleção" para `/u/:username`, se o PO quiser
   (não é requisito hoje).
4. **Peças repetidas:** os links das redes, o "Link copiado" e o PNG no `canvas` existem nas duas. A primeira que entrar
   no `develop` define o lugar (`src/features/collection/shared/` ou `src/lib/share/`) e a outra passa a importar de lá.
5. **Seed:** se a CCD012 também ligar uma coleção no seed, fica uma ligação só.
6. **Coleção privada:** a decisão de Daniel para a L12 da CCD012 (perfil público sem os álbuns) vale para `/u/:username`;
   a página do álbum continua com o `404` do R16 até a decisão da L12 desta spec.

## Decisões técnicas

- **Link montado no navegador** (`window.location.origin`), e não pela API: o `FRONTEND_URL` do backend é opcional e
  cai no primeiro `CORS_ORIGIN` ou em `''` (`src/config/env.ts`), e o link é determinístico (L6), então nada precisa
  ser gravado nem calculado no servidor.
- **Um cartão, três usos:** `ShareProgressCard` desenha o modal e a página pública; o PNG desenha os mesmos campos no
  `canvas`. Os números vêm de `buildCard` no backend e do `albumProgressOf` no frontend, os mesmos do cabeçalho
  (CCD019).
- **Imagem no `canvas`, sem lib** (como o plano da CCD012): texto, barra e totais. As imagens dos destaques entram com
  `crossOrigin = 'anonymous'`; se o storage não responder com CORS, o PNG sai sem elas (registrar no PR se acontecer).
- **QR Code pela biblioteca `qrcode`** (nenhuma no `package.json`; gerar o QR à mão não é razoável), só no navegador e
  embrulhada no `ShareQrCode`: dependência nova do frontend, registrada no
  [ADR-094](../../docs/ADR/ADR-094-qr-code-do-link-gerado-no-navegador.md) (`Proposto`, T12).
- **Rota pública registrada antes do `collectionModule`** em `src/routes.ts`, pelo `router.use(authenticate)` do router
  de `/collections`.
- **Valor estimado numa função só:** a conta privada do `CollectionAlbumDetailService` (CCD019) vira
  `collection-album-prices.ts`, usada pelo detalhe e pelo compartilhar, sem SQL novo.
