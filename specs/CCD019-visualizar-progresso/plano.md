# Plano — CCD019 Visualizar Progresso

> Refeito em 01/12/2026 sobre o código atual, com a spec aprovada (decisões de Lucca Rocha). Substitui o plano de
> 22/11/2026, que gravava o progresso em `user_albums.progress_percentage` e criava uma rota só do progresso.

- **Spec:** [spec.md](spec.md), Aprovada (L1–L12)
- **Repositórios:** backend e frontend lidos da branch `feature/120-marcar-carta-como-possuo` (CCD014, sobre a
  `feature/119-visualizar-cartas` da CCD013), e, só para conferir, `feature/114-listar-album` (CCD008, sobre a
  `feature/113-visualizar-resumo-da-colecao` da CCD007)
- **Data:** 2026-12-01 · **Autor:** Daniel Andrade

## Solução

O progresso é calculado na hora, pelas cartas marcadas (CCD014 L12, CCD007 L21, CCD055 L13): cartas `OWNED` ou
`DUPLICATE` do álbum, cada uma uma vez, sobre `albums.total_cards`. O detalhe do álbum (CCD013) já devolve no
`GET /collections/me/albums/:albumId` o `totalCards` e as contagens das abas (`counts.owned`), e a marcação (CCD014) já
reescreve essas contagens no cache da tela, na hora (otimista) e com a resposta da API. Por isso esta story não cria rota
nem consulta nova para o progresso: o cabeçalho do detalhe lê o mesmo cache e se atualiza sem recarregar (R8).

O que falta e esta story entrega:

- **Backend:** o detalhe passa a devolver as cópias extras do álbum (`counts.extraCopies`, para "REPETIDAS", R10) e o
  valor estimado do álbum (`estimatedValue`, para "VALOR ESTIMADO", pela função da CCD007, L10). As contagens são as da
  função `countAlbumCards`, que a marcação também devolve, então o `PATCH` da CCD014 passa a trazer `extraCopies` sem
  mudar de código.
- **Frontend:** no cabeçalho do detalhe, o painel "Progresso do Álbum" com a barra e os quatro indicadores do frame
  `1160-23696`, mais o estado "Progresso indisponível" (R6, L8, L12). O percentual inteiro, arredondado para baixo (L3),
  sai de uma função pura da tela.

"Meus álbuns" e o Início (R4, R5, R11, R12) já mostram o progresso nos PRs da CCD008 e da CCD007 (frontend #66 e #64,
backend #89 e o resumo da CCD007 no `develop`). Essas telas estão em outra pilha de branches e não entram nos PRs desta
story; o que falta nelas fica como pendência (L11, T13).

## Dependências

- **CCD013** (backend #92, frontend #68): `GET /collections/me/albums/:albumId`, `CollectionAlbumNotFoundError`
  (`404 COLLECTION_ALBUM_NOT_FOUND`), `AlbumDetailHeader` e `AlbumDetailPage`.
- **CCD014** (backend #97, frontend #73): `countAlbumCards` na marcação, o cache otimista (`changeCounts`,
  `writeMarking`, `countsAfterMarking`) e o `albumProgress` de `collection-progress.ts`.
- **CCD007** (backend no `develop`): `CollectionPrices.averagePrices`, a média de venda das cartas numa janela, usada
  no valor estimado (L10).
- **CCD008 e CCD007** (frontend #66 e #64): os cartões de "Meus álbuns" e o "Álbum em destaque" do Início.
- Os PRs desta story ficam empilhados sobre a `feature/120-marcar-carta-como-possuo` nos dois apps.

## Dados

| Tabela | Já no `schema.prisma`? | Migration | Observação |
|---|---|---|---|
| `albums` | sim (`totalCards`) | — | total do álbum; 0 = progresso indisponível (R6, L2) |
| `collection_cards` | sim | — | só leitura: possuídas (`OWNED`/`DUPLICATE`, uma vez cada) e cópias extras (`quantity − 1` das `DUPLICATE`) |
| `cards` | sim | — | `album_id` liga a marcação ao álbum; só as cartas visíveis entram (`visibleCardSql`) |
| `price_history` | sim | — | média de venda dos últimos 30 dias, pela função da CCD007 (L10) |
| `user_albums` | sim | — | só o vínculo do álbum com a coleção; `progress_percentage` não é lido (CCD014 L12) |

Nenhuma migration.

## Regras

- **Possuídas** (R2, L1): cartas distintas do álbum com `OWNED` ou `DUPLICATE` e `deleted_at` nulo (`counts.owned`).
- **Total** (R2, L2): `albums.total_cards` (`totalCards`), e não a contagem das cartas cadastradas (`counts.all`).
- **Percentual** (R2, R7, L3): `floor(possuídas × 100 ÷ total)`, calculado pelos inteiros, nunca pelo `progressPercentage`
  de 2 casas da marcação; 100 só com todas as cartas. A barra usa a proporção exata, limitada a 100%.
- **Faltam e FALTANTES** (R3, R10, L4): `total − possuídas`, nunca negativo (não é `counts.missing`, que conta as cartas
  cadastradas).
- **REPETIDAS** (R10): cópias além da primeira, `Σ (quantity − 1)` das cartas `DUPLICATE` (CCD014 L4).
- **VALOR ESTIMADO** (R10, L10): soma da média de venda dos últimos 30 dias das cartas possuídas do álbum, cada carta uma
  vez, com a mesma função da CCD007; carta sem venda não soma.
- **Indisponível** (R6, L8, L12): com `totalCards` = 0, o painel mostra "Progresso indisponível" sem barra nem percentual;
  "NO ÁLBUM" mostra só "<x> cartas" e "FALTANTES" mostra "—".
- **Quem vê** (R1, L9): a rota do detalhe já exige login, recusa o `ADMIN` com `403` e responde `404` ao álbum fora da
  coleção.

## Contrato da API

Convenções do ADR-011: `/api/v1`, `{ data }`, JSON camelCase, erros `{ error, message, details? }`. Nenhuma rota nova.

### `GET /api/v1/collections/me/albums/:albumId` (CCD013) — R1–R3, R6, R7, R10

- **Acesso:** `authenticate` + `authorize('CUSTOMER', 'SELLER')` (já existe).
- **Muda:** `counts` ganha `extraCopies`, e o álbum ganha `estimatedValue` (reais, 2 casas, `"0.00"` sem venda).

  ```json
  { "data": { "albumId": "uuid", "title": "Copa do Mundo 2026", "publisher": "Panini", "coverUrl": null,
              "totalCards": 54, "category": { "id": "uuid", "name": "Futebol" },
              "counts": { "all": 54, "owned": 44, "missing": 10, "duplicateCards": 6, "extraCopies": 6 },
              "estimatedValue": "12785.00", "collectionAlbums": [] } }
  ```

- **Erros** (sem mudança):

  | Status | `error` | Quando | Requisito |
  |---|---|---|---|
  | 400 | `VALIDATION_ERROR` | `albumId` não é uuid | R1 |
  | 401 | `UNAUTHORIZED` | sem token | R1 (CA7) |
  | 403 | `FORBIDDEN` | papel `ADMIN` | R1 (L9) |
  | 404 | `COLLECTION_ALBUM_NOT_FOUND` | álbum inexistente, excluído ou fora da coleção do cliente | R1 (CA7) |

### `PATCH /api/v1/collections/me/cards/:cardId` (CCD014) — R8

- `album.counts` ganha `extraCopies`, porque vem da mesma `countAlbumCards`. O resto da resposta não muda.

## Backend — `apps/cromocard-backend`

Domínio `src/domains/collection/`, no modelo de `src/domains/users/` (ADR-004).

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `collection-album-detail.repository.ts` | `countAlbumCards` soma `extraCopies`; `findOwnedCardIds(scope)` lista as cartas possuídas visíveis do álbum | R10 |
| `collection-album-detail.service.ts` + `.spec.ts` | `getAlbum` devolve `estimatedValue`, pela `CollectionPrices.averagePrices` na janela de 30 dias que o detalhe já usa | R10 (L10) |
| `collection-album-detail.module.ts` | injeta `PrismaCollectionPrices` | R10 |
| `collection-album-detail.swagger.ts` · `collection-card-marking.swagger.ts` | documentam `extraCopies` e `estimatedValue` no `/docs` | R10 |
| `tests/integration/collection-progress.spec.ts` | novo: o detalhe com 44 de 54, as cópias extras, o valor estimado, o álbum sem total, o `PATCH` trazendo as contagens novas e o `401`/`404` | CA1, CA4–CA7 |

## Frontend — `apps/cromocard-frontend`

Feature `src/features/collection/album-detail/`, no modelo de `src/features/users/` (ADR-040).

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `album-detail.types.ts` | `AlbumCardCounts.extraCopies`; `CollectionAlbum.estimatedValue` | R10 |
| `album-detail.progress.ts` + `.spec.ts` | novo: `albumProgressOf(totalCards, counts)` (disponível, percentual inteiro, proporção da barra, possuídas, faltam) e `extraCopiesAfterMarking` para a previsão otimista | R2, R3, R6–R8, R10 |
| `album-detail.labels.ts` | `albumProgressTexts`: "Progresso do Álbum:", "<n>% Concluído", "<x> de <total> cartas colecionadas (Faltam apenas <y> cartas)", "Progresso indisponível", "NO ÁLBUM", "FALTANTES", "REPETIDAS", "VALOR ESTIMADO", "cartas (<n>%)", "para fechar", "a mais", com singular | R3, R6, R10 |
| `components/AlbumProgressPanel/` | novo: ícone, rótulo, percentual, texto da direita e barra — frame `1160-23696`; com o total 0, só "Progresso indisponível" (L8) | R3, R6, R7, R9 |
| `components/AlbumStats/` | novo: os quatro indicadores com ícone, rótulo, número e unidade — frame `1160-23696` (L12 no indisponível) | R10, R9 |
| `components/AlbumDetailHeader/` | o bloco do cabeçalho ganha o painel e os indicadores, abaixo da capa e do título | R3, R10, R9 |
| `album-detail.queries.ts` | a previsão otimista da marcação também move `extraCopies` (o resto das contagens já se move) | R8 |
| `pages/AlbumDetailPage/AlbumDetailPage.spec.tsx` | CA6: marcar uma carta muda o cabeçalho de 44 para 45 de 54 sem recarregar | R8 |

- **Rotas:** nenhuma nova.
- **Estados:** carregando e erro já são da página (CCD013); o indisponível fica dentro do painel e dos indicadores.
- **Tokens:** medidas do frame que o `tokens.css` não tem entram como `--size-album-progress-*`.

## Testes

| Critério | O que o teste verifica | Onde |
|---|---|---|
| CA1 | 44 de 54: barra em 44/54, "81%", "44 de 54 cartas colecionadas (Faltam apenas 10 cartas)"; a API devolve `owned` 44 e `totalCards` 54 | `album-detail.progress.spec.ts` · `AlbumProgressPanel.spec.tsx` · integração |
| CA2, CA3, CA9–CA12 | cartões de "Meus álbuns" e destaque do Início | testes e evidências dos PRs da CCD008 e da CCD007 (frontend #66 e #64) |
| CA4 | `totalCards` 0: "Progresso indisponível", sem barra e sem percentual, no detalhe | `AlbumProgressPanel.spec.tsx` · `AlbumStats.spec.tsx` · integração (contagens com total 0) |
| CA5 | sem possuídas: "0%", barra vazia e "0 de 54 cartas colecionadas" | `album-detail.progress.spec.ts` · `AlbumProgressPanel.spec.tsx` |
| CA6 | marcar Possuo leva o cabeçalho de 44 para 45 de 54 sem recarregar; o `PATCH` devolve as contagens novas | `AlbumDetailPage.spec.tsx` · integração |
| CA7 | sem token `401`; álbum fora da coleção `404 COLLECTION_ALBUM_NOT_FOUND` | integração |
| CA8 | print em 1280 px igual ao frame `1160-23696` no cabeçalho e na barra; sem quebra em 320, 360, 768, 1024, 1366 e 1920 px | validação no navegador (ADR-060, item 5) e GIF Figma × sistema no PR |

## Decisões técnicas

- **Sem rota nem consulta própria do progresso.** O cabeçalho lê o `totalCards` e as contagens do detalhe, o mesmo cache
  que a marcação já move na hora; uma consulta separada ficaria atrasada em relação às abas e duplicaria a rota. O
  `CA7` vale pela rota do detalhe.
- **Sem gravar `user_albums.progress_percentage`.** O plano antigo recalculava a coluna; a CCD014 (L12), a CCD007 (L21)
  e a CCD055 (L13) decidiram calcular na hora. Esta story não lê nem grava a coluna. A `feature/120` ainda grava a coluna
  e a `feature/114` ainda a lê em "Meus álbuns": fica registrado no PR para quem juntar as pilhas.
- **Uma regra só por app.** No backend, a fórmula de 2 casas é o `albumProgress` de `collection-progress.ts` (CCD014),
  com cópias em `percentageOf` (`collection.service.ts`, `feature/1315-favoritar-album`) e na leitura da coluna da
  `feature/114`. No frontend, o percentual inteiro é o `albumProgressOf` desta story, com o `formatPercent` de
  `collection.format.ts` (CCD007/CCD008) fazendo o mesmo arredondamento sobre o `progressPercentage`. Quando as pilhas se
  juntarem, as cópias passam a chamar essas duas funções.
- **Valor estimado pela função da CCD007** (L10): `CollectionPrices.averagePrices(cartas possuídas, janela de 30 dias)`,
  sem SQL novo. A `feature/114` tem o mesmo cálculo agrupado por álbum (`averagePricesByAlbum`); ao juntar as pilhas, o
  detalhe pode passar a usá-lo.
