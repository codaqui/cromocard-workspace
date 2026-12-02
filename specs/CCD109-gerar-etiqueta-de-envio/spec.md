# CCD109 — Gerar Etiqueta de Envio

- **Status:** Em implementação
- **Fase:** MVP (fatia mínima do marketplace desde 18/11/2026: legenda de `user-stories.md` e ADR-027)
- **User story:** #921 `CCD109-Gerar Etiqueta de Envio`
- **Caso de uso:** [109-gerar-etiqueta-de-envio.md](../../docs/Casos-De-Uso/109-gerar-etiqueta-de-envio.md)
- **Atores:** Vendedor · **Pré-condições:** autenticado como `SELLER`, com um pedido Pago (`PAID`) ainda não enviado
- **Data:** 2026-11-21 (decisões em 2026-11-29) · **Autor:** Daniel Andrade
- **Aprovação:** Daniel Andrade, 2026-11-29 (decisões L1–L22); validada pelo PO (Felipe Consulim, 30/11/2026) na revisão de codaqui/cromocard-workspace#86

## Objetivo

> Como Vendedor preciso gerar a etiqueta de envio de um pedido pago para despachar a carta com rastreio.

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
| R1 | Só o `SELLER` vendedor do pedido vê e gera a etiqueta: `401` sem token, `403` para outro papel, `404` para pedido de outro vendedor | Permissão | `109`, Atores e Pré-condições; ADR-005, item 4; ADR-011 |
| R2 | "Pedidos e envios" lista as vendas por aba, filtrando pela aba: Aguardando envio (`PAID`), Em trânsito (`SHIPPED`), Entregues (`DELIVERED` e `COMPLETED`, este com "Pagamento liberado") e Cancelados (`CANCELED`), cada aba com a quantidade; `AWAITING_PAYMENT` não aparece. Cada linha mostra o número `#PED-00001`, a data, a carta com a condição, o comprador e a cidade, o valor e o status | Tela | `109`, FP 1–2 e FA 8; DBML `order_status`; ADR-076 (L3, L6) |
| R3 | Cada venda aguardando envio mostra as horas que faltam do prazo de 48 h corridas, contado do pagamento ("Envie em até 47h") | Regra | `109`, FP 2; `72`, FP 9; DBML `orders.paid_at` (L4) |
| R4 | "Gerar etiqueta" num pedido aguardando envio mostra o número e as horas do prazo, a carta, o comprador e o valor, o endereço de entrega com o nome completo, o frete escolhido pelo comprador com o valor pago (sem o prazo de entrega, L5), o pacote padrão (envelope de 16 × 11 × 2 cm, 100 g, valor declarado igual ao preço da carta) e o remetente (o endereço principal do vendedor) | Tela | `109`, FP 3–4; ADR-067, item 3 (L5) |
| R5 | Confirmar "Gerar etiqueta" compra a etiqueta no Melhor Envio, no serviço escolhido no checkout, como envio não comercial com declaração de conteúdo. Remetente: o CPF do credenciamento (`seller_verifications.responsible_cpf`; sem credenciamento, `users.cpf`), o telefone do perfil (`users.phone`; sem ele, `responsible_phone`) e o endereço principal. Destinatário: o CPF do comprador e o endereço do pedido | Ação | `109`, FP 5–6; ADR-067, item 4; DBML `orders.shipping_service` (L11) |
| R6 | Com a etiqueta comprada, o pedido fica Enviado (`SHIPPED`), com o id da etiqueta, o código e o link de rastreio e a data do envio (a da compra, até o webhook da postagem, R21) | Regra | `109`, FP 6; ADR-067, item 6; DBML `orders` (L10) |
| R7 | O comprador recebe por e-mail o aviso do envio com o código e o link de rastreio, sempre, como os e-mails de pagamento da CCD072; o e-mail sai depois do commit | Ação | `109`, FP 6; ADR-059; ADR-080, item 5 |
| R8 | Depois da compra, o sistema mostra "Etiqueta gerada", com o código de rastreio e o serviço e o botão "Imprimir etiqueta", que abre numa nova aba o link de impressão pedido ao Melhor Envio na hora (sem coluna nova) | Tela | `109`, FP 7–9 (L12) |
| R9 | Se o Melhor Envio recusa a etiqueta, o sistema informa o motivo e mantém o pedido Pago, para tentar de novo | Regra | `109`, FA 1 |
| R10 | Pedido ainda Pago 48 h depois do pagamento ganha o selo "atrasado" para o administrador, com ou sem uma etiqueta paga e ainda não gerada (R27): vale o status, porque o pedido ainda não foi enviado | Regra | `109`, FA 2; `111`, FP 2 (L4, L27) |
| R11 | Só pedido `PAID` gera etiqueta; em outro status a API responde `422` | Regra | `109`, Pré-condições; ADR-011 |
| R12 | O Melhor Envio fica atrás do `ShippingProvider`, com um provider falso no PC de cada pessoa e nos testes: frete fixo, etiqueta e código de exemplo, recusa simulada, agências de exemplo e, no PC, a postagem simulada alguns segundos depois da compra | Regra | ADR-067, item 1; ADR-009; ADR-072 |
| R13 | Cada tela desta user story fica igual ao seu frame do Figma (seção **Telas (Figma)**): layout, medidas, espaçamentos, cores, tipografia, ícones, imagens, textos e estados | Fidelidade | Figma (frames `675-7139`, `675-7788`, `1112-9466`); ADR-060, itens 1 e 5; `CLAUDE.md`, Figma |
| R14 | O topo mostra o selo "<n> aguardando envio" e os cartões "Aguardando envio" (pedidos `PAID`, selo "Prazo de até 48h"), "Em trânsito" (pedidos `SHIPPED`, com as transportadoras deles, "Correios e Jadlog"), "Entregues no mês" (entregues no mês atual, com "+<n> esta semana" dos últimos 7 dias) e "Valor retido" (carta menos a taxa dos pedidos `PAID`, `SHIPPED` e `DELIVERED`, "Liberado após a entrega"). Os cartões não seguem o filtro de período | Tela | `109`, FP 2; EA-109-01 (L1, L17) |
| R15 | O filtro de período da lista tem "Últimos 7 dias", "Últimos 30 dias" (padrão) e "Últimos 90 dias", pela data da compra; trocar de aba ou de período atualiza a lista e as quantidades das abas | Tela | `109`, FA 9–10; EA-109-01 (L1) |
| R16 | "Acompanhar" (pedido em trânsito) abre o `tracking_url` numa nova aba; "Ver detalhes" (entregue ou concluído) abre o modal da etiqueta só para leitura, com o código de rastreio e "Imprimir etiqueta" | Tela | `109`, FA 5–8; EA-109-02 (L2) |
| R17 | O modal mostra o selo "🔒 Pagamento retido" e o aviso "A etiqueta é comprada pelo Melhor Envio e o código de rastreio entra no pedido. O valor líquido de <carta − taxa> (menos a taxa de 5%) vai para sua conta Stripe quando o comprador confirmar o recebimento, ou <n> dias após a entrega.", com `n` = `PAYMENT_RELEASE_DAYS` vindo da API | Tela | `109`, FP 4; EA-109-03; CCD077 L13 (L7) |
| R18 | "Etiqueta gerada" mostra "Imprima a etiqueta, cole no envelope e poste até <DD/MM/AAAA>. O comprador recebe o código por e-mail.", com a data do fim do prazo de 48 h | Tela | `109`, FP 7; EA-109-04 (L8) |
| R19 | Pedido com frete da Jadlog mostra no modal "Agência de postagem", com as agências da Jadlog da cidade do endereço principal do vendedor; "Gerar etiqueta" só habilita com uma agência escolhida, e a compra leva a agência; sem agência na cidade, o modal informa e o pedido continua `PAID`. O checkout não muda | Ação | `109`, FA 3 (L15, L16) |
| R20 | Sem CPF, telefone ou endereço principal do vendedor, o modal informa o que falta, com o link para o Perfil, e "Gerar etiqueta" fica desabilitado; a API responde `422 SENDER_DATA_REQUIRED` com os campos que faltam | Regra | `109`, FA 4 (L11) |
| R21 | O webhook `order.posted` do Melhor Envio, com a assinatura `X-ME-Signature` conferida, grava em `shipped_at` a data da postagem e em `tracking_code` e `tracking_url` o código da transportadora do pedido `SHIPPED` daquela etiqueta. Assinatura inválida responde `400 INVALID_SIGNATURE`, como o webhook da Stripe; evento repetido ou de etiqueta desconhecida não muda nada e responde `200` | Regra | `109`, FP 10; ADR-067, item 5; ADR-077, item 3 (L10) |
| R22 | Sem vendas, a página mostra "Você ainda não tem vendas. Quando alguém comprar uma carta sua, o pedido aparece aqui." com "Criar anúncio"; aba sem pedidos no período mostra "Nenhum pedido nesta aba nos últimos <7, 30 ou 90> dias." | Tela | `109`, FA 11 (L9) |
| R23 | O comprador aparece na lista e no topo do modal pelos nomes e a inicial do último sobrenome ("Ana Beatriz L."); o nome completo só no endereço de entrega | Tela | `109`, FP 2 e 4 (L18) |
| R24 | O grupo "Vendedor" do menu lateral ganha "Pedidos e envios", em `/vendedor/pedidos`, só para `SELLER`; "Meus anúncios" e "Financeiro" ficam para as suas user stories | Tela | `109`, FP 1; escopo adicional, menu lateral único (L19) |
| R25 | Dois pedidos simultâneos de etiqueta para o mesmo pedido compram uma etiqueta só: a compra trava a linha do pedido, e a segunda recebe `422 INVALID_ORDER_STATUS` | Regra | ADR-080 (L14) |
| R26 | Comprador sem CPF ou sem telefone: a API responde `422 BUYER_DATA_REQUIRED`, com os campos que faltam (`cpf`, `phone`), sem chamar o provider, como o R20 faz com o remetente | Regra | `109`, FA 12 (L24) |
| R27 | Etiqueta paga cujo passo seguinte falha (geração ou rastreio): o id fica guardado no pedido, que continua Pago, e a próxima tentativa retoma a mesma etiqueta sem pagar outra, com a agência da primeira compra. Se o Melhor Envio recusar a geração (`422 SHIPPING_LABEL_REJECTED`), o id é apagado, o pedido volta a Pago sem etiqueta e o id da etiqueta recusada vai para o log, para o cancelamento no painel do Melhor Envio | Regra | `109`, FA 13; ADR-093 (L23) |
| R28 | Sem o código de rastreio na geração, `tracking_code` e `tracking_url` ficam nulos até o `order.posted` trazer o código da transportadora (R21), e o e-mail ao comprador sai sem o link de rastreio | Regra | `109`, FA 14 (L26) |

## Critérios de aceite

- **CA1** (R2, R3) — **Dado** um vendedor com 2 pedidos `PAID`, 1 `SHIPPED`, 1 `DELIVERED` e 1 `CANCELED`, **quando** abre "Pedidos e envios", **então** vê as abas "Aguardando envio (2)", "Em trânsito (1)", "Entregues (1)" e "Cancelados (1)", e cada pedido aguardando envio mostra quanto falta do prazo de 2 dias ("Envie em até 47h").
- **CA2** (R4) — **Dado** um pedido `PAID`, **quando** o vendedor seleciona "Gerar etiqueta", **então** vê a carta, o comprador, o endereço de entrega, o frete escolhido com o valor pago pelo comprador, "Envelope 16 × 11 × 2 cm, 100 g • valor declarado <preço da carta>" e o remetente com o endereço principal dele.
- **CA3** (R5–R8) — **Dado** o modal "Gerar etiqueta" aberto, **quando** o vendedor confirma, **então** a etiqueta é comprada no provider (falso, nos testes), o pedido fica `SHIPPED` com `shipping_label_id`, `tracking_code`, `tracking_url` e `shipped_at`, o comprador recebe o e-mail com o código, e o modal mostra "Etiqueta gerada" com o código e "Imprimir etiqueta".
- **CA4** (R8) — **Dado** a etiqueta gerada, **quando** o vendedor seleciona "Imprimir etiqueta", **então** abre a etiqueta para impressão.
- **CA5** (R9) — **Dado** o Melhor Envio recusando a etiqueta com um motivo, **quando** o vendedor confirma, **então** vê o motivo, o pedido continua `PAID`, nenhum e-mail sai e ele pode tentar de novo.
- **CA6** (R10) — **Dado** um pedido `PAID` há 3 dias sem etiqueta, **quando** o administrador abre "Pedidos e pagamentos", **então** o pedido tem o selo "Atrasado".
- **CA7** (R11) — **Dado** um pedido `SHIPPED`, **quando** a API recebe o pedido de gerar etiqueta, **então** responde `422` e não compra outra etiqueta.
- **CA8** (R1) — **Dado** um visitante sem login, **quando** chama a lista ou a etiqueta, **então** recebe `401`; **dado** um `CUSTOMER`, recebe `403`; **dado** outro vendedor, **quando** tenta gerar a etiqueta do pedido, recebe `404`.
- **CA9** (R2) — **Dado** um vendedor sem vendas, **quando** abre "Pedidos e envios", **então** vê o estado vazio (L9); durante o carregamento, vê o carregamento; se a API falhar, vê o erro com a opção de tentar de novo.
- **CA10** (R5) — **Dado** a compra em andamento, **quando** o vendedor confirma "Gerar etiqueta", **então** o botão fica em carregamento e não aceita um segundo clique, para não comprar duas etiquetas.
- **CA11** (R13) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é comparado lado a lado com o print do frame `675-7139` (Pedidos e envios), **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA12** (R13) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é comparado lado a lado com o print do frame `675-7788` (Gerar etiqueta), **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA13** (R13) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é comparado lado a lado com o print do frame `1112-9466` (Etiqueta gerada), **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.

- **CA14** (R14) — **Dado** o vendedor do seed com 2 `PAID`, 1 `SHIPPED` pela Jadlog, 1 `DELIVERED` neste mês há 3 dias e 1 `COMPLETED`, **quando** abre "Pedidos e envios", **então** vê "2 aguardando envio", os cartões "Aguardando envio 2", "Em trânsito 1 • Jadlog", "Entregues no mês" com os entregues do mês e "+<n> esta semana", e "Valor retido" com a soma da carta menos a taxa dos pedidos `PAID`, `SHIPPED` e `DELIVERED`.
- **CA15** (R15) — **Dado** um pedido de 40 dias atrás, **quando** o vendedor está em "Últimos 30 dias", **então** ele não aparece; **quando** troca para "Últimos 90 dias", **então** ele aparece, e os cartões não mudam.
- **CA16** (R16) — **Dado** um pedido em trânsito, **quando** o vendedor seleciona "Acompanhar", **então** o rastreio abre numa nova aba; **dado** um pedido concluído, **quando** seleciona "Ver detalhes", **então** vê o modal só de leitura com "Entregue", "Pagamento liberado", o código de rastreio e "Imprimir etiqueta", sem "Gerar etiqueta".
- **CA17** (R17) — **Dado** uma carta de R$ 1.750,00 e `PAYMENT_RELEASE_DAYS` = 7, **quando** o modal abre, **então** o aviso diz "O valor líquido de R$ 1.662,50 (menos a taxa de 5%) … ou 7 dias após a entrega." e o selo "🔒 Pagamento retido" aparece.
- **CA18** (R18) — **Dado** um pedido pago em 19/11/2026 às 10:00, **quando** a etiqueta é gerada, **então** "Etiqueta gerada" diz "poste até 21/11/2026".
- **CA19** (R19) — **Dado** um pedido com frete "Jadlog .Package", **quando** o modal abre, **então** "Gerar etiqueta" fica desabilitado até o vendedor escolher uma agência em "Agência de postagem", e a compra leva a agência escolhida; **dado** uma cidade sem agência, **então** o modal informa e o pedido continua `PAID`.
- **CA20** (R20) — **Dado** um vendedor sem telefone no perfil nem no credenciamento, **quando** abre o modal, **então** vê o aviso com o link para o Perfil e "Gerar etiqueta" desabilitado; **quando** a API recebe a compra, **então** responde `422 SENDER_DATA_REQUIRED` com `phone` nos campos que faltam e não chama o provider.
- **CA21** (R21) — **Dado** um pedido `SHIPPED` com a etiqueta `X`, **quando** chega um `order.posted` assinado da etiqueta `X`, **então** `shipped_at` vira a data da postagem e `tracking_code` o código da transportadora; **quando** o mesmo evento chega de novo ou chega de uma etiqueta desconhecida, **então** nada muda e a resposta é `200`; **quando** a assinatura é inválida, **então** a resposta é `400 INVALID_SIGNATURE` e nada muda.
- **CA22** (R23) — **Dado** o comprador "Ana Beatriz Lima", **quando** o vendedor abre a lista e o modal, **então** vê "Ana Beatriz L." na lista e em "Comprador:", e "Ana Beatriz Lima" no endereço de entrega.
- **CA23** (R24) — **Dado** um `SELLER`, **quando** abre o menu lateral, **então** vê "Pedidos e envios" no grupo "Vendedor", que leva a `/vendedor/pedidos`; **dado** um `CUSTOMER`, **então** não vê o item.
- **CA24** (R26) — **Dado** um pedido Pago de um comprador sem CPF, **quando** o vendedor gera a etiqueta, **então** a API responde `422 BUYER_DATA_REQUIRED` com `cpf` nos campos que faltam, não chama o provider e o pedido continua Pago.
- **CA25** (R27) — **Dado** uma etiqueta paga cuja geração falhou com o Melhor Envio fora do ar, **quando** o vendedor tenta de novo, **então** a mesma etiqueta é retomada sem outra compra e o pedido fica Enviado; **dado** que o Melhor Envio recusa a geração, **então** a API responde `422 SHIPPING_LABEL_REJECTED`, o pedido fica Pago sem `shipping_label_id` e a próxima tentativa compra uma etiqueta nova.
- **CA26** (R28) — **Dado** uma etiqueta gerada sem código de rastreio, **quando** a compra termina, **então** o pedido fica Enviado com `tracking_code` e `tracking_url` nulos e o e-mail sai sem o link; **quando** chega o `order.posted` com o código, **então** os dois são gravados.
- **CA27** (R10) — **Dado** um pedido Pago há mais de 48 h com uma etiqueta paga e não gerada, **então** ele é atrasado.

## Dados

| Tabela | Colunas e enums usados | Observação |
|---|---|---|
| `orders` | `code`, `seller_id`, `buyer_id`, `listing_id`, `shipping_address_id`, `items_amount`, `shipping_amount`, `shipping_method`, `shipping_service`, `status` (`order_status`), `shipping_label_id`, `tracking_code`, `tracking_url`, `platform_fee`, `paid_at`, `shipped_at`, `created_at` | `PAID` → `SHIPPED`; `shipping_label_id` varchar(60), `tracking_code` varchar(40), `tracking_url` varchar(255) |
| `addresses` | `user_id`, `zip_code`, `street`, `number`, `complement`, `neighborhood`, `city`, `state`, `is_primary` | destino (`orders.shipping_address_id`) e remetente (endereço principal do vendedor) |
| `users` | `name`, `username`, `email`, `cpf`, `phone` | CPF do comprador e, sem credenciamento, do vendedor; telefone do vendedor; e-mail do comprador (L11) |
| `seller_verifications` | `user_id`, `responsible_cpf`, `responsible_phone` | CPF do remetente e telefone de reserva (L11) |
| `listings` / `cards` / `card_conditions` | `card_id`, `condition_id`; `name`, `front_image_url`; `name` | carta, miniatura e condição na lista e no modal |

## Telas (Figma)

| Tela | Frame | Requisitos | Veredito |
|---|---|---|---|
| Painel Vendedor - pedidos e envios | [675-7139](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=675-7139) | R2, R3, R14–R16, R22–R24 | ✅ Bate, com as diferenças decididas abaixo |
| Painel Vendedor - gerar etiqueta | [675-7788](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=675-7788) | R4, R5, R17, R19, R20 | ✅ Bate, com as diferenças decididas abaixo |
| Painel Vendedor - gerar etiqueta - etiqueta gerada | [1112-9466](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1112-9466) | R6–R8, R18 | ✅ Bate, com as diferenças decididas abaixo |

Frames conferidos de novo em 29/11/2026 pelo Playwright (prints em `.playwright-mcp/ccd109/`).

- Lista: título "Pedidos & Envios", "Acompanhe suas vendas, gere a etiqueta e poste a carta no prazo. O pagamento é liberado
  depois da entrega.", selo "<n> aguardando envio", cartões "Aguardando envio" ("Prazo de até 48h"), "Em trânsito" (as
  transportadoras), "Entregues no mês" ("+<n> esta semana") e "Valor retido" ("Liberado após a entrega"), abas, filtro
  "Últimos 30 dias ▾", colunas "Pedido", "Carta", "Comprador", "Valor", "Status" e "Ações", ações "Gerar etiqueta",
  "Acompanhar" e "Ver detalhes".
- Gerar etiqueta: "Gerar etiqueta", "Pedido #PED-00001 • prazo para envio: 47h", "Comprador: … • R$ …", selo "🔒 Pagamento
  retido", "Endereço de entrega", "Frete escolhido pelo comprador" ("Correios SEDEX • R$ 38,40 pago pelo comprador"),
  "PACOTE PADRÃO", "Remetente: seu endereço principal (…)", o aviso do valor líquido (R17), "Cancelar" e "Gerar etiqueta".
- Etiqueta gerada: "Etiqueta gerada", "CÓDIGO DE RASTREIO", "<código> • <serviço>", "Imprima a etiqueta, cole no envelope e
  poste até <data>. O comprador recebe o código por e-mail.", "Fechar" e "Imprimir etiqueta".
- **Diferenças decididas** (a tela fica diferente do frame nestes pontos, e o Figma é ajustado pelo time, L20):
  - sem "Imprimir etiquetas" e "Exportar Fiscal/CSV" no topo (L1);
  - frete escolhido sem "• entrega em até 2 dias úteis" (L5);
  - "Agência de postagem" no modal do pedido Jadlog (L15), que o frame (um pedido Correios) não mostra;
  - o aviso do valor líquido com os dias de `PAYMENT_RELEASE_DAYS` (L7);
  - número do pedido no formato `#PED-00001` (L6) e comprador "Pedro Henrique S." no lugar de "Pedro H. Santos" (L18);
  - no menu "Vendedor", só "Visão geral" e "Pedidos e envios" até as user stories de "Meus anúncios" e "Financeiro"
    (L19);
  - o concluído aparece na aba "Entregues" com o selo "Entregue" e "Pagamento liberado" (L3), como em `675-7788`, e não
    "Concluído" como em `675-7139`.
- **O que falta no Figma** (feito no estilo da tela): R9 a recusa com o motivo; R20 o aviso dos dados do remetente; R22 o
  estado vazio; o carregamento e o erro da lista (CA9).

## Fora do escopo

- Pagamento do pedido e cotação do frete no checkout — CCD072 (o checkout não muda com a agência da Jadlog, L16).
- Entrega (`order.delivered`), confirmação do recebimento e liberação do pagamento — CCD110.
- Lista do BackOffice com o selo "Atrasado" e o cancelamento com reembolso — CCD111 (aqui só a regra do atraso, R10).
- "Imprimir etiquetas" em lote e "Exportar Fiscal/CSV" (L1).
- Prazo de entrega do frete no modal: o pedido não guarda o `deliveryDays` da cotação (L5).
- Itens "Meus anúncios" (CCD076), "Propostas", "Financeiro" e "Avaliações" do menu "Vendedor" (L19).
- Renovação automática do token do Melhor Envio — o ADR-072 usa token fixo, renovado à mão.

## Lacunas e decisões

| ID | Pergunta | Decisão | Onde foi registrada |
|---|---|---|---|
| L1 | Cartões, filtro "Últimos 30 dias", "Imprimir etiquetas" e "Exportar Fiscal/CSV" só existem no Figma. Faz sentido implementar? | Sim para os 4 cartões e o filtro (7, 30 ou 90 dias, abre em 30); não para a impressão em lote e a exportação. Daniel, 29/11/2026 | `109`, FP 2 e FA 9–10; EA-109-01; R14, R15 |
| L2 | O que fazem "Acompanhar" e "Ver detalhes"? | "Acompanhar" abre o `tracking_url` numa nova aba; "Ver detalhes" abre o modal só de leitura, com o código e "Imprimir etiqueta". Daniel, 29/11/2026 | `109`, FA 5–8; EA-109-02; R16 |
| L3 | Em qual aba entram `COMPLETED` e `AWAITING_PAYMENT`, e como aparece o concluído? | A aba filtra; Entregues = `DELIVERED` e `COMPLETED`, este com o selo "Entregue" e "Pagamento liberado"; `AWAITING_PAYMENT` não aparece. Daniel, 29/11/2026 | `109`, FP 2 e FA 8; R2 |
| L4 | 48 h corridas ou 2 dias úteis? | 48 h corridas desde `paid_at`, como o `SHIPPING_DEADLINE_DAYS` da CCD072; a tela pública `1160-2268` ("2 dias úteis") é ajustada no Figma pelo time. Daniel, 29/11/2026 | `109`, FP 2 e FA 2; R3, R10 |
| L5 | Mostrar "entrega em até 2 dias úteis", que o pedido não guarda? | Não mostrar; sem coluna nova. Daniel, 29/11/2026 | R4; Fora do escopo |
| L6 | Formato do número do pedido | `orders.code` exibido como `#PED-00001`, como na CCD072 e na CCD077 (ADR-076). Daniel, 29/11/2026 | ADR-076; R2 |
| L7 | Aviso do valor líquido e selo "Pagamento retido"? | Sim; o líquido é a carta menos a taxa, e os dias vêm de `PAYMENT_RELEASE_DAYS` pela API. Daniel, 29/11/2026 | `109`, FP 4; EA-109-03; R17 |
| L8 | "poste até <data>"? | Sim, com o fim do prazo de 48 h. Daniel, 29/11/2026 | `109`, FP 7; EA-109-04; R18 |
| L9 | Textos do estado vazio | Geral: "Você ainda não tem vendas. Quando alguém comprar uma carta sua, o pedido aparece aqui." com "Criar anúncio"; por aba: "Nenhum pedido nesta aba nos últimos <n> dias." Daniel, 29/11/2026 | `109`, FA 11; R22 |
| L10 | Enviado na compra ou na postagem (`order.posted`)? | Enviado na compra; o webhook `order.posted` entra nesta spec e grava a data real da postagem e o código da transportadora. Daniel, 29/11/2026 ("sempre usar as funcionalidades do webhook") | `109`, FP 6 e 10; R6, R21 |
| L11 | Remetente sem CPF ou telefone | CPF do credenciamento (sem credenciamento, `users.cpf`), telefone do perfil ou do credenciamento, endereço principal; sem algum deles, o modal avisa e a API responde `422 SENDER_DATA_REQUIRED`. Daniel, 29/11/2026 | `109`, FA 4; R5, R20 |
| L12 | Como "Imprimir etiqueta" chega ao arquivo? | A API pede o link ao Melhor Envio na hora e devolve `{ url }`; sem coluna nova. Daniel, 29/11/2026 | `109`, FP 8–9; R8 |
| L13 | Rotas da API das vendas | `/api/v1/sales`, sem `/me`, no padrão do `/orders` da CCD077 (L13 de lá), só para `SELLER` e sempre pelo `sellerId` do token. Daniel, 29/11/2026 | plano.md |
| L14 | Dois cliques gerando a etiqueta ao mesmo tempo | Trava da linha do pedido (`SELECT … FOR UPDATE`) durante a compra; a segunda chamada recebe `422 INVALID_ORDER_STATUS`. Daniel, 29/11/2026 | ADR-080; R25 |
| L15 | A Jadlog exige agência de postagem no Melhor Envio | O vendedor escolhe a agência no modal, entre as da cidade do endereço principal. Daniel, 29/11/2026 | `109`, FA 3; R19 |
| L16 | A agência muda o checkout? | Não: a agência é de quem posta, e a cotação usa só os CEPs. Daniel, 29/11/2026 | R19; Fora do escopo |
| L17 | Conteúdo dos cartões | Aguardando envio = `PAID`; Em trânsito = `SHIPPED` com as transportadoras; Entregues no mês, com "+<n> esta semana"; Valor retido = carta menos a taxa dos `PAID`, `SHIPPED` e `DELIVERED`; os cartões não seguem o período. Daniel, 29/11/2026 | `109`, FP 2 e FA 10; R14 |
| L18 | Nome do comprador ("Ana Beatriz L." e "Pedro H. Santos" no frame) | Os nomes e a inicial do último sobrenome na lista e no topo do modal; o nome completo só no endereço. Daniel, 29/11/2026 | `109`, FP 2 e 4; R23 |
| L19 | Itens do menu "Vendedor" | Só "Pedidos e envios" nesta spec; "Meus anúncios" e "Financeiro" com as suas user stories. Daniel, 29/11/2026 | R24; Fora do escopo |
| L20 | Quem ajusta o Figma nas diferenças decididas? | O time ajustou os frames `675-7139`, `675-7788`, `1112-9466` e `1160-2268` pelo Playwright, e o Gabriel confere antes do merge; daqui para frente, os ajustes no Figma são do Gabriel. Daniel, 29/11/2026; decisão do PO na revisão do #86 (30/11/2026) | Telas (Figma) |
| L21 | E-mail ao comprador e códigos de erro | Como na CCD072: o e-mail sai sempre, sem depender das preferências; reaproveita `404 ORDER_NOT_FOUND`, `422 INVALID_ORDER_STATUS` e `502 SHIPPING_PROVIDER_ERROR`; novos `422 SHIPPING_LABEL_REJECTED` e `422 SENDER_DATA_REQUIRED`. Daniel, 29/11/2026 | R7, R20; plano.md |
| L22 | O Melhor Envio recusa seguro acima de R$ 1.000,00 em envio não comercial (E-CRT-0001, visto no teste com o sandbox em 30/11/2026) | Seguro até R$ 1.000,00 na cotação e na etiqueta; o valor declarado continua o preço da carta, e a carta mais cara viaja com seguro parcial. Daniel, 30/11/2026 | R5; ADR-085 |
| L23 | Retomada da etiqueta paga: a geração pode falhar depois do pagamento, e desfazer a transação fazia o novo clique pagar outra etiqueta | Retomar a etiqueta paga (PO, Felipe Consulim, na revisão do backend codaqui/cromocard-backend#64, 01/12/2026). A recusa da geração solta a etiqueta e registra o id em log para o cancelamento no painel, e a agência é a da primeira compra (Lucas Lima, 01/12/2026, na mesma revisão) | `109`, FA 13; R27; ADR-093; `plano.md`, Desvios |
| L24 | Comprador sem CPF ou telefone ia para o Melhor Envio com os campos vazios | Recusar com `422 BUYER_DATA_REQUIRED` antes de chamar o provider (PO, Felipe Consulim, na revisão do backend codaqui/cromocard-backend#64, 01/12/2026) | `109`, FA 12; R26; CA24 |
| L25 | A cotação do checkout (CCD072) passou a pedir só os serviços `1,2,3,4,17`, que a etiqueta consegue comprar | Aceito: o checkout só oferece os serviços cuja etiqueta o sistema compra (PO, Felipe Consulim, na revisão do backend codaqui/cromocard-backend#64, 01/12/2026) | `plano.md`, Desvios |
| L26 | Sem `tracking` nem `self_tracking`, o código de rastreio virava o id interno da etiqueta | O rastreio fica nulo até o `order.posted` trazer o código, e o e-mail sai sem o link (PO, Felipe Consulim, na revisão do backend codaqui/cromocard-backend#64, 01/12/2026) | `109`, FA 14; R28; CA26 |
| L27 | Pedido Pago com etiqueta paga e não gerada nunca ficava atrasado | Vale o status: Pago depois de 48 h é atrasado, com ou sem etiqueta guardada (PO, Felipe Consulim, na revisão do backend codaqui/cromocard-backend#64, 01/12/2026: `isShipmentLate` passa a ser `PAID` depois do prazo, sem olhar a etiqueta; registrada por Lucas Lima) | R10; CA27 |
| L28 | Fuso da data sem fuso do Melhor Envio no `order.posted` | UTC, como na CCD110 (L22 de lá). Lucas Lima, 01/12/2026, na revisão do backend codaqui/cromocard-backend#69 | R21; CCD110, L22 |
