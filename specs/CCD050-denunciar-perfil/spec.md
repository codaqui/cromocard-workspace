# CCD050 — Denunciar Perfil

- **Status:** Rascunho
- **Fase:** MVP
- **User story:** #1265 `CCD050 - Denunciar Perfil` (criada em 22/11/2026)
- **Caso de uso:** [50-denunciar-perfil.md](../../docs/Casos-De-Uso/50-denunciar-perfil.md)
- **Atores:** Cliente · **Pré-condições:** autenticado e com acesso ao perfil que deseja denunciar
- **Data:** 2026-11-21 · **Autor:** Daniel Andrade
- **Aprovação:** — (L1–L6, L8, L9, L11 e L12 validadas pelo PO nas revisões de codaqui/cromocard-backend#101 e codaqui/cromocard-frontend#77 em 01/12/2026; a L7, da análise no BackOffice, segue pendente e fora do escopo)

## Objetivo

> Como Cliente preciso poder reportar um perfil inteiro na plataforma caso suspeite que seja um bot ou golpista.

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
| R1 | Denunciar exige login: a API responde `401` sem token | Permissão | `50`, Pré-condições; ADR-005 (L1) |
| R2 | O perfil público do usuário mostra a opção "⚑ Denunciar perfil" | Tela | `50`, FP 1–2; EA-080-01; Figma `1160-1396` |
| R3 | "Denunciar perfil" abre o modal "Denunciar @<nome de usuário>" com as categorias "Perfil falso ou bot", "Tentativa de golpe", "Conteúdo ofensivo no perfil" e "Outro motivo", uma só escolhida | Campo | `50`, FP 3–5; Figma `1160-17495` (L5) |
| R4 | "DETALHES (OPCIONAL)" aceita uma descrição de até 500 caracteres | Campo | `50`, FP 5; DBML `reports.description` (500) |
| R5 | O motivo é obrigatório: sem motivo, a denúncia não é enviada e a tela pede a seleção de um motivo; a API responde `400` | Regra | `50`, FP 6 e FA 1–2; DBML `reports.reason` (obrigatória) |
| R6 | "Enviar denúncia" grava `reports` com `reporter_id` = usuário, `target_user_id` = dono do perfil, `target_type = PROFILE`, `reason`, `description` e `status = PENDING` | Regra | `50`, FP 7–8; DBML `reports`, `report_target_type`; ADR-032 |
| R7 | Depois de gravar, a tela informa que a denúncia foi enviada para análise | Mensagem | `50`, FP 8 (L6) |
| R8 | "Cancelar" ou o "✕" fecha o modal sem registrar a denúncia | Ação | `50`, FA 3–4 |
| R9 | Perfil inexistente ou de conta excluída responde `404`; perfil de usuário suspenso ou bloqueado pode ser denunciado (L11) | Regra | ADR-015, item 8; ADR-011 |
| R10 | Cada tela desta user story fica igual ao seu frame do Figma (seção **Telas (Figma)**): layout, medidas, espaçamentos, cores, tipografia, ícones, imagens, textos e estados | Fidelidade | Figma (`1160-1396`, `1160-17495`); ADR-060, itens 1 e 5; `CLAUDE.md`, Figma |
| R11 | Denunciar de novo um perfil que o usuário já denunciou, com a denúncia ainda `PENDING`, responde `409 REPORT_ALREADY_PENDING` e nada é gravado | Regra | `47` (mesma regra da denúncia pelo chat); L3 |
| R12 | Denunciar o próprio perfil responde `400 CANNOT_REPORT_SELF`, e o link "Denunciar perfil" não aparece para o dono | Regra | L2 |
| R13 | Só `CUSTOMER` e `SELLER` denunciam; `ADMIN` recebe `403` | Permissão | L9 |

## Critérios de aceite

- **CA1** (R2, R3, R6, R7) — **Dado** Gabriel logado no perfil público de tiago_trocas, **quando** seleciona "Denunciar perfil", escolhe "Tentativa de golpe", escreve um detalhe e seleciona "Enviar denúncia", **então** `reports` é gravado com `target_type = PROFILE`, `target_user_id` de tiago_trocas e `status = PENDING`, e a tela informa que a denúncia foi enviada para análise.
- **CA2** (R5) — **Dado** o modal sem motivo escolhido, **quando** Gabriel seleciona "Enviar denúncia", **então** nada é gravado e a tela pede a seleção de um motivo; a API responde `400` sem `reason`.
- **CA3** (R4) — **Dado** um detalhe com mais de 500 caracteres, **quando** Gabriel envia, **então** a API responde `400` e nada é gravado.
- **CA4** (R8) — **Dado** o modal com um motivo escolhido, **quando** Gabriel seleciona "Cancelar" ou o "✕", **então** o modal fecha e nada é gravado.
- **CA5** (R1) — **Dado** um visitante sem login, **quando** chama a rota de denúncia, **então** recebe `401`.
- **CA6** (R9) — **Dado** um perfil de conta excluída, **quando** Gabriel tenta denunciá-lo, **então** recebe `404`; já um perfil de usuário suspenso ou bloqueado é denunciado normalmente (`201`).
- **CA7** (R10) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é comparado lado a lado com o print do frame `1160-1396` (perfil público com "Denunciar perfil"), **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA8** (R10) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é comparado lado a lado com o print do frame `1160-17495` (denunciar perfil), **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA9** (R11) — **Dado** Gabriel com uma denúncia `PENDING` contra tiago_trocas, **quando** denuncia o mesmo perfil de novo, **então** a API responde `409 REPORT_ALREADY_PENDING` e continua só uma denúncia gravada.
- **CA10** (R12) — **Dado** Gabriel logado, **quando** a rota de denúncia recebe o id dele mesmo, **então** a API responde `400 CANNOT_REPORT_SELF` e nada é gravado; no próprio perfil, o link "Denunciar perfil" não aparece.
- **CA11** (R13) — **Dado** um administrador logado, **quando** chama a rota de denúncia, **então** recebe `403`.

## Dados

| Tabela | Colunas e enums usados | Observação |
|---|---|---|
| `reports` | `reporter_id`, `target_user_id`, `target_type` (`PROFILE`), `reason`, `description`, `status` (`PENDING`) | `reason` obrigatório (90); `description` até 500; `status` default `PENDING`; alvo polimórfico (ADR-032) |
| `users` | `id`, `username`, `deleted_at` | dono do perfil denunciado |

## Telas (Figma)

| Tela | Frame | Requisitos | Veredito |
|---|---|---|---|
| Público - Perfil público do usuário | [1160-1396](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1160-1396) | R2 | ✅ Bate: o visitante vê "Denunciar perfil", e o link abre o "Entre para continuar" (L1) |
| Público - Perfil público - denunciar perfil | [1160-17495](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1160-17495) | R3–R5, R8 | ⚠️ Bate, menos a frase do prazo de 24 horas, que o PO tirou (L4) |

- **Diferenças com o Figma** (decididas em Lacunas e decisões): perfil público — o frame é da visão do visitante ("Entrar",
  "Criar conta grátis") e mostra "Denunciar perfil"; o `50` exige login, então o link abre o "Entre para continuar" (L1). No
  celular e no tablet (até `48rem`), o campo de detalhes e os botões têm 16 px de texto e 40 px de altura (L12).
- **Só no Figma** (decidido em Lacunas e decisões): "A moderação analisa em até 24 horas." não entra (L4).
- **O que falta no Figma** (implementar mesmo assim, no estilo da tela): R5 aviso de motivo obrigatório; R7 confirmação de
  denúncia enviada.

## Fora do escopo

- O perfil público em si (dados, vendas, anúncios) — CCD080 (EA-080-01). A vitrine de conquistas — CCD049.
- Bloquear ou denunciar pelo chat — CCD047. Denunciar anúncio — CCD082. Denunciar vendedor — CCD083. A CCD090 (Denunciar Usuário) fechou sem código: o caminho pelo perfil público dela é este, também para o vendedor (L10).
- Analisar a denúncia no BackOffice (L7).

## Lacunas e decisões

| ID | Pergunta | Decisão | Onde foi registrada |
|---|---|---|---|
| L1 | O visitante vê "Denunciar perfil" no frame `1160-1396`. Ao selecionar, o que acontece? (proposta: o "Entre para continuar" da busca, `1160-2457`) Ou o link só aparece para quem está logado? | O link "⚑ Denunciar perfil" aparece para o visitante, como no frame; ao selecioná-lo, abre o "Entre para continuar" (o diálogo da busca, `1160-2457`) e nada é enviado, porque a API exige login (R1); validada pelo PO (Felipe Consulim, 01/12/2026) na revisão de codaqui/cromocard-frontend#77 | R1, R2; plano (Frontend) |
| L2 | O dono do perfil vê "Denunciar perfil" na própria página? (proposta: não; a API recusa denunciar a si mesmo com `400`) | Não: o link fica escondido para o dono e a API recusa com `400 CANNOT_REPORT_SELF`; validada pelo PO (Felipe Consulim, 01/12/2026) na revisão de codaqui/cromocard-backend#101 | R12; CA10; plano (Regras) |
| L3 | Denunciar o mesmo perfil de novo, com uma denúncia ainda `PENDING`, cria outra ou é recusado? | Recusada com `409 REPORT_ALREADY_PENDING`, igual à denúncia pelo chat (CCD047); quando a denúncia deixa de ser `PENDING`, o usuário pode denunciar de novo; validada pelo PO (Felipe Consulim, 01/12/2026) na revisão de codaqui/cromocard-backend#101 | R11; CA9; plano (Regras) |
| L4 | Só no Figma: "A denúncia é sigilosa: a pessoa não sabe quem denunciou. A moderação analisa em até 24 horas.". Faz sentido prometer sigilo e prazo? (sigilo: a API nunca mostra o denunciante ao denunciado) | Só o sigilo: "A denúncia é sigilosa: a pessoa não sabe quem denunciou."; o prazo de 24 horas do frame não entra, porque nenhuma fila do BackOffice analisa denúncia de perfil (L7). O Gabriel é avisado de que o frame promete mais do que o sistema cumpre; validada pelo PO (Felipe Consulim, 01/12/2026) na revisão de codaqui/cromocard-frontend#77 | R3; frame `1160-17495`; plano (Frontend) |
| L5 | Os motivos são fixos? Como ficam gravados em `reports.reason` (texto da tela ou código)? "Outro motivo" exige detalhes? A lista difere da do chat (CCD047) | Os quatro motivos são fixos e o texto da tela é gravado como está em `reports.reason`; "Outro motivo" não exige detalhe; validada pelo PO (Felipe Consulim, 01/12/2026) na revisão de codaqui/cromocard-backend#101 | R3, R4; plano (Regras) |
| L6 | Texto exato da confirmação de envio e do aviso de motivo obrigatório; pedir o frame ao Gabriel | Aviso de motivo obrigatório: "Escolha um motivo para enviar a denúncia."; confirmação: toast "Denúncia enviada" com o detalhe "Obrigado por avisar. Nossa equipe vai analisar o perfil, e a pessoa não sabe quem denunciou."; denúncia repetida: "Você já denunciou este perfil. A moderação está analisando."; falha: "Não foi possível enviar a denúncia. Tente de novo."; validada pelo PO (Felipe Consulim, 01/12/2026) na revisão de codaqui/cromocard-frontend#77 | R5, R7, R11; plano (Frontend) |
| L7 | Quem analisa a denúncia de perfil? A fila do BackOffice (CCD062) só trata `GROUP_MESSAGE` | pendente | — |
| L8 | O perfil do frame é de um vendedor: a denúncia usa `PROFILE` ou `SELLER` (CCD083)? (proposta: `PROFILE` sempre que vier desta página) | `PROFILE` sempre que a denúncia vier desta página, também para o vendedor; validada pelo PO (Felipe Consulim, 01/12/2026) na revisão de codaqui/cromocard-backend#101 | R6; plano (Regras) |
| L9 | O ator é Cliente: `SELLER` e `ADMIN` também denunciam por aqui? (proposta: `CUSTOMER` e `SELLER`) | `CUSTOMER` e `SELLER` denunciam; `ADMIN` recebe `403`; validada pelo PO (Felipe Consulim, 01/12/2026) na revisão de codaqui/cromocard-backend#101 | R13; CA11; plano (Regras) |
| L10 | A CCD090 (Denunciar Usuário) pede "Denunciar" no perfil do comprador para o vendedor, com o mesmo modal desta spec. Onde fica? | Nesta spec: o "⚑ Denunciar perfil" vale para cliente e vendedor, e a CCD090 fechou sem código. Decisão do Gabriel na CCD090 (30/11/2026) | CCD090, L2; **Fora do escopo** |
| L11 | O perfil de um usuário suspenso ou bloqueado pode ser denunciado? | Pode: só conta excluída ou inexistente responde `404` (R9). A página pública não abre perfil suspenso ou bloqueado (CCD080, L10), então esse caso só chega pela API; validada pelo PO (Felipe Consulim, 01/12/2026) na revisão de codaqui/cromocard-backend#101 | R9; CA6 |
| L12 | O campo "DETALHES (OPCIONAL)" e os botões do modal têm 38 px de altura e texto de 13 px no frame; a regra de responsividade do projeto pede 16 px de texto e 40 px de alvo de toque no celular. Qual vale? | Desktop como o frame; até `48rem` (celular e tablet), 16 px de texto e 40 px de altura, no mesmo estilo; validada pelo PO (Felipe Consulim, 01/12/2026) na revisão de codaqui/cromocard-frontend#77 | R10; CA7, CA8; plano (Frontend) |
