# CCD085 — Editar Anúncio

- **Status:** Em implementação
- **Fase:** MVP (sem marca nas user stories do Painel Vendedor)
- **User story:** #344 `CCD085-Editar Anúncio`
- **Agrupa:** CCD086 Excluir Anúncio (#345), CCD087 Pausar Anúncio (#346), CCD088 Reativar Anúncio (#347)
- **Caso de uso:** [85-editar-anuncio.md](../../docs/Casos-De-Uso/85-editar-anuncio.md) · [86-excluir-anuncio.md](../../docs/Casos-De-Uso/86-excluir-anuncio.md) · [87-pausar-anuncio.md](../../docs/Casos-De-Uso/87-pausar-anuncio.md) · [88-reativar-anuncio.md](../../docs/Casos-De-Uso/88-reativar-anuncio.md)
- **Atores:** Vendedor · **Pré-condições:** autenticado como `SELLER`, com anúncio ativo ou pausado (editar e excluir), ativo (pausar) ou pausado (reativar)
- **Data:** 2026-11-21 · **Autor:** Daniel Andrade
- **Aprovação:** Felipe Consulim (PO), em 29/11/2026; L17 e L18 registradas na revisão de 30/11/2026 (Lucas Oliveira Lima e Daniel Andrade), a confirmar pelo PO

## Objetivo

> Como Vendedor preciso editar meus anúncios para manter suas informações atualizadas.
>
> Como Vendedor preciso excluir um anúncio para retirar uma carta definitivamente do marketplace.
>
> Como Vendedor preciso pausar um anúncio para interromper temporariamente sua disponibilidade para venda.
>
> Como Vendedor preciso reativar um anúncio para disponibilizar novamente uma carta para venda.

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
| R1 | Só o `SELLER` dono do anúncio edita, exclui, pausa ou reativa: `401` sem token, `403` para outro papel, `404` para anúncio de outro vendedor ou excluído | Permissão | `85`–`88`, Atores e Pré-condições; ADR-005, item 4; ADR-011 |
| R2 | Lista "Meus Anúncios" com os anúncios ativos e pausados do vendedor; cada um tem "Editar" e "Excluir", os ativos têm "Pausar" e os pausados, "Reativar" | Tela | `85`, FP 1; `86`, FP 1; `87`, FP 1; `88`, FP 1; DBML `listings.status` |
| R3 | "Editar" abre "Editar Anúncio" com os dados atuais: a carta do catálogo só para leitura, a condição, o preço, a quantidade, a descrição, as fotos e o rodapé "Última edição: hoje às HH:mm" ("ontem às HH:mm"; nos outros dias, a data e a hora), com `updated_at` e sem visitas | Tela | `85`, FP 1–2; Regras (L2, L8, L17); DBML `listings`, `listing_photos` |
| R4 | "Salvar Alterações" grava as alterações e mostra "Anúncio atualizado"; o marketplace passa a mostrar os dados novos, e os pedidos já criados mantêm o valor da compra | Ação | `85`, FP 3–4 (L10, L11) |
| R5 | Condição, preço e quantidade são obrigatórios, com as regras da criação: campo vazio mostra "Preencha este campo"; preço zero ou negativo mostra "Por favor, insira um valor válido maior que zero"; quantidade de 1 a 99 | Regra | `85`, FA 1–2 (L9, L11); `84`, FA 1–2 |
| R6 | No formulário de edição, a taxa de 5% e o valor líquido por unidade acompanham o preço, como na criação | Tela | `84`, FP 4; ADR-066, item 4 |
| R7 | "Excluir" abre "Excluir anúncio?" com o aviso de ação permanente e a caixa "Entendo que esta ação não pode ser desfeita"; "Excluir definitivamente" só fica habilitado com a caixa marcada | Tela | `86`, FP 1–2; FA 3 (L5) |
| R8 | Confirmar a exclusão grava `deleted_at` (soft delete), tira o anúncio do marketplace e do painel e mostra "Anúncio excluído"; com pedido `AWAITING_PAYMENT`, `PAID`, `SHIPPED` ou `DELIVERED` do anúncio, a API responde `422 LISTING_HAS_OPEN_ORDERS` e a tela mostra "Este anúncio tem pedidos em andamento e não pode ser excluído" | Ação | `86`, FP 3–4; FA 4 (L7, L11); ADR-015 |
| R9 | "Cancelar" no diálogo fecha o aviso e mantém o anúncio inalterado | Ação | `86`, FA 1–2 |
| R10 | "Pausar" abre a caixa "Pausar anúncio" (sem motivo); confirmar muda o status para `PAUSED` e mostra "Anúncio pausado" | Ação | `87`, FP 1–4 (L4, L11); DBML `listing_status` |
| R11 | Anúncio pausado sai na hora das buscas e listagens públicas do marketplace | Regra | `87`, FP 3 |
| R12 | Anúncio com pedido `AWAITING_PAYMENT` (a reserva da CCD072) não pode ser pausado: a tela alerta "Este anúncio tem uma compra em andamento e não pode ser pausado agora" e a API responde `422 LISTING_HAS_PENDING_ORDER`; pedido `PAID` não impede | Regra | `87`, FA 1 (L11, L16); `72`, FP 6 |
| R13 | "Reativar" muda o status do anúncio pausado para `ACTIVE` sem caixa de confirmação, mostra "Anúncio reativado" e o recoloca nas buscas; sem estoque, ele aparece como "Esgotado" | Ação | `88`, FP 1–3 (L6, L13) |
| R14 | Com a conta Stripe do vendedor fora de `READY`, a reativação é impedida: a API responde `422 ACCOUNT_RESTRICTED` e a tela mostra "Não foi possível reativar: sua conta está com restrição" | Regra | `88`, FA 1 (L11, L12, L18); ADR-066, item 5 |
| R15 | Só anúncio ativo é pausado e só anúncio pausado é reativado; editar e excluir valem para ativo ou pausado. Fora disso a API responde `422` | Regra | `85`–`88`, Pré-condições; ADR-011 |
| R16 | Cada tela desta user story fica igual ao seu frame do Figma (seção **Telas (Figma)**): layout, medidas, espaçamentos, cores, tipografia, ícones, imagens, textos e estados | Fidelidade | Figma (frames `675-1452`, `675-4218`, `675-2112`, `675-2808`, `675-3522`); ADR-060, itens 1 e 5; `CLAUDE.md`, Figma |
| R17 | Anúncio esgotado (`ACTIVE` com estoque 0, regra da CCD076) mostra "Repor estoque", que abre "Editar Anúncio" com o foco na quantidade | Ação | `85`, FA 7–8 (L3) |
| R18 | No editar, "Clique para trocar a foto" troca uma foto, as não trocadas mostram "✓ Foto atual mantida", o anúncio tem até 4 fotos (2 espaços e mais espaços até 4, como na CCD084) e "Descartar" fecha sem salvar | Tela | `85`, FA 3–6 (L14, L15) |
| R19 | Cancelar a caixa de pausar fecha o aviso e mantém o anúncio ativo | Ação | `87`, FA 2–3 (L4) |

## Critérios de aceite

- **CA1** (R2) — **Dado** um vendedor com 2 anúncios ativos, 1 pausado e 1 excluído, **quando** abre "Meus anúncios", **então** vê os 3 não excluídos, com "Editar", "Pausar" e "Excluir" nos ativos e "Editar", "Reativar" e "Excluir" no pausado.
- **CA2** (R3, R4, R6) — **Dado** um anúncio ativo de R$ 1.850,00, **quando** o vendedor seleciona "Editar", muda o preço para 1.790,00 e salva, **então** o formulário veio com os dados atuais, mostrou a taxa (R$ 89,50) e o líquido (R$ 1.700,50), a API grava o preço novo, a tela confirma a edição e o anúncio mostra R$ 1.790,00 no marketplace.
- **CA3** (R5) — **Dado** o formulário de edição, **quando** o vendedor apaga o preço e salva, **então** a tela pede o preenchimento do campo e nada é gravado; com preço 0, vê "Por favor, insira um valor válido maior que zero"; chamando a API direto, ela responde `400`.
- **CA4** (R7, R8) — **Dado** um anúncio pausado, **quando** o vendedor seleciona "Excluir" e confirma no diálogo, **então** o anúncio some de "Meus anúncios" e do marketplace e fica com `deleted_at` preenchido.
- **CA5** (R9) — **Dado** o diálogo de exclusão aberto, **quando** o vendedor seleciona "Cancelar", **então** o diálogo fecha e o anúncio continua igual, com o mesmo status.
- **CA6** (R10, R11) — **Dado** um anúncio ativo visível no marketplace, **quando** o vendedor o pausa, **então** o status passa a "Pausado" na lista e o anúncio some das buscas e listagens públicas na hora.
- **CA7** (R12) — **Dado** um anúncio com um pedido aguardando pagamento, **quando** o vendedor tenta pausá-lo, **então** vê o alerta de que o anúncio não pode ser pausado no momento, o status continua ativo e a API responde `422`.
- **CA8** (R13) — **Dado** um anúncio pausado, **quando** o vendedor seleciona "Reativar", **então** o status passa a "Ativo" e o anúncio volta às buscas do marketplace.
- **CA9** (R14) — **Dado** um vendedor com a conta Stripe fora de `READY` (L12), **quando** tenta reativar um anúncio pausado, **então** vê a notificação de erro, o anúncio continua pausado e a API recusa.
- **CA10** (R15) — **Dado** um anúncio pausado, **quando** a API recebe o pedido de pausar, **então** responde `422`; **dado** um anúncio ativo, **quando** recebe o de reativar, **então** responde `422`.
- **CA11** (R1) — **Dado** um visitante sem login, **quando** chama qualquer das ações, **então** recebe `401`; **dado** um `CUSTOMER`, recebe `403`; **dado** outro vendedor, **quando** tenta editar o anúncio que não é dele, recebe `404`.
- **CA12** (R2) — **Dado** um vendedor sem anúncios, **quando** abre "Meus anúncios", **então** vê o estado vazio (L11) com "Criar Novo Anúncio"; enquanto a lista carrega, vê o carregamento; se a API falhar, vê o erro com a opção de tentar de novo.
- **CA18** (R7) — **Dado** a caixa "Excluir anúncio?" aberta, **quando** a caixa "Entendo que esta ação não pode ser desfeita" está desmarcada, **então** "Excluir definitivamente" fica desabilitado; marcada, ele habilita.
- **CA19** (R8) — **Dado** um anúncio com pedido pago ainda não entregue, **quando** o vendedor confirma a exclusão, **então** vê "Este anúncio tem pedidos em andamento e não pode ser excluído", o anúncio continua e a API responde `422`.
- **CA20** (R17) — **Dado** um anúncio esgotado, **quando** o vendedor seleciona "Repor estoque", **então** abre "Editar Anúncio" com o foco na quantidade; salvando 3, o anúncio volta à aba Ativos.
- **CA21** (R3, R18) — **Dado** "Editar Anúncio" aberto, **quando** o vendedor troca a foto frontal, **então** a frontal mostra a nova imagem e a do verso mostra "✓ Foto atual mantida"; **quando** seleciona "Descartar", **então** fecha sem salvar; a carta do catálogo nunca é editável.
- **CA22** (R4) — **Dado** um pedido aguardando pagamento do anúncio, **quando** o vendedor muda o preço e salva, **então** o anúncio mostra o preço novo e o pedido mantém o valor da compra.
- **CA23** (R13) — **Dado** um anúncio pausado com estoque 0, **quando** o vendedor o reativa, **então** ele passa para a aba Esgotados.
- **CA24** (R19) — **Dado** a caixa "Pausar anúncio" aberta, **quando** o vendedor seleciona "Cancelar", **então** a caixa fecha e o anúncio continua ativo.
- **CA13** (R16) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é comparado lado a lado com o print do frame `675-1452` (Meus anúncios), **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA14** (R16) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é comparado lado a lado com o print do frame `675-4218` (Editar anúncio), **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA15** (R16) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é comparado lado a lado com o print do frame `675-2112` (Excluir anúncio), **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA16** (R16) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é comparado lado a lado com o print do frame `675-2808` (Pausar anúncio), **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA17** (R16) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é comparado lado a lado com o print do frame `675-3522` (Reativar anúncio, depois da decisão da L6), **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.

## Dados

| Tabela | Colunas e enums usados | Observação |
|---|---|---|
| `listings` | `seller_id`, `card_id`, `condition_id`, `price`, `available_quantity`, `description`, `status` (`listing_status`: `ACTIVE`, `PAUSED`, `CLOSED`), `updated_at`, `deleted_at` | `price` decimal(10,2) obrigatório; `available_quantity` obrigatório, default 1; exclusão por `deleted_at` (ADR-015, L7) |
| `listing_photos` | `listing_id`, `url`, `sort_order`, `deleted_at` | até 4 fotos (`84`, FP 2) |
| `card_conditions` | `id`, `name` | Mint, Near Mint, Ótimo, Bom, Regular |
| `orders` | `listing_id`, `status` (`order_status`) | pedido `AWAITING_PAYMENT` bloqueia a pausa (R12, L16) |
| `users` | `role`, `status` (`user_status`), `suspended_until`, `stripe_account_status` | restrição de conta na reativação (R14, L12, L13) |

## Telas (Figma)

| Tela | Frame | Requisitos | Veredito |
|---|---|---|---|
| Painel Vendedor - meus anúncios | [675-1452](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=675-1452) | R2, R17 | ⚠️ Decidido (29/11/2026): a lista é a tela da CCD076; esta story acrescenta as ações; sem "Visitas" e sem "Exportar CSV" |
| Painel Vendedor - editar anúncio | [675-4218](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=675-4218) | R3–R6, R18 | ⚠️ Decidido: carta só para leitura, "Última edição" sem visitas, fotos até 4 |
| Painel Vendedor - excluir anúncio | [675-2112](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=675-2112) | R7–R9 | ⚠️ Decidido: sem o "Motivo da exclusão" |
| Painel Vendedor - pausar anúncio | [675-2808](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=675-2808) | R10, R11, R19 | ⚠️ Decidido: sem o "Motivo da pausa" |
| Painel Vendedor - reativar anúncio | [675-3522](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=675-3522) | R13 | ⚠️ Decidido: reativação direta com aviso; o frame não tem caixa |

- Meus anúncios: título "Meus Anúncios", subtítulo "Gerencie as cartas que você colocou à venda: edite, pause, reative ou
  exclua anúncios do marketplace.", colunas "Carta", "Condição", "Preço", "Estoque", "Visitas", "Status" e "Ações", selos
  "Ativo", "Pausado" e "Esgotado", botões "Editar", "Pausar", "Reativar", "Repor estoque" e "Excluir".
- Editar anúncio: "Editar Anúncio", "Atualize preço, fotos, estado e descrição. As alterações aparecem no marketplace na
  hora.", "Clique para trocar a foto", "✓ Foto atual mantida", "Descartar", "Salvar Alterações" e "Última edição: hoje às
  09:42 • 1.204 visitas".
- Excluir anúncio: "Excluir anúncio?", "Esta ação é permanente e não pode ser desfeita.", "Ao excluir este anúncio:",
  "•  A carta sai definitivamente do marketplace e da sua loja pública.", "•  O histórico de vendas já concluídas continua
  no seu painel.", "Motivo da exclusão (opcional)", "Entendo que esta ação não pode ser desfeita", "Cancelar" e "Excluir
  definitivamente".
- Pausar anúncio: "Pausar anúncio", "O anúncio sai do marketplace temporariamente. Você pode reativá-lo quando quiser.",
  "Motivo da pausa" com "Vou revisar preço ou fotos", "Carta reservada para outro comprador", "Estou viajando / sem envio no
  momento" e "Outro motivo", "Cancelar" e "Pausar anúncio".
- Reativar anúncio: o frame mostra só a lista desfocada, sem caixa de diálogo nem mensagem (L6).
- **Diferenças com o Figma** (decisão em Lacunas e decisões): Pausar — o Figma pede confirmação num modal com motivo; o caso
  de uso pausa direto pelo botão ou switch (L4). Fotos — o Figma desenha 2 espaços; o caso de uso da criação pede até 4
  (L15). Reativar — o frame não desenha nada além do fundo (L6).
- **Só no Figma** (faz sentido implementar? decisão em Lacunas e decisões): cartões "Anúncios ativos", "Pausados" e
  "Esgotados", abas com contagem, busca "Buscar por carta ou coleção...", ordenação "Mais recentes ▾", paginação "Mostrando
  4 de 103 anúncios", "Exportar CSV" e o selo "86 ativos • 14 pausados" (L1); coluna "Visitas" e "Última edição" (L2);
  status "Esgotado" e "Repor estoque" (L3); motivo da pausa (L4); motivo da exclusão e a caixa "Entendo que esta ação não
  pode ser desfeita" (L5); campo "Carta do catálogo" no editar (L8).
- **O que falta no Figma** (implementar mesmo assim, no estilo da tela): R4 a confirmação da edição; R5 o pedido de campo
  obrigatório; R12 o alerta de pausa bloqueada; R13 o retorno da reativação; R14 a notificação de erro da reativação; o
  estado vazio de "Meus anúncios" (L11).

## Fora do escopo

- Criar anúncio ("Criar Novo Anúncio" e "Criar Anúncio" do topo) — CCD084.
- Propostas recebidas — removidas do projeto em 22/11/2026 (CCD089, ADR-069).
- Visão geral, Pedidos e envios e Financeiro do menu do vendedor — CCD092, CCD093 e CCD109.
- Loja pública do vendedor citada no diálogo de exclusão — CCD080 e CCD091.

## Lacunas e decisões

| ID | Pergunta | Decisão | Onde foi registrada |
|---|---|---|---|
| L1 | A lista do Figma tem cartões de contagem ("+6 esta semana", "Fora do marketplace", "Sem estoque"), abas com contagem, busca, ordenação "Mais recentes", paginação, "Exportar CSV" e o selo "86 ativos • 14 pausados"; o caso de uso só diz "lista dos seus anúncios". Faz sentido implementar? (proposta: sim para cartões, abas, busca, ordenação e paginação; não para "Exportar CSV" e "+6 esta semana") | Decidida na CCD076 (L3, L6): cartões, abas, busca, ordenação e paginação entram e são montados pela CCD076, junto com o `GET /me/listings`; "Exportar CSV" fica fora; esta story acrescenta os botões de ação das linhas. Decisão do PO (Felipe, 29/11/2026) | `76`, FP 2 e FA 2–7; spec da CCD076 |
| L2 | Coluna "Visitas" e "Última edição: … • 1.204 visitas" não têm coluna no DBML. Faz sentido implementar? (proposta: tirar as visitas; "Última edição" vem de `listings.updated_at`) | A coluna "Visitas" sai (decidido na CCD076, L5). "Última edição" fica, com `updated_at` e sem as visitas (`85`, FP 2; R3). Decisão do PO (Felipe, 29/11/2026). O formato do rodapé ficou na L17 | spec da CCD076, L5 |
| L3 | "Esgotado" não existe em `listing_status`, e "Repor estoque" não tem caso de uso. Faz sentido implementar? (proposta: "Esgotado" = `ACTIVE` com `available_quantity = 0`, calculado; "Repor estoque" abre o editar com a quantidade em foco) | "Esgotado" = `ACTIVE` com estoque 0, calculado (já decidido na CCD076, L5); "Repor estoque" abre o editar com o foco na quantidade, sem endpoint novo. Decisão do PO (Felipe, 29/11/2026) | `85`, FA 7–8; R17 |
| L4 | Pausar: direto pelo botão (`87`, FP 1) ou num modal de confirmação com "Motivo da pausa" (Figma)? O motivo não tem coluna no DBML (proposta: modal de confirmação sem gravar o motivo, e o Gabriel tira o motivo do frame) | Caixa de confirmação "Pausar anúncio" sem o motivo (não há onde gravar); o Gabriel tira o motivo do frame. Decisão do PO (Felipe, 29/11/2026) | `87`, FP 2–3 e FA 2–3; R10, R19 |
| L5 | Excluir: o "Motivo da exclusão (opcional)" não tem coluna, e a caixa "Entendo que esta ação não pode ser desfeita" só existe no Figma. Faz sentido implementar? (proposta: a caixa habilita "Excluir definitivamente"; o motivo sai do frame) | A caixa "Entendo que esta ação não pode ser desfeita" habilita "Excluir definitivamente"; o motivo sai do frame. Decisão do PO (Felipe, 29/11/2026) | `86`, FP 2–3 e FA 3; R7 |
| L6 | Reativar: o frame `675-3522` mostra só o fundo desfocado. A reativação é direta (`88`, FP 1) ou tem confirmação? (proposta: direta, com aviso de sucesso no estilo da tela; o Gabriel ajusta ou tira o frame) | Reativação direta, sem caixa, com o aviso "Anúncio reativado"; o Gabriel ajusta ou tira o frame. Decisão do PO (Felipe, 29/11/2026) | `88`, FP 2; R13 |
| L7 | Excluir grava `deleted_at` (ADR-015) ou muda o status para `CLOSED`? E com pedido pago ainda não concluído? (proposta: `deleted_at`; bloquear com `422` se houver pedido `AWAITING_PAYMENT`, `PAID`, `SHIPPED` ou `DELIVERED`) | `deleted_at` (ADR-015); com pedido `AWAITING_PAYMENT`, `PAID`, `SHIPPED` ou `DELIVERED`, `422 LISTING_HAS_OPEN_ORDERS`. Decisão do PO (Felipe, 29/11/2026) | `86`, FA 4; R8 |
| L8 | No editar, a carta do catálogo pode ser trocada? O Figma mostra o campo de busca; o caso de uso cita preço e descrição (proposta: a carta fica travada; para trocar, cria-se outro anúncio) | A carta fica travada, só para leitura; para trocar, cria-se outro anúncio. Decisão do PO (Felipe, 29/11/2026) | `85`, Regras; R3 |
| L9 | Quais campos são obrigatórios no editar (`85`, FA 1)? (proposta: condição, preço e quantidade; descrição e fotos opcionais) | Iguais à criação: condição, preço (> 0) e quantidade (1 a 99) obrigatórios; descrição e fotos opcionais. Decisão do PO (Felipe, 29/11/2026) | `85`, FA 1–2; R5 |
| L10 | Editar o preço com um pedido aguardando pagamento muda o valor desse pedido? (proposta: não; o pedido guarda `items_amount` e a edição vale para compras novas) | Não muda: o pedido guarda o valor da compra e o preço novo vale para compras novas. Decisão do PO (Felipe, 29/11/2026) | `85`, FP 4; R4 |
| L11 | Textos sem frame: confirmação da edição, campo obrigatório, alerta de pausa bloqueada, erro da reativação, sucesso de exclusão, pausa e reativação, e o estado vazio da lista (propostas: "Anúncio atualizado", "Preencha este campo", "Este anúncio tem uma compra em andamento e não pode ser pausado agora", "Não foi possível reativar: sua conta está com restrição", "Anúncio excluído", "Anúncio pausado", "Anúncio reativado", "Você ainda não tem anúncios") | Textos aprovados: "Anúncio atualizado", "Anúncio excluído", "Anúncio pausado", "Anúncio reativado", "Preencha este campo", "Este anúncio tem uma compra em andamento e não pode ser pausado agora", "Não foi possível reativar: sua conta está com restrição" e "Este anúncio tem pedidos em andamento e não pode ser excluído"; o estado vazio da lista é o da CCD076. Decisão do PO (Felipe, 29/11/2026) | `85`–`88`; R4, R5, R8, R10, R12–R14 |
| L12 | O que é "restrição na conta" (`88`, FA 1)? Conta `SUSPENDED` ou `BLOCKED` (CCD099) nem entra no sistema (proposta: suspensão com `suspended_until` vigente e conta Stripe que deixou de estar `READY`) | Restrição = conta Stripe fora de `READY` (ADR-066). Decisão do PO (Felipe, 29/11/2026) | `88`, FA 1; R14 |
| L13 | Reativar exige a conta Stripe pronta (ADR-066, item 5) e estoque maior que zero? (proposta: exige a conta pronta; com estoque 0, reativa e aparece como "Esgotado") | Reativa mesmo com estoque 0, e o anúncio aparece como "Esgotado". Decisão do PO (Felipe, 29/11/2026) | `88`, FP 3; R13 |
| L14 | No editar, "Descartar", "Clique para trocar a foto" e "✓ Foto atual mantida" só existem no Figma. Faz sentido implementar? (proposta: sim; "Descartar" fecha sem salvar) | Sim: "Descartar" fecha sem salvar, "Clique para trocar a foto" troca a foto e "✓ Foto atual mantida" marca as não trocadas. Decisão do PO (Felipe, 29/11/2026) | `85`, FA 3–6; R18 |
| L15 | Fotos: o Figma desenha 2 espaços e o rótulo diz "até 4" (mesma lacuna da CCD084, L1) | Igual à CCD084 (L1): os 2 espaços do frame e mais espaços até 4. Decisão do PO (Felipe, 29/11/2026) | `85`, FA 4; R18 |
| L17 | O rodapé do editar mostra "Última edição: hoje às 09:42" (Figma `675-4218`); a L2 não decidiu o formato. Qual vale? | Seguir o Figma: "hoje às HH:mm", "ontem às HH:mm" e, nos outros dias, "DD/MM/AAAA às HH:mm". Decisão do usuário na revisão dos PRs #78 e #57 (30/11/2026) | `85`, FP 2; R3 |
| L18 | Apagar a descrição no editar não gravava nada (o schema da criação troca vazio por `undefined`). Como o editar limpa a descrição? | Descrição vazia grava `null` (R4, L9): o editar manda o texto vazio e a API o grava como `null`. O erro da reativação ganha o código próprio `ACCOUNT_RESTRICTED`, porque `STRIPE_ACCOUNT_NOT_READY` já é o erro "Conecte sua conta" da criação. Decisão técnica na correção da revisão (30/11/2026) | `85`, FP 2; plano |
| L16 | "Negociação em andamento (carrinho/pagamento pendente)" = pedido `AWAITING_PAYMENT` do anúncio? E pedido `PAID`? (proposta: só `AWAITING_PAYMENT`, a reserva de 30 minutos da CCD072) | Só pedido `AWAITING_PAYMENT` impede pausar; `PAID` não. Decisão do PO (Felipe, 29/11/2026) | `87`, FA 1; R12 |
