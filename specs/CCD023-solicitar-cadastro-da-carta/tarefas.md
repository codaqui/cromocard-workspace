# Tarefas — CCD023 Solicitar Cadastro da Carta

- **Plano:** [plano.md](plano.md) · **User story:** AB#156
- Ordem de execução de cima para baixo. `[P]` = pode ser feita em paralelo com a anterior.
- As branches dos apps saem do `origin/develop` (a CCD064, a CCD103 e a CCD021 já entraram). As da CCD010 saem destas.

## Backend — `apps/cromocard-backend`, branch `feature/156-solicitar-cadastro-da-carta`

- [x] **T1** · Criar validator e erros da solicitação de carta — R4, R5, R6, R10 · AB#1087
  - Pronto quando: `createCatalogRequestSchema` recusa obrigatório ausente com `400 VALIDATION_ERROR` e `InvalidReferenceError` responde `422 INVALID_REFERENCE`.
- [x] **T2** · Criar repository das opções e da gravação da solicitação — R5, R7, R12, R14 · AB#1088
  - Pronto quando: traz álbuns ativos com editora e franquia, confere as referências, grava `CARD` `PENDING` e pagina as solicitações do cliente.
- [x] **T3** · Criar service de solicitar cadastro da carta — R5–R8, R10, R12, R14 · CA1, CA3, CA4, CA12 · AB#1089
  - Pronto quando: `customer-catalog-requests.service.spec.ts` cobre completo, sem verso, sem franquia, franquia do álbum, referência inválida e a lista do cliente, com 90% de cobertura.
- [x] **T4** · Criar endpoints GET /catalog-requests/options, POST /catalog-requests e GET /me/catalog-requests — R1 · CA1–CA4, CA8, CA12 · AB#1090
  - Pronto quando: as rotas aparecem no `/docs` e `tests/integration/customer-catalog-requests.spec.ts` cobre `200`, `201` (aprovável pela CCD064), `400`, `401`, `403` e `422`.
- [x] **T5** · Liberar o upload de imagem para cliente e vendedor — R6 · CA5, CA13 · AB#1091
  - Pronto quando: `tests/integration/uploads.spec.ts` cobre o cliente na pasta `requests` com `201`, `400`, `403` (outra pasta) e `413`.

## Frontend — `apps/cromocard-frontend`, branch `feature/156-solicitar-cadastro-da-carta`

- [x] **T6** [P] · Criar tipos, api, queries, schema e textos da solicitação de carta — R4–R8, R10, R14 · AB#1092
  - Pronto quando: o typecheck passa e `card-request.schemas.spec.ts` e `customer-requests.api.spec.ts` cobrem os obrigatórios e as chamadas.
- [x] **T7** · Criar formulário de solicitar cadastro da carta — R4–R6, R10–R12 · CA2, CA3, CA5, CA10, CA12, CA13 · AB#1093
  - Pronto quando: `CardRequestForm.spec.tsx` e `RequestPhotoField.spec.tsx` cobrem erros por campo sem perder o preenchido, a franquia travada pelo álbum e a foto recusada; print em 1280 px igual ao frame `1160-24389`.
  - Desvio: o `Select` compartilhado ganhou o ícone à direita (`trailingIcon`), para o globo do idioma do frame, e o `Icon`
    ganhou a lâmpada da dica, o fone da ajuda e a ampulheta de "Em análise".
- [x] **T11** · Criar prévia no catálogo e Minhas solicitações — R13, R14 · AB#156
  - Pronto quando: `RequestPreview.spec.tsx` e `MyRequestsPanel.spec.tsx` cobrem a prévia ao digitar, sem preço, e as 3 últimas com o status.
  - Desvio: a prévia ao digitar ficou coberta por `card-request.summary.spec.ts` e `CardRequestPage.spec.tsx` (R13), sem
    um `RequestPreview.spec.tsx` próprio.
- [x] **T8** · Criar confirmação Solicitação enviada — R8, R9, R11 · CA1, CA6, CA11 · AB#1094
  - Pronto quando: `RequestSentDialog.spec.tsx` cobre o resumo e "Solicitar Outra Carta"; print em 1280 px igual ao frame `1160-24932`.
- [x] **T9** · Criar página e rota /cartas/solicitar com o link do modal — R1–R3, R11, R14 · CA1, CA6, CA7, CA9, CA14 · AB#1095
  - Pronto quando: `CardRequestPage.spec.tsx`, `AddCardModal.spec.tsx` e `CatalogCardsTab.spec.tsx` cobrem a navegação e o envio; prints em 1280 px iguais aos frames `1160-24389` e `1160-28449` e sem quebra em 320/360/768/1024/1366/1920 px.
  - Desvio: os links do modal (`1160-28449`) e da busca sem resultado (`1112-4356`) já existiam (CCD021 e CCD024) e só
    trocaram o destino em construção pela página; ficaram cobertos pelos testes, sem print novo. A rota de "Solicitar
    álbum" (`/albuns/solicitar`) e a de "Minhas solicitações" (`/solicitacoes`, L18) ficam em construção.

## Fechamento — workspace

- [ ] **T10** · Atualizar os ponteiros `apps/*` e marcar a spec como `Implementada` · AB#1096
  - Pronto quando: os PRs dos apps estão mergeados em `develop` e o índice de `specs/README.md` foi atualizado.

## Cobertura

| Requisito | Tarefas |
|---|---|
| R1 | T4, T9 |
| R2, R3 | T9 |
| R4 | T1, T6, T7 |
| R5 | T1, T2, T3, T6, T7 |
| R6 | T1, T3, T5, T6, T7 |
| R7 | T2, T3, T6 |
| R8 | T3, T6, T8 |
| R9 | T8 |
| R10 | T1, T3, T6, T7 |
| R11 | T7, T8, T9 |
| R12 | T2, T3, T7 |
| R13 | T11 |
| R14 | T2, T3, T6, T9, T11 |
