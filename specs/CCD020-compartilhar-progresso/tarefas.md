# Tarefas — CCD020 Compartilhar Progresso

- **Plano:** [plano.md](plano.md) · **User story:** AB#126
- Ordem de execução de cima para baixo. `[P]` = pode ser feita em paralelo com a anterior.
- Refeitas em 01/12/2026 sobre o código atual; os IDs e os `AB#` das Tasks de 22/11/2026 continuam. As tarefas novas
  (T11–T15) ainda não têm Task no Azure.
- Os PRs dos apps saem da `feature/125-visualizar-progresso` (CCD019) e ficam empilhados sobre ela. A CCD012 não é
  pré-requisito: ao entrar, siga **Quando a CCD012 entrar** no plano.

## Docs — workspace

- [x] **T1** · Registrar no DBML a coluna da opção de mostrar as faltantes — R8 · AB#1062
  - Feito antes deste plano (L8): `user_albums.show_missing_on_share` nos `.dbml` 01 e 03, no README do DER e no
    diagrama de classes (`AlbumUsuario.mostrarFaltantesNoLink`), com o ADR-088 `Proposto`.
- [x] **T12** · Registrar ADR da biblioteca de QR Code no frontend — R13
  - Feito: [ADR-094](../../docs/ADR/ADR-094-qr-code-do-link-gerado-no-navegador.md) `Proposto` (biblioteca `qrcode`),
    com o índice de `docs/ADR/README.md`. A T15 segue o ADR; se o PO recusar, o R13 volta para a spec como lacuna.

## Backend — `apps/cromocard-backend`, branch `feature/126-compartilhar-progresso` (de `feature/125-visualizar-progresso`)

- [x] **T2** · Criar migration da opção de mostrar as faltantes — R8 · AB#1063
  - Pronto quando: `UserAlbum.showMissingOnShare` (`boolean`, default `true`) está no `schema.prisma`, a migration
    `add_show_missing_on_share_to_user_albums` aplica num banco limpo e o `migrate diff` sai vazio.
- [x] **T11** [P] · Ligar a coleção pública do seed — R16
  - Pronto quando: `collection.seed.spec.ts` confere `isPublic = true` na coleção do seed. Se a CCD012 já tiver feito, nada a fazer.
  - Desvio: a única coleção do seed é a da Elisa (`elisa@cromocard.dev`, `elisa.raras`), não a da Ana, que não tem
    coleção; ficou pública a da Elisa. O estado da coleção privada aparece nos testes e, no app, desligando a coluna no
    banco local (a CCD012 não mexeu no seed).
- [x] **T13** · Extrair o valor estimado e calcular as cartas em destaque — R14 · CA15
  - Pronto quando: `collection-album-prices.spec.ts` cobre a soma das médias, a carta sem venda, as três maiores, o
    empate pelo número e menos de três; o `collection-album-detail.service.spec.ts` da CCD019 continua verde usando a
    função nova.
- [x] **T3** · Criar validator, erros e repository do compartilhamento — R1, R3, R8, R9, R14–R16 · AB#1064
  - Pronto quando: o validator recusa `albumId` fora de uuid, `username` fora do formato e corpo sem booleano ou com campo
    a mais; o repository acha o álbum pelo dono e por `username` + `albumId` (sem excluídos), lê `isPublic`,
    `showMissingOnShare` e `updatedAt`, grava a opção e reusa `countAlbumCards` e `findCardsPage(scope, 'MISSING')`.
- [x] **T4** · Criar service do cartão, do link e da página pública — R3, R8, R9, R14–R16 · CA1, CA6, CA13–CA15 · AB#1065
  - Pronto quando: `collection-album-share.service.spec.ts` cobre 44/54 com repetidas e valor, 0 possuídas, total 0,
    sem `username`, opção ligada e desligada na página pública, coleção privada (`404 SHARED_ALBUM_NOT_FOUND`) e o álbum
    fora da coleção (`404 COLLECTION_ALBUM_NOT_FOUND`).
- [x] **T5** · Criar endpoints GET e PATCH /collections/me/albums/:albumId/share e GET /users/:username/albums/:albumId/progress — R1, R8, R9 · CA6, CA7, CA9, CA13, CA14 · AB#1066
  - A rota pública ficou `GET /collections/shared/:username/albums/:albumId` (plano, Contrato da API); o título segue o
    da Task no Azure.
  - Pronto quando: as três rotas aparecem no `/docs`, o `sharedAlbumsModule` está registrado antes do `collectionModule`
    e `tests/integration/collection-album-share.spec.ts` cobre `200`, `400`, `401`, `403`, os dois `404`, a opção
    persistida e os destaques.

## Frontend — `apps/cromocard-frontend`, branch `feature/126-compartilhar-progresso` (de `feature/125-visualizar-progresso`)

- [x] **T6** [P] · Criar tipos, api, queries e textos do compartilhamento — R2–R9, R13–R16 · AB#1067
  - Pronto quando: o typecheck passa, `album-share.queries.spec.tsx` cobre a opção otimista com rollback no erro e
    `album-share.labels.spec.ts` cobre os textos do modal, do alerta, do cartão, da coleção privada, do nome de usuário,
    do "Link copiado" e da página pública, com singular.
- [x] **T14** · Criar os links das redes, a cópia com "Link copiado" e a imagem PNG do cartão — R4–R6, R12 · CA2, CA3
  - Pronto quando: `album-share.links.spec.ts` cobre o link do álbum e as URLs de WhatsApp, X e Facebook,
    `useCopyFeedback.spec.ts` cobre os 2 s e a falha da área de transferência, e `album-share.image.spec.ts` gera um PNG
    com os campos do cartão.
- [x] **T15** · Criar o QR Code rápido com "Ampliar QR" — R13
  - Pronto quando: a `qrcode` entrou como o ADR-094 diz e `ShareQrCode.spec.tsx` cobre o QR do link, "Ampliar QR" abrindo o código
    maior e o estado desabilitado da coleção privada.
- [x] **T7** · Criar botão Compartilhar progresso e o alerta de álbum vazio — R2, R7, R11 · CA4, CA5, CA10, CA12 · AB#1068
  - Pronto quando: o botão do `AlbumDetailHeader` deixa de estar desabilitado, `ShareProgressButton.spec.tsx` e
    `EmptyAlbumShareDialog.spec.tsx` cobrem 0 possuídas, 1 de 200 (0% arredondado, sem alerta), total 0 (L13) e > 0; print em 1280 px igual aos frames `1160-23696` e
    `1160-26693`, sem quebra em 320, 360, 768, 1024, 1366 e 1920 px, com o GIF Figma × sistema de cada frame.
- [x] **T8** · Criar modal de compartilhar progresso — R2–R6, R8, R10–R16 · CA1–CA3, CA7, CA8, CA11, CA13, CA15 · AB#1069
  - Pronto quando: `ShareProgressCard.spec.tsx` e `ShareProgressModal.spec.tsx` cobrem o cartão de 44/54 com valor,
    destaques e "Atualizado", copiar, redes, compartilhamento nativo, "Baixar imagem", a opção salva ao mudar, a coleção
    privada, o pedido de nome de usuário, carregando, erro e fechar; print em 1280 px igual ao frame `1160-25301`
    (onde o frame não desenha, no estilo da tela: L1, L2, L7), sem quebra em 320, 360, 768, 1024, 1366 e 1920 px, com o
    GIF Figma × sistema.
- [x] **T9** · Criar página pública do progresso do álbum e a rota /u/:username/albuns/:albumId — R9, R16 · CA6, CA13, CA14 · AB#1070
  - Pronto quando: `SharedAlbumPage.spec.tsx` cobre com e sem faltantes e o `404`, sem login; sem quebra em 320, 360,
    768, 1024, 1366 e 1920 px (sem frame, L10).

- Desvios do frontend em relação ao plano (01/12/2026): o modal ficou em `ShareProgressModal/` com as peças
  `ShareLinkBox`, `ShareOptions`, `ShareBlockedNotice` e `ShareFooter` (as redes e "Baixar imagem" no rodapé, à esquerda
  de "Fechar", porque o frame não as desenha); o progresso do álbum entra em `album-share.progress.ts` (reexporta o
  `albumProgressOf` da CCD019, pela regra de import do ESLint); o `ShareProgressButton` sai pelo `index.ts` da feature
  para o `AlbumDetailHeader`; o `OverlayDialog` ganhou as variantes `share` e `alert` e o `ConfirmDialog` a `alert`; o
  QR é desenhado em SVG a partir da `create()` da `qrcode` (ADR-094). O interruptor do frame é o `Switch` padrão
  (44 × 24) com o trilho escuro, e não o `size="sm"` da CCD012.

## Fechamento — workspace

- [ ] **T10** · Atualizar os ponteiros `apps/*` e marcar a spec como `Implementada` · AB#1071
  - Pronto quando: os PRs dos apps estão mergeados em `develop` e o índice de `specs/README.md` foi atualizado.

## Cobertura

| Requisito | Tarefas |
|---|---|
| R1 | T3, T4, T5 |
| R2 | T6, T7, T8 |
| R3 | T3, T4, T6, T8 |
| R4 | T6, T8, T14 |
| R5, R6 | T6, T8, T14 |
| R7 | T6, T7 |
| R8 | T1, T2, T3, T4, T5, T6, T8 |
| R9 | T3, T4, T5, T6, T9 |
| R10 | T8 |
| R11 | T7, T8 |
| R12 | T8, T14 |
| R13 | T6, T8, T12, T15 |
| R14 | T3, T4, T8, T13 |
| R15 | T3, T4, T8 |
| R16 | T3, T4, T5, T6, T8, T9, T11, T15 |
