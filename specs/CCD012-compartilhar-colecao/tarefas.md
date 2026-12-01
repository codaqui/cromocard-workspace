# Tarefas — CCD012 Compartilhar Coleção

- **Plano:** [plano.md](plano.md) · **User story:** AB#118
- Ordem de execução de cima para baixo. `[P]` = pode ser feita em paralelo com a anterior.
- Tasks no Azure criadas em 22/11/2026 (Sprint 08); revistas em 01/12/2026 com o plano novo, mantendo os IDs e os `AB#`.

## Backend — `apps/cromocard-backend`, branch `feature/118-compartilhar-colecao` (sobre `feature/114-listar-album`)

- [x] **T1** · Criar repository, validações e erros do compartilhamento da coleção — R3, R8, R9, R15 · AB#1014
  - Pronto quando: o repository grava `is_public` e `share_link` (liberando o valor velho de outra coleção), acha o dono
    público pelo nome de usuário, o `findPage` aceita `albumId` e o `collection.validator.spec.ts` cobre os schemas novos.
- [x] **T2** · Criar services do link, da coleção pública e da página compartilhada — R3, R8, R9, R14, R15 · CA1, CA2, CA5, CA6, CA13, CA15 · AB#1015
  - Pronto quando: `collection-sharing.service.spec.ts` e `shared-collection.service.spec.ts` cobrem CA1, CA2, CA5, CA6,
    CA13 e CA15.
- [x] **T3** · Criar endpoints de compartilhamento e da coleção compartilhada — R1, R3, R8, R9, R15 · CA1, CA2, CA5–CA7, CA12–CA15 · AB#1016
  - Pronto quando: as 5 rotas aparecem no `/docs`, `/shared/*` responde sem token e
    `tests/integration/collection-sharing.spec.ts` cobre CA1, CA2, CA5–CA7 e CA12–CA15.

## Frontend — `apps/cromocard-frontend`, branch `feature/118-compartilhar-colecao` (sobre `feature/114-listar-album`)

- [x] **T4** [P] · Criar types, api, queries e links das redes do compartilhamento — R3–R6, R9 · CA4 · AB#1017
  - Pronto quando: o typecheck passa e `sharing.links.spec.ts` cobre o link exibido e os links de WhatsApp, X e Facebook.
- [x] **T5** · Criar modal Compartilhar coleção com cópia, redes, imagem e coleção pública — R3–R8, R10–R14 · CA1, CA3–CA5, CA8, CA9, CA12, CA13 · AB#1018
  - Pronto quando: `ShareCollectionDialog.spec.tsx` e `sharing.image.spec.ts` cobrem CA1, CA3, CA4, CA5, CA8, CA12, CA13 e
    o PNG, e o print em 1280 px fica igual ao frame `1160-9616`, sem quebra de 320 a 1920 px.
- [x] **T6** · Acrescentar o botão Compartilhar coleção no Início e em Meus álbuns — R2, R11 · CA10, CA11 · AB#1019
  - Pronto quando: o botão abre o modal nas duas páginas, o "Em construção" de `/colecao/compartilhar` saiu, e o print em
    1280 px fica igual aos frames `1122-17812` e `1160-23080`, sem quebra de 320 a 1920 px.
- [x] **T7** · Criar página pública da coleção compartilhada — R9, R15 · CA6, CA14, CA15 · AB#1020
  - Pronto quando: `/u/:username` abre sem login no `PublicLayout`, `SharedCollectionPage.spec.tsx` cobre CA6, CA14 e
    CA15, e a tela segue o estilo do perfil público (sem frame, L3), sem quebra de 320 a 1920 px.

Desvios do plano, registrados no `plano.md`: os arquivos `sharing.snapshot.ts` e os hooks `useCopyFeedback` e
`useShareCollection` (T5), o `size="sm"` do `Switch` (T5) e o ícone `shareOutline` (T6).

## Fechamento — workspace

- [ ] **T8** · Atualizar os ponteiros `apps/*` e marcar a spec como `Implementada` · AB#1021
  - Pronto quando: os PRs dos apps estão mergeados em `develop` e o índice de `specs/README.md` foi atualizado.

## Cobertura

| Requisito | Tarefas |
|---|---|
| R1 | T3 |
| R2 | T6 |
| R3 | T1, T2, T3, T4, T5 |
| R4, R5, R6, R7 | T4, T5 |
| R8 | T1, T2, T3, T5 |
| R9 | T1, T2, T3, T4, T7 |
| R10 | T5 |
| R11 | T5, T6 |
| R12, R13 | T5 |
| R14 | T2, T5 |
| R15 | T1, T2, T3, T7 |
