# ADR-083 — Contagem de cartas por categoria em cache na API

- **Status:** Substituído parcialmente por ADR-090 (itens 1 e 2: a limpeza do cache a cada escrita); o resto segue aceito (validado pelo PO em 01/12/2026)
- **Data:** 2026-11-30
- **Decisores:** Lucas Lima (infraestrutura); validação: Felipe Consulim (PO)

## Contexto

A lista de categorias do BackOffice (`GET /api/v1/admin/catalog/categories`), o detalhe de uma categoria e as
categorias padrão das configurações (`GET` e `PATCH /api/v1/admin/settings/default-categories`, este dentro de uma
transação) mostram quantas cartas cada uma tem, contando as subcategorias e as cartas dos álbuns da categoria. A contagem
(`src/domains/catalog/catalog-category-counts.repository.ts`) é uma consulta recursiva que, a cada requisição, junta
as cartas achadas pela categoria e pelo álbum e as deduplica com `UNION`. Como toda carta pertence a alguma categoria,
cada página da lista percorre o catálogo inteiro.

No teste de carga ([teste-de-carga.md](../Infraestrutura/teste-de-carga.md), seção 13; ADR-065), com 180 mil cartas e
já com os índices do ADR-082, essa consulta levou em média 801 ms e ocupou **~49% do tempo do PostgreSQL** no teste de
pico. O banco ficou a 194% de CPU (teto de 2), e o pico parou em ~53 req/s, metade da meta de 105 req/s. Nenhum índice
resolve: o custo cresce com o número de cartas.

O número muda pouco (só quando o administrador cria, edita, move ou exclui carta, álbum ou categoria) e é lido muito.

## Decisão

1. Guarde a contagem por categoria num cache em memória na `api`, com validade curta (proposta: **60 s**), atrás da
   mesma interface `CategoryCardCounts`, sem mudar o contrato da API. As leituras feitas dentro de uma transação
   (parâmetro `tx`) também usam o cache, porque nenhuma delas muda a contagem.
2. Limpe o cache inteiro em toda escrita do catálogo que muda a contagem: criar (inclusive quando reaproveita uma carta
   excluída), editar, excluir e excluir em lote cartas, importar CSV, e criar, editar e excluir álbuns e categorias. Essas
   escritas ficam em três services: `catalog.service.ts`, `catalog-import.service.ts` e `catalog-bulk-delete.service.ts`.
   A escrita do próprio administrador aparece na hora; a validade cobre qualquer caminho esquecido.
3. Mantenha a consulta recursiva atual como a fonte do valor: o cache só evita repeti-la a cada requisição.
4. O cache vale para uma instância da `api`, que é a topologia atual (ADR-055). Se a API passar a ter mais de uma
   instância, esta decisão precisa ser revista.

## Alternativas consideradas

- **Contador guardado na tabela (`categories.cards_count`), como `albums.total_cards`:** leitura instantânea e
  consistente, mas a contagem é da subárvore e inclui as cartas dos álbuns: mover uma carta, um álbum ou uma
  subcategoria obriga a recalcular vários ancestrais na mesma transação. Muda o DER e o diagrama de classes e espalha a
  regra pelas services. Fica como evolução se o cache não bastar.
- **View materializada atualizada periodicamente:** tira a consulta do caminho da requisição, mas o `REFRESH` ainda
  percorre o catálogo inteiro e o número fica atrasado até o próximo refresh, inclusive para o administrador que acabou
  de editar.
- **Reescrever a consulta (`COUNT(DISTINCT)`, `EXISTS`):** reduz o custo constante, mas continua proporcional ao
  catálogo em toda requisição.
- **Redis:** resolveria o cache entre várias instâncias, mas é um serviço novo para operar sem necessidade com uma
  instância só.

## Consequências

- A lista de categorias deixa de consultar o catálogo inteiro a cada página: no pior caso, uma vez por minuto ou a cada
  escrita.
- O número pode ficar até 60 s atrasado para uma mudança que não passe pelas services do catálogo (ex.: um script
  direto no banco).
- Mais um ponto a lembrar: escrita nova no catálogo precisa limpar o cache. Testes das services cobrem a limpeza.
- Depois da implementação, repetir os testes 2 e 3 do plano para medir o ganho real.

## Referências

- [ADR-065](ADR-065-teste-de-carga-com-k6.md) e a seção 13 de [teste-de-carga.md](../Infraestrutura/teste-de-carga.md).
- [ADR-082](ADR-082-indices-de-busca-do-catalogo-com-pg-trgm.md) — índices do catálogo.
- [ADR-055](ADR-055-topologia-de-ambientes-e-implantacao.md) — uma instância da `api` por ambiente.
- `apps/cromocard-backend/src/domains/catalog/`: `catalog-category-counts.repository.ts` (a contagem),
  `catalog.service.ts` e `catalog-default-categories.service.ts` (leituras), `catalog-import.service.ts` e
  `catalog-bulk-delete.service.ts` (escritas, além do `catalog.service.ts`).
