# Plano — CCD036 Adicionar Carta ao Portfólio

- **Spec:** [spec.md](spec.md), aprovada em 2026-12-01 (Daniel Andrade, com as decisões de Lucca Rocha)
- **Repositórios:** backend · frontend (lidos da `feature/128-adicionar-carta` dos dois apps em 01/12/2026, a CCD022 em
  revisão sobre a CCD014; a CCD017, que cria o `PATCH` com `quantity`, está em `feature/123-adicionar-quantidade`,
  codaqui/cromocard-backend#103)
- **Data:** 2026-12-01 · **Autor:** Daniel Andrade (refeito sobre o código atual; o plano de 22/11 previa o `409` com
  `details.quantity`, o `422 INVALID_QUANTITY` e um `PATCH` próprio, que a CCD022 e a CCD017 já resolvem de outro jeito)

## Solução

O modal "Adicionar carta" (CCD021), aberto pelo "+ Adicionar carta" do detalhe do álbum (CCD013), já adiciona com 1
unidade e mostra o selo "JÁ ESTÁ NA COLEÇÃO" (CCD022). Esta story põe ao lado do "Adicionar" de cada resultado um campo
de quantidade (padrão 1, inteiro de 1 a 999) e manda a quantidade no mesmo `POST /api/v1/collections/me/cards`: a carta
entra como `OWNED` com 1 ou `DUPLICATE` com 2 ou mais. No selo, "Atualizar quantidade" abre o mesmo campo com a quantidade
atual e salva pelo `PATCH /api/v1/collections/me/cards/:cardId` com `{ quantity }` da CCD017, com o aviso "Quantidade
atualizada para <n>". O link "Solicitar cadastro da carta" do rodapé e do vazio já vem da CCD021.

## Dependências

- **CCD022** (`feature/128-adicionar-carta`, em revisão; esta story empilha sobre ela): o `POST /collections/me/cards`, a
  service `collection-card-adding`, o `inCollection` da busca, o `AddCardAction`, o `AddCardToCollectionModal`, a
  mutação `useAddCardToCollection` e o aviso de sucesso.
- **CCD017** (`feature/123-adicionar-quantidade`, codaqui/cromocard-backend#103, em revisão): o `PATCH
  /collections/me/cards/:cardId` com `{ quantity }` e a regra `withQuantity` (1 = `OWNED`, 2 ou mais = `DUPLICATE`). O
  "Atualizar quantidade" chama essa rota; sem o #103 no `develop`, ela responde `400`.
- **CCD021** (no `develop`): o modal, a busca e o link "Solicitar cadastro da carta →" no rodapé e no vazio (R9, L11 da
  CCD021); **CCD023**: o formulário de solicitar (rota `/cartas/solicitar`).
- **CCD013** e **CCD014**: o "+ Adicionar carta" do detalhe do álbum, as abas e o `writeMarking`.
- **CCD019**: a barra de progresso do detalhe (CCD022, L10).

## Dados

| Tabela | Já no `schema.prisma`? | Migration | Observação |
|---|---|---|---|
| `collection_cards` | sim | — | `status` `OWNED` com 1 ou `DUPLICATE` com 2 ou mais, e a `quantity` informada (R6); a linha excluída volta com o status e a quantidade novos (R10) |
| `user_albums` | sim | — | o mesmo da CCD022 (R7, R12) |

Nenhuma migration e nenhuma coluna nova.

## Regras

- **Quantidade** (R5, L4): inteiro de 1 a 999, padrão 1; fora disso, a tela recusa com "Informe um número inteiro de 1 a
  999." e a API responde `400 VALIDATION_ERROR` (CA5), a mesma validação do `PATCH` da CCD017.
- **Status** (R6): 1 unidade = `OWNED`; 2 ou mais = `DUPLICATE` (CCD014, L4).
- **Já na coleção** (R8, L5): o `POST` continua `409 CARD_ALREADY_IN_COLLECTION` (CCD022, L2); a tela oferece "Atualizar
  quantidade", que grava pelo `PATCH` da CCD017. A carta avulsa fica só com o selo (L11).
- O resto (coleção, álbum da carta, carta inválida, restauração e recálculo) é o da CCD022.

## Contrato da API

Convenções do ADR-011.

### `POST /api/v1/collections/me/cards` (CCD022) — R1, R5, R6, R10

- **Entrada:** `{ "cardId": "uuid", "quantity": 2 }`; `quantity` é opcional (padrão 1), inteiro de 1 a 999.
- **Sucesso:** `201` com o mesmo corpo da CCD022: `{ "data": { "card": { "cardId", "status": "DUPLICATE", "quantity": 2 }, "album": { … } | null } }`.
- **Erro novo:** `400 VALIDATION_ERROR` com "Informe um número inteiro de 1 a 999." quando a quantidade não é inteiro de 1 a
  999 (R5, CA5). Os da CCD022 continuam (`401`, `403`, `404 CARD_NOT_FOUND`, `409 CARD_ALREADY_IN_COLLECTION`).

### `PATCH /api/v1/collections/me/cards/:cardId` (CCD017) — R8

Sem mudança: `{ "quantity": 3 }` → `200` com a carta e o álbum (o mesmo corpo da CCD014); `400`, `401`, `403`,
`404 COLLECTION_CARD_NOT_FOUND` e `422 CARD_NOT_OWNED` como no plano da CCD017.

## Backend — `apps/cromocard-backend`

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `collection-card-adding.validator.ts` + `.spec.ts` | `quantity` opcional (padrão 1, inteiro de 1 a 999, com a mensagem da L4) | R5 |
| `collection-card-adding.service.ts` + `.spec.ts` | a carta entra com a quantidade informada e o status dela | R6, R10 |
| `collection-card-adding.controller.ts` · `.swagger.ts` | passa a quantidade e a documenta | R5 |
| `tests/integration/collection-card-adding.spec.ts` | CA1, CA4, CA5, CA9 | R5, R6, R10 |

## Frontend — `apps/cromocard-frontend`

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `collection-cards/collection-cards.schemas.ts` + `.spec.ts` | `cardQuantitySchema` (inteiro de 1 a 999), espelho do validator | R5 |
| `collection-cards/collection-cards.api.ts` · `.queries.ts` · `.labels.ts` | `add` com a quantidade, `updateQuantity` (`PATCH` da CCD017) e `useUpdateCardQuantity`, que grava a carta como o `useAddCardToCollection`; os textos | R5–R8 |
| `collection-cards/components/CardQuantityField/` | o campo de quantidade com o erro, no estilo do campo de busca do modal — frame `1160-28449` | R5, R11 |
| `collection-cards/components/AddCardAction/` | o campo ao lado de "Adicionar"; no selo, "Atualizar quantidade" abre o campo com a quantidade atual, "Salvar" e "Cancelar" (L10); a carta avulsa fica só com o selo (L11) | R5, R8, R11 |
| `collection-cards/hooks/useCardAdding.ts` · `components/AddCardToCollectionModal/` | adicionar com a quantidade e atualizar, com o aviso "Quantidade atualizada para <n>" (L5, L6) | R7, R8 |

- **Estados:** o botão fica desabilitado enquanto grava; erro de validação no próprio campo; erro da API com `Toast`
  `danger` (L10).
- **Componentes reaproveitados:** `Button`, `Toast`; da feature: `AddCardModal`, `writeMarking`.

## Testes

| Critério | O que o teste verifica | Onde |
|---|---|---|
| CA1 | quantidade 2: `DUPLICATE` com 2, progresso sobe e o aviso | `collection-card-adding.service.spec.ts` · integração · `AddCardToCollectionModal.spec.tsx` |
| CA2, CA10 | já com 1: "Atualizar quantidade" salva 3 (ou 2) pelo `PATCH` e avisa "Quantidade atualizada para <n>" | `AddCardAction.spec.tsx` · `AddCardToCollectionModal.spec.tsx` · `collection-cards.queries.spec.tsx` |
| CA3 | sem resultado: "Solicitar cadastro da carta" leva a `/cartas/solicitar` | `AddCardToCollectionModal.spec.tsx` |
| CA4 | linha excluída: volta como `OWNED` com 1 | service · integração |
| CA5 | 0 ou negativa: a tela recusa com a mensagem e a API responde `400` | `CardQuantityField.spec.tsx` · `collection-cards.schemas.spec.ts` · validator · integração |
| CA6 | sem token `401` | integração (CCD022) |
| CA7, CA8 | print em 1280 px igual aos frames `1160-23696` e `1160-28449`; sem quebra em 320/360/768/1024/1366/1920 px | validação no navegador do `/cromocard-desenvolver` (ADR-060, item 5) |
| CA9 | 3 unidades: entra com 3 e o selo "2 REPETIDAS" no álbum; 0 não salva | service · integração · `AddCardToCollectionModal.spec.tsx` |

## Decisões técnicas

- **A quantidade vai no mesmo `POST`** da CCD022, opcional e com o padrão 1: as duas stories dividem a rota (L3), e a
  CCD022 continua mandando só o `cardId`.
- **Quantidade fora da faixa é `400 VALIDATION_ERROR`**, como o CA5 pede e como o `PATCH` da CCD017 já faz; o plano de
  22/11 previa `422 INVALID_QUANTITY`.
- **"Atualizar quantidade" reaproveita o `PATCH` da CCD017**, em vez de um `409` com a quantidade atual: a busca já traz a
  quantidade em `inCollection`, e a regra de status por quantidade fica num lugar só (`withQuantity`).
