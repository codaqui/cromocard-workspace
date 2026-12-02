# ADR-095 — A carta com álbum aceita uma subcategoria da franquia do álbum

- **Status:** Aceito (validado pelo PO, Felipe Consulim, em 2026-12-01)
- **Data:** 2026-12-01
- **Decisores:** Felipe Consulim (PO, decisão L3 da CCD034); validação: Felipe Consulim (PO)
- **Complementa:** ADR-064, item 2

## Contexto

A CCD034 filtra as figurinhas do detalhe do álbum por seleção ou time (frames `1226-2361`, `1226-3003` e `1226-3625`).
Seleção e time são subcategorias da franquia, pela hierarquia de `categories.parent_category_id`
(`03-der-completo.dbml`: "Hierarquia: seleção / time").

O ADR-064, item 2, exige que a carta com álbum tenha exatamente a franquia do álbum, com `422 CARD_CATEGORY_MISMATCH`
para qualquer outra. Com essa regra, a figurinha "Messi" do álbum da Copa (franquia "Copa do Mundo") não pode ter a
categoria "Argentina", e o filtro por seleção não tem dado para filtrar.

## Decisão

1. A carta com álbum aceita a franquia do álbum **ou uma categoria descendente dela** (seleção, time, em qualquer nível).
   Categoria fora dessa árvore continua respondendo `422 CARD_CATEGORY_MISMATCH`, no cadastro, na edição e na importação
   CSV.
2. No formulário da carta, escolher o álbum continua preenchendo a franquia dele. O admin pode trocar por uma
   subcategoria dela.
3. Trocar a franquia do álbum (ADR-064, item 3) leva para a nova franquia as cartas que estavam na franquia antiga ou numa
   descendente dela. A seleção ou o time dessas cartas se perde, porque pertencia à árvore antiga.
4. O filtro por seleção da CCD034 usa `cards.category_id`. Escolher uma categoria traz as cartas dela e das descendentes.

## Alternativas consideradas

- **Coluna nova na carta para a seleção ou o time** (`cards.team_category_id`): mantém o ADR-064 intacto, mas duplica a
  hierarquia que `categories` já tem e exige mexer no DER e no diagrama de classes.
- **Adiar a CCD034:** sem dado para filtrar, a story voltaria para Futuro.

## Consequências

- A checagem do `CARD_CATEGORY_MISMATCH` no catálogo (CCD061) passa a subir a árvore de `categories` a partir da
  categoria da carta até achar a franquia do álbum.
- Nenhuma coluna nova: o DER não muda.
- A contagem de cartas por categoria (CCD104) continua contando cada carta na sua própria categoria.

## Referências

- [ADR-064](ADR-064-categoria-sem-tipo-e-franquia-da-carta-pelo-album.md)
- [Caso de uso 34](../Casos-De-Uso/34-buscar-categoria-do-album.md) e [caso de uso 61](../Casos-De-Uso/61-gestao-de-catalogo.md)
- [specs/CCD034-buscar-categoria-do-album/spec.md](../../specs/CCD034-buscar-categoria-do-album/spec.md)
