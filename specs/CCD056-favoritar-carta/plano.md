# Plano — CCD056 Favoritar Carta

- **Spec:** [spec.md](spec.md), aprovada em 28/11/2026 (decisões L1–L7); L8 e L9 em 29/11/2026, vindas da CCD055; L10 do PO
  em 30/11/2026, na revisão de codaqui/cromocard-frontend#44
- **Repositórios:** backend (de `origin/develop`) · frontend (empilhado sobre a CCD053, `feature/1294-visualizar-notificacoes`, e a CCD072, `feature/1352-comprar`)
- **Data:** 2026-11-28 (refeito depois das decisões; o plano de 22/11 dependia da base da CCD055; rotas e "Carregar mais" em 29/11) · **Autor:** Daniel Andrade

## Solução

A CCD056 cria a base de favoritos (L7): a tabela `favorites` inteira, com os índices parciais e o `CHECK` do ADR-078,
e o módulo `/me/favorites` genérico por tipo (ADR-078, item 6), com um Strategy por alvo (`favorite-targets.ts`) em que só o alvo `cards`
existe por enquanto. No frontend, o `FavoriteButton` entra no perfil da carta (`1112-4615`) e no detalhe do anúncio
(`1112-5772`), e a aba "Meus Favoritos" da central de Notificações & Favoritos (CCD053) ganha a lista de cartas
(`675-10296`). O visitante continua no "Entre para continuar" da CCD030 (`LoginRequiredDialog`), que já devolve à
página de origem.

## Dependências

- **CCD030** (em `develop`): perfil público da carta, `LoginRequiredDialog` e `GET /cards/:id`.
- **CCD053** (frontend #41, aberto): a central com as abas "Central de Notificações" e "Meus Favoritos" e a rota `/favoritos`.
- **CCD072** (frontend #43, aberto): o detalhe do anúncio com o botão "Favoritar" que hoje abre o "Em construção".
- `cards.status` já está no `schema.prisma` (CCD106).

## Dados

| Tabela | Já no `schema.prisma`? | Migration | Observação |
|---|---|---|---|
| `favorites` | não | `create_favorites_table` | model `Favorite` e enum `FavoriteType` (`ALBUM`, `CARD`, `GROUP`) como no DBML, FKs para `users`, `albums`, `cards` e `groups`; em SQL: os três índices únicos parciais `(user_id, <alvo>) WHERE deleted_at IS NULL` e o `CHECK` de alvo único conforme o `type` (ADR-078) |
| `cards`, `albums`, `listings` | sim | — | leitura: disponibilidade (R8), cartão (R12) e o `card_id` do anúncio (R11, no frontend) |

## Regras

- **Alvo carta** (R8): inexistente, excluída ou `status = DRAFT` → `404 CARD_NOT_FOUND`, nada gravado.
- **Favoritar** (R4, R7): `INSERT … ON CONFLICT DO NOTHING` contra o índice parcial; responde `{ favorited: true }` também quando já existia.
- **Remover** (R6): `deleted_at = now()` no favorito ativo; sem favorito ativo, `204` do mesmo jeito (idempotente).
- **Lista** (R9, R12, R14, R16): favoritos ativos de cartas ainda públicas (`ACTIVE`, não excluídas), mais recentes primeiro, 20 por página (ADR-011), que a tela soma com "Carregar mais"; `q` (até 90 caracteres) filtra pelo nome sem diferenciar maiúsculas e acentos (`translate(lower(...))` + `LIKE`); `pageSize` vai até 100, com 20 por padrão; o menor preço vem da service de anúncios (`CardPricesReader.lowestPricesByCards`): anúncio ativo, com estoque e de vendedor ativo (R12).
- **Resumo** (R13): contagem de favoritos ativos por tipo, só com alvos ainda públicos; `ALBUM` e `GROUP` contam o que houver (hoje 0).

## Contrato da API

Rotas em `/api/v1/me/favorites`, com o `PUT` de favoritar como exceção registrada ao ADR-011 (ADR-078, item 6; L9).
`:type` aceita só `cards` nesta spec (a CCD055 e a CCD057 acrescentam `albums` e `groups`).

```ts
FavoriteState = { favorited: boolean }
FavoriteCardItem = {
  id: string; favoritedAt: string;
  card: { id: string; name: string; number: string | null; frontImageUrl: string | null; album: { id: string; title: string } | null };
  lowestListingPrice: string | null; // "1750.00", money como string (padrão da CCD030)
}
FavoritesSummary = { cards: number; albums: number; groups: number; total: number }
```

| Método e caminho | Sucesso | Erros | Requisitos |
|---|---|---|---|
| `GET /api/v1/me/favorites/:type/:id` | `200` `{ data: FavoriteState }` | `400 VALIDATION_ERROR`, `401`, `403 FORBIDDEN` (administrador, L10) | R5, R17 |
| `PUT /api/v1/me/favorites/:type/:id` | `200` `{ data: FavoriteState }` | `400 VALIDATION_ERROR`, `401`, `403 FORBIDDEN` (administrador, L10), `404 CARD_NOT_FOUND` | R1, R4, R7, R8, R17 |
| `DELETE /api/v1/me/favorites/:type/:id` | `204` | `400 VALIDATION_ERROR`, `401`, `403 FORBIDDEN` (administrador, L10) | R6, R17 |
| `GET /api/v1/me/favorites/:type?q=&page=&pageSize=` | `200` `{ data: FavoriteCardItem[], meta }` | `400 VALIDATION_ERROR`, `401`, `403 FORBIDDEN` (administrador, L10) | R9, R12, R14, R16, R17 |
| `GET /api/v1/me/favorites/summary` | `200` `{ data: FavoritesSummary }` | `401`, `403 FORBIDDEN` (administrador, L10) | R13, R17 |

## Backend — `apps/cromocard-backend`

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `database/schema.prisma` · `database/migrations/<data>_create_favorites_table/` | model, enum, índices parciais e `CHECK` em SQL | R4, R7 |
| `src/domains/notifications/favorites/favorites.{routes,controller,service,repository,validator,swagger,errors,module}.ts` | módulo autenticado `/me/favorites` (`basePath` do módulo e caminhos do Swagger) | R1, R4–R9, R12–R14, R16 |
| `src/domains/notifications/favorites/favorite-targets.ts` | Strategy por tipo: o alvo `cards` (disponibilidade e coluna) | R4, R8 |
| `src/routes.ts` | registra o módulo | — |
| `database/seeds/favorites.seed.ts` · `data/favorites.json` | 3 cartas favoritas da Ana, uma sem anúncio | R9, R12 |

## Frontend — `apps/cromocard-frontend`

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `src/features/notifications/favorites/favorites.{api,queries,types,labels,format}.ts` | chamadas em `/me/favorites`, cache (React Query, a lista com `useInfiniteQuery`) e textos | R5, R6, R8, R13–R16 |
| `src/features/notifications/favorites/components/FavoriteButton/` · `hooks/useFavoriteToggle.ts` | "Favoritar" / "♥ Favoritada", confirmação e aviso; visitante → `LoginRequiredDialog` | R1–R3, R5, R6, R8, R11 |
| `src/features/catalog/hooks/useCardProfileActions.ts` · `CardMarketStats` | troca o "Disponível em breve." pelo botão | R3, R5 |
| `src/features/marketplace/listings/components/ListingPurchasePanel/` · `marketplace.routes.ts` | botão com o `card.id` do anúncio; sai o "Em construção" | R11 |
| `src/features/notifications/favorites/components/FavoriteCardsList/` · `FavoriteCardItem/` · `FavoritesToolbar/` · `hooks/useFavoriteCardsPage.ts` | abas com contagem, busca, cartões, "Carregar mais", vazio, sem resultado, carregando e erro | R6, R9, R12–R16 |
| `src/features/notifications/pages/FavoritesPage/` · `notifications.routes.ts` · `NotificationsHeader` · `NotificationTabs` | página `/favoritos` na central; "Itens Salvos" com o total | R9, R13 |

## Testes

| Critério | O que o teste verifica | Onde |
|---|---|---|
| CA1 | grava `CARD` com só o `card_id`; botão favoritado e confirmação | `favorites.service.spec.ts` · `tests/integration/favorites.spec.ts` · `FavoriteButton.spec.tsx` |
| CA2 | remove pelo botão e pelo ♥ da lista | integração · `FavoriteButton.spec.tsx` · `FavoriteCardsList.spec.tsx` |
| CA3 | duas chamadas simultâneas, um ativo; favoritar de novo cria outra linha; `CHECK` recusa dois alvos | integração (`favorites.repository.spec.ts`) |
| CA4 | `DRAFT` e excluída → `404`, nada gravado; aviso na tela | service · integração · `FavoriteButton.spec.tsx` |
| CA5, CA11 | visitante → "Entre para continuar" → volta à página; `401` sem token; botão do anúncio favorita a carta | `FavoriteButton.spec.tsx` · `ListingPurchasePanel.spec.tsx` · integração |
| CA6, CA7, CA12–CA14 | lista, ordem, preço ou "Sem anúncios", Comprar, contagens, busca, vazio, carregando e erro | service · integração · `FavoritesPage.spec.tsx` · `FavoriteCardsList.spec.tsx` |
| CA16 | 25 favoritas: a primeira página traz 20 e `meta.totalPages` 2; a tela mostra "Carregar mais", soma as 25 e o botão some | integração · `FavoritesPage.spec.tsx` · `favorites.api.spec.ts` |
| L9 | as rotas respondem em `/api/v1/me/favorites` e o caminho antigo `/api/v1/favorites` responde `404` | integração · `favorites.api.spec.ts` |
| CA8–CA10, CA15 | prints em 1280 px iguais aos frames; sem quebra em 375/768/1024 px | validação no navegador (ADR-060, item 5) |

## Decisões técnicas

- ADR-078 (índice parcial, `CHECK`, idempotência e as rotas em `/me/favorites` com o `PUT` como exceção ao ADR-011).
- Frontend em `src/features/notifications/favorites/`, montado na rota `/favoritos` da central da CCD053, espelhando o domínio `notifications/favorites` do backend, como o componente "Notificações e Favoritos" do C4 (ver Desvios).

## Desvios durante o código (28 e 29/11/2026)

- **Pasta do frontend:** a feature ficou em `src/features/notifications/favorites/`, espelhando o `notifications/favorites` do
  backend. Numa feature `favorites` separada, a página de favoritos importaria o cabeçalho e as abas da central, e a central
  importaria o resumo dos favoritos, o que cria importação circular entre features. A página fica em
  `notifications/pages/FavoritesPage/`, ao lado da central, por causa do limite de dois níveis de `../` do ESLint.
- **Menor preço:** em vez de calcular no SQL dos favoritos, a service de favoritos pede os preços em lote à service de
  anúncios (`CardPricesReader.lowestPricesByCards`), que usa a mesma regra do perfil da carta (anúncio ativo, com estoque e de
  vendedor ativo). Um domínio não lê o repository de outro.
- **"Comprar" no cartão:** abre `/cartas/:id#anuncios`, e o perfil da carta passou a rolar até a seção de anúncios quando a URL
  tem `#anuncios` (`useScrollToListingsOnHash`).
- **Rota de álbuns e grupos:** `/favoritos/albuns` e `/favoritos/grupos` ficam em construção (CCD055 e CCD057). Sai a rota
  `/anuncios/:id/favoritar`, que levava ao "Em construção".

## Mudanças de 29/11/2026 (decisões da CCD055)

- **Rotas** (L9): o módulo sai de `/favorites` para `/me/favorites` (ADR-078, item 6); o `PUT` de favoritar continua, como
  exceção registrada ao ADR-011. O frontend troca a base das chamadas em `favorites.api.ts`.
- **"Carregar mais"** (L8, R16): a lista de cartas passa a `useInfiniteQuery`, pedindo `page` de 20 em 20, e a
  aba mostra "Carregar mais" enquanto `meta.page < meta.totalPages`.
- **Aba Álbuns** (R13): a CCD055 troca o "Em construção" de `/favoritos/albuns` pela aba de álbuns.
