# Plano — CCD035 Resetar Progresso do Álbum

> Refeito em 01/12/2026 sobre o código atual, com a spec aprovada (decisões de Lucca Rocha). Substitui o plano de
> 22/11/2026, feito antes do detalhe do álbum (CCD013), da marcação (CCD014) e do progresso (CCD019) existirem.

- **Spec:** [spec.md](spec.md), Aprovada (L1–L6)
- **Repositórios:** backend e frontend lidos da branch `feature/125-visualizar-progresso` (CCD019, sobre a
  `feature/120-marcar-carta-como-possuo` da CCD014 e a `feature/119-visualizar-cartas` da CCD013), e, só para conferir,
  `feature/117-remover-album` (CCD011, sobre a `feature/114-listar-album` da CCD008)
- **Data:** 2026-12-01 · **Autor:** Daniel Andrade

## Solução

O "⋯" do cabeçalho do detalhe do álbum (hoje desabilitado, L12 da CCD013) vira o menu do frame `1160-26090`, com
"Resetar progresso" e "Remover da minha coleção". "Resetar progresso" abre a confirmação do frame `1160-27304`;
confirmar chama `POST /api/v1/collections/me/albums/:albumId/reset`. Numa transação, a API trava o álbum na coleção do
cliente (a mesma trava da marcação), confere que há carta possuída, preenche `deleted_at` em todas as marcações ativas
das cartas do álbum e zera `user_albums.progress_percentage`. A tela recarrega o cabeçalho e as cartas do álbum, que
voltam em 0% e com todas as cartas "FALTANDO", e mostra o aviso "Progresso do álbum resetado". Marcar de novo uma carta
restaura a mesma linha com o status e a quantidade novos, pelo `PATCH` da CCD014, que já faz isso.

## Dependências

- **CCD013** (backend #92, frontend #68): `GET /collections/me/albums/:albumId`, `COLLECTION_ALBUM_NOT_FOUND`, o
  cabeçalho com o "⋯" e as listas de cartas.
- **CCD014** (backend #97, frontend #73): a trava `FOR UPDATE` da linha de `user_albums`, a `countAlbumCards` e a
  restauração da linha excluída no `PATCH` (CA5, CA9).
- **CCD019** (backend #104, frontend do mesmo empilhamento): o progresso calculado pelas contagens do detalhe; depois
  do reset, ele aparece em 0% sem código novo.
- **CCD011** (frontend #72) e **CCD008** (frontend #66): a confirmação de remover e o "⋮" do cartão de "Meus álbuns",
  na outra pilha (L5, L6).
- Os PRs desta story ficam empilhados sobre a `feature/125-visualizar-progresso` nos dois apps.

## Dados

| Tabela | Já no `schema.prisma`? | Migration | Observação |
|---|---|---|---|
| `collection_cards` | sim | — | reset = `deleted_at` nas marcações ativas das cartas do álbum (R4, R5); re-marcar restaura a linha (R11) |
| `user_albums` | sim | — | travada na transação; `progress_percentage` volta a 0 e a linha continua (R4, R6) |
| `cards` | sim | — | `album_id` escolhe as marcações do álbum |
| `albums` | sim | — | título na confirmação (já vem no detalhe) |

Nenhuma migration.

## Regras

- **Escopo** (R4, R6): só as marcações ativas da coleção do cliente cujas cartas têm `album_id` = o álbum. As de outros
  álbuns, o `user_albums` e os anúncios ficam como estão.
- **Lógico** (R5): `UPDATE … SET deleted_at = now()`, nunca `DELETE`.
- **Sem marcação** (R10, L1): o "tem marcação" é ter carta possuída (`OWNED` ou `DUPLICATE`) visível no álbum, o mesmo
  `counts.owned` que a tela usa para desabilitar o item; a linha `MISSING` sozinha não conta (CCD014 L3). Sem possuída,
  a API responde `422 ALBUM_HAS_NO_MARKINGS` e nada muda.
- **Progresso** (R4): a tela calcula o progresso pelas contagens (CCD019); a API também zera `progress_percentage`,
  porque a pilha atual ainda grava e lê a coluna (CCD014 e CCD008).
- **Concorrência:** a linha de `user_albums` fica travada (`FOR UPDATE`) durante o reset, como na marcação, para um
  reset e uma marcação do mesmo álbum não se cruzarem.
- **Quem reseta** (R1, L4): `CUSTOMER` e `SELLER`; `ADMIN` recebe `403`; álbum fora da coleção, `404`.
- **Remover** (L5): o item "Remover da minha coleção" leva à página em construção da CCD011 nesta pilha.

## Contrato da API

Convenções do ADR-011: ação via `POST /:id/<acao>`, `{ data }`, erros `{ error, message, details? }`.

### `POST /api/v1/collections/me/albums/:albumId/reset` — R1, R4–R6, R10, R11

- **Acesso:** `authenticate` + `authorize('CUSTOMER', 'SELLER')`
- **Entrada:** `albumId` (uuid) no caminho; sem corpo.
- **Sucesso:** `200`, com as marcações excluídas e as contagens do álbum depois do reset (o mesmo formato das contagens
  do detalhe e da marcação):

  ```json
  { "data": { "albumId": "uuid", "resetCards": 50,
              "counts": { "all": 54, "owned": 0, "missing": 54, "duplicateCards": 0, "extraCopies": 0 } } }
  ```

- **Erros:**

  | Status | `error` | Quando | Requisito |
  |---|---|---|---|
  | 400 | `VALIDATION_ERROR` | `albumId` não é uuid | R1 |
  | 401 | `UNAUTHORIZED` | sem token | R1 (CA4) |
  | 403 | `FORBIDDEN` | papel `ADMIN` | R1 (L4) |
  | 404 | `COLLECTION_ALBUM_NOT_FOUND` | álbum inexistente, excluído ou fora da coleção do cliente | R1 (CA4) |
  | 422 | `ALBUM_HAS_NO_MARKINGS` | o álbum não tem carta possuída | R10 (L1) |

## Backend — `apps/cromocard-backend`

Domínio `src/domains/collection/`, no modelo de `src/domains/users/` (ADR-004). Módulo próprio, montado no mesmo
`/collections/me/albums` do detalhe.

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `collection.errors.ts` | `AlbumHasNoMarkingsError` (`422 ALBUM_HAS_NO_MARKINGS`) | R10 |
| `collection-album-reset.repository.ts` | `lockAlbum(userId, albumId, tx)` (trava a linha de `user_albums`), `countAlbumCards` (a da CCD013), `softDeleteMarkings(scope, tx)` e `resetProgress(scope, tx)` | R4–R6 |
| `collection-album-reset.service.ts` + `.spec.ts` | `reset(userId, albumId)`: trava, `404`, `422` sem possuída, exclui logicamente, zera o progresso e devolve as contagens, numa transação | R1, R4–R6, R10 |
| `collection-album-reset.controller.ts` · `.routes.ts` · `.swagger.ts` · `.module.ts` + `routes.ts` | rota `POST /:albumId/reset` com o `albumIdParamSchema` da CCD013, documentada no `/docs` | R1 |
| `tests/integration/collection-album-reset.spec.ts` | reset, outro álbum intacto, `user_albums` mantido, re-marcar restaurando a linha, `401`, `403`, `404` e `422` | CA1, CA2, CA4, CA5, CA9 |

## Frontend — `apps/cromocard-frontend`

Feature `src/features/collection/album-detail/`, no modelo de `src/features/users/` (ADR-040).

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `album-detail.types.ts` · `album-detail.api.ts` | `AlbumReset`; `albumDetailApi.reset(albumId)` | R4 |
| `album-detail.queries.ts` | `useResetAlbumProgress(albumId)`: no sucesso, invalida o cabeçalho e as listas do álbum | R4, R7 |
| `album-detail.labels.ts` | `albumActionsTexts`: "Resetar progresso", "Remover da minha coleção", "Resetar o progresso do álbum?", o texto com o título, "Cancelar", "Progresso do álbum resetado" | R2, R3, R7 |
| `components/AlbumActionsMenu/` | o "⋯" do cabeçalho abre o menu do frame `1160-26090`; "Resetar progresso" desabilitado sem carta possuída (L1); "Remover da minha coleção" leva à página em construção da CCD011 (L5); abre a confirmação e mostra o aviso de sucesso com o `Toast` | R2, R7, R9, R10 |
| `components/ResetProgressDialog/` | a confirmação do frame `1160-27304` sobre o `Modal`, com "Cancelar", "Resetar progresso" e "✕"; erro da API dentro da confirmação | R3, R8, R9 |
| `components/AlbumDetailHeader/` | troca o "⋯" desabilitado pelo `AlbumActionsMenu`; o estilo de desabilitado sem esmaecer fica só no "Compartilhar progresso" | R2 |
| `src/components/OverlayDialog/` · `src/styles/tokens.css` | a variante `confirm` (500 px, borda azul) e os tokens do menu (`--size-album-menu`, `--color-warning-action`, `--color-danger-link`, `--size-dialog-confirm`), iguais aos da `feature/117-remover-album`, para as duas pilhas se juntarem sem conflito; e `--color-reset-action` (`#ef4444`), o vermelho do botão do frame `1160-27304`, mais vivo que o do Remover álbum | R9 |
| `routes/paths.ts` · `collection.routes.ts` | `albumRemove` (`/albuns/:id/remover`) como `underConstructionRoute` da CCD011 (L5) | R2 |

- **Estados:** "Resetar progresso" da confirmação mostra "Resetando…" e trava os botões durante a chamada; erro da API
  aparece na própria confirmação, que continua aberta.
- **Componentes reaproveitados de `src/components/`:** `Modal`, `Button`, `Toast`, `Icon`; `useDismiss` e
  `useMenuKeyboard` de `src/hooks/`.

## Testes

| Critério | O que o teste verifica | Onde |
|---|---|---|
| CA1 | marcações com `deleted_at`, progresso 0 e contagens zeradas; a tela confirma, mostra o aviso e as cartas voltam "FALTANDO" | `collection-album-reset.service.spec.ts` · integração · `AlbumDetailPage.spec.tsx` |
| CA2 | outro álbum intacto e o álbum resetado continua na coleção | service · integração |
| CA3 | "Cancelar" e "✕" fecham sem chamar a API | `ResetProgressDialog.spec.tsx` |
| CA4 | sem token `401`; fora da coleção `404` | integração |
| CA5, CA9 | depois do reset, "Possuo" pelo `PATCH` restaura a linha com 1 unidade e o progresso sobe | integração |
| CA6, CA7 | print em 1280 px igual aos frames `1160-26090` e `1160-27304`; sem quebra em 320, 360, 768, 1024, 1366 e 1920 px | validação no navegador e GIF Figma × sistema no PR |
| CA8 | sem carta possuída, "Resetar progresso" desabilitado; a API responde `422` | `AlbumActionsMenu.spec.tsx` · service · integração |

## Decisões técnicas

- **Ação no álbum da coleção** (`POST …/reset`, ADR-011), e não `DELETE`, porque o álbum continua na coleção (R6).
- **`422` em vez de `200` vazio** sem marcação: a L1 decidiu que o reset sem marcação é recusado; o predicado é o mesmo
  `counts.owned` que desabilita o item na tela.
- **Trava e contagem reaproveitadas da CCD014/CCD013**, para o reset e a marcação do mesmo álbum serem serializados e
  usarem a mesma regra de "possuída".
- **Sem nova consulta de progresso:** depois do reset, a tela recarrega o cabeçalho, e o progresso (CCD019) sai das
  contagens zeradas.
