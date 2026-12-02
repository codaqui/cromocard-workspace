# Tarefas — CCD038 Acessibilidade

- **Plano:** [plano.md](plano.md) · **User story:** AB#141
- **Fase MVP** desde 22/11/2026 (ADR-069).
- Ordem de execução de cima para baixo. As Tasks T1–T6 foram criadas no Azure em 22/11/2026; o plano foi revisto em 01/12/2026.

## Frontend — `apps/cromocard-frontend`, branch `feature/141-acessibilidade` (sobre `feature/1242-editar-dados-do-perfil`)

- [x] **T1** · Criar tipos, textos e armazenamento das preferências de acessibilidade — R2, R4, R8, R10, R11 · CA6 · AB#1154
  - Pronto quando: `accessibility.storage.spec.ts` cobre gravar, ler, valor inválido e o armazenamento indisponível.
- [x] **T2** · Criar provider e aplicação das preferências no site, fora do BackOffice — R3, R7, R8, R11, R12 · CA2, CA3, CA5, CA6, CA10 · AB#1155
  - Pronto quando: os specs do provider e do `useApplyAccessibility` cobrem cada atributo, a volta ao padrão e a layout sem o hook.
- [x] **T3** · Criar o CSS de escala, filtros de cor, alto contraste e redução de animações — R4, R5, R10, R11 · CA2, CA3, CA8 · AB#1156
  - Pronto quando: os atributos mudam a interface no navegador.
- ~~T4~~ · removida: o narrador de tela próprio saiu (L3, L12) · AB#1157
- [x] **T5** · Criar bloco Acessibilidade na página Perfil — R1–R5, R7, R9–R11 · CA1, CA2, CA7–CA9 · AB#1158
  - Pronto quando: `AccessibilitySettings.spec.tsx` cobre o padrão e cada mudança; print em 1280 px igual ao frame `1160-37708` e matriz de responsividade sem quebra.

## Fechamento — workspace

- [ ] **T6** · Atualizar o ponteiro `apps/cromocard-frontend` e marcar a spec como `Implementada` · AB#1159

## Cobertura

| Requisito | Tarefas |
|---|---|
| R1 | T5 |
| R2, R3 | T1, T2, T5 |
| R4, R5 | T1, T2, T3, T5 |
| R7, R8 | T1, T2 |
| R9 | T5 |
| R10, R11 | T1, T2, T3, T5 |
| R12 | T2 |
