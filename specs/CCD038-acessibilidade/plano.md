# Plano — CCD038 Acessibilidade

> **Fase MVP** desde 22/11/2026 (ADR-069).

- **Spec:** [spec.md](spec.md), Em implementação (L1–L9 do PO; L10–L15 aguardam a validação do PO)
- **Repositórios:** só o frontend, na branch `feature/141-acessibilidade`, criada sobre `feature/1242-editar-dados-do-perfil` (PR frontend #63, L15)
- **Data:** 2026-12-01 · **Autor:** Lucca Rocha (revisão do plano de 22/11/2026 de Daniel Andrade)

## Solução

Tudo no frontend, sem rota nem tabela (L6). Um `AccessibilityProvider` na raiz do app guarda as quatro preferências
(escala, filtro, alto contraste e redução de animações) e grava no `localStorage`. As layouts da área pública e do
cliente (`SiteShell` e `AuthLayout`) chamam `useApplyAccessibility`, que põe as preferências como atributos no `<html>`
enquanto estão montadas e os tira ao sair; por isso o BackOffice (`AdminLayout`) fica no padrão (R12). O CSS global lê os
atributos: tamanho de fonte da raiz (as medidas são em `rem`), filtro SVG de cor, tokens de alto contraste e animações
zeradas. O bloco "Acessibilidade" entra na página Perfil, depois dos endereços.

## Dependências

- **CCD048** — a página Perfil (frame `1160-37708`), refeita no PR frontend #63: o bloco entra nela, e a branch desta story
  sai da `feature/1242-editar-dados-do-perfil` (L15).
- **ADR-042 / tokens** — `src/styles/tokens.css`, de onde o alto contraste muda as cores.

## Dados

| Tabela | Já no `schema.prisma`? | Migration | Observação |
|---|---|---|---|
| — | — | — | as preferências ficam no `localStorage` do navegador, sem coluna nova (L6) |

## Regras

- **Padrão** (R2, R7): escala `default` (100%), filtro `none`, alto contraste desligado, redução de animações `null` (segue o sistema).
- **Independentes e na hora** (R3): cada setter muda só a sua preferência e grava; sem botão de salvar.
- **Escala** (R10): `small` 85%, `default` 100%, `large` 115%, `extraLarge` 130%, em `html { font-size }`.
- **Filtro** (R4): `filter: url(#a11y-<filtro>)` no `<html>`, com as matrizes de correção (daltonização) de protanopia, deuteranopia e tritanopia num `<svg>` escondido.
- **Alto contraste** (R5): `html[data-contrast='high']` reforça bordas, texto secundário e contorno de foco nos temas `site` e `auth`.
- **Redução de animações** (R11): `null` usa `matchMedia('(prefers-reduced-motion: reduce)')`; escolhido, vale a escolha. Ligada, zera `animation` e `transition`.
- **Persistência** (R8): chave `cromocard.a11y`; JSON inválido, valor fora da lista ou armazenamento indisponível voltam ao padrão. Não depende do login.

## Contrato da API

Nenhuma rota (L6).

## Frontend — `apps/cromocard-frontend`

Nova feature `src/features/accessibility/` (ADR-040).

| Arquivo | O que muda | Requisitos |
|---|---|---|
| `accessibility.types.ts` · `accessibility.labels.ts` | preferências, opções e textos do frame | R2, R4, R5, R10, R11 |
| `accessibility.storage.ts` + `.spec.ts` | ler e gravar no `localStorage`, validando cada campo | R8 |
| `contexts/AccessibilityProvider.tsx` + `.spec.tsx` · `hooks/useAccessibility.ts` | estado, setters e gravação; o `<svg>` dos filtros | R3, R7, R8 |
| `hooks/useApplyAccessibility.ts` + `.spec.tsx` · `hooks/useSystemReducedMotion.ts` | atributos no `<html>` enquanto a layout está montada; preferência do sistema | R4, R5, R10–R12 |
| `src/styles/accessibility.css` (importado em `globals.css`) | escala, filtro, alto contraste e animações por atributo | R4, R5, R10, R11 |
| `components/AccessibilitySettings/` + `.spec.tsx` | bloco do frame `1160-37708`: escala (grupo de botões), `Select` do filtro e dois `Switch` | R1–R5, R7, R9–R11 |
| `src/app/App.tsx` | envolve o app no `AccessibilityProvider` | R8 |
| `SiteShell.tsx` · `AuthLayout.tsx` | chamam `useApplyAccessibility` | R12 |
| `features/users/pages/ProfilePage/ProfilePage.tsx` | mostra o `AccessibilitySettings` depois dos endereços | R1 |

## Testes

| Critério | O que o teste verifica | Onde |
|---|---|---|
| CA1 | padrão: 100%, "Nenhum (Visão Padrão)", alto contraste desligado, animações iguais ao sistema | `AccessibilitySettings.spec.tsx` |
| CA2 | alto contraste: `data-contrast="high"` na hora, outras preferências iguais | `AccessibilitySettings.spec.tsx` · `useApplyAccessibility.spec.tsx` |
| CA3 | filtro: `data-color-filter="deuteranopia"` na hora | `useApplyAccessibility.spec.tsx` |
| CA5 | voltar tudo ao padrão remove os atributos | `useApplyAccessibility.spec.tsx` |
| CA6 | sair e voltar: lê o alto contraste do armazenamento | `accessibility.storage.spec.ts` · `AccessibilityProvider.spec.tsx` |
| CA7 | print em 1280 px igual ao frame; matriz de responsividade | navegador (ADR-060, item 5) |
| CA8 | escala: `data-font-scale="large"` e o rótulo "Grande (115%)" | `AccessibilitySettings.spec.tsx` |
| CA9 | sistema com movimento reduzido: interruptor ligado; desligar grava `false` | `AccessibilitySettings.spec.tsx` |
| CA10 | layout do BackOffice não aplica os atributos; sair da área do cliente os remove | `useApplyAccessibility.spec.tsx` |

## Decisões técnicas

- As preferências ficam no navegador, e não no banco (L6): é preferência local, não dado do usuário. O `localStorage` aqui
  não guarda credencial (o ADR-043 só proíbe o token).
- O alto contraste, o filtro e a escala mudam por atributo no `<html>`, sem tema novo em cada componente: as telas que já
  usam os tokens e o `rem` mudam juntas.
- Quem aplica os atributos são as layouts da área pública e do cliente, e não o provider: assim o BackOffice fica no padrão
  sem regra própria (R12).

## Desvios na implementação

- O frontend #87 não criou o `AccessibilityProvider.spec.tsx`: o provider é coberto pelo `useApplyAccessibility.spec.tsx`
  (inclusive o erro de `useAccessibility` fora do provider) e pelo `AccessibilitySettings.spec.tsx`, e a leitura do
  armazenamento (CA6) pelo `accessibility.storage.spec.ts`.
