# ADR-090 — Cache da contagem por categoria sem limpeza a cada escrita

- **Status:** Aceito (validado pelo PO, Felipe Consulim, em 2026-12-01)
- **Data:** 2026-12-01
- **Decisores:** Lucas Lima (infraestrutura); validação: Felipe Consulim (PO)
- **Substitui parcialmente:** ADR-083 (itens 1 e 2: a limpeza do cache a cada escrita)

## Contexto

O teste de carga de 01/12/2026 ([teste-de-carga.md](../Infraestrutura/teste-de-carga.md), seção 13; ADR-065) repetiu os
testes 2 e 3 com a `develop` que já tinha os ADRs 082 e 083. Em vez de melhorar, o resultado piorou em relação a
30/11: 1.150 iterações descartadas na carga média e o pico parado em 24 req/s. Um dos dois motivos é deste ADR (o
outro, as contagens do dashboard sem índice, é o [ADR-092](ADR-092-indice-das-contagens-do-dashboard.md)):
**o cache do ADR-083 quase nunca guardava nada.** Toda escrita do catálogo apagava o cache inteiro, e a mistura do
teste faz cerca de 12 escritas por segundo. Pior: uma leitura que começava antes de uma escrita era descartada ao
terminar, e com a consulta levando ~300 ms e uma escrita a cada ~80 ms, quase nenhuma leitura chegava a ser
guardada. A consulta recursiva rodou 1.984 vezes em 15 minutos e continuou sendo a mais cara do banco.

## Decisão

1. **Não apague o cache numa escrita do catálogo: encurte a validade.** Depois da escrita, as entradas guardadas valem no
   máximo mais **5 s** (`CARD_COUNTS_TTL_AFTER_WRITE_MS`), em vez dos 60 s normais. Escritas
   repetidas não adiam esse prazo. Na porta usada pelas services, troque `clear()` por `invalidate()`; as escritas que
   chamam a invalidação continuam as do ADR-083, item 2.
2. **Guarde por só 5 s a leitura feita durante uma escrita**, em vez de descartá-la.
3. **Faça as leituras simultâneas das mesmas categorias compartilharem uma consulta só**: as que chegam enquanto a
   primeira está no banco esperam o mesmo resultado.
4. Mantenha na classe um `clear()` que descarta tudo na hora, só para quem grava cartas fora das services (os testes de
   integração que gravam direto no banco).

O resto do ADR-083 continua valendo: validade de 60 s sem escritas, a consulta recursiva como fonte do valor e uma
instância da `api` por ambiente.

## Alternativas consideradas

- **Manter a limpeza a cada escrita (ADR-083):** medido, não funciona com escritas frequentes (Contexto).
- **Invalidar só as categorias afetadas pela escrita:** exato, mas a contagem é da subárvore e inclui os álbuns: a
  escrita precisaria descobrir todos os ancestrais da categoria da carta e da do álbum, com mais consultas em cada
  escrita. Fica como evolução se 5 s de atraso não forem aceitáveis.
- **Não invalidar nas escritas, só pela validade de 60 s:** mais simples, mas o administrador esperaria até um minuto
  para ver a contagem da carta que acabou de criar.
- **Contador em tabela:** o mesmo motivo do ADR-083 (muda o DER e espalha a regra pelas services).

## Consequências

- Na réplica (seção 13), junto com o ADR-092, a carga média passou em todas as metas de latência e de erro, com 83
  iterações descartadas (meta 0); a consulta recursiva caiu de 1.984 para cerca de 150 chamadas em 15 min. O pico
  subiu de 24 req/s (de manhã) e 53 req/s (30/11) para 63 req/s, ainda abaixo da meta de
  105 req/s.
- A contagem por categoria pode ficar até 5 s atrasada depois de uma escrita do próprio administrador, e até 60 s para
  uma mudança fora das services do catálogo.
- O gargalo seguinte é a listagem de cartas do BackOffice (`findMany` e `COUNT` de `catalog-cards.repository.ts`),
  que passa a ocupar mais da metade do tempo do PostgreSQL no pico.

## Referências

- [ADR-083](ADR-083-contagem-de-cartas-por-categoria-em-cache.md) — o cache que este ADR ajusta (itens 1 e 2).
- [ADR-092](ADR-092-indice-das-contagens-do-dashboard.md) — o índice das contagens do dashboard, medido no mesmo teste.
- [ADR-065](ADR-065-teste-de-carga-com-k6.md) e a seção 13 de [teste-de-carga.md](../Infraestrutura/teste-de-carga.md).
- `apps/cromocard-backend/src/domains/catalog/catalog-category-counts.cache.ts`.
