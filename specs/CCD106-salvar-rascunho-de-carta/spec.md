# CCD106 — Salvar Rascunho de Carta

- **Status:** Em implementação
- **Fase:** Escopo Adicional
- **User story:** #610 `CCD106-Salvar Rascunho de Carta` · responsável Lucas Oliveira Lima · Sprint 06
- **Caso de uso:** [106-salvar-rascunho-de-carta.md](../../docs/Casos-De-Uso/106-salvar-rascunho-de-carta.md) · índice: [escopo-adicional.md](../../docs/Casos-De-Uso/escopo-adicional.md)
- **Atores:** Administrador · **Pré-condições:** autenticado com papel `ADMIN`
- **Data:** 2026-10-22 · **Autor:** Daniel Andrade
- **Aprovação:** 2026-10-22, Daniel Andrade (PO); reaprovada em 2026-11-12, depois da revisão do Figma do painel admin; reaprovada em 2026-11-28, Lucas Oliveira Lima, com as decisões L7–L10; reaprovada em 2026-11-29 com L11–L13

## Objetivo

> Como Administrador eu quero salvar uma carta incompleta como rascunho, fora do catálogo, para terminar o cadastro depois.

## Requisitos

| ID | Requisito | Tipo | Origem |
|---|---|---|---|
| R1 | Só `ADMIN`; `401` sem token, `403` para outro papel | Permissão | `106`, Pré-condições; ADR-005, item 4; ADR-011 |
| R2 | "Salvar como Rascunho" grava a carta com `status = DRAFT`, sem exigir todos os campos obrigatórios | Ação | `106`, FP 1–3; ADR-053, item 5 |
| R3 | O rascunho não aparece no catálogo, nas buscas nem nas coleções | Regra | `106`, FP 4 |
| R4 | O admin abre o rascunho pelo filtro de status "Rascunhos" da Gestão de Catálogo; a linha mostra o selo "Rascunho" e só as ações editar e excluir | Ação | `106`, FP 5–6 |
| R5 | "Cadastrar Carta no Catálogo" valida os obrigatórios (nome, franquia, raridade, idioma e imagem da frente), muda para `ACTIVE` e registra em `audit_logs` | Regra | `106`, FP 7–8; CCD061 L6 |
| R6 | Publicar com campo obrigatório vazio indica o campo e mantém o rascunho | Regra | `106`, FA 1–2 |
| R7 | Excluir o rascunho (soft delete), com modal de confirmação e `audit_logs` | Ação | `106`, FA 3–4; ADR-015 |
| R8 | Ano de lançamento da carta | Campo | EA-061-06; DBML `cards.release_year` |
| R9 | Sem verso enviado, a publicação grava em `back_image_url` o verso padrão da franquia (ou da categoria raiz dela) | Regra | EA-061-07; L8 |
| R10 | Aviso de possível carta duplicada (mesmo nome no mesmo álbum ou sem álbum, sem diferenciar maiúsculas e acentos, contando rascunhos), com o link "Ver carta existente" (que, para rascunho, abre a Gestão no filtro Rascunhos com a busca pelo nome), sem bloquear | Regra | EA-061-08; L7; L11 |
| R12 | A mesma numeração no mesmo álbum bloqueia o cadastro e o rascunho com `409` no campo "A numeração 004 já existe neste álbum." | Regra | `832-7170`; DBML `cards (album_id, number) [unique]`; L7 |
| R11 | Imagem da frente e do verso com no mínimo 1200×1600 px, no rascunho e na publicação | Regra | EA-061-09; L9 |

## Critérios de aceite

- **CA1** (R2, R3) — **Dado** o formulário só com o nome, **quando** o admin salva como rascunho, **então** a carta fica `DRAFT` e não aparece no catálogo público.
- **CA2** (R4) — **Dado** um rascunho salvo, **quando** o admin filtra por "Rascunhos", **então** vê a carta com o selo "Rascunho" e, ao editar, o formulário vem com os dados salvos.
- **CA3** (R5) — **Dado** um rascunho completo, **quando** o admin publica, **então** a carta fica `ACTIVE` e o log registra.
- **CA4** (R6) — **Dado** um rascunho sem raridade, **quando** o admin publica, **então** a API responde `400` no campo e a carta continua `DRAFT`.
- **CA5** (R9) — **Dado** uma franquia com verso padrão, **quando** o admin cadastra sem verso, **então** a carta usa o verso padrão.
- **CA6** (R10) — **Dado** uma carta com o mesmo nome no álbum e outra numeração, **quando** o admin começa outra igual, **então** a tela avisa da possível duplicata com "Ver carta existente" e deixa cadastrar.
- **CA10** (R12) — **Dado** uma carta com a numeração 004 no álbum, **quando** o admin salva outra com 004 no mesmo álbum, como rascunho ou publicando, **então** a API responde `409` e a carta não é gravada.
- **CA12** (R10) — **Dado** um rascunho com o mesmo nome, **quando** o admin clica em "Ver carta existente", **então** a Gestão de Catálogo abre no filtro Rascunhos com a busca pelo nome.
- **CA13** (R5, R6) — **Dado** um rascunho editado no formulário, **quando** o admin publica e a publicação falha, **então** nenhuma alteração do formulário fica gravada.
- **CA11** (R9) — **Dado** uma subcategoria sem verso padrão próprio e a categoria raiz com verso padrão, **quando** o admin publica sem verso, **então** a carta grava o verso da categoria raiz.
- **CA7** (R11) — **Dado** uma imagem de 800×1000 px, na frente ou no verso, **quando** o admin envia, **então** a API responde `400 IMAGE_TOO_SMALL` com o tamanho mínimo.
- **CA8** (R1) — **Dado** um token de `CUSTOMER`, **quando** chama uma das rotas, **então** recebe `403`.
- **CA9** (R7) — **Dado** um rascunho, **quando** o admin clica em excluir e confirma no modal, **então** o rascunho recebe `deleted_at` e o log registra.

## Dados

| Tabela | Colunas usadas | Observação |
|---|---|---|
| `cards` | `status`, `release_year`, `back_image_url` | `status` e o enum `card_status` já vieram da CCD030; `release_year` é coluna nova (ADR-053) |
| `global_settings` | `catalog.default_backs` | só leitura; a chave já é gravada pela CCD066/CCD104 (L2) |
| `audit_logs` | — | ação nova `CARD_PUBLISHED` |

## Telas (Figma)

Conferidas de novo em 28/11/2026 (antes, em 12/11/2026, depois do ajuste do Figma à documentação). Links: `https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=<frame>`.

| Tela | Frame | Requisitos | Veredito |
|---|---|---|---|
| Cadastrar nova carta | `278-3246` | R2, R5, R8, R9, R11 | ✅ Bate |
| Erros de validação (rascunho sem raridade, imagem pequena) | `832-7170` | R6, R11 | ✅ Bate |
| Possível duplicata | `832-7887` | R10 | ⚠️ Texto muda (L7): "Já existe uma carta com este nome neste álbum: …", porque a mesma numeração bloqueia |
| Rascunhos | `832-4379` | R3, R4 | ✅ Bate |
| Excluir rascunho | `832-5330` | R7 | ✅ Bate |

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
| L3 | O que conta como duplicata? (proposta: mesmo nome e numeração no mesmo álbum, ou mesmo nome sem álbum; só aviso, sem bloquear) | ~~Mesmo nome e numeração no mesmo álbum, ou mesmo nome sem álbum; só aviso, sem bloquear~~ Substituída pela L7 | `escopo-adicional.md`, EA-061-08 |
| L4 | Onde os rascunhos aparecem? (proposta: filtro "Rascunhos" na lista de cartas) | Filtro "Rascunhos" na lista de cartas | `106`, FP 5 |
| L5 | Quais campos a publicação exige? | Nome, franquia, raridade, idioma e imagem da frente (CCD061 L6). Decisão do PO (Daniel, 12/11/2026), na revisão do Figma | `106`, FP 8 |
| L6 | Como o rascunho aparece na lista? | Filtro de status "Publicadas / Rascunhos" e selo "Rascunho"; na linha, só editar e excluir. Decisão do PO (Daniel, 12/11/2026) | `106`, FP 5 |
| L7 | O que é duplicata e o que bloqueia? O `832-7887` avisa para mesmo nome e numeração, mas o `832-7170` e o índice único `(album_id, number)` bloqueiam a numeração | A numeração repetida no álbum bloqueia (`409`). O aviso sem bloquear vale para o mesmo nome no mesmo álbum com outra numeração ou para o mesmo nome sem álbum, sem diferenciar maiúsculas e acentos, contando rascunhos e ignorando as excluídas. O texto do aviso vira "Já existe uma carta com este nome neste álbum: …". Decisão do Lucas, 28/11/2026 | `escopo-adicional.md`, EA-061-08; R10, R12 |
| L8 | O verso padrão é gravado na carta ou resolvido na leitura? E para subcategoria? | É gravado em `back_image_url` ao publicar sem verso; a subcategoria usa o da categoria raiz. Trocar o padrão depois não muda as cartas já publicadas. Decisão do Lucas, 28/11/2026 | `escopo-adicional.md`, EA-061-07; R9 |
| L9 | O mínimo de 1200×1600 vale para o verso e para o rascunho? | Sim: frente e verso, sempre. A API recusa no upload da pasta `cards` com `400 IMAGE_TOO_SMALL`. Decisão do Lucas, 28/11/2026 | `escopo-adicional.md`, EA-061-09; R11 |
| L10 | Como publicar e auditar? | Pelo `POST /cards/:id/publish` ou criando já com `status = ACTIVE`, que exige os obrigatórios. Publicar registra `CARD_PUBLISHED`, e o rascunho pode ser editado e salvo de novo quantas vezes for preciso. Decisão técnica confirmada pelo Lucas, 28/11/2026 | plano |
| L11 | Para onde leva "Ver carta existente" quando a duplicata é um rascunho, que não tem página pública? | Para a Gestão de Catálogo, no filtro Rascunhos e com a busca pelo nome. Decisão do Lucas na revisão, 29/11/2026 | `escopo-adicional.md`, EA-061-08; R10, CA12 |
| L12 | Como publicar um rascunho editado sem gravar pela metade? | `POST /cards/:id/publish` aceita os campos do formulário (opcionais), grava e publica numa transação só. Decisão do Lucas, 29/11/2026 | plano, contrato; CA13 |
| L13 | Quem lê o verso padrão de `global_settings`? | Um leitor do domínio settings (`settings-default-backs.reader.ts`), injetado no catalog pela porta `DefaultBacksReader`; no frontend, a consulta das categorias padrão sai pelo catalog. Decisão do Lucas, 29/11/2026 | plano |
