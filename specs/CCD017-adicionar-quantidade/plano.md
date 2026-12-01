# Plano — CCD017 Adicionar Quantidade

- **Spec:** [spec.md](spec.md), aprovada em 2026-12-01 (Daniel Andrade, com as decisões de Lucca Rocha)
- **Repositórios:** backend · frontend (lidos da `feature/120-marcar-carta-como-possuo` dos dois apps em 01/12/2026, a
  CCD014, que empilha sobre a CCD013 `feature/119-visualizar-cartas`, as duas em revisão)
- **Data:** 2026-12-01 · **Autor:** Daniel Andrade (refeito sobre o código atual; o plano de 22/11 foi feito com a spec
  em Rascunho e previa uma rota `…/quantity` própria)

## Solução

O controle "Qtd:" que a CCD013 deixou sem ação ganha o "+" e o número editável (L4). O "+" envia a quantidade atual + 1;
o número vira um campo ao ser clicado e envia o valor digitado. Os dois usam o mesmo
`PATCH /api/v1/collections/me/cards/:cardId` da CCD014, agora com `quantity` no corpo: a API valida o inteiro de 1 a 999,
trava o álbum, grava a quantidade com o status derivado (1 = `OWNED`, 2 ou mais = `DUPLICATE`, L2), recalcula o progresso
e devolve a carta e as contagens, no mesmo formato da marcação. Valor inválido fica no campo, com o alerta, sem chamar a
API; erro da API mostra a mensagem dela e mantém o valor anterior (sem atualização otimista).

## Dependências

- **CCD014** (`feature/120-marcar-carta-como-possuo`, em revisão; esta story empilha sobre ela): o `PATCH`, a regra de
  estado (`collection-card-state.ts`), a trava do álbum, o recálculo do progresso, a resposta `CardMarking` e, no
  frontend, as `AlbumCardActions`, o `writeMarking` e a fila das marcações do álbum.
- **CCD013** (`feature/119-visualizar-cartas`, em revisão): o `CardQuantityControl`, o `AlbumCardTile` e o
  `AlbumCardRow`, onde o controle "Qtd:" fica (L5).
- **CCD018**: o "−" do mesmo controle continua sem ação até ela.

## Dados

| Tabela | Já no `schema.prisma`? | Migration | Observação |
|---|---|---|---|
| `collection_cards` | sim | — | grava `quantity` e o `status` derivado (R3) |
| `user_albums` | sim | — | trava e `progress_percentage` recalculado (não muda de `OWNED` para `DUPLICATE`, mas a regra é a mesma da CCD014) |

Nenhuma migration e nenhuma coluna nova.

## Regras

- **Valor válido** (R5, L4): inteiro de 1 a 999; negativo, zero, decimal, texto, vazio ou acima de 999 é inválido. No
  frontend o alerta é "Informe um número inteiro de 1 a 999." abaixo do controle; na API, `400 VALIDATION_ERROR`.
- **Status** (R3, L2): `collection-card-state.ts` ganha `withQuantity(current, quantity)`: 1 → `OWNED`, 2 a 999 →
  `DUPLICATE`, a partir de uma carta `OWNED` ou `DUPLICATE`. A mesma quantidade de antes grava de novo sem erro (o
  `PATCH` é idempotente).
- **Carta faltante** (R8, L3): `MISSING` (ou sem linha) responde `422 CARD_NOT_OWNED`; no frontend o "+" fica desabilitado
  e o número não é editável.
- **Teto:** com 999, o "+" fica desabilitado (R5).
- **Corpo do `PATCH`:** `status` (CCD014) ou `quantity` (esta story), um dos dois; os dois juntos ou nenhum respondem
  `400 VALIDATION_ERROR`.
- **Só da coleção do cliente** (R1): a mesma carta válida e a mesma trava da CCD014 (`404 COLLECTION_CARD_NOT_FOUND`).
- **Na tela** (R4, R6): sem previsão otimista; enquanto a resposta não chega, o controle da carta fica desabilitado; com
  a resposta, a carta e as contagens mudam e as listas das abas são recarregadas (como na CCD014, L14); no erro, o aviso
  mostra a mensagem da API e a quantidade continua a de antes. O campo confirma com Enter ou ao sair dele, e Esc
  desiste sem salvar.

## Contrato da API

Convenções do ADR-011.

### `PATCH /api/v1/collections/me/cards/:cardId` — R1, R3, R5 (o mesmo da CCD014, com `quantity`)

- **Acesso:** `authenticate` + `authorize('CUSTOMER', 'SELLER')` (L1)
- **Entrada:**

  ```json
  { "quantity": 2 }
  ```

- **Sucesso:** `200` — o mesmo corpo da marcação (CCD014):

  ```json
  { "data": { "card": { "cardId": "uuid", "status": "DUPLICATE", "quantity": 2 },
      "album": { "albumId": "uuid", "progressPercentage": 81.48,
        "counts": { "all": 54, "owned": 44, "missing": 10, "duplicateCards": 8 } } } }
  ```

- **Erros:**

  | Status | `error` | Quando | Requisito |
  |---|---|---|---|
  | 400 | `VALIDATION_ERROR` | `quantity` não é inteiro de 1 a 999, ou o corpo traz `status` e `quantity` juntos ou nenhum | R5 |
  | 401 | `UNAUTHORIZED` | sem token | R1, CA3 |
  | 403 | `FORBIDDEN` | papel `ADMIN` (L1) | R1 |
  | 404 | `COLLECTION_CARD_NOT_FOUND` | carta fora da coleção do cliente | R1, CA3 |
  | 422 | `CARD_NOT_OWNED` | carta faltante (L3) | R8 |

## Backend — `apps/cromocard-backend`

Domínio `src/domains/collection/`, nos arquivos `collection-card-marking.*` da CCD014.

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `collection-card-state.ts` + `.spec.ts` | `withQuantity` e o `CardNotOwnedError` | R3, R8 |
| `collection.errors.ts` | `CardNotOwnedError` (`422 CARD_NOT_OWNED`) | R8 |
| `collection-card-marking.validator.ts` + `.spec.ts` | `updateCollectionCardBodySchema`: `status` ou `quantity` (inteiro de 1 a 999), um dos dois | R5 |
| `collection-card-marking.service.ts` + `.spec.ts` | `setQuantity(key, quantity)` na mesma transação da marcação; `update` escolhe pela entrada | R1, R3 |
| `collection-card-marking.controller.ts` · `.swagger.ts` | o corpo novo e a documentação do `quantity` e do `422 CARD_NOT_OWNED` | R1, R5 |
| `tests/integration/collection-card-quantity.spec.ts` | a rota de ponta a ponta | CA1–CA3, CA6, CA7 |

## Frontend — `apps/cromocard-frontend`

Na subpasta `src/features/collection/album-detail/`.

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `album-detail.api.ts` + `.spec.ts` | `setQuantity(cardId, quantity)` no mesmo `PATCH` | R3 |
| `album-detail.schemas.ts` + `.spec.ts` | `cardQuantitySchema` (`zod`, espelha o validator) com "Informe um número inteiro de 1 a 999." | R5 |
| `album-detail.queries.ts` + `.spec.tsx` | `useSetCardQuantity(albumId)`: grava a resposta com o `writeMarking` e recarrega as listas, na mesma fila do álbum, sem previsão otimista | R3, R4, R6 |
| `album-detail.types.ts` | `AlbumCardActions` ganha `setQuantity` e `isSaving` | R2, R4 |
| `hooks/useCardMarking.ts` | a ação de quantidade e o aviso com a mensagem da API | R4, R6 |
| `components/CardQuantityControl/` | "+" com ação (desabilitado na faltante, no teto e enquanto salva), o número que vira campo ao clicar e o alerta abaixo do controle; frame `1160-23696` | R2, R4, R5, R7, R8 |
| `components/AlbumCardTile/` · `AlbumCardRow/` | passam a ação de quantidade ao controle | R2 |

- **Componentes reaproveitados:** `Toast`, `FormError` e o `Icon`.

## Testes

| Critério | O que o teste verifica | Onde |
|---|---|---|
| CA1 | "+" em "Qtd: 1" grava 2 e mostra "Qtd: 2" | `collection-card-marking.service.spec.ts` · integração · `AlbumDetailPage.spec.tsx` |
| CA2 | "-1" e "abc" não salvam, mantêm 3 e mostram o alerta; a API responde `400 VALIDATION_ERROR` | `album-detail.schemas.spec.ts` · `CardQuantityControl.spec.tsx` · `collection-card-marking.validator.spec.ts` · integração |
| CA3 | `401` sem token; a carta de outro cliente não muda | integração |
| CA4 | API fora do ar: a mensagem de erro e a quantidade anterior | `AlbumDetailPage.spec.tsx` |
| CA5 | print em 1280 px igual a `1160-23696` no controle "Qtd:" (normal e desabilitado); 320/360/768/1024/1366/1920 px sem quebra | revisão visual com o seed (Playwright) |
| CA6 | "+" em "Qtd: 1" deixa "Qtd: 2" e o selo de repetida (L6) | `collection-card-state.spec.ts` · integração · `AlbumDetailPage.spec.tsx` |
| CA7 | "+" desabilitado na carta faltante; a API responde `422 CARD_NOT_OWNED` | `CardQuantityControl.spec.tsx` · integração |

## Decisões técnicas

- **O mesmo `PATCH` da CCD014, com `quantity`:** status e quantidade são campos do mesmo recurso "carta na coleção"
  (ADR-011, `PATCH` parcial); o "+" e o valor manual mandam o valor absoluto. O "−" da CCD018 é uma ação própria, porque
  chega a zero e vira faltante, o que o `quantity` de 1 a 999 não aceita.
- **Sem atualização otimista na quantidade:** o número só muda com a resposta, para um valor manual nunca aparecer como
  salvo antes de a API aceitar (R5, R6).
- A ação de quantidade usa a mesma fila (`scope`) das marcações do álbum, para um "+" logo depois de um "Possuo" chegar
  à API na ordem dos cliques.

## Desvios na implementação

- O campo da quantidade ganhou um hook próprio, `hooks/useQuantityEditor.ts`, que não estava na tabela: ele guarda o
  rascunho, confirma com Enter ou ao sair do campo, desiste com Esc e valida com o `cardQuantitySchema`. O
  `CardQuantityControl` fica só com a apresentação.
- `album-detail.queries.ts` ganhou o `useSavingCards(albumId)`, que lê as ações pendentes da fila do álbum
  (`useMutationState`), para o controle da carta esperar a resposta também quando um "Possuo" ainda está na fila. A
  configuração da fila (`mutationKey`, `scope`, gravar a última resposta e recarregar as listas) foi para uma função
  comum, usada pela marcação e pela quantidade.
- Três tokens novos em `styles/tokens.css`: a largura do campo e do alerta (`--size-album-detail-quantity-input` e
  `--size-album-detail-quantity-alert`) e a opacidade do controle da carta faltante (`--opacity-album-detail-missing`,
  0,5, medida no frame).
- Na comparação com o frame `1160-23696`, o `CardQuantityControl.module.css` (da CCD013) estava com as cores da caixa e dos
  botões trocadas, e a carta faltante apagava só o rótulo e o número: agora a caixa usa `--color-neutral-soft`, os botões
  `--color-surface-raised`, o controle inteiro da faltante fica apagado, como no frame, e o "−" e o "+" usam ícones de
  traço grosso (`addBold` e `removeBold`, novos no `Icon`), como os do frame. Na lista, as ações quebram a
  linha até 64rem, para o campo aberto não empurrar o "Ver Detalhes" para fora da carta em 320 px.
- Na API, o `quantity` fora do intervalo (-1, 0, 1000) responde a mensagem "Informe um número inteiro de 1 a 999."; um
  decimal, um texto, o corpo vazio ou `status` e `quantity` juntos respondem a mensagem da união ("Informe o status
  (possuo, faltante ou repetida) ou a quantidade, de 1 a 999."). Os dois são `400 VALIDATION_ERROR`. O corpo do `status`
  (CCD014) também passou a ser estrito: uma chave a mais responde `400`.
- O progresso do álbum segue a CCD014: a transação ainda grava `user_albums.progress_percentage`, e a L12 da CCD014
  (decisão do PO de 01/12/2026, progresso calculado na hora, sem gravar a coluna) chega a esta story por merge quando a
  CCD014 for ajustada.
