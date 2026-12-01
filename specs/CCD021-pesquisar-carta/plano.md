# Plano — CCD021 Pesquisar Carta

- **Spec:** [spec.md](spec.md), com as lacunas L1–L10 decididas em 30/11/2026
- **Repositórios:** backend · frontend (lidos do `develop` de 30/11/2026: backend `a846ff2`, frontend `eaa43f5`)
- **Data:** 2026-11-22 · **Autor:** Daniel Andrade · **Revisão:** 2026-11-30, Felipe Consulim (decisões do PO e o código atual)

## Solução

O modal "Adicionar carta" tem um campo de busca com debounce que chama `GET /api/v1/cards/search?q=&albumId=`. A rota
procura o termo no nome e no número das cartas publicadas do catálogo inteiro, sem diferenciar maiúsculas, e devolve até 20,
com as do álbum aberto primeiro (L3, L5). Cada resultado mostra imagem, nome e "<álbum> • Nº <número> • <variante>" (L4,
L8). A ação "Adicionar" de cada resultado é da CCD022 e da CCD036: o modal recebe essa ação por propriedade. O detalhe do
álbum (CCD013) abre o modal (L10).

## Dependências

- **CCD106** — `cards.status` e o filtro `visibleCardWhere`, já no `develop` (backend `a846ff2`).
- **CCD013** — o detalhe do álbum, com o "+ Adicionar carta" que abre o modal (L10). Ainda não existe no frontend.
- **CCD022 / CCD036** — a ação "Adicionar", o campo de quantidade e o selo "JÁ ESTÁ NA COLEÇÃO" em cada resultado; a
  CCD022 acrescenta `inCollection` a esta rota. **CCD023** — o link de solicitar cadastro.

## Dados

| Tabela | Já no `schema.prisma`? | Migration | Observação |
|---|---|---|---|
| `cards` | sim, com `status` | — | só leitura: `name`, `number`, `album_id`, `variants`, `front_image_url`, `status`, `deleted_at` |
| `albums` | sim | — | só leitura: `title`, `status`, `deleted_at` |

## Regras

- **Termo** (R3): de 2 a 60 caracteres, `contains` com `mode: 'insensitive'` no `name` ou no `number`, que usa os índices
  `pg_trgm` do ADR-082. O acento conta (L5).
- **Filtro** (R4): `activeCardWhere` (publicada, não excluída, álbum e categoria não excluídos) e, quando há álbum,
  `album.status = ACTIVE`. A carta avulsa (`album_id` nulo) entra (L8).
- **Ordem e limite** (R10): até 20. Primeiro as cartas do `albumId` informado, por `name` e `id`; depois as demais, pela
  mesma ordem, até completar 20. São duas consultas, porque o Prisma não ordena por "é deste álbum".
- **Linha do resultado** (R5): `variant` é o primeiro item de `cards.variants` ou `null`; a carta avulsa vem com
  `album: null`.
- **Quem pesquisa** (R1): `CUSTOMER` e `SELLER`; o `ADMIN` recebe `403` (L7).

## Contrato da API

Convenções do ADR-011: `/api/v1`, `{ data }`, JSON camelCase, erros `{ error, message, details? }`.

### `GET /api/v1/cards/search` — R1, R3–R5, R10

- **Acesso:** `authenticate` + `authorize('CUSTOMER', 'SELLER')`
- **Entrada (query):** `q` (2 a 60 caracteres, obrigatório), `albumId` (uuid, opcional: o álbum aberto, para a ordem).
- **Sucesso:** `200`, lista vazia quando nada corresponde (R7)

  ```json
  { "data": [{ "id": "uuid", "name": "Kylian Mbappé", "number": "09", "variant": "Refractor",
               "frontImageUrl": "https://…", "album": { "id": "uuid", "title": "Copa do Mundo 2026" } }] }
  ```

  `number`, `variant`, `frontImageUrl` e `album` podem vir `null`.

- **Erros:**

  | Status | `error` | Quando | Requisito |
  |---|---|---|---|
  | 400 | `VALIDATION_ERROR` | `q` ausente, curto ou longo; `albumId` não é uuid | R3 |
  | 401 | `UNAUTHORIZED` | sem token | R1 |
  | 403 | `FORBIDDEN` | papel `ADMIN` | R1 |

## Backend — `apps/cromocard-backend`

O módulo `src/domains/catalog/cards/` já existe (CCD030, `basePath: '/cards'`). A rota `/search` é declarada antes de
`/:id`, senão o Express a trata como um id.

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `cards.validator.ts` | `searchCardsQuerySchema` (`q`, `albumId`) | R3 |
| `cards.repository.ts` | `searchActive({ q, albumId, limit })`, com o filtro e as duas consultas das Regras | R3, R4, R10 |
| `cards.view.ts` | `toCardSearchResult` (primeira variante, álbum ou `null`) | R5 |
| `cards.service.ts` + `cards.search.spec.ts` | `search(query)` com o limite de 20 e o mapeamento | R3–R5, R10 |
| `cards.controller.ts` · `cards.routes.ts` · `cards.swagger.ts` | rota `GET /search` com `authenticate` e `authorize('CUSTOMER', 'SELLER')`, antes de `/:id` | R1 |

## Frontend — `apps/cromocard-frontend`

Feature `src/features/collection/` (o modal pertence à coleção do cliente).

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `card-search/card-search.types.ts` · `card-search.api.ts` · `card-search.queries.ts` · `card-search.labels.ts` | contrato, `useCardSearch(q, albumId)` com debounce e só a partir de 2 caracteres, a orientação e a mensagem de vazio | R2, R3, R7 |
| `card-search/components/CardSearchResult/` | imagem, nome e a linha "<álbum> • Nº <número> • <variante>" ("Carta avulsa" sem álbum), com o espaço da ação (`renderAction`) | R5, R6, R9 |
| `card-search/components/AddCardModal/` | modal "Adicionar carta": campo, lista, carregando, vazio, "Fechar" e "✕"; recebe `albumId` e `renderAction`, exportado pelo `index.ts` da feature | R2, R6–R9, R11 |

- **Estados:** carregando com `LoadingState` e vazio com `EmptyState`, dentro do modal (L6).
- **Componentes reaproveitados de `src/components/`:** `Modal`, `SearchBar`, `EmptyState`, `LoadingState`, `ErrorState`, `Button`.
- Enquanto a CCD013 não existe, o modal não tem rota: é validado no navegador por uma página de teste local, que não
  entra no commit.

## Testes

| Critério | O que o teste verifica | Onde |
|---|---|---|
| CA1 | "mbappé" traz as três, com imagem, nome e a linha | `cards.search.spec.ts` · `tests/integration/cards-search.spec.ts` · `AddCardModal.spec.tsx` |
| CA2 | "09" acha pelo número | `cards.search.spec.ts` · integração |
| CA3 | rascunho e excluída não aparecem | integração |
| CA4 | termo sem carta: "Nenhuma carta encontrada com os termos informados" | `AddCardModal.spec.tsx` |
| CA5 | a ação do resultado recebe a carta escolhida | `CardSearchResult.spec.tsx` |
| CA6 | "Fechar" e "✕" fecham | `AddCardModal.spec.tsx` |
| CA7 | sem token `401`; `ADMIN` `403` | integração |
| CA8 | print em 1280 px igual ao frame `1160-28449`; sem quebra em 375/768/1024 px | validação no navegador do `/cromocard-desenvolver` (ADR-060, item 5) |
| CA9 | avulsa entra com "Carta avulsa"; álbum `INACTIVE` fica de fora | integração · `CardSearchResult.spec.tsx` |
| CA10 | álbum aberto primeiro, no máximo 20; com 1 caractere a busca não roda | `cards.search.spec.ts` · integração · `card-search.queries.spec.ts` |

## Decisões técnicas

- A busca do modal é uma rota própria (`/cards/search`), separada do `GET /cards` do anúncio do vendedor (CCD084), porque
  só `CUSTOMER` e `SELLER` pesquisam, a CCD022 acrescenta a situação na coleção de quem pesquisa e o vendedor não precisa de
  número nem de variante (L9).
- Ignorar acento ficou fora (L5): pediria `unaccent` e um ADR, e não usaria os índices `pg_trgm` do ADR-082.
