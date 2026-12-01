# Tarefas — CCD035 Resetar Progresso do Álbum

- **Plano:** [plano.md](plano.md) · **User story:** AB#138
- Ordem de execução de cima para baixo. `[P]` = pode ser feita em paralelo com a anterior.
- Refeitas em 01/12/2026 sobre o código atual; os IDs e os `AB#` das Tasks de 22/11/2026 continuam.
- Os PRs dos apps ficam empilhados sobre a `feature/125-visualizar-progresso` (CCD019).

## Backend — `apps/cromocard-backend`, branch `feature/138-resetar-progresso-do-album`

- [ ] **T1** · Criar service de resetar o progresso do álbum — R1, R4–R6, R10 · CA1, CA2, CA8 · AB#1133
  - Pronto quando: `collection-album-reset.service.spec.ts` cobre o reset, outro álbum intacto, o `422` sem carta
    possuída e o `404`, com o erro, o repository (trava, exclusão lógica e progresso) e 90% de cobertura.
- [ ] **T2** · Criar endpoint POST /collections/me/albums/:albumId/reset — R1, R5, R11 · CA1, CA2, CA4, CA5, CA8, CA9 · AB#1134
  - Pronto quando: a rota aparece no `/docs` e `tests/integration/collection-album-reset.spec.ts` cobre `200`, `401`,
    `403`, `404`, `422` e a restauração ao marcar de novo pelo `PATCH` da CCD014.

## Frontend — `apps/cromocard-frontend`, branch `feature/138-resetar-progresso-do-album`

- [ ] **T3** [P] · Criar mutação e textos do reset do álbum — R3, R4, R7 · AB#1135
  - Pronto quando: o typecheck passa e a mutação recarrega o cabeçalho e as listas do álbum.
- [ ] **T4** · Criar item Resetar progresso no menu do álbum — R2, R9, R10 · CA6, CA8 · AB#1136
  - Pronto quando: `AlbumActionsMenu.spec.tsx` cobre o item, o desabilitado (L1) e "Remover da minha coleção" levando à
    página em construção (L5); print em 1280 px igual ao frame `1160-26090` e sem quebra em 320, 360, 768, 1024, 1366 e
    1920 px.
- [ ] **T5** · Criar confirmação de resetar o progresso — R3, R7, R8, R9 · CA1, CA3, CA7 · AB#1137
  - Pronto quando: `ResetProgressDialog.spec.tsx` e `AlbumDetailPage.spec.tsx` cobrem confirmar, cancelar, "✕" e o erro;
    print em 1280 px igual ao frame `1160-27304` e sem quebra em 320, 360, 768, 1024, 1366 e 1920 px.
- [ ] **T7** · Abrir a confirmação pelo "⋮" do cartão de Meus álbuns — R2
  - Pendente (L6): o `AlbumOptionsMenu` está na pilha da CCD008; o `ResetProgressDialog` desta story fica na mesma feature, pronto para ele importar.
  - Pronto quando: "Resetar progresso" do "⋮" abre a mesma confirmação, no lugar do link para `/albuns/:id/resetar`.

## Fechamento — workspace

- [ ] **T6** · Atualizar os ponteiros `apps/*` e marcar a spec como `Implementada` · AB#1138
  - Pronto quando: os PRs dos apps estão mergeados em `develop` e o índice de `specs/README.md` foi atualizado.

## Cobertura

| Requisito | Tarefas |
|---|---|
| R1 | T1, T2 |
| R2 | T4, T7 |
| R3 | T3, T5 |
| R4 | T1, T3 |
| R5 | T1, T2 |
| R6 | T1 |
| R7 | T3, T5 |
| R8 | T5 |
| R9 | T4, T5 |
| R10 | T1, T4 |
| R11 | T2 |
