# ADR-088 — Opção de mostrar as faltantes no link do álbum em `user_albums.show_missing_on_share`

- **Status:** Proposto (aguardando validação do PO)
- **Data:** 2026-11-30
- **Decisores:** Lucca Rocha (proposta, na CCD020, L8); validação do PO pendente

## Contexto

O modal "Compartilhar progresso do álbum" (CCD020, frame `1160-25301`) tem a opção "Mostrar as cartas faltantes na
página do link", salva ao mudar ("Salvo automaticamente") e ligada no frame (EA-020-01). Ligada, quem abre o link
público do álbum vê a lista das cartas que faltam. O DER não tinha onde guardar essa escolha: `user_albums` só tinha
`is_favorite` e `progress_percentage`, e `collections` guarda a privacidade da coleção inteira (`is_public`), não a de
um álbum.

## Decisão

1. **Coluna `user_albums.show_missing_on_share`.** `boolean`, obrigatória, default `true` (ligada, como no frame). A
   opção é por álbum da coleção do cliente: cada álbum acompanhado guarda a sua.
2. **Leitura.** A página pública do link do álbum (CCD020, FP 5) mostra a lista das faltantes só com a coluna `true`.
   A privacidade da coleção (`collections.is_public`, CCD020, L7) vem antes: com a coleção privada, o link não abre,
   qualquer que seja o valor da coluna.
3. **Escrita.** Só o dono da coleção muda a opção, pelo próprio modal, sem botão de salvar.
4. A coluna entra nos `.dbml` 01 e 03 e no diagrama de classes (`AlbumUsuario.mostrarFaltantesNoLink`, ADR-036). O
   `02-diagrama-relacionamentos.dbml` só mostra chaves e não muda.

## Alternativas consideradas

- **Guardar no navegador (`localStorage`).** Não muda o DER, mas a página pública é aberta por outra pessoa, que não
  vê o navegador do dono: a opção não teria efeito.
- **Uma opção só para a coleção inteira (coluna em `collections`).** Mais simples, mas o modal é de um álbum e diz
  "Lista as <y> cartas que faltam para completar o álbum.": a escolha é por álbum.

## Consequências

- Migration nova em `user_albums` (coluna com default, sem preencher linhas à mão).
- Mudar a opção atualiza `user_albums.updated_at`, como já acontece com `is_favorite`. O "Atualizado <quando>" do
  cartão (CCD020, R15) usa essa coluna; se ele tiver que mostrar só a última mudança do progresso, o plano da CCD020
  resolve isso.
- O `schema.prisma` só ganha a coluna quando a CCD020 for implementada.

## Referências

- `docs/Casos-De-Uso/20-compartilhar-progresso.md` (FP 5) e `docs/Casos-De-Uso/escopo-adicional.md` (EA-020-01)
- `specs/CCD020-compartilhar-progresso/spec.md` (L8, R8)
- `docs/Diagramas/DER/03-der-completo.dbml` (`user_albums`)
- ADR-003 (nomes em inglês), ADR-036 (diagrama de classes 1:1 com o DER)
