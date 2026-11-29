# CCD054 — Limpar Central de Notificações

- **Status:** Em implementação
- **Fase:** MVP
- **User story:** #1308 `CCD054 - Limpar Central de Notificações` (criada em 22/11/2026)
- **Caso de uso:** [54-limpar-central-de-notificacoes.md](../../docs/Casos-De-Uso/54-limpar-central-de-notificacoes.md) · escopo adicional: EA-054-01 a EA-054-03 ([escopo-adicional.md](../../docs/Casos-De-Uso/escopo-adicional.md))
- **Atores:** Cliente e Vendedor · **Pré-condições:** autenticado como cliente ou vendedor, com notificações na central
- **Data:** 2026-11-21 (decisões em 2026-11-29) · **Autor:** Daniel Andrade
- **Aprovação:** Daniel Andrade, 2026-11-29 (decisões L1–L7); validada pelo PO (Felipe Consulim, 29/11/2026), com o ADR-079, na revisão de codaqui/cromocard-workspace#83

## Objetivo

> Como Cliente preciso um botão de "Marcar todas como lidas" para zerar rapidamente o contador de avisos do sistema.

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
| R1 | Só usuário autenticado (cliente ou vendedor) marca, limpa ou exclui na própria central: `401` sem token; as notificações de outros usuários não mudam | Permissão | `54`, Pré-condições; ADR-005; ADR-011; ADR-079, item 2 |
| R2 | A central tem a opção "Limpar notificações", no estilo dos botões do topo, ao lado de "Marcar todas como lidas" e "Configurar Alertas" | Ação | `54`, FP 1–3 (L1) |
| R3 | "Limpar notificações" pede confirmação: "Limpar a central?", "Todas as notificações saem da central. Esta ação não pode ser desfeita.", com "Limpar notificações" e "Cancelar" | Ação | `54`, FP 4 (L3) |
| R4 | Confirmada a limpeza, todas as notificações do usuário saem da central: `deleted_at = now()` (soft delete), mesmo com um filtro aplicado | Regra | `54`, FP 5–6; ADR-079, itens 1 e 3 (L2, L7) |
| R5 | Depois da limpeza, a central é atualizada e informa "Central de notificações limpa." | Mensagem | `54`, FP 7 (L3) |
| R6 | Cancelar a confirmação mantém as notificações sem alteração | Ação | `54`, FA 1–2 |
| R7 | Sem notificações, "Limpar notificações" informa "Sua central já está vazia." e nada é gravado | Mensagem | `54`, FA 3 (L3) |
| R8 | "Marcar todas como lidas" marca todas as notificações não lidas do usuário como lidas (`is_read = true`), mesmo com filtro, zera o contador do sino e o "Não Lidas" e mostra "Tudo em dia!" | Ação | user story (narrativa); `54`, FA 4–5 (L1, L7) |
| R9 | Cada tela desta user story fica igual ao seu frame do Figma (seção **Telas (Figma)**): layout, medidas, espaçamentos, cores, tipografia, ícones, imagens, textos e estados | Fidelidade | Figma (frames da seção Telas); ADR-060, itens 1 e 5; `CLAUDE.md`, Figma |
| R10 | Depois de marcar todas, aparece o aviso "<n> notificações marcadas como lidas" com "Desfazer", que volta a não lidas exatamente as notificações que acabaram de ser marcadas | Ação | `54`, FA 5, 7–8; EA-054-01 (L4) |
| R11 | O menu "⋮" de cada notificação tem "Excluir notificação", que a remove da central (`deleted_at = now()`) e informa "Notificação excluída." | Ação | `54`, FA 9–10; EA-054-02; ADR-079 (L5) |
| R12 | O grupo "HOJE" mostra só as notificações não lidas; o grupo "ANTERIORES" mostra todas | Tela | `54`, FA 6; EA-054-03 (L6) |

## Critérios de aceite

- **CA1** (R2–R5) — **Dado** um cliente com 4 notificações, **quando** ele seleciona "Limpar notificações" e confirma, **então** as 4 ficam com `deleted_at` preenchido, a central fica vazia e aparece "Central de notificações limpa.".
- **CA2** (R6) — **Dado** a confirmação aberta, **quando** o cliente cancela, **então** as 4 notificações continuam na central, sem mudança no banco.
- **CA3** (R7) — **Dado** um cliente sem notificações, **quando** seleciona "Limpar notificações", **então** vê "Sua central já está vazia." e nada é gravado.
- **CA4** (R8, R10, R12) — **Dado** 5 notificações não lidas, **quando** o cliente seleciona "Marcar todas como lidas", **então** as 5 ficam com `is_read = true`, o contador do sino e o "Não Lidas" passam a 0, a central mostra "Tudo em dia!", o grupo "HOJE" some e aparece "5 notificações marcadas como lidas" com "Desfazer".
- **CA5** (R1) — **Dado** uma chamada sem token, **quando** pede para marcar todas, desfazer, limpar ou excluir, **então** recebe `401`; **dado** os clientes A e B com notificações, **quando** A marca todas ou limpa a central, **então** as notificações de B não mudam.
- **CA6** (R4, R8, R11) — **Dado** a API falhando ao marcar, limpar ou excluir, **quando** o cliente faz a ação, **então** as notificações continuam como estavam e aparece um aviso de erro no estilo da tela.
- **CA7** (R9) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é comparado lado a lado com o print do frame `490-796`, **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem, fora o botão "Limpar notificações" (L1); e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA8** (R9) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é comparado lado a lado com o print do frame `675-11716`, **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA9** (R9) — **Dado** a tela implementada aberta em 1280 px com o menu "⋮" aberto, **quando** o print dela é comparado lado a lado com o print do frame `675-12111`, **então** o menu tem "Excluir notificação" como no frame, sem "Fixar no topo" (CCD053, L8) e sem a barra de seleção (L5); e em 375, 768 e 1024 px o menu se adapta sem corte.
- **CA10** (R10) — **Dado** as 5 notificações recém-marcadas e uma sexta que já estava lida, **quando** o cliente seleciona "Desfazer", **então** as 5 voltam a `is_read = false`, a sexta continua lida, o "Não Lidas" volta a 5 e o grupo "HOJE" volta a mostrá-las.
- **CA11** (R11) — **Dado** uma notificação na central, **quando** o cliente escolhe "Excluir notificação" no menu "⋮", **então** ela fica com `deleted_at` preenchido, sai da central e aparece "Notificação excluída."; excluir a notificação de outro usuário responde `404`.
- **CA12** (R12) — **Dado** uma notificação de hoje não lida, **quando** o cliente a marca como lida pelo "✓", **então** ela sai do grupo "HOJE"; uma notificação lida de ontem continua em "ANTERIORES".
- **CA13** (R4, R8) — **Dado** o filtro "Novas Mensagens" aplicado, **quando** o cliente marca todas como lidas ou limpa a central, **então** a ação vale também para as notificações das outras categorias.

## Dados

| Tabela | Colunas e enums usados | Observação |
|---|---|---|
| `notifications` | `id`, `user_id`, `is_read`, `created_at`, `deleted_at` | `is_read` default `false`; `deleted_at` nulo = na central; remover é soft delete (ADR-079) |

## Telas (Figma)

| Tela | Frame | Requisitos | Veredito |
|---|---|---|---|
| Painel principal de notificações | [490-796](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=490-796) | R2, R8 | ⚠️ Tem "Marcar todas como lidas"; "Limpar notificações" entra no mesmo estilo (L1) |
| Notificações — central com todas lidas | [675-11716](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=675-11716) | R8, R10, R12 | ✅ Bate (L4, L6) |
| Notificações — ações da notificação | [675-12111](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=675-12111) | R11 | ⚠️ "Excluir notificação" bate; sem a barra de seleção (L5) |

- Textos: "Marcar todas como lidas", "Limpar notificações", "Limpar a central?", "Todas as notificações saem da central. Esta ação não pode ser desfeita.", "Cancelar", "Central de notificações limpa.", "Sua central já está vazia.", "<n> notificações marcadas como lidas", "Desfazer", "0 Não Lidas", "Tudo em dia!", "Você não tem notificações não lidas. Avisaremos quando chegar algo novo.", "Configurar alertas", "Excluir notificação", "Notificação excluída.".
- **Diferenças com o Figma** (decididas): o topo ganha o botão "Limpar notificações" (L1); `675-12111` sem a barra "2 notificações selecionadas" (L5).
- **O que falta no Figma** (implementar no estilo da tela): R2 o botão "Limpar notificações"; R3 a confirmação; R5, R7 e R11 os avisos; o aviso de erro (CA6).

## Fora do escopo

- Seleção de várias notificações e as ações em lote da barra de seleção (L5).
- "Fixar no topo" no menu "⋮" (CCD053, L8).
- Ver, abrir e marcar uma notificação como lida; filtros — CCD053.
- A aba "Meus Favoritos" — CCD055, CCD056 e CCD057.

## Lacunas e decisões

| ID | Pergunta | Decisão | Onde foi registrada |
|---|---|---|---|
| L1 | "Limpar notificações" (caso 54) ou "Marcar todas como lidas" (user story e Figma)? | Os dois: "Marcar todas como lidas" como no Figma e "Limpar notificações" com confirmação, no estilo dos botões do topo (Daniel, 29/11/2026) | `54`, Finalidade, FP 3–7 e FA 4–5; R2, R8 |
| L2 | O ADR-015 (item 4) diz que `notifications` nunca é excluída, mas o DBML tem `deleted_at` | Soft delete com `deleted_at`, só pelo dono (Daniel, 29/11/2026) | ADR-079; R4, R11 |
| L3 | Textos da confirmação e dos avisos de limpar | "Limpar a central?", "Todas as notificações saem da central. Esta ação não pode ser desfeita.", "Central de notificações limpa.", "Sua central já está vazia." (Daniel, 29/11/2026) | `54`, FP 4 e 7, FA 3; R3, R5, R7 |
| L4 | "Desfazer" no aviso de marcar todas (só no Figma) | Sim: volta a não lidas exatamente as que acabaram de ser marcadas (Daniel, 29/11/2026) | `54`, FA 7–8; EA-054-01; R10 |
| L5 | Seleção de várias notificações e "Excluir notificação" (só no Figma) | Só "Excluir notificação" no "⋮", com soft delete; a seleção fica fora porque o Figma não desenha como selecionar (Daniel, 29/11/2026) | `54`, FA 9–10; EA-054-02; R11 |
| L6 | Depois de marcar todas, as lidas somem ou só perdem o destaque? | Seguir o Figma: o grupo "HOJE" mostra só as não lidas, "ANTERIORES" mostra todas; nada muda no banco. Ajusta o R3 da CCD053 e o FP 3 do `53` para o grupo "HOJE" (Daniel, 29/11/2026) | `54`, FA 6; EA-054-03; R12 |
| L7 | Com filtro, marcar todas e limpar valem só para o filtro? | Valem para a central inteira (Daniel, 29/11/2026) | `54`, FP 6 e FA 5; R4, R8, CA13 |
