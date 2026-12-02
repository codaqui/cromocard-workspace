# CCD106 — Salvar Rascunho de Carta

- **Status:** Implementada
- **Fase:** Escopo Adicional
- **User story:** #610 `CCD106-Salvar Rascunho de Carta` · responsável Lucas Oliveira Lima · Sprint 06
- **Caso de uso:** [106-salvar-rascunho-de-carta.md](../../docs/Casos-De-Uso/106-salvar-rascunho-de-carta.md) · índice: [escopo-adicional.md](../../docs/Casos-De-Uso/escopo-adicional.md)
- **Atores:** Administrador · **Pré-condições:** autenticado com papel `ADMIN`
- **Data:** 2026-10-22 · **Autor:** Daniel Andrade · revista em 2026-11-28 e 2026-11-29 por Lucas Oliveira Lima (L7–L13) e em 2026-11-30 com as decisões da revisão do código (L14–L28)
- **Aprovação:** 2026-10-22, Daniel Andrade (PO); reaprovada em 2026-11-12, depois da revisão do Figma do painel admin; volta a Rascunho em 2026-11-30: as decisões L7–L13 (propostas por Lucas Oliveira Lima em 28 e 29/11/2026) e L14–L28 (tomadas na revisão do código dos PRs codaqui/cromocard-backend#59 e codaqui/cromocard-frontend#45) foram validadas pelo PO, Felipe Consulim, em 01/12/2026 (registrada por Lucas Oliveira Lima a pedido do PO)

## Objetivo

> Como Administrador eu quero salvar uma carta incompleta como rascunho, fora do catálogo, para terminar o cadastro depois.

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
| R1 | Só `ADMIN`; `401` sem token, `403` para outro papel | Permissão | `106`, Pré-condições; ADR-005, item 4; ADR-011 |
| R2 | "Salvar como Rascunho" grava a carta com `status = DRAFT`, sem exigir todos os campos obrigatórios | Ação | `106`, FP 1–3 e Regras; ADR-053, item 5 |
| R3 | O rascunho não aparece no catálogo, nas buscas, nas coleções nem nas contagens do Dashboard do admin (total de cartas e novas na semana, pelo `created_at` da carta) | Regra | `106`, FP 4 e Regras; L15 |
| R4 | O admin abre o rascunho pelo filtro de status "Rascunhos" da Gestão de Catálogo; a linha mostra o selo "Rascunho" e só as ações editar e excluir, e o contador diz "N rascunhos encontrados" ("1 rascunho encontrado") | Ação | `106`, FP 5–6; frame `832-4379`; L22 |
| R5 | "Cadastrar Carta no Catálogo" (o botão padrão do formulário, também pelo Enter) valida os obrigatórios (nome, franquia, raridade, idioma e imagem da frente), muda para `ACTIVE` e registra `CARD_PUBLISHED` em `audit_logs` na mesma transação; cadastrar a carta direto, já `ACTIVE`, registra `CARD_CREATED` | Regra | `106`, FP 7–8 e Regras; CCD061 L6; L10; L16; L19; L26 |
| R6 | Publicar com campo obrigatório vazio indica o campo e mantém o rascunho | Regra | `106`, FA 1–2 |
| R7 | Excluir o rascunho (soft delete), com modal de confirmação e `audit_logs` | Ação | `106`, FA 3–4; ADR-015 |
| R8 | Ano de lançamento da carta | Campo | EA-061-06; DBML `cards.release_year` |
| R9 | Sem verso enviado, a publicação grava em `back_image_url` o verso padrão da própria categoria da carta ou do ancestral mais próximo que tenha um; editar uma carta publicada deixando o verso vazio grava o verso padrão da franquia final, também quando a franquia muda na mesma edição | Regra | EA-061-07; `106`, Regras; L8; L17; L18 |
| R10 | Aviso de possível carta duplicada (mesmo nome no mesmo álbum ou sem álbum, sem diferenciar maiúsculas e acentos, contando rascunhos), sem bloquear, mostrando só a primeira carta parecida, com o link "Ver carta existente" em nova aba (o perfil público da carta publicada ou, para rascunho, a Gestão no filtro Rascunhos com a busca pelo nome); a nota "Nenhuma carta parecida encontrada no catálogo." só aparece depois que a busca responde sem cartas | Regra | EA-061-08; `106`, Regras; L7; L11; L24; L25; L27 |
| R11 | Imagem da frente e do verso com no mínimo 1200×1600 px, no rascunho e na publicação | Regra | EA-061-09; `106`, Regras; L9 |
| R12 | A mesma numeração no mesmo álbum bloqueia o cadastro, o rascunho e a publicação com `409 CARD_NUMBER_TAKEN`, e o campo mostra "A numeração 004 já existe neste álbum." (número com três dígitos) | Regra | `832-7170`; DBML `cards (album_id, number) [unique]`; EA-061-08; `106`, Regras; L7; L21 |
| R13 | Cada tela desta user story fica igual ao seu frame do Figma (seção **Telas (Figma)**): layout, medidas, espaçamentos, cores, tipografia, ícones, imagens, textos e estados | Fidelidade | Figma (frames `278-3246`, `832-7170`, `832-7887`, `832-4379`, `832-5330`); ADR-060, itens 1 e 5; ADR-070; `CLAUDE.md`, Figma |

## Critérios de aceite

- **CA1** (R2, R3) — **Dado** o formulário só com o nome, **quando** o admin salva como rascunho, **então** a carta fica `DRAFT` e não aparece no catálogo público.
- **CA2** (R4) — **Dado** um rascunho salvo, **quando** o admin filtra por "Rascunhos", **então** vê a carta com o selo "Rascunho" e, ao editar, o formulário vem com os dados salvos.
- **CA3** (R5) — **Dado** um rascunho completo, **quando** o admin publica, **então** a carta fica `ACTIVE` e o log registra; dois cliques rápidos em "Confirmar" gravam uma vez só (L28).
- **CA4** (R6) — **Dado** um rascunho sem raridade, **quando** o admin publica, **então** a API responde `400` no campo e a carta continua `DRAFT`.
- **CA5** (R9) — **Dado** uma franquia com verso padrão, **quando** o admin cadastra sem verso, **então** a carta usa o verso padrão.
- **CA6** (R10) — **Dado** uma carta com o mesmo nome no álbum e outra numeração, **quando** o admin começa outra igual, **então** a tela avisa da possível duplicata com "Ver carta existente" e deixa cadastrar; com várias cartas parecidas, o aviso mostra só a primeira, e a nota "Nenhuma carta parecida encontrada no catálogo." só aparece depois que a busca responde sem cartas (L24, L27).
- **CA7** (R11) — **Dado** uma imagem de 800×1000 px, na frente ou no verso, **quando** o admin envia, **então** a API responde `400 IMAGE_TOO_SMALL` com o tamanho mínimo.
- **CA8** (R1) — **Dado** um token de `CUSTOMER`, **quando** chama uma das rotas, **então** recebe `403`.
- **CA9** (R7) — **Dado** um rascunho, **quando** o admin clica em excluir e confirma no modal, **então** o rascunho recebe `deleted_at` e o log registra.
- **CA10** (R12) — **Dado** uma carta com a numeração 004 no álbum, **quando** o admin salva outra com 004 no mesmo álbum, como rascunho ou publicando, **então** a API responde `409` e a carta não é gravada; o campo mostra "A numeração 004 já existe neste álbum." também quando o admin digitou "4" (L21).
- **CA11** (R9) — **Dado** uma subcategoria sem verso padrão próprio e ancestrais com verso padrão, **quando** o admin publica sem verso, **então** a carta grava o verso do ancestral mais próximo que tenha um (L18).
- **CA12** (R10) — **Dado** um rascunho com o mesmo nome, **quando** o admin clica em "Ver carta existente", **então** a Gestão de Catálogo abre no filtro Rascunhos com a busca pelo nome; e "Limpar todos os filtros" sai de Rascunhos e tira `status` e `q` da URL (L23).
- **CA13** (R5, R6) — **Dado** um rascunho editado no formulário, **quando** o admin publica e a publicação falha, **então** nenhuma alteração do formulário fica gravada.
- **CA14** (R3) — **Dado** um rascunho, uma carta publicada e um rascunho criado antes da semana e publicado hoje, **quando** o admin abre o Dashboard, **então** o total conta só as cartas publicadas e as "novas na semana" não contam o rascunho antigo publicado hoje (L15).
- **CA15** (R5) — **Dado** um rascunho completo, **quando** duas publicações dele chegam ao mesmo tempo, **então** só uma publica e grava um `CARD_PUBLISHED`, e a outra recebe `409 ALREADY_PUBLISHED`; se a gravação do log falha, a API responde `500` e a carta continua `DRAFT`, sem nada gravado (L19).
- **CA16** (R5) — **Dado** o formulário completo, **quando** o admin cadastra a carta direto, sem rascunho, **então** o log registra `CARD_CREATED`, e não `CARD_PUBLISHED` (L16).
- **CA17** (R9) — **Dado** uma carta publicada e uma franquia com verso padrão, **quando** o admin edita a carta deixando o verso vazio, trocando ou não a franquia na mesma edição, **então** a carta grava o verso padrão da franquia final; um rascunho editado sem verso continua sem verso (L17).
- **CA18** (R10) — **Dado** uma carta publicada com o mesmo nome, **quando** o admin clica em "Ver carta existente", **então** o perfil público da carta abre em nova aba, e o link tem o nome acessível "Ver carta existente (abre em nova aba)" (L25).
- **CA19** (R5) — **Dado** o formulário só com o nome, **quando** o admin aperta Enter num campo, **então** a tela valida como cadastro e marca os obrigatórios, sem salvar o rascunho (L26).
- **CA20** (R13) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é comparado lado a lado com o print do frame `278-3246` (Cadastrar nova carta), **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem, exceto a nota de duplicata no formulário vazio (L27); e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA21** (R13) — Igual ao CA20, para o frame `832-7170` (Erros de validação).
- **CA22** (R13) — Igual ao CA20, para o frame `832-7887` (Possível duplicata), exceto o texto do aviso (L7).
- **CA23** (R13) — Igual ao CA20, para o frame `832-4379` (Rascunhos).
- **CA24** (R13) — Igual ao CA20, para o frame `832-5330` (Excluir rascunho).

## Dados

| Tabela | Colunas usadas | Observação |
|---|---|---|
| `cards` | `status`, `release_year`, `back_image_url` | `status` e o enum `card_status` já vieram da CCD030; `release_year` é coluna nova (ADR-053) |
| `global_settings` | `catalog.default_backs` | só leitura, pelo `SettingsStore` (L20, ADR-089); a chave já é gravada pela CCD066/CCD104 (L2) |
| `audit_logs` | — | ação nova `CARD_PUBLISHED`, só para rascunho publicado; criar a carta já `ACTIVE` continua `CARD_CREATED` (L16) |

## Telas (Figma)

Conferidas de novo em 28/11/2026 (antes, em 12/11/2026, depois do ajuste do Figma à documentação); diferenças decididas na revisão do código em 30/11/2026 (L21, L22, L27). Links: `https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=<frame>`.

| Tela | Frame | Requisitos | Veredito |
|---|---|---|---|
| Cadastrar nova carta | `278-3246` | R2, R5, R8, R9, R11, R13 | ⚠️ Diferença decidida (L27): o frame mostra "Nenhuma carta parecida encontrada no catálogo." no formulário vazio; o app só mostra a nota depois que a busca pelo nome (2 letras ou mais) responde sem cartas |
| Erros de validação (rascunho sem raridade, imagem pequena) | `832-7170` | R6, R11, R12, R13 | ✅ Bate; a numeração repetida aparece com três dígitos, como no frame (L21) |
| Possível duplicata | `832-7887` | R10, R13 | ⚠️ Texto muda (L7): "Já existe uma carta com este nome neste álbum: …", porque a mesma numeração bloqueia |
| Rascunhos | `832-4379` | R3, R4, R13 | ✅ Bate, com o contador "N rascunhos encontrados" (L22) |
| Excluir rascunho | `832-5330` | R7, R13 | ✅ Bate |

- O verso deixou de ser obrigatório no Figma (R9).

## Fora do escopo

- Duplicar carta — CCD105.
- "Hash SHA-256 da imagem", "Checksum de Metadados", graduação "PSA GEM MT" e espaço de cor da imagem: efeito visual,
  retirados do Figma em 12/11/2026.

## Lacunas e decisões

| ID | Pergunta | Decisão | Onde foi registrada |
|---|---|---|---|
| L1 | O que o rascunho exige no mínimo? (proposta: só o nome, porque `cards.name` é obrigatório no DER) | Só o nome, porque `cards.name` é obrigatório no DER | `106`, FP 3 |
| L2 | Onde fica o verso padrão de cada franquia? (proposta: chave `catalog.default_backs` em `global_settings`, por categoria) | Chave `catalog.default_backs` em `global_settings`, por categoria | `escopo-adicional.md`, EA-061-07 |
| ~~L3~~ | ~~O que conta como duplicata? (proposta: mesmo nome e numeração no mesmo álbum, ou mesmo nome sem álbum; só aviso, sem bloquear)~~ | Substituída pela L7 | `escopo-adicional.md`, EA-061-08 |
| L4 | Onde os rascunhos aparecem? (proposta: filtro "Rascunhos" na lista de cartas) | Filtro "Rascunhos" na lista de cartas | `106`, FP 5 |
| L5 | Quais campos a publicação exige? | Nome, franquia, raridade, idioma e imagem da frente (CCD061 L6). Decisão do PO (Daniel, 12/11/2026), na revisão do Figma | `106`, FP 8 |
| L6 | Como o rascunho aparece na lista? | Filtro de status "Publicadas / Rascunhos" e selo "Rascunho"; na linha, só editar e excluir. Decisão do PO (Daniel, 12/11/2026) | `106`, FP 5 |
| L7 | O que é duplicata e o que bloqueia? O `832-7887` avisa para mesmo nome e numeração, mas o `832-7170` e o índice único `(album_id, number)` bloqueiam a numeração | A numeração repetida no álbum bloqueia (`409`). O aviso sem bloquear vale para o mesmo nome no mesmo álbum com outra numeração ou para o mesmo nome sem álbum, sem diferenciar maiúsculas e acentos, contando rascunhos e ignorando as excluídas. O texto do aviso vira "Já existe uma carta com este nome neste álbum: …". R10 e CA6 reescritos (antes, mesmo nome e numeração era só aviso). Proposta do Lucas, 28/11/2026, aguardando o PO | `escopo-adicional.md`, EA-061-08; R10, R12 |
| L8 | O verso padrão é gravado na carta ou resolvido na leitura? E para subcategoria? | É gravado em `back_image_url` ao publicar sem verso; ~~a subcategoria usa o da categoria raiz~~ vale o verso da própria categoria ou do ancestral mais próximo que tenha um (corrigido pela L18). Trocar o padrão depois não muda as cartas já publicadas. Proposta do Lucas, 28/11/2026, aguardando o PO | `escopo-adicional.md`, EA-061-07; R9 |
| L9 | O mínimo de 1200×1600 vale para o verso e para o rascunho? | Sim: frente e verso, sempre. A API recusa no upload da pasta `cards` com `400 IMAGE_TOO_SMALL`. Proposta do Lucas, 28/11/2026, aguardando o PO | `escopo-adicional.md`, EA-061-09; R11 |
| L10 | Como publicar e auditar? | Pelo `POST /cards/:id/publish` ou criando já com `status = ACTIVE`, que exige os obrigatórios. Publicar um rascunho registra `CARD_PUBLISHED`; criar já `ACTIVE` registra `CARD_CREATED` (L16). O rascunho pode ser editado e salvo de novo quantas vezes for preciso (`106`, Regras). Decisão técnica proposta pelo Lucas, 28/11/2026, aguardando o PO | plano; `106`, Regras |
| L11 | Para onde leva "Ver carta existente" quando a duplicata é um rascunho, que não tem página pública? | Para a Gestão de Catálogo, no filtro Rascunhos e com a busca pelo nome. Proposta do Lucas na revisão, 29/11/2026, aguardando o PO | `escopo-adicional.md`, EA-061-08; R10, CA12 |
| L12 | Como publicar um rascunho editado sem gravar pela metade? | `POST /cards/:id/publish` aceita os campos do formulário (opcionais), grava e publica numa transação só (completada pela L19). Proposta do Lucas, 29/11/2026, aguardando o PO | plano, contrato; CA13; ADR-089 |
| L13 | Quem lê o verso padrão de `global_settings`? | Um leitor do domínio settings (`settings-default-backs.reader.ts`), injetado no catalog pela porta `DefaultBacksReader`; no frontend, a consulta das categorias padrão sai pelo catalog. O leitor passou a usar o `SettingsStore` (L20). Proposta do Lucas, 29/11/2026, aguardando o PO | plano; ADR-089 |
| L14 | A prévia do verso padrão no formulário pode ficar limitada às 100 primeiras categorias (o `pageSize` máximo da API)? | Não: o formulário busca todas as páginas de categorias (`useAllCategories`) para subir a cadeia da franquia, e a prévia "PADRÃO" sai igual ao que a API grava. Um campo `effectiveBackImageUrl` vindo da API não foi feito porque mudaria o contrato. Decidido na revisão do código, 30/11/2026 (pedido na revisão do PR #79, 29/11/2026) | plano; R9 |
| L15 | O Dashboard do admin conta rascunhos? | Não: o total de cartas e as "novas na semana" contam só cartas `ACTIVE`. "Nova na semana" usa o `created_at` da carta, então um rascunho antigo publicado hoje não entra. Decidido na revisão do código, 30/11/2026 | `106`, Regras; R3, CA14 |
| L16 | Criar a carta já `ACTIVE` grava `CARD_PUBLISHED`? | Não: `CARD_PUBLISHED` vale só para rascunho publicado; criar a carta já `ACTIVE` grava `CARD_CREATED`. Decidido na revisão do código, 30/11/2026 | `106`, Regras; R5, CA16; plano |
| L17 | Editar uma carta publicada e apagar o verso deixa a carta sem verso? | Não: editar carta publicada deixando o verso vazio grava o verso padrão da franquia final, também quando a franquia muda no mesmo `PATCH`; o rascunho não é afetado. Sem verso padrão na cadeia, a carta fica sem verso. Decidido na revisão do código, 30/11/2026 | `106`, Regras; `escopo-adicional.md`, EA-061-07; R9, CA17 |
| L18 | De qual categoria vem o verso padrão de uma subcategoria? | Vale o verso da própria categoria ou do ancestral mais próximo que tenha um (corrige a L8, que dizia "da raiz"). Decidido na revisão do código, 30/11/2026 | `escopo-adicional.md`, EA-061-07; R9, CA11 |
| L19 | Duas publicações ao mesmo tempo, ou o log que falha, podem deixar a publicação pela metade? | Publicar troca o status só se a carta ainda for rascunho não excluído (`UPDATE` condicional) e grava `CARD_PUBLISHED` na mesma transação. Quem perde a corrida recebe `409 ALREADY_PUBLISHED`; se o log falha, `500` e nada fica gravado. Depois do commit, a publicação limpa o cache da contagem de cartas por categoria (ADR-083). Decidido na revisão do código, 30/11/2026 | ADR-089; plano; R5, CA15 |
| L20 | O leitor do verso padrão pode consultar `global_settings` direto pelo Prisma? | Não: o leitor usa a porta `findValue` do `SettingsStore`, montado num `settings-store.module` próprio, sem ciclo com o catalog. JSON quebrado em `catalog.default_backs` passa a dar erro (`500`), como nas outras chaves. Decidido na revisão do código, 30/11/2026 | ADR-089; plano |
| L21 | Como a mensagem do `409` da numeração mostra o número? | A API devolve `409 CARD_NUMBER_TAKEN` com `details [{ field: "number", message: "A numeração <n> já existe neste álbum." }]`, com o número como foi enviado; o frontend formata com três dígitos: "A numeração 004 já existe neste álbum.", como no frame `832-7170`. Decidido na revisão do código, 30/11/2026 | `escopo-adicional.md`, EA-061-08; R12, CA10; plano, contrato |
| L22 | O que o contador da lista diz no filtro Rascunhos? | "N rascunhos encontrados" ou "1 rascunho encontrado", como no frame `832-4379`. Decidido na revisão do código, 30/11/2026 | R4; Telas |
| L23 | "Limpar todos os filtros" sai de Rascunhos quando a Gestão abriu pelo link da duplicata? | Sim: sai de Rascunhos e tira `status` e `q` da URL. Decidido na revisão do código, 30/11/2026 | CA12 |
| L24 | Quantas cartas parecidas o aviso mostra? | Só a primeira que a API devolve, com "neste álbum" ou "sem álbum" e ", salva como rascunho" quando ela é rascunho. Decidido na revisão do código, 30/11/2026 | `escopo-adicional.md`, EA-061-08; R10, CA6 |
| L25 | Onde "Ver carta existente" abre? | Em nova aba: o perfil público da carta publicada ou a Gestão em Rascunhos para o rascunho (L11), com o nome acessível "Ver carta existente (abre em nova aba)". Decidido na revisão do código, 30/11/2026 | `escopo-adicional.md`, EA-061-08; R10, CA18 |
| L26 | O que o Enter faz no formulário? | Valida como cadastro: o botão padrão é "Cadastrar Carta no Catálogo", e "Salvar como Rascunho" é um botão comum. Decidido na revisão do código, 30/11/2026 | R5, CA19 |
| L27 | Quando aparece a nota "Nenhuma carta parecida encontrada no catálogo."? | Só depois que a busca pelo nome (2 letras ou mais) responde sem cartas; o formulário vazio fica sem a nota. Diferença aceita em relação ao estado inicial do frame `278-3246`. Decidido na revisão do código, 30/11/2026 | `escopo-adicional.md`, EA-061-08; R10, CA6, CA20; Telas |
| L28 | Dois cliques rápidos em "Confirmar" gravam duas vezes? | Não: gravam uma vez só (cadastro ou publicação), como já acontecia em "Salvar como Rascunho". Decidido na revisão do código, 30/11/2026 | CA3; plano |
