# Tarefas — CCD030 Visualizar Detalhes

- **Plano:** [plano.md](plano.md) · **User story:** AB#163
- Ordem de execução de cima para baixo. `[P]` = pode ser feita em paralelo com a anterior.
- A T12 cria antes o mínimo das dependências (decisão de 23/11/2026, no plano).

## Backend — `apps/cromocard-backend`, branch `feature/163-visualizar-detalhes`

- [x] **T12** · Criar `cards.status`, `card_conditions`, `listings` e `price_history` no schema, com migration e seed — R8, R13 · AB#163
  - Pronto quando: `prisma migrate` aplica e o schema bate com o DBML.
- [x] **T1** · Criar validator e repository do perfil público da carta — R3, R5, R13 · AB#1106
  - O `404` reaproveita o `CardNotFoundError` de `catalog.errors.ts`.
  - Pronto quando: `findPublicById` traz identificação e fotos e ignora excluída e rascunho.
- [x] **T2** · Criar leitura dos anúncios ativos da carta — R7, R8 · CA2 · AB#1107
  - Contrato dividido com a CCD079 (`pageSize` padrão 10, `sort=price`, `excludeListingId`).
  - Pronto quando: `listings.service.spec.ts` cobre ordem por menor preço, pausado de fora, contagem e menor preço.
- [x] **T3** · Criar service do perfil da carta — R3–R5, R13 · CA1 · AB#1108
  - Pronto quando: `cards.service.spec.ts` cobre o perfil completo, sem preço (`null`, L2) e o `404`, com 90% de cobertura.
- [x] **T4** · Criar endpoints GET /cards/:id e GET /cards/:cardId/listings — R1, R7, R13 · CA1, CA2, CA8 · AB#1109
  - Pronto quando: as rotas aparecem no `/docs` e `tests/integration/cards-profile.spec.ts` responde `200` sem token, `404` para rascunho e `400` para id inválido.

## Frontend — `apps/cromocard-frontend`, branch `feature/163-visualizar-detalhes`

- [x] **T5** [P] · Criar tipos, api, queries e textos do perfil da carta — R3–R5, R10–R12 · AB#1110
  - Pronto quando: o typecheck passa e `card-profile.api.spec.ts` cobre as duas chamadas.
- [x] **T6** · Criar galeria, preços e identificação do perfil da carta — R3–R5, R14 · CA1, CA9 · AB#1111
  - Pronto quando: `CardGallery.spec.tsx`, `CardMarketStats.spec.tsx` e `CardIdentification.spec.tsx` passam; print em 1280 px igual ao frame `1112-4615` e sem quebra em 375/768/1024 px.
- [x] **T7** · Criar lista de anúncios disponíveis da carta — R7–R9, R12, R14, R16, R18 · CA2, CA3, CA7, CA9, CA13, CA15 · AB#1112
  - Pronto quando: `CardListingsList.spec.tsx` cobre a ordem, "Ver anúncio", vazia e o botão do vendedor; print em 1280 px igual ao frame `1112-4615` e sem quebra em 375/768/1024 px.
- [x] **T8** · Criar modal Entre para continuar com retorno para a carta — R11, R14 · CA4, CA5, CA11 · AB#1113
  - Reaproveita o `LoginRequiredDialog` da CCD002 (feature `auth`); se a CCD030 entrar antes, cria o componente lá.
  - Pronto quando: `LoginRequiredDialog.spec.tsx` cobre as três saídas e o retorno; print em 1280 px igual ao frame `1112-5461` e sem quebra em 375/768/1024 px.
- [x] **T9** · Criar página e rota /cartas/:id com o histórico de preços — R1, R2, R6, R10, R14, R15, R17 · CA1, CA4–CA6, CA9, CA12, CA14 · AB#1114
  - Pronto quando: `CardProfilePage.spec.tsx` cobre visitante, logado, carregando, erro e `404`; print em 1280 px igual aos frames `1112-4615` e `1112-5038` e sem quebra em 375/768/1024 px.
- [x] **T10** · Ligar os cartões da busca, do marketplace e da Home ao perfil da carta — R2 · CA1 · AB#1115
  - Transferida (L17): sai da CCD030 e passa para a CCD001, a CCD002 e a CCD068, que ligam o cartão a `cardProfilePathFor(id)` quando cada lista for feita.
  - Pronto quando: o clique nos cartões existentes leva a `/cartas/:id`, coberto nos testes de cada lista.

## Fechamento — workspace

- [x] **T11** · Atualizar os ponteiros `apps/*` e marcar a spec como `Implementada` · AB#1116
  - Pronto quando: os PRs dos apps estão mergeados em `develop` e o índice de `specs/README.md` foi atualizado.
  - Prints do DER: não mudam. A CCD030 só acrescentou `indexes` no `01-diagrama-entidades.dbml` e no
    `03-der-completo.dbml`, e o dbdiagram.io não desenha índices no diagrama; os `.png` atuais continuam valendo.

## Cobertura

| Requisito | Tarefas |
|---|---|
| R1 | T4, T9 |
| R2 | T9, T10 |
| R3, R5 | T1, T3, T5, T6 |
| R4 | T3, T5, T6 |
| R6 | T9 |
| R7, R8 | T2, T4, T7 |
| R9 | T7 |
| R10 | T5, T9 |
| R11 | T5, T8 |
| R12 | T5, T7 |
| R13 | T1, T3, T4 |
| R14 | T6, T7, T8, T9 |
| R15, R17 | T9 |
| R16, R18 | T7 |
