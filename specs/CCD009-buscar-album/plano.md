# Plano — CCD009 Buscar Álbum

> Feito sobre a spec em Rascunho: as lacunas L1–L5 estão decididas por Lucca Rocha (30/11/2026), mas a aprovação da
> spec ainda não foi registrada. O código segue estas decisões; se a aprovação mudar alguma, o plano é revisto antes do
> merge.

- **Spec:** [spec.md](spec.md), em Rascunho, com as lacunas L1–L5 decididas
- **Repositórios:** backend e frontend, os dois na branch `feature/115-buscar-album` empilhada sobre a
  `feature/114-listar-album` da CCD008 (codaqui/cromocard-backend#89 e codaqui/cromocard-frontend#66, ainda não
  mergeados), relidos em 01/12/2026
- **Data:** 2026-11-22 (revisado em 2026-12-01) · **Autor:** Daniel Andrade

## Solução

"Meus álbuns" (`/albuns`, CCD008) ganha o campo "Buscar álbum pelo nome ou ano" na linha das abas, à esquerda de
"Ordenar por". A lista que a página já carregou do `GET /api/v1/collections/me/albums` (só os álbuns ativos da coleção
do cliente, sem paginação, CCD008 L7) é filtrada no navegador a cada caractere: primeiro pela aba de categoria
selecionada, depois pelo texto (trecho do título sem diferenciar maiúsculas e acentos, ou o ano exato de 4 dígitos).
Sem resultado, a grade dá lugar a "Nenhum álbum encontrado para "<texto>"", com o bloco "Não encontrou a coleção que
você coleciona?" que a página já mostra abaixo da lista. Nenhum endpoint novo.

## Dependências

- **CCD008** (#89 e #66, em revisão): a página `MyAlbumsPage`, as abas por categoria (`albumsInCategory`), o
  `GET /collections/me/albums` sem paginação, o bloco "Não encontrou a coleção que você coleciona?" e o vazio da
  coleção com "Ver catálogo" e "Solicitar álbum". Os dois apps desta story saem das branches da CCD008 e só entram no
  `develop` depois delas.
- **CCD013**: o "Abrir álbum" do cartão leva a `/albuns/:id`, ainda em construção (R5, CA4).
- **CCD010**: "Solicitar álbum" leva a `/albuns/solicitar`, em construção (R8).

## Dados

Nenhuma tabela nem coluna nova: `albums.title` e `albums.year` já vêm na resposta da CCD008, e o backend já filtra
`user_albums.deleted_at` e a coleção do cliente.

## Regras

- **Comparação** (R3, L4): o texto e o título passam por `normalize('NFD')`, sem os diacríticos e em minúsculas; combina
  se o título contém o texto. Texto de exatamente 4 dígitos também combina com o `year` igual. Espaços nas pontas são
  ignorados; texto vazio mostra a lista inteira (CA3).
- **Com a aba** (L4): a busca roda sobre a lista já filtrada pela aba selecionada. Os rótulos e as contagens das abas
  continuam os da CCD008 (contam a coleção inteira).
- **Tempo real** (R4): o filtro roda no `onChange`, sem botão e sem debounce, porque a lista já está na memória.
- **Resultado vazio** (R8, L3): "Nenhum álbum encontrado para "<texto>"" no lugar da grade; o bloco "Não encontrou a
  coleção que você coleciona?" com "Solicitar álbum" (CCD010) continua abaixo, sem repetir.
- **Sem álbuns** (R6, L5): o mesmo vazio da CCD008, sem o campo de busca (a barra das abas só existe com álbuns).

## Contrato da API

Nenhum endpoint novo. Reaproveita `GET /api/v1/collections/me/albums` (CCD008): `authenticate` +
`authorize('CUSTOMER', 'SELLER')` (L1), `401` sem token, `403` para o `ADMIN`, e só devolve os álbuns da coleção do
cliente (R1).

## Backend — `apps/cromocard-backend`

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `tests/integration/collection-albums.spec.ts` (CCD008) | bloco `(CCD009)`: um álbum que só está na coleção de outro cliente não volta na lista do cliente; sem token, `401` | R1 · CA6 |

## Frontend — `apps/cromocard-frontend`

Feature `src/features/collection/`.

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `collection.albums.ts` + `.spec.ts` | `albumsMatching(albums, text)`: normalização, trecho do título, ano exato de 4 dígitos, texto vazio | R3, R4 |
| `collection.labels.ts` | "Buscar álbum pelo nome ou ano" e "Nenhum álbum encontrado para "<texto>"" | R2, R8 |
| `pages/MyAlbumsPage/` (CCD008) | estado do texto, campo com a lupa (`TextField`, no estilo de "Buscar carta na coleção" do Início) entre as abas e "Ordenar por", busca depois da aba, `EmptyState` do resultado vazio no lugar da grade; frames `1160-23080` e `1160-29088` | R2, R4–R8 |
| `styles/tokens.css` | `--size-albums-search` (18,5rem), a largura em que "Buscar álbum pelo nome ou ano" cabe sem corte | R2, R7 |

- **Componentes reaproveitados:** `TextField` (com `icon="search"`), `EmptyState`, `FilterPills`, `Select`.

## Testes

| Critério | O que o teste verifica | Onde |
|---|---|---|
| CA1 | "cop" mostra só "Copa do Mundo 2026", sem confirmar | `collection.albums.spec.ts` · `MyAlbumsPage.spec.tsx` |
| CA2 | "2002" mostra só o álbum de 2002 | `collection.albums.spec.ts` · `MyAlbumsPage.spec.tsx` |
| CA3 | apagar o texto volta a lista inteira | `collection.albums.spec.ts` · `MyAlbumsPage.spec.tsx` |
| CA4 | o álbum do resultado leva a `/albuns/:id` | `MyAlbumsPage.spec.tsx` |
| CA5 | coleção vazia mostra o vazio da CCD008, sem o campo de busca | `MyAlbumsPage.spec.tsx` |
| CA6 | álbum só da coleção de outro cliente não vem; `401` sem token | `tests/integration/collection-albums.spec.ts` |
| CA7, CA8 | prints em 1280 px lado a lado com `1160-23080` (com o campo no estilo da tela, L2) e `1160-29088`; 320, 360, 768, 1024, 1366 e 1920 px sem quebra | revisão visual com o seed |
| CA9 | "pokemon" acha "Pokémon Espada"; "2026" acha os álbuns de 2026 | `collection.albums.spec.ts` · `MyAlbumsPage.spec.tsx` |
| CA10 | "xyz" mostra "Nenhum álbum encontrado para "xyz"" e "Solicitar álbum" | `MyAlbumsPage.spec.tsx` |
| L4 | a busca combina com a aba selecionada | `MyAlbumsPage.spec.tsx` |

## Decisões técnicas

- A busca é no navegador: a CCD008 já carrega a lista inteira (L7 de lá), e filtrar na memória atende o "tempo real"
  (R4) sem uma chamada por caractere. Se a lista passar a paginar, a busca vira o parâmetro `q` do mesmo endpoint e o
  plano muda.
- Na linha das abas (L2): as abas ocupam o espaço que sobra e quebram dentro dele, e a busca e "Ordenar por" ficam
  juntas à direita, para "Ordenar por" nunca descer sozinho. Até 1024 px, os dois controles descem juntos para a linha
  de baixo; no celular, cada um ocupa a largura da tela.
- Sem componentes próprios para o campo e o resultado vazio: o `TextField` com a lupa e o `EmptyState` já são os do
  Início ("Buscar carta na coleção" e "Nenhuma carta encontrada").
