# Plano — CCD011 Remover Álbum

> Feito sobre a spec em Rascunho: as lacunas L1–L9 estão decididas por Lucca Rocha (30/11/2026), mas a aprovação da
> spec ainda não foi registrada. O código segue estas decisões; se a aprovação mudar alguma, o plano é revisto antes do
> merge.

- **Spec:** [spec.md](spec.md), em Rascunho, com as lacunas L1–L9 decididas
- **Repositórios:** backend na branch `feature/117-remover-album` empilhada sobre a `feature/114-listar-album` da CCD008
  (codaqui/cromocard-backend#89); frontend na `feature/117-remover-album` empilhada sobre a `feature/115-buscar-album`
  da CCD009, que sai da `feature/114-listar-album` (codaqui/cromocard-frontend#66), porque as duas mexem em
  `MyAlbumsPage` e nos rótulos; relidos em 01/12/2026
- **Data:** 2026-11-22 (revisado em 2026-12-01) · **Autor:** Daniel Andrade

## Solução

O menu "⋮" do cartão em "Meus álbuns" (CCD008) tem "Remover da minha coleção", que abre o modal "Remover o álbum da sua
coleção?". Ao confirmar, o frontend chama `DELETE /api/v1/collections/me/albums/:albumId`, que, numa transação, preenche
`deleted_at` do `user_albums` (zerando o `progress_percentage`) e das `collection_cards` das cartas do álbum. O frontend
leva o cliente para "Meus álbuns" com o aviso "Álbum removido da sua coleção" e invalida as consultas da coleção (lista,
resumo e cartas), que voltam sem o álbum.

## Dependências

- **CCD007** (#86 e #64) e **CCD008** (#89 e #66), em revisão: domínio `collection`, `user_albums` e `collection_cards`
  no `schema.prisma`, a página "Meus álbuns", o cartão `CollectionAlbumCard`, o `AlbumOptionsMenu` (hoje com links para
  páginas em construção) e a query `useMyAlbums`.
- **CCD009** (frontend): o PR do frontend desta story vai empilhado sobre o dela.
- **CCD013** (detalhe do álbum, em construção): o "⋯" do detalhe (frame `1160-26090`) entra com ela, reaproveitando o
  `AlbumOptionsMenu` desta story. Até lá, a parte do detalhe de R2, R5 e CA10 fica pendente.
- **CCD022** (adicionar álbum à coleção): ainda não existe escrita em `user_albums`. Quem readicionar restaura a linha
  (ADR-015, item 7): o `progress_percentage` já fica 0 na remoção e as `collection_cards` continuam excluídas (R9). O CA9
  de ponta a ponta depende dela; aqui, o teste de integração mostra que restaurar o vínculo não traz as marcações.
- **CCD035**: "Resetar progresso", o outro item do mesmo menu, continua levando à página em construção.

## Dados

| Tabela | Já no `schema.prisma`? | Migration | Observação |
|---|---|---|---|
| `user_albums` | sim (CCD007) | — | `deleted_at = now()` e `progress_percentage = 0` (R4, R9) |
| `collection_cards` | sim (CCD007) | — | `deleted_at = now()` nas marcações das cartas do álbum (`cards.album_id`), inclusive de carta em rascunho (R4) |
| `albums`, `cards` | sim | — | não mudam: o álbum continua no catálogo (R4) |

Nenhuma coluna nova.

## Regras

- **Só da coleção do cliente** (R1): o `updateMany` do `user_albums` filtra a coleção do cliente, o `album_id` e
  `deleted_at` nulo; se não mudou nenhuma linha, a transação para e a API responde `404` (álbum fora da coleção ou já
  removido). Um update condicional, sem ler antes, para duas remoções ao mesmo tempo não passarem as duas.
- **Exclusão lógica** (R4, ADR-015): na mesma transação, `updateMany` em `collection_cards` da coleção com
  `card.albumId` e `deleted_at` nulo. Sem o filtro de carta visível do catálogo: a marcação de carta em rascunho também
  sai. As marcações de outros álbuns não mudam (CA3).
- **Progresso** (R9): `progress_percentage = 0` na remoção. O modal promete que as marcações são apagadas, e a linha
  restaurada pela CCD022 já volta com 0%.
- **Anúncios** (L7): não mudam.
- **Leituras** (R11, L8): resumo (CCD007), lista (CCD008) e cartas já filtram `user_albums.deleted_at` e
  `collection_cards.deleted_at`; o teste de integração confere o resumo depois da remoção.
- **Aviso e destino** (R5, R10, L4, L6): depois do `204`, o cliente vai para `/albuns` com o estado de navegação do
  aviso, e "Meus álbuns" mostra "Álbum removido da sua coleção" com o `Toast`. O aviso sai do estado da navegação
  (não de um `useState` inicial), para aparecer também quando o cliente já está em `/albuns`, e fechar o aviso limpa o
  estado. A navegação acontece no `onSuccess` do `useMutation`, antes de invalidar as consultas, enquanto o cartão
  ainda está na tela.
- **Erro** (R7): a mensagem da API aparece dentro do modal (`errorMessage` do `ConfirmDialog`) e o álbum continua na
  lista.
- **Cancelar e "✕"** (R6, L9): fecham o modal sem chamar a API.

## Contrato da API

Convenções do ADR-011.

### `DELETE /api/v1/collections/me/albums/:albumId` — R1, R4, R9

- **Acesso:** `authenticate` + `authorize('CUSTOMER', 'SELLER')` (L1)
- **Entrada:** `albumId` (uuid) no caminho
- **Sucesso:** `204`, sem corpo
- **Erros:**

  | Status | `error` | Quando | Requisito |
  |---|---|---|---|
  | 400 | `VALIDATION_ERROR` | `albumId` não é uuid | R1 |
  | 401 | `UNAUTHORIZED` | sem token | R1 |
  | 403 | `FORBIDDEN` | papel `ADMIN` (L1) | R1 |
  | 404 | `COLLECTION_ALBUM_NOT_FOUND` | álbum fora da coleção do cliente ou já removido | R1 |
  | 404 | `COLLECTION_NOT_FOUND` | a coleção do cliente foi excluída (como nos outros endpoints da coleção) | R1 |

## Backend — `apps/cromocard-backend`

Domínio `src/domains/collection/`.

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `collection.errors.ts` (novo) | `CollectionAlbumNotFoundError` (`404`, `COLLECTION_ALBUM_NOT_FOUND`) | R1 |
| `collection.validator.ts` + `.spec.ts` | `collectionAlbumParamsSchema` (`albumId` uuid) | R1 |
| `collection-albums.repository.ts` | `removeAlbum({ collectionId, albumId, removedAt })`: a transação com os dois `updateMany`; devolve se removeu | R4, R9 |
| `collection-albums.service.ts` + `.spec.ts` | `removeAlbum(userId, albumId)`: acha a coleção, remove e lança o `404` quando não removeu | R1, R4 |
| `collection.controller.ts` · `collection.routes.ts` | `removeAlbum` e `DELETE /me/albums/:albumId`, com `204` | R1 |
| `collection.swagger.ts` | a rota no `/docs`, com os erros | R1 |
| `tests/integration/collection-remove-album.spec.ts` (novo) | rota de ponta a ponta | CA2, CA3, CA5, CA9 (parte), CA11 |

## Frontend — `apps/cromocard-frontend`

Feature `src/features/collection/`.

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `collection.api.ts` + `.spec.ts` | `removeAlbum(albumId)` | R4 |
| `collection.queries.ts` + `.spec.tsx` | `useRemoveAlbum(onRemoved)`: chama `onRemoved` e invalida `collectionKeys.all` no `onSuccess` | R5, R11 |
| `collection.labels.ts` | textos do modal (frame `1160-27915`) e o aviso | R3, R10 |
| `hooks/useAlbumRemovedNotice.ts` + `.spec.tsx` (novo) | o estado de navegação do aviso, a leitura dele em "Meus álbuns" e o fechar que limpa o estado | R5, R10 |
| `components/RemoveAlbumDialog/` (novo) | `Modal` com "Remover o álbum da sua coleção?", o texto do frame com o nome do álbum, "Cancelar", "Remover álbum" (o vermelho de ação, `--color-danger-action`, como o `ListingActionDialog`) e o "✕"; erro da API no modal; ao remover, vai para `/albuns` com o aviso; frame `1160-27915` | R3, R5–R8, R10 |
| `components/OverlayDialog/` (comum) | variante `confirm`: 500 px, borda azul, respiro de 28 px, título de 20 px e texto de 14 px, como o frame `1160-27915`; só acrescenta, nenhum outro modal muda | R8 |
| `styles/tokens.css` | `--size-dialog-confirm`, `--size-album-menu`, `--color-warning-action` e `--color-danger-link`, com as medidas e as cores dos frames | R8 |
| `components/AlbumOptionsMenu/` (CCD008) | "Remover da minha coleção" vira um `menuitem` botão que fecha o menu e abre o `RemoveAlbumDialog`; itens sem ícone, "Resetar progresso" em âmbar e "Remover da minha coleção" em vermelho, como o menu do frame `1160-26090` (L3) | R2, R8 |
| `pages/MyAlbumsPage/` (CCD008) | o `Toast` do aviso, também com a coleção vazia depois de remover o último álbum | R5, R10 |
| `collection.routes.ts` · `routes/paths.ts` (+ specs) | sai a página em construção `/albuns/:id/remover` (`paths.albumRemove`) | R2 |

- **Componentes reaproveitados:** `Modal` (com o "✕"), `Button`, `Toast`, `Icon`.

## Testes

| Critério | O que o teste verifica | Onde |
|---|---|---|
| CA1 | o "⋮" abre o menu e "Remover da minha coleção" abre o modal com o aviso das marcações | `AlbumOptionsMenu.spec.tsx` · `RemoveAlbumDialog.spec.tsx` |
| CA2 | `204`, `deleted_at` nas duas tabelas, álbum no catálogo, lista sem o álbum; na tela, a lista sem o álbum e o aviso | `collection-albums.service.spec.ts` · integração · `MyAlbumsPage.spec.tsx` |
| CA3 | marcações do outro álbum intactas | integração |
| CA4 | "Cancelar" e "✕" fecham sem chamar a API | `RemoveAlbumDialog.spec.tsx` |
| CA5 | `404` fora da coleção e já removido, `401` sem token, `403` do `ADMIN`, `400` sem uuid | `collection-albums.service.spec.ts` · integração |
| CA6 | API fora do ar: mensagem de erro no modal e álbum na lista | `RemoveAlbumDialog.spec.tsx` · `MyAlbumsPage.spec.tsx` |
| CA7, CA8 | prints em 1280 px lado a lado com `1160-26090` (o menu, no "⋮" do cartão) e `1160-27915`; 320, 360, 768, 1024, 1366 e 1920 px sem quebra | revisão visual com o seed |
| CA9 | (parte desta story) restaurar o vínculo removido devolve o álbum com 0% e sem as marcações | integração; de ponta a ponta com a CCD022 |
| CA10 | (parte de "Meus álbuns") o aviso aparece em `/albuns` depois de remover; do detalhe, com a CCD013 | `MyAlbumsPage.spec.tsx` · `useAlbumRemovedNotice.spec.tsx` |
| CA11 | depois de remover, o resumo conta um álbum a menos e as cartas sem as do álbum removido | integração |

## Decisões técnicas

- `DELETE` no vínculo (`/me/albums/:albumId`) e não no álbum: o recurso removido é o álbum da coleção, e o catálogo não
  muda (ADR-011, ADR-015).
- As duas exclusões lógicas vão numa transação, com o `404` tirado da contagem do update condicional, para o álbum não
  sair da lista com as marcações ainda ativas e para duas remoções ao mesmo tempo não passarem as duas.
- O modal usa o `Modal` com a variante nova `confirm`, e não o `ConfirmDialog`: o `ConfirmDialog` só tem as variantes `default` (512 px, título de 24 px, sem borda) e `compact` (sem o "✕"), e nenhuma fica igual ao frame.
- O aviso vai pelo estado da navegação até "Meus álbuns", como o aviso do anúncio (`ListingDetailPage`), porque a
  remoção pode partir do detalhe (CCD013) e o cartão some da lista assim que ela recarrega.
