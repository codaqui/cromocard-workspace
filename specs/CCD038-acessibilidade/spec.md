# CCD038 — Acessibilidade

- **Status:** Em implementação
- **Fase:** MVP (era Futuro; puxada para o MVP em 22/11/2026 com as telas já no Figma, ADR-069)
- **User story:** #141 `CCD038 - Acessibilidade`
- **Caso de uso:** [38-acessibilidade.md](../../docs/Casos-De-Uso/38-acessibilidade.md) · complementos EA-038-01 e EA-038-02 em [escopo-adicional.md](../../docs/Casos-De-Uso/escopo-adicional.md)
- **Atores:** Cliente · **Pré-condições:** o cliente está logado e abre a página Perfil
- **Data:** 2026-12-01 · **Autor:** Lucca Rocha (revisão da spec de 21/11/2026 de Daniel Andrade, assumida do Gabriel Nascimento)
- **Aprovação:** Felipe Consulim (PO), 01/12/2026, com as decisões L1–L9 (codaqui/cromocard-workspace#150; aprovação repassada por Gabriel Nascimento). As L10–L15, decididas por Lucca Rocha em 01/12/2026, aguardam a validação do PO

## Objetivo

> Como Cliente preciso ajustar o tamanho do texto, o modo daltonismo, o alto contraste e as animações para conseguir navegar e visualizar as informações da plataforma com clareza.

A narrativa vem da Finalidade do caso de uso, revista em 01/12/2026: o narrador de tela saiu (L3) e a escala tipográfica e a redução de animações entraram (L7, L8).

## Fidelidade ao Figma (obrigatória)

> ⚠️ **A tela implementada tem que ficar IGUAL ao Figma.** Os frames listados em **Telas (Figma)** são o contrato visual
> desta user story: não são referência, sugestão nem inspiração. Layout, ordem dos blocos, medidas, espaçamentos,
> alinhamentos, cores, tipografia (fonte, peso, tamanho e altura de linha), raios, bordas, sombras, ícones, imagens, textos
> (letra por letra) e estados (vazio, erro, carregando, hover, foco, desabilitado) seguem o frame. Medidas e cores saem do
> Figma, nunca "a olho".
>
> - Nada é inventado, trocado ou "melhorado" fora do frame. Diferença entre o Figma e a documentação vira lacuna em
>   **Lacunas e decisões** e é decidida antes do código (ADR-060). Até a decisão, vale a documentação.
> - O que o Figma não desenha (R marcado em "O que falta no Figma") segue o estilo da própria tela: os mesmos componentes,
>   tokens e espaçamentos.
> - A tela só está pronta quando o print dela em 1280 px, lado a lado com o print do frame, não mostra diferença. Em
>   celular (375 px), tablet (768 px) e laptop (1024 px), mantém o mesmo design adaptado, sem quebra, corte nem rolagem
>   horizontal.
> - A revisão (`/cromocard-revisor`) reprova o PR que não estiver igual ao Figma.

## Requisitos

| ID | Requisito | Tipo | Origem |
|---|---|---|---|
| R1 | O bloco "Acessibilidade" ("Ajuste o tamanho do texto, o contraste e as animações.") fica na página Perfil do cliente logado | Tela | `38`, FP 1; Figma `1160-37708` (L1, L10) |
| R2 | O bloco oferece "Ajuste de Escala Tipográfica", "Filtro para Daltonismo", "Modo de Alto Contraste" e "Redução de Animações" | Campo | `38`, FP 2; Figma `1160-37708` (L3, L7, L8) |
| R3 | O cliente muda cada recurso de forma independente, e cada mudança vale na hora, sem botão de salvar e sem recarregar | Ação | `38`, FP 3–4 (L9) |
| R4 | "Filtro para Daltonismo" ("Otimiza as cores dos selos de raridade (Holo, Secret, Ultra Rare).") oferece "Nenhum (Visão Padrão)", "Protanopia", "Deuteranopia" e "Tritanopia", começa em "Nenhum (Visão Padrão)" e, escolhido um filtro, ajusta as cores da interface toda | Regra | `38`, FP 2 e 4; Figma `1160-37708` (L4, L13) |
| R5 | "Modo de Alto Contraste" ("Intensifica delineamento de bordas acrílicas") liga e desliga o contraste alto, começando desligado | Regra | `38`, FP 4; Figma `1160-37708` |
| ~~R6~~ | removido: sem narrador próprio; basta funcionar com os leitores de tela do sistema, critério de qualidade de todas as telas (L3, L5, L12) | — | — |
| R7 | Desativar todos os recursos volta ao tema padrão: escala "Padrão (100%)", filtro "Nenhum (Visão Padrão)", sem alto contraste e com as animações | Ação | `38`, FA 1–2 (L7, L8) |
| R8 | As escolhas ficam no navegador e continuam valendo nas próximas visitas naquele aparelho, inclusive depois de sair da conta | Regra | `38`, FP 5 (L6, L10) |
| R9 | O bloco fica igual ao frame `1160-37708`: layout, medidas, espaçamentos, cores, tipografia, ícones, textos e estados | Fidelidade | Figma `1160-37708`; ADR-060, itens 1 e 5; `CLAUDE.md`, Figma |
| R10 | "Ajuste de Escala Tipográfica" oferece "Pequeno (85%)", "Padrão (100%)", "Grande (115%)" e "Extra Grande (130%)", começa em "Padrão (100%)", mostra a escolha à direita do título e muda o tamanho do texto | Regra | EA-038-01; Figma `1160-37708` (L7) |
| R11 | "Redução de Animações" ("Desativa os efeitos animados das cartas.") desliga as animações e transições; sem escolha salva, começa igual ao `prefers-reduced-motion` do sistema, e depois vale a escolha do cliente | Regra | EA-038-02; `38`, FA 3–4 (L8, L11) |
| R12 | Os recursos valem na área pública e na do cliente; o BackOffice (`/backoffice`) fica sempre no tema padrão | Regra | `38`, FP 4 (L2, L14) |

## Critérios de aceite

- **CA1** (R1, R2) — **Dado** o cliente logado sem escolhas salvas, **quando** abre o Perfil, **então** vê o bloco "Acessibilidade" com a escala em "Padrão (100%)", o filtro em "Nenhum (Visão Padrão)", o alto contraste desligado e a redução de animações igual à do sistema.
- **CA2** (R3, R5) — **Dado** o alto contraste desligado, **quando** o cliente o liga, **então** a interface passa ao contraste alto sem recarregar, e as outras opções não mudam.
- **CA3** (R4) — **Dado** o filtro em "Nenhum (Visão Padrão)", **quando** o cliente escolhe "Deuteranopia", **então** as cores da interface mudam na hora.
- ~~CA4~~ removido com o R6 (L12).
- **CA5** (R7) — **Dado** os quatro recursos ativados, **quando** o cliente volta cada um ao padrão, **então** a interface volta ao tema padrão.
- **CA6** (R8) — **Dado** o alto contraste ligado, **quando** o cliente sai da conta e abre o site de novo no mesmo navegador, **então** o alto contraste continua ligado.
- **CA7** (R9) — **Dado** o bloco aberto em 1280 px, **quando** o print é comparado com o frame `1160-37708`, **então** não há diferença; e em 375, 768 e 1024 px o design se adapta sem quebra, corte nem rolagem horizontal.
- **CA8** (R10) — **Dado** a escala em "Padrão (100%)", **quando** o cliente escolhe "Grande (115%)", **então** o texto da interface cresce 15% na hora e o rótulo à direita passa a "Grande (115%)".
- **CA9** (R11) — **Dado** o sistema pedindo menos movimento e nenhuma escolha salva, **quando** o cliente abre o bloco, **então** a redução de animações aparece ligada; **quando** ele a desliga, **então** as animações voltam e a escolha fica salva.
- **CA10** (R12) — **Dado** o alto contraste e a escala "Extra Grande (130%)" salvos, **quando** um administrador abre o BackOffice no mesmo navegador, **então** o BackOffice aparece no tema e no tamanho padrão.

## Dados

| Tabela | Colunas e enums usados | Observação |
|---|---|---|
| — | — | As preferências ficam no `localStorage` do navegador, sem coluna nova no DER (L6) |

## Telas (Figma)

| Tela | Frame | Requisitos | Veredito |
|---|---|---|---|
| Perfil - meu perfil — bloco "Acessibilidade" | [1160-37708](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1160-37708) | R1–R5, R7, R9–R11 | ✅ Bate, com as decisões de 01/12/2026: o filtro vale para a interface toda, mas o texto do frame fica (L13) |

- Os outros frames de Perfil (`1160-38269`, `1160-38711`, `1160-39158`, `1160-39672`, `1160-40220`, `1160-40789`) repetem o
  bloco igual; os estados deles são da CCD048.
- O frame mostra a "Redução de Animações" ligada como exemplo; o estado inicial segue a R11.

## Fora do escopo

- Editar os dados pessoais, a foto e os endereços na mesma página — CCD048 e CCD091.
- Narrador de tela próprio (L3) e compatibilidade com leitores de tela, critério de qualidade de todas as telas (L12).
- O bloco para o visitante sem login (L10) e no BackOffice (L2).
- Guardar as preferências na conta, para valerem em outro aparelho (L6).

## Lacunas e decisões

| ID | Pergunta | Decisão | Onde foi registrada |
|---|---|---|---|
| L1 | O FP 1 põe "Acessibilidade" no menu de configurações; o Figma põe o bloco na página Perfil. Onde fica? | Na página Perfil, como no Figma. PO (Felipe Consulim), 01/12/2026 | `38`, FP 1; R1 |
| L2 | O visitante também ativa os recursos? E o administrador no BackOffice? | O visitante também ativa (salvo no navegador); o BackOffice fica de fora. PO, 01/12/2026; o lugar do visitante foi revisto na L10 | `38`, FP 4; R12 |
| L3 | Narrador próprio ou compatibilidade com os leitores de tela do sistema? | Basta funcionar com os leitores de tela do sistema; sem narrador próprio. PO, 01/12/2026 | `38`, Regras; R6 removido |
| L4 | Quais filtros e onde valem? | Protanopia, deuteranopia e tritanopia, na interface toda. PO, 01/12/2026 | `38`, FP 2; R4 |
| L5 | O que o narrador lê além do elemento focado? | Cai com a L3. PO, 01/12/2026 | R6 removido |
| L6 | Onde guardar as preferências? | No navegador (localStorage), sem coluna nova. PO, 01/12/2026 | `38`, FP 5; R8 |
| L7 | "Ajuste de Escala Tipográfica" só existe no Figma: implementar? | Sim. PO, 01/12/2026 | EA-038-01; R10 |
| L8 | "Redução de Animações" só existe no Figma: implementar? Respeita o sistema? | Sim, e respeita o prefers-reduced-motion. PO, 01/12/2026 | EA-038-02; R11 |
| L9 | As mudanças valem na hora ou depois de "Salvar alterações"? | Na hora, sem botão. PO, 01/12/2026 | `38`, FP 4; R3 |
| L10 | O bloco fica no Perfil (exige login), mas a L2 inclui o visitante. Onde ele acessa? | Só logado no MVP; as escolhas já salvas no navegador continuam valendo depois do logout. Lucca Rocha, 01/12/2026 | `38`, Pré-condições e Regras; R1, R8 |
| L11 | Redução de animações: qual vale quando o sistema e o site divergem? | Sem escolha salva, o interruptor começa igual ao sistema; depois vale a escolha do cliente. Lucca Rocha, 01/12/2026 | `38`, FA 3–4; R11 |
| L12 | O que substitui o FP 5 (narrador)? | Nada a mais: R6 e CA4 saem, e a compatibilidade com leitores segue como qualidade de todas as telas. Lucca Rocha, 01/12/2026 | Fora do escopo |
| L13 | O filtro vale para tudo, mas o texto do Figma cita só os selos de raridade. Qual texto? | Mantém o texto do Figma. Lucca Rocha, 01/12/2026 | R4; `38`, Regras |
| L14 | A escala tipográfica vale onde? | Na área pública e na do cliente; o BackOffice fica no padrão. Lucca Rocha, 01/12/2026 | EA-038-01; R10, R12 |
| L15 | A página Perfil está sendo refeita no PR frontend #63 (CCD048). Sobre o que nasce a branch? | Sobre `feature/1242-editar-dados-do-perfil`; o PR da CCD038 entra depois do #63. Lucca Rocha, 01/12/2026 | plano.md |
