# CCD077 — Visualizar Pedidos

- **Status:** Em implementação
- **Fase:** MVP (fatia mínima do marketplace, ADR-027)
- **User story:** #1390 `CCD077 - Visualizar Pedidos` (criada em 22/11/2026)
- **Caso de uso:** [77-visualizar-pedidos.md](../../docs/Casos-De-Uso/77-visualizar-pedidos.md) · relacionado: [110-confirmar-entrega-e-liberar-pagamento.md](../../docs/Casos-De-Uso/110-confirmar-entrega-e-liberar-pagamento.md)
- **Atores:** Cliente · **Pré-condições:** autenticado
- **Data:** 2026-11-21 · **Autor:** Daniel Andrade · **Revisão:** 2026-11-29 (decisões L1–L14)
- **Aprovação:** Daniel Andrade, 2026-11-29 (decisões L1–L14); validada pelo PO (Felipe Consulim, 30/11/2026) na revisão de codaqui/cromocard-workspace#84

## Objetivo

> Como Cliente preciso visualizar meus pedidos para acompanhar as compras realizadas na plataforma.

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
| R1 | Só usuário autenticado vê os pedidos, e só os que ele comprou (`orders.buyer_id`): `401` sem token; o pedido de outra pessoa responde `404` | Permissão | `77`, Pré-condições; ADR-005; ADR-011 |
| R2 | "Meus pedidos" abre pelo item do menu lateral, entre "Mensagens" e "Sugestões", para Cliente e Vendedor | Ação | `77`, FP 1 (L6); Figma `1112-8445` |
| R3 | A lista mostra, para cada pedido, o número (`#PED-` + `orders.code` com 5 dígitos, ex. `#PED-00042`), a carta com a imagem, o vendedor (`@usuario`), a data da compra (`created_at`), o total e o status (Aguardando pagamento, Pago, Enviado, Entregue, Concluído ou Cancelado) | Tela | `77`, FP 2; DBML `order_status`; ADR-076 (L1) |
| R4 | A aba "Todos" abre primeiro, seguida de uma aba por status, cada uma com a quantidade de pedidos | Ação | `77`, FP 2; EA-077-01 (L2) |
| R5 | "Ver pedido" abre o detalhe do pedido | Ação | `77`, FP 3 |
| R6 | O detalhe mostra a linha do tempo pago, enviado, entregue e concluído, cada etapa com data e hora (`paid_at`, `shipped_at`, `delivered_at`, `released_at`); etapa sem data fica pendente | Tela | `77`, FP 4; DBML `orders` (L14) |
| R7 | O detalhe mostra o frete (`shipping_method`, ex. "Correios SEDEX"), o código e o link de rastreio (`tracking_code`, `tracking_url`), com o texto "Acompanhar entrega nos Correios →" ou "Acompanhar entrega na Jadlog →", pela primeira palavra do `shipping_method` | Campo | `77`, FP 4; ADR-067, itens 3 e 6; CCD072, L3 (L9) |
| R8 | O detalhe mostra o número e a data do pedido, o endereço de entrega com o nome do comprador (`users.name`), a carta com a coleção • número e a condição, o vendedor com as iniciais e a cidade do endereço principal, e os valores da carta, do frete e o total (`items_amount`, `shipping_amount`, `total_amount`) | Campo | `77`, FP 4; EA-077-03 (L12) |
| R9 | Pedido entregue e ainda não concluído (`DELIVERED`) mostra, na etapa "Concluído", "O valor é liberado ao vendedor em <data> ou assim que você confirmar o recebimento." (`releaseAt` = `delivered_at` + `PAYMENT_RELEASE_DAYS`, 7 dias; 0 em homologação), o botão "Confirmar recebimento" e o aviso "Se a carta chegou diferente do anúncio, não confirme: o suporte analisa e pode devolver seu dinheiro." com o link "Falar com o suporte", que abre a Central de ajuda. **Superado pela CCD110 (R14, L20 de lá; Daniel, 29/11/2026):** o link passa a se chamar "Relatar problema" e abre o modal do relato, como a L4 previa | Estado | `77`, FP 5; `110`, FP 2; EA-077-02 (L4, L13) |
| R10 | Sem pedidos, a lista mostra "Você ainda não possui pedidos." | Mensagem | `77`, FA 1 |
| R11 | Pedido cancelado mostra o motivo (`cancel_reason`: "pagamento não concluído" ou o motivo informado pelo administrador) e, se houve pagamento, que o valor foi reembolsado no cartão (`payments.status = REFUNDED`, `refunded_at`) | Estado | `77`, FA 2 |
| R12 | Cada tela desta user story fica igual ao seu frame do Figma (seção **Telas (Figma)**): layout, medidas, espaçamentos, cores, tipografia, ícones, imagens, textos e estados | Fidelidade | Figma (frames da seção Telas); ADR-060, itens 1 e 5; `CLAUDE.md`, Figma |
| R13 | O detalhe mostra o status com a frase de orientação: "Status: Aguardando pagamento. Conclua o pagamento em até 30 minutos ou o pedido é cancelado.", "Status: Pago. O vendedor vai enviar a carta.", "Status: Enviado. Acompanhe a entrega pela transportadora.", "Status: Entregue. Confira a carta e confirme o recebimento.", "Status: Concluído. O valor foi liberado ao vendedor." ou "Status: Cancelado. Motivo: <motivo>." | Mensagem | `77`, FP 4 (L10) |
| R14 | A lista mostra os pedidos dos mais recentes para os mais antigos, pela data da compra, 20 por página, com a paginação só quando há mais de 20 | Ação | `77`, FP 2; ADR-011 (L8) |
| R15 | O detalhe do pedido aguardando pagamento mostra o estado, a linha do tempo sem etapas concluídas e o resumo, sem ação | Estado | `77`, FA 3 (L7) |
| R16 | A etapa "Pago" mostra "<data> às <hora> • valor retido pela CromoCard", sem o final do cartão | Tela | ADR-066 (L3) |

## Critérios de aceite

- **CA1** (R2, R3) — **Dado** um cliente com 5 pedidos, **quando** ele seleciona "Meus pedidos" no menu lateral, **então** vê os 5 com número, carta, vendedor, data, total e status.
- **CA2** (R4) — **Dado** os 5 pedidos, 1 Enviado e 1 Cancelado, **quando** o cliente seleciona a aba "Enviado", **então** vê só o pedido enviado, e cada aba mostra a quantidade certa.
- **CA3** (R5–R8) — **Dado** um pedido `DELIVERED`, **quando** o cliente seleciona "Ver pedido", **então** vê a linha do tempo com data e hora de pago, enviado e entregue, a transportadora, o código e o link de rastreio, o endereço de entrega, o vendedor e os valores da carta, do frete e o total.
- **CA4** (R9) — **Dado** um pedido `DELIVERED` em 20/11/2026 às 10:05, fora de homologação, **quando** o cliente abre o detalhe, **então** vê que o valor é liberado ao vendedor em 27/11/2026 e o botão "Confirmar recebimento"; **dado** um pedido `COMPLETED`, **então** o botão não aparece e a etapa "Concluído" mostra a data e a hora.
- **CA5** (R7) — **Dado** um pedido `SHIPPED`, **quando** o cliente seleciona o link de rastreio, **então** a página da transportadora abre com o código do pedido.
- **CA6** (R10) — **Dado** um cliente sem pedidos, **quando** abre "Meus pedidos", **então** vê "Você ainda não possui pedidos."
- **CA7** (R11) — **Dado** um pedido cancelado por expiração do pagamento, **quando** o cliente abre o detalhe, **então** vê o motivo "pagamento não concluído" e nenhuma menção a reembolso; **dado** um pedido pago e cancelado pelo administrador, **então** vê o motivo do administrador e que o valor foi reembolsado no cartão.
- **CA8** (R1) — **Dado** uma chamada sem token, **quando** pede a lista, **então** recebe `401`; **dado** o cliente A, **quando** pede o detalhe de um pedido do cliente B, **então** recebe `404`.
- **CA9** (R3) — **Dado** a lista abrindo, **quando** a busca não respondeu ou falhou, **então** a tela mostra o carregamento ou um aviso de erro no estilo da tela, e não a mensagem de lista vazia.
- **CA10** (R12) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é comparado lado a lado com o print do frame `1112-8445`, **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA11** (R12) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é comparado lado a lado com o print do frame `1112-8820`, **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA12** (R4, R14) — **Dado** um cliente com 25 pedidos, **quando** abre "Meus pedidos", **então** a aba "Todos (25)" vem aberta, com os 20 mais recentes pela data da compra, e a página 2 mostra os 5 restantes.
- **CA13** (R13, R15) — **Dado** um pedido `AWAITING_PAYMENT`, **quando** o cliente abre o detalhe, **então** vê "Status: Aguardando pagamento. Conclua o pagamento em até 30 minutos ou o pedido é cancelado.", a linha do tempo sem etapas concluídas e nenhum botão; **dado** um pedido `PAID`, **então** vê "Status: Pago. O vendedor vai enviar a carta."
- **CA14** (R7) — **Dado** um pedido enviado por "Correios SEDEX", **então** o link diz "Acompanhar entrega nos Correios →"; **dado** um enviado por "Jadlog .Package", **então** diz "Acompanhar entrega na Jadlog →".
- **CA15** (R9) — **Dado** um pedido `DELIVERED`, **quando** o cliente seleciona "Falar com o suporte", **então** a Central de ajuda abre. **Superado pela CCD110 (R14):** o link vira "Relatar problema" e abre o modal do relato.
- **CA16** (R8, R16) — **Dado** o pedido da carta "Lionel Messi" (Copa do Mundo 2026, nº 10, condição Bom) de um vendedor de São Paulo - SP, **quando** o cliente abre o detalhe, **então** o Resumo mostra "Copa do Mundo 2026 • Nº 10", "Bom" e "São Paulo - SP", e a etapa "Pago" mostra a data, a hora e "valor retido pela CromoCard", sem final do cartão.

## Dados

| Tabela | Colunas e enums usados | Observação |
|---|---|---|
| `orders` | `id`, `listing_id`, `buyer_id`, `seller_id`, `shipping_address_id`, `items_amount`, `shipping_amount`, `total_amount`, `shipping_method`, `shipping_service`, `status` (`order_status`: `AWAITING_PAYMENT`, `PAID`, `SHIPPED`, `DELIVERED`, `COMPLETED`, `CANCELED`), `tracking_code`, `tracking_url`, `cancel_reason`, `paid_at`, `shipped_at`, `delivered_at`, `released_at`, `code`, `cancel_reason`, `paid_at` (sequencial e único, ADR-076, criado pela CCD072) é o número do pedido (L1) |
| `payments` | `order_id`, `status` (`payment_status`: `REFUNDED`), `refunded_at` | reembolso no cancelado (R11); não guarda o final do cartão (L3) |
| `listings`, `cards`, `albums`, `card_conditions` | `card_id`, `condition_id`; `name`, `number`, `front_image_url`, `album_id`; `name`; `name` | carta do pedido, com a coleção (álbum) e a condição (L12) |
| `users` | `username`, `name` | vendedor (`@usuario`) e destinatário |
| `addresses` | `street`, `number`, `complement`, `neighborhood`, `city`, `state`, `zip_code`, `is_primary` | endereço de entrega, mesmo se excluído depois (o pedido aponta para ele); cidade do vendedor pelo endereço principal dele (L12) |

## Telas (Figma)

| Tela | Frame | Requisitos | Veredito |
|---|---|---|---|
| Compras — Meus pedidos | [1112-8445](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1112-8445) | R2–R5, R14 | ✅ Bate (aba "Todos" decidida na L2) |
| Compras — Detalhe do pedido | [1112-8820](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1112-8820) | R6–R9, R13, R16 | ⚠️ Bate, salvo o final do cartão (L3) e a hora no "Enviado" (L14) |

- Lista: "COMPRAS", "Meus pedidos", "Acompanhe o pagamento, o envio e a entrega das suas compras.", abas "Todos (12)", "Aguardando pagamento (1)", "Pago (2)", "Enviado (3)", "Entregue (1)", "Concluído (4)", "Cancelado (1)", colunas "Pedido", "Carta", "Vendedor", "Data", "Total", "Status", "Ver pedido".
- Detalhe: "Meus pedidos / #PED-88213", "Status: Entregue. Confira a carta e confirme o recebimento.", "Acompanhamento", "Pago", "Enviado", "Entregue", "Concluído", "valor retido pela CromoCard", "confirmado pela transportadora", "O valor é liberado ao vendedor em 27/11/2026 ou assim que você confirmar o recebimento.", "Acompanhar entrega nos Correios →", "Endereço de entrega", "Resumo", "Carta", "Frete", "Total", "Confirmar recebimento", "Se a carta chegou diferente do anúncio, não confirme: o suporte analisa e pode devolver seu dinheiro.", "Falar com o suporte".
- O modal "Confirmar recebimento?" (`1112-9136`) é da CCD110 (Fora do escopo).
- **Diferenças com o Figma** (decididas): a etapa "Pago" sem "cartão final 4242" (L3); a etapa "Enviado" com a hora, como as outras (L14).
- **Só no Figma, implementados** (decididos): aba "Todos" (L2, EA-077-01); o aviso e "Falar com o suporte" (L4, EA-077-02); coleção • número, condição e cidade do vendedor no Resumo (L12, EA-077-03).
- **O que falta no Figma** (implementar no estilo da tela): R10 a lista vazia; R11 o detalhe do pedido cancelado; R13 e R15 o detalhe nos outros status; R14 a paginação; os estados de carregando e erro (CA9).

## Fora do escopo

- Confirmar o recebimento (o modal `1112-9136`) e liberar o pagamento — CCD110.
- Cancelar e reembolsar — CCD111; gerar a etiqueta — CCD109; comprar — CCD072.
- Vendas do vendedor ("Pedidos e envios") — CCD109 (L5).
- Acesso a "Meus pedidos" pelo Perfil (L6).
- Retomar o pagamento de um pedido aguardando pagamento (L7).
- O final do cartão no detalhe (L3, ADR-066).
- "Relatar problema" e a suspensão da liberação com problema relatado (`110`, FA 4–7) — CCD110.
- Avaliar o pedido — fora do MVP (ADR-027).

## Lacunas e decisões

| ID | Pergunta | Decisão | Onde foi registrada |
|---|---|---|---|
| L1 | O Figma mostra o número "#PED-88213"; o DBML não tem coluna de número do pedido (o `id` é UUID v7). Como gerar e guardar? (mesma pergunta da CCD072, L1) | Coluna `orders.code` sequencial e única, exibida como `#PED-00042`, decidida na CCD072 (L1). Decisão do Daniel, 28/11/2026 | ADR-076; R3 |
| L2 | Aba "Todos" (só no Figma; o caso de uso fala em abas por status). Faz sentido implementar? Qual aba abre primeiro? | Sim: a aba "Todos" abre primeiro, antes das abas por status. Decisão do Daniel, 29/11/2026 | `77`, FP 2; EA-077-01; R4 |
| L3 | "cartão final 4242" (só no Figma): o DBML não guarda o final do cartão. Faz sentido implementar (coluna nova ou leitura na Stripe)? | Não: a etapa "Pago" mostra a data, a hora e "valor retido pela CromoCard", sem o final do cartão (ADR-066: nada de dado de cartão no CromoCard). Decisão do Daniel, 29/11/2026 | R16; Fora do escopo |
| L4 | "Falar com o suporte" e "Se a carta chegou diferente do anúncio, não confirme: o suporte analisa e pode devolver seu dinheiro." (só no Figma): não há caso de uso de suporte (o chat do suporte saiu, `escopo-adicional.md`, seção 3). Faz sentido implementar? Leva para onde? | Sim: o aviso e o link aparecem no pedido entregue, e o link abre a Central de ajuda; a CCD110 pode trocar o destino pelo "Relatar problema". Decisão do Daniel, 29/11/2026 | `77`, FP 5; EA-077-02; R9 |
| L5 | A narrativa da user story fala em "compras e vendas"; o caso de uso e o Figma só mostram compras. As vendas ficam em "Pedidos e envios" do vendedor (CCD109)? | Só compras: a narrativa passa a dizer "compras" e as vendas ficam em "Pedidos e envios" (CCD109). Decisão do Daniel, 29/11/2026 | `user-stories.md`; `resumo-user-stories.md`; Fora do escopo |
| L6 | O FP 1 diz que "Meus pedidos" abre também por Perfil e configurações; as telas Perfil e Configurações do Figma não têm esse acesso (só o menu lateral). Onde fica? | Só o menu lateral, como no Figma e no "Menu lateral único" de 20/11/2026. Decisão do Daniel, 29/11/2026 | `77`, FP 1; R2; Fora do escopo |
| L7 | Detalhe do pedido "Aguardando pagamento": o que mostra? Dá para retomar o pagamento na Stripe enquanto a reserva vale? Não documentado e sem desenho | O detalhe só mostra o estado, a linha do tempo pendente e o resumo, sem ação; o pedido se resolve sozinho em até 30 minutos. Decisão do Daniel, 29/11/2026 | `77`, FA 3; R15; CA13 |
| L8 | Paginação: o Figma não desenha; o ADR-011 pagina de 20 em 20. Como fica a lista com mais de 20 pedidos? | 20 por página (ADR-011), dos mais recentes para os mais antigos pela data da compra (`created_at`), com a paginação do app só com mais de 20. Decisão do Daniel, 29/11/2026 | `77`, FP 2; R14; CA12 |
| L9 | A transportadora vem de `shipping_method` ou de `shipping_service` (CCD072, L3)? O link "Acompanhar entrega nos Correios →" muda com a transportadora (Jadlog)? | `shipping_method` é o nome do frete (CCD072, L3); o link diz "nos Correios" ou "na Jadlog" pela primeira palavra dele. Decisão do Daniel, 29/11/2026 | `77`, FP 4; R7; CA14 |
| L10 | Subtítulo de status: o Figma só desenha "Status: Entregue. Confira a carta e confirme o recebimento."; os textos dos outros status não estão definidos | Os textos propostos para cada status, no formato do frame. Decisão do Daniel, 29/11/2026 | `77`, FP 4; R13; CA13 |
| L11 | A legenda de `user-stories.md` não lista a CCD077 entre as que perderam a marca `***`, mas o ADR-027 lista e a narrativa está sem marca. A fase é MVP; corrigir a legenda? | Sim: a CCD077 entra na legenda de `user-stories.md`, como no ADR-027. Decisão do Daniel, 29/11/2026 | `user-stories.md` |
| L12 | O Resumo do frame `1112-8820` mostra a coleção • número ("Copa do Mundo 2026 • Nº 10"), a condição ("Bom") e, no cartão do vendedor, as iniciais e a cidade ("São Paulo - SP"), que o R8 não pede. Faz sentido implementar? | Sim, como no frame; a cidade vem do endereço principal do vendedor, como no anúncio da CCD072. Decisão do Daniel, 29/11/2026 | `77`, FP 4; EA-077-03; R8; CA16 |
| L13 | O plano da CCD110 cita `GET /api/v1/me/orders/:id`, `releaseAt` e `PAYMENT_RELEASE_DAYS`; o desta spec usava `/orders`, `releaseDate` e `ORDER_RELEASE_DAYS`. A CCD072 já criou `GET /orders/:id`. Qual contrato vale? | `/api/v1/orders` (com `authorize` CUSTOMER e SELLER, como o comprar), com os nomes da CCD110: esta spec cria `releaseAt`, `canConfirmReceipt` (`DELIVERED`) e `PAYMENT_RELEASE_DAYS`; a CCD110 acrescenta "sem transferência" e a suspensão por problema relatado. Decisão do Daniel, 29/11/2026 | plano desta spec; plano da CCD110; R9 |
| L14 | O R6 pede data e hora em todas as etapas; o frame mostra hora no "Pago" e no "Entregue", mas só a data no "Enviado" | Hora em todas as etapas, como a documentação. Decisão do Daniel, 29/11/2026 | R6; Telas |
