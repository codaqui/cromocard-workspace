# CCD111 — Gerenciar Pedidos e Pagamentos

- **Status:** Em implementação
- **Fase:** MVP (fatia mínima do marketplace desde 18/11/2026: legenda de `user-stories.md` e ADR-027)
- **User story:** #923 `CCD111-Gerenciar Pedidos e Pagamentos`
- **Caso de uso:** [111-gerenciar-pedidos-e-pagamentos.md](../../docs/Casos-De-Uso/111-gerenciar-pedidos-e-pagamentos.md) · relacionado: [110-confirmar-entrega-e-liberar-pagamento.md](../../docs/Casos-De-Uso/110-confirmar-entrega-e-liberar-pagamento.md)
- **Atores:** Administrador · **Pré-condições:** autenticado com papel `ADMIN`
- **Data:** 2026-11-21 (decisões em 2026-11-29) · **Autor:** Daniel Andrade
- **Aprovação:** Daniel Andrade, 2026-11-29 (decisões L1–L22); validada pelo PO (Felipe Consulim, 01/12/2026) na revisão de codaqui/cromocard-workspace#91

## Objetivo

> Como Administrador eu quero acompanhar os pedidos e pagamentos do marketplace e cancelar com reembolso ou liberar o pagamento de um pedido para resolver problemas entre comprador e vendedor.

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
| R1 | Só `ADMIN`: `401` sem token, `403` para outro papel | Permissão | `111`, Atores e Pré-condições; ADR-005, item 4; ADR-011 |
| R2 | Item "Pedidos e pagamentos" no menu do BackOffice, logo abaixo de Catálogo (entre Catálogo e Comunidades) | Tela | `111`, FP 1; `escopo-adicional.md`, BackOffice, pedidos e pagamentos (20/11/2026) |
| R3 | Totais, que não seguem os filtros da lista: "Em custódia" = valor pago (carta e frete) e quantidade dos pedidos `PAID`, `SHIPPED` e `DELIVERED` ainda não liberados; "A liberar em 7 dias" = líquido (carta menos a taxa de 5%) e quantidade dos `DELIVERED` com a liberação nos próximos 7 dias, sem problema relatado; "Liberado no mês" = líquido e quantidade dos `COMPLETED` pelo `released_at` no mês corrente, no fuso de Brasília; "Repasses pendentes" = quantidade de pedidos com `release_failed_at` preenchido, sem problema relatado. Mesma regra do Dashboard (CCD097), que a CCD110 alinha | Regra | `111`, FP 2 (L1); `97`; CCD110 (`release_failed_at`) |
| R4 | Lista dos pedidos criados no período (R15), do mais recente para o mais antigo, 8 por página, com o número (`#PED-00001`), a data, a carta, o comprador, o vendedor ("vendido por @…"), o valor e o status (Aguardando pagamento, Pago, Enviado, Entregue, Concluído ou Cancelado) | Tela | `111`, FP 2 (L3, L12); ADR-076; DBML `orders`, `order_status` |
| R5 | Selo "Atrasado" no pedido Pago há mais de 2 dias sem etiqueta, com a linha "Sem etiqueta há N dias" | Regra | `111`, FP 2; `109`, FA 2; DBML `orders.paid_at`, `shipping_label_id` (L4) |
| R6 | Abas "Todos", uma por status e "Problema relatado" (R17), cada uma com a quantidade, e a busca pelo número do pedido (com ou sem "#PED-"), pelo nome de usuário e pelo nome do comprador e do vendedor, sem diferenciar maiúsculas, atualizam a lista | Ação | `111`, FP 3–4 (L11); ADR-076, item 3 |
| R7 | O detalhe do pedido mostra a linha do tempo (pago, enviado, entregue e concluído, com as datas, e a liberação automática "Prevista para DD/MM (N dias após a entrega)", com o N de `PAYMENT_RELEASE_DAYS` vindo da API), o pagamento (valor da carta, "Frete (<serviço>)", total pago pelo comprador, taxa de 5%, líquido do vendedor, "Pagamento na Stripe" com o `charge_id` (`ch_…`) e "Transferência" com o `stripe_transfer_id` ou "Aguardando liberação") e o envio (serviço, código de rastreio e "Abrir rastreio no Melhor Envio ↗") | Tela | `111`, FP 5–6 (L5, L21); DBML `orders`, `payments.charge_id` |
| R8 | "Cancelar e reembolsar" aparece no pedido Pago, Enviado ou Entregue e pede o motivo (de 3 a 255 caracteres), avisando que o comprador recebe de volta o valor total (carta e frete) | Tela | `111`, FA 1–2 (L17) |
| R9 | Confirmado com o motivo, o sistema reembolsa o total (carta e frete) pela Stripe, com a chave de idempotência `refund-<orderId>`, e só considera o reembolso feito pela resposta da API (`succeeded` ou `pending`), sem webhook. Grava o pedido `CANCELED` com o `cancel_reason`, o pagamento `REFUNDED` com o `refunded_at` e uma linha em `audit_logs` (`ORDER_REFUNDED`, com o motivo e o `refundId`); depois do commit, comprador e vendedor recebem o e-mail com o motivo, sempre, sem depender das preferências; a tela mostra "Pedido #PED-… cancelado e reembolsado. O comprador e o vendedor foram avisados por e-mail." | Ação | `111`, FA 3–4 (L13, L16); ADR-066, item 7; ADR-034; ADR-059; DBML `orders.cancel_reason`, `payments.refunded_at` |
| R10 | Confirmar com o motivo vazio não cancela e mostra "O motivo é obrigatório."; com 1 ou 2 caracteres, "O motivo precisa ter pelo menos 3 caracteres."; o campo não passa de 255 caracteres; a API responde `400` a um motivo fora de 3 a 255 caracteres | Mensagem | `111`, FA 5–6 (L17) |
| R11 | "Liberar agora" aparece no pedido Entregue (inclusive com o repasse automático falhado ou com problema relatado), pede a confirmação e chama a liberação da CCD110 (taxa de 5%, transferência, `COMPLETED`, e-mail ao vendedor); a linha `ORDER_PAYMENT_RELEASED` em `audit_logs` é gravada na mesma transação; a tela mostra "Pagamento do pedido #PED-… liberado. O vendedor foi avisado por e-mail." no componente do aviso do frame `1157-34488` | Ação | `111`, FA 7–8 (L8, L14); `110`, FP 6; ADR-034 |
| R12 | Pedido Concluído ou Cancelado não oferece ações e mostra "Pedido encerrado: não há ações disponíveis."; a API responde `422 ORDER_ALREADY_CLOSED` a qualquer ação nele. Pedido Aguardando pagamento não mostra ações nem aviso, e a API responde `422 INVALID_ORDER_STATUS` | Regra | `111`, FA 9 (L7, L20); ADR-011 |
| R13 | Busca ou filtro sem resultado mostra "Nenhum pedido encontrado", "Confira o número do pedido ou o nome de usuário, ou limpe os filtros." e "Limpar filtros", que volta à aba "Todos", ao período de 30 dias e sem busca | Estado | `111`, FA 10–11 |
| R14 | Cada tela desta user story fica igual ao seu frame do Figma (seção **Telas (Figma)**): layout, medidas, espaçamentos, cores, tipografia, ícones, imagens, textos e estados | Fidelidade | Figma (frames `1157-29979`, `1157-30793`, `1157-31707`, `1157-32634`, `1157-33562`, `1157-34488`, `1157-35305`); ADR-060, itens 1 e 5; `CLAUDE.md`, Figma |
| R15 | Filtro "Período" com "Últimos 7 dias", "Últimos 30 dias" (padrão), "Últimos 90 dias" e "Todos", pela data de criação do pedido; vale para a lista e para as quantidades das abas, e os 4 totais não mudam | Tela | `111`, FP 3–4; EA-111-01 (L2) |
| R16 | Linha de apoio do status e selo "Repasse pendente": Aguardando pagamento "Reserva até HH:MM" (criação + 30 min); Pago no prazo "Prazo até DD/MM" (fim das 48 h); Pago atrasado "Sem etiqueta há N dias" (R5); Enviado o serviço do frete ("Correios PAC", como no frame); Entregue "Libera em DD/MM"; Entregue com `release_failed_at` "Falha na Stripe" e o selo "Repasse pendente"; Concluído "Liberado em DD/MM"; Cancelado com reembolso "Reembolsado" | Tela | `111`, FP 2; EA-111-02; CCD110 (`release_failed_at`) (L4) |
| R17 | Problema relatado pelo comprador num pedido Enviado ou Entregue: selo "Problema relatado" na linha, aba "Problema relatado (n)" depois das abas de status, com os pedidos Enviados e Entregues com problema, e um bloco no detalhe com a descrição e a data do relato. Esses pedidos ficam fora de "A liberar em 7 dias" e de "Repasses pendentes"; o admin resolve com "Liberar agora" (a favor do vendedor) ou "Cancelar e reembolsar" (a favor do comprador), e o relato continua no detalhe como histórico, sem coluna nova | Regra | `111`, FP 2, 3 e 6 e FA 15; `110`, FA 4–7; DBML `orders.problem_description`, `problem_reported_at` (L13) |
| R18 | O detalhe mostra a carta com "<categoria> • <álbum> • <condição>" e o bloco "Comprador e vendedor": o nome e o @usuário de cada um (ou só o nome, para quem não tem nome de usuário, como na CCD077) e, do vendedor, "conta Stripe pronta" quando `stripe_account_status = READY` | Tela | `111`, FP 6; EA-111-03; DBML `users.username`, `stripe_account_status` (L6) |
| R19 | No cancelamento de um pedido Enviado, o sistema pergunta ao Melhor Envio se a etiqueta ainda pode ser cancelada: se pode, cancela a etiqueta e devolve a unidade ao estoque do anúncio; se a carta já foi postada, só reembolsa, sem devolver o estoque (a plataforma arca com a etiqueta e a devolução da carta fica fora da plataforma). O cancelamento de um pedido Pago devolve a unidade ao estoque. Com o Melhor Envio fora do ar, nada muda e a API responde `502 SHIPPING_PROVIDER_ERROR`, para o admin tentar de novo | Regra | `111`, FA 4, 12 e 14 (L9, L13); DBML `listings.available_quantity` |
| R20 | O cancelamento e a liberação travam a linha do pedido (`SELECT … FOR UPDATE`, como no ADR-080): dentro da trava, a ordem é etiqueta, reembolso e gravação, com tempo-limite na transação; uma falha desfaz tudo e o pedido fica como estava; a segunda requisição simultânea espera e recebe `422 ORDER_ALREADY_CLOSED`, sem reembolsar nem transferir de novo | Regra | ADR-080, itens 1–4 (padrão); `111`, FA 14 (L15) |
| R21 | "Liberar agora" aparece mesmo com a conta Stripe do vendedor não pronta; ao confirmar, a API responde `422 STRIPE_ACCOUNT_NOT_READY` ("A conta Stripe do vendedor não está pronta"), o diálogo mostra o erro e o pedido continua Entregue | Regra | `111`, FA 13 (L10) |
| R22 | Se a Stripe recusa o reembolso ou a transferência, ou não responde, a API responde `502 PAYMENT_PROVIDER_ERROR`, o diálogo mostra o erro e o pedido continua como estava, para o admin tentar de novo | Regra | `111`, FA 14 (L16, L18) |

## Critérios de aceite

- **CA1** (R2–R5, R15, R16) — **Dado** os pedidos do seed em todos os status, um deles `PAID` há 3 dias sem etiqueta, **quando** o admin abre "Pedidos e pagamentos", **então** vê "Pedidos e pagamentos" no menu abaixo de Catálogo, os 4 totais, o período "Últimos 30 dias" e a lista dos criados nos últimos 30 dias, do mais recente para o mais antigo, 8 por página, com número `#PED-…`, data, carta, comprador, vendedor, valor e status, e o pedido atrasado tem o selo "Atrasado" e a linha "Sem etiqueta há 3 dias".
- **CA2** (R6) — **Dado** a lista aberta, **quando** o admin seleciona a aba "Entregue", **então** só aparecem pedidos `DELIVERED`; **quando** busca pelo nome de usuário de um vendedor, **então** só aparecem os pedidos dele; **quando** busca pelo nome do comprador em minúsculas, **então** aparecem os pedidos dele; **quando** busca pelo número de um pedido como "#PED-00010", "PED-00010" ou "10", **então** só ele aparece.
- **CA3** (R7, R18) — **Dado** o pedido `DELIVERED` de R$ 1.750,00 de carta e R$ 38,40 de frete (Correios SEDEX), **quando** o admin seleciona "Ver", **então** o detalhe mostra pago, enviado e entregue com as datas e "Prevista para DD/MM (7 dias após a entrega)", carta R$ 1.750,00, "Frete (Correios SEDEX)" R$ 38,40, total R$ 1.788,40, taxa R$ 87,50, líquido R$ 1.662,50, "Pagamento na Stripe" com o `ch_…` do pagamento, "Transferência" "Aguardando liberação", o serviço, o código e o link do rastreio, a linha "<categoria> • <álbum> • <condição>" e o bloco "Comprador e vendedor" com nome, @usuário e "conta Stripe pronta".
- **CA4** (R8, R9) — **Dado** esse pedido `DELIVERED` de R$ 1.788,40, **quando** o admin seleciona "Cancelar e reembolsar", escreve o motivo e confirma, **então** a Stripe (provider falso, nos testes) recebe um reembolso de R$ 1.788,40 da cobrança do pedido com a chave `refund-<orderId>`, o pedido fica `CANCELED` com `cancel_reason`, o pagamento fica `REFUNDED` com `refunded_at`, comprador e vendedor recebem o e-mail com o motivo, `audit_logs` registra `ORDER_REFUNDED` com o motivo e o `refundId`, e a tela mostra "Pedido #PED-… cancelado e reembolsado. O comprador e o vendedor foram avisados por e-mail."
- **CA5** (R10) — **Dado** o diálogo de cancelamento aberto, **quando** o admin confirma com o motivo vazio, **então** vê "O motivo é obrigatório."; **quando** confirma com "ab", **então** vê "O motivo precisa ter pelo menos 3 caracteres."; nada é reembolsado, e a API responde `400` a um motivo vazio, com 2 caracteres ou com 256 caracteres.
- **CA6** (R11) — **Dado** um pedido `DELIVERED` com a liberação automática falhada (`release_failed_at`), **quando** o admin seleciona "Liberar agora" e confirma, **então** a transferência de carta menos 5% é criada para a conta do vendedor, o pedido fica `COMPLETED` com `stripe_transfer_id` e `released_at`, o vendedor recebe o e-mail, `audit_logs` registra `ORDER_PAYMENT_RELEASED` e a tela mostra "Pagamento do pedido #PED-… liberado. O vendedor foi avisado por e-mail."
- **CA7** (R8, R11) — **Dado** um pedido `PAID`, **quando** o admin abre o detalhe, **então** vê "Cancelar e reembolsar" e não vê "Liberar agora"; **dado** um `DELIVERED`, vê os dois.
- **CA8** (R12) — **Dado** um pedido `COMPLETED` ou `CANCELED`, **quando** o admin abre o detalhe, **então** não vê nenhuma ação e vê "Pedido encerrado: não há ações disponíveis."; chamando a API direto, ela responde `422 ORDER_ALREADY_CLOSED`. **Dado** um `AWAITING_PAYMENT`, não vê ações nem o aviso, e a API responde `422 INVALID_ORDER_STATUS`.
- **CA9** (R13) — **Dado** a busca "PED-99999" sem pedido correspondente, **quando** o admin busca, **então** vê "Nenhum pedido encontrado", "Confira o número do pedido ou o nome de usuário, ou limpe os filtros." e "Limpar filtros", que volta à lista completa dos últimos 30 dias.
- **CA10** (R1) — **Dado** um visitante sem login, **quando** chama qualquer rota de pedidos do admin, **então** recebe `401`; **dado** um `CUSTOMER` ou `SELLER`, recebe `403`.
- **CA11** (R9, R22) — **Dado** a Stripe recusando o reembolso, **quando** o admin confirma o cancelamento, **então** vê o erro, a API responde `502 PAYMENT_PROVIDER_ERROR`, o pedido continua no status anterior, o estoque não muda e nada é registrado como cancelado.
- **CA12** (R4) — **Dado** a lista carregando, **quando** a tela abre, **então** mostra o carregamento; se a API falhar, mostra o erro com a opção de tentar de novo.
- **CA13** (R14) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é comparado lado a lado com o print do frame `1157-29979` (Pedidos e pagamentos), **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem, salvo as diferenças decididas em **Telas**; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA14** (R14) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é comparado lado a lado com o print do frame `1157-30793` (detalhe do pedido), **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem, salvo as diferenças decididas em **Telas**; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA15** (R14) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é comparado lado a lado com o print do frame `1157-31707` (cancelar e reembolsar), **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA16** (R14) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é comparado lado a lado com o print do frame `1157-32634` (motivo obrigatório), **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA17** (R14) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é comparado lado a lado com o print do frame `1157-33562` (liberar agora), **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA18** (R14) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é comparado lado a lado com o print do frame `1157-34488` (operação concluída), **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA19** (R14) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é comparado lado a lado com o print do frame `1157-35305` (nenhum pedido encontrado), **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA20** (R15) — **Dado** um pedido criado há 40 dias, **quando** a lista abre em "Últimos 30 dias", **então** ele não aparece; **quando** o admin escolhe "Últimos 90 dias" ou "Todos", **então** ele aparece e as quantidades das abas aumentam, e os 4 totais continuam iguais.
- **CA21** (R16) — **Dado** um pedido em cada status, **quando** a lista abre, **então** cada um mostra a sua linha de apoio ("Reserva até HH:MM", "Prazo até DD/MM", "Libera em DD/MM", "Liberado em DD/MM", "Reembolsado"), e o `DELIVERED` com `release_failed_at` mostra o selo "Repasse pendente" e "Falha na Stripe".
- **CA22** (R3, R17) — **Dado** um pedido `DELIVERED` com problema relatado, **quando** o admin abre a lista, **então** a linha tem o selo "Problema relatado", a aba "Problema relatado (1)" mostra só ele, o valor dele fica fora de "A liberar em 7 dias" e de "Repasses pendentes", e o detalhe mostra a descrição e a data do relato com "Liberar agora" e "Cancelar e reembolsar"; **quando** o admin resolve com uma das ações, **então** o pedido sai da aba e o detalhe continua mostrando o relato.
- **CA23** (R19) — **Dado** um pedido `SHIPPED` cuja etiqueta ainda pode ser cancelada, **quando** o admin cancela e reembolsa, **então** a etiqueta é cancelada no Melhor Envio (provider falso, nos testes), o anúncio ganha 1 unidade, e só então o reembolso e o `CANCELED` são gravados; **dado** um `SHIPPED` já postado, o reembolso sai e o estoque não muda; **dado** o Melhor Envio fora do ar, a API responde `502 SHIPPING_PROVIDER_ERROR`, nada é reembolsado e o pedido continua `SHIPPED`.
- **CA24** (R19) — **Dado** um pedido `PAID`, **quando** o admin cancela e reembolsa, **então** o anúncio ganha 1 unidade.
- **CA25** (R20) — **Dado** duas chamadas simultâneas de cancelamento do mesmo pedido, **quando** as duas chegam à API, **então** a Stripe recebe um reembolso só e a segunda responde `422 ORDER_ALREADY_CLOSED`; **dado** um cancelamento e um "Liberar agora" simultâneos, só um deles muda o pedido.
- **CA26** (R21) — **Dado** um pedido `DELIVERED` cujo vendedor não tem a conta Stripe pronta, **quando** o admin abre o detalhe, **então** vê "Liberar agora"; **quando** confirma, **então** a API responde `422 STRIPE_ACCOUNT_NOT_READY`, o diálogo mostra "A conta Stripe do vendedor não está pronta", nada é transferido e o pedido continua `DELIVERED`.
- **CA27** (R22) — **Dado** a Stripe recusando a transferência, **quando** o admin confirma "Liberar agora", **então** a API responde `502 PAYMENT_PROVIDER_ERROR`, o diálogo mostra o erro e o pedido continua `DELIVERED`, sem `audit_logs`.

## Dados

| Tabela | Colunas e enums usados | Observação |
|---|---|---|
| `orders` | `id`, `code`, `listing_id`, `buyer_id`, `seller_id`, `items_amount`, `shipping_amount`, `total_amount`, `shipping_method`, `status` (`order_status`), `shipping_label_id`, `tracking_code`, `tracking_url`, `platform_fee`, `stripe_transfer_id`, `cancel_reason`, `problem_description`, `problem_reported_at`, `release_failed_at`, `paid_at`, `shipped_at`, `delivered_at`, `released_at`, `created_at` | `cancel_reason` varchar(255); `CANCELED` no reembolso; `COMPLETED` no "Liberar agora"; `release_failed_at` chega com a CCD110 (ADR-081); nenhuma coluna nova nesta spec |
| `payments` | `order_id`, `value`, `status` (`payment_status`: `APPROVED` → `REFUNDED`), `gateway_reference`, `charge_id`, `refunded_at` | `gateway_reference` = sessão do Checkout; `charge_id` = cobrança, mostrada em "Pagamento na Stripe" e origem do reembolso (ADR-066, item 8; L5) |
| `listings` | `available_quantity` | + 1 no cancelamento de pedido Pago ou com a etiqueta cancelada (L9) |
| `users` | `name`, `username`, `email`, `stripe_account_status` | comprador e vendedor; e-mails do cancelamento; "conta Stripe pronta" (L6) |
| `cards` · `albums` · `categories` · `card_conditions` | `name`, `front_image_url`; `title`; `name`; `name` | carta da linha e "<categoria> • <álbum> • <condição>" (L6) |
| `audit_logs` | `admin_id`, `action`, `entity_type`, `entity_id`, `details` | uma linha por cancelamento (`ORDER_REFUNDED`) e por liberação (`ORDER_PAYMENT_RELEASED`), com `entity_type` `ORDER` (ADR-034); o IP não é gravado aqui (fica com a CCD102, L19) |

## Telas (Figma)

| Tela | Frame | Requisitos | Veredito |
|---|---|---|---|
| Administração - pedidos e pagamentos | [1157-29979](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1157-29979) | R2–R6, R15–R17 | ✅ Bate, com as diferenças decididas abaixo |
| Administração - pedidos e pagamentos - detalhe do pedido | [1157-30793](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1157-30793) | R7, R8, R11, R12, R17, R18 | ✅ Bate, com as diferenças decididas abaixo |
| Administração - pedidos e pagamentos - cancelar e reembolsar | [1157-31707](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1157-31707) | R8, R9 | ✅ Bate, com o número `#PED-` |
| Administração - pedidos e pagamentos - cancelar e reembolsar - motivo obrigatório | [1157-32634](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1157-32634) | R10 | ✅ Bate |
| Administração - pedidos e pagamentos - liberar agora | [1157-33562](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1157-33562) | R11, R21 | ✅ Bate |
| Administração - pedidos e pagamentos - operação concluída | [1157-34488](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1157-34488) | R9, R11 | ✅ Bate, com o número `#PED-` |
| Administração - pedidos e pagamentos - nenhum pedido encontrado | [1157-35305](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1157-35305) | R13 | ✅ Bate, com o exemplo "PED-99999" |

A lista e o detalhe foram conferidos de novo em 29/11/2026 pelo Playwright, no modo protótipo (textos em
`.playwright-mcp/ccd111/`).

- Lista: "BACKOFFICE • MARKETPLACE", "Pedidos e pagamentos", "Acompanhe o pagamento, o envio e o repasse de cada pedido e
  resolva as exceções.", totais "Em custódia" ("R$ 18.420,00", "23 pedidos"), "A liberar em 7 dias" ("R$ 6.180,00", "9
  pedidos entregues"), "Liberado no mês" ("R$ 41.250,00", "38 pedidos concluídos") e "Repasses pendentes" ("1", "Falha na
  transferência"); "Buscar por pedido, comprador ou vendedor", "Período: Últimos 30 dias ▾", abas "Todos (312)",
  "Aguardando pagamento (2)", "Pago (6)", "Enviado (8)", "Entregue (9)", "Concluído (271)" e "Cancelado (16)", "PEDIDOS"
  com "8 de 312 pedidos", colunas "Pedido" (número e data), "Carta", "Comprador e vendedor" ("@comprador" e "vendido por
  @vendedor"), "Valor" e "Status" (selo e linha de apoio: "Libera em 25/11", "Correios PAC", "Sem etiqueta há 3 dias",
  "Prazo até 18/11", "Falha na Stripe", "Liberado em 16/11", "Reembolsado", "Reserva até 10:42"), selos "Atrasado" e
  "Repasse pendente", "Ver", e a paginação "Mostrando 1 a 8 de 312 pedidos", "Anterior", "1", "2", "3", "Próximo". No menu,
  "Pedidos e pagamentos" fica entre "Catálogo" e "Comunidades".
- Detalhe (painel lateral): "PEDIDO", número e selo, "✕", carta com "<categoria> • <álbum> • <condição>" ("Pokémon TCG •
  Espada & Escudo • Near Mint"), "Linha do tempo" (Pago "14/11/2026 às 10:32 • cartão final 4242", "Etiqueta gerada e
  enviado" "15/11/2026 às 09:10 • Correios SEDEX", Entregue "18/11/2026 às 14:05 • confirmado pelo rastreio", "Liberação
  automática" "Prevista para 25/11/2026 (7 dias após a entrega)"), "Pagamento" (Carta, "Frete (<serviço>)", "Total pago
  pelo comprador", "Taxa CromoCard (5%)" com "− R$ …", "Líquido do vendedor", "Pagamento na Stripe", "Transferência"),
  "Envio" ("Serviço", "Código de rastreio", "Abrir rastreio no Melhor Envio ↗"), "Comprador e vendedor" (iniciais, nome,
  "Comprador • @usuário" e "Vendedor • @usuário • conta Stripe pronta"), "Cancelar e reembolsar", "Liberar agora" e
  "Cancelar e reembolsar fica disponível até a liberação. Depois de Concluído, o pedido não tem mais ações."
- Diálogos: "Cancelar e reembolsar o pedido #…?", "O comprador recebe de volta R$ … (carta e frete) no cartão usado na
  compra. O pedido fica Cancelado e nada é transferido ao vendedor. Essa ação não pode ser desfeita.", "Motivo
  (obrigatório)", "Descreva o motivo do cancelamento (o comprador e o vendedor recebem este texto por e-mail)", "Voltar",
  "Cancelar e reembolsar", "O motivo é obrigatório."; "Liberar o pagamento agora?", "R$ … vão para a conta Stripe de @…
  (R$ … da carta menos a taxa de 5%). O pedido fica Concluído e não pode mais ser cancelado.", "Use quando o comprador
  confirmou fora da plataforma ou quando o repasse automático falhou.", "Voltar", "Liberar agora".
- **Diferenças decididas** (a tela fica diferente do frame nestes pontos até o ajuste do Figma, feito pelo time pelo
  Playwright, com backup de versão):
  - número do pedido `#PED-10482` no lugar de `#CC-10482`, na lista, no detalhe, nos diálogos e no aviso (L3);
  - "Pagamento na Stripe" com um id `ch_…` (cobrança) no lugar de `pi_…` (L5);
  - o exemplo do vazio passa a ser "PED-99999" (L3).
- **Ajustes de Figma a fazer** (o frame não desenha; a tela segue o estilo dela até o ajuste):
  - problema relatado: o selo "Problema relatado" na linha, a aba "Problema relatado (n)" depois das abas de status e o
    bloco no detalhe com a descrição e a data do relato (L13);
  - o detalhe do pedido encerrado, sem botões, com "Pedido encerrado: não há ações disponíveis." (L7);
  - o sucesso do "Liberar agora", "Pagamento do pedido #PED-… liberado. O vendedor foi avisado por e-mail.", no componente
    do aviso de `1157-34488` (L8);
  - o erro da conta Stripe não pronta no diálogo "Liberar agora" (L10) e o erro da Stripe ou do Melhor Envio nos dois
    diálogos (R22);
  - o motivo com 1 ou 2 caracteres, "O motivo precisa ter pelo menos 3 caracteres." (L17).
- **O que falta no Figma** (implementar no estilo da tela): o carregamento e o erro da lista e do detalhe (CA12); o detalhe
  do pedido Aguardando pagamento, sem ações (L20).
- **Visto na conferência de 29/11/2026 e fora das decisões desta spec:** o "cartão final 4242" na linha "Pago" do detalhe.
  Vale a documentação: o DBML não guarda o final do cartão e o ADR-066 não deixa dado de cartão no CromoCard, como a CCD077
  decidiu para o mesmo texto (L3 de lá). A tela mostra só a data e a hora do pagamento, e o frame perde o "• cartão final
  4242" no ajuste do Figma.

## Fora do escopo

- Indicadores financeiros do Dashboard — CCD097 (custódia, liquidado e retido); a CCD110 alinha a regra com R3.
- Liberação automática, confirmação do comprador, "Relatar problema" e o serviço de liberação — CCD110 (aqui só o "Liberar
  agora", que chama o serviço dela).
- Gerar a etiqueta — CCD109; checkout e pagamento — CCD072.
- Exportar os pedidos em relatório — não está no caso de uso.
- Webhook do reembolso da Stripe: o reembolso vale pela resposta da API (L16).
- Devolução física da carta ao vendedor no pedido já postado: fica fora da plataforma (L13).
- Registro da resolução do problema relatado numa coluna própria: o relato fica como histórico (L13).
- IP do administrador no log de auditoria — CCD102 (L19).
- O final do cartão na linha "Pago" do detalhe (ADR-066; a CCD077 decidiu o mesmo na L3 de lá).

## Lacunas e decisões

| ID | Pergunta | Decisão | Onde foi registrada |
|---|---|---|---|
| L1 | Como calcular cada total? | "Em custódia" = total (carta e frete) dos `PAID`, `SHIPPED` e `DELIVERED` ainda não liberados; "A liberar em 7 dias" = líquido (carta menos 5%) dos `DELIVERED` com liberação nos próximos 7 dias, sem problema relatado; "Liberado no mês" = líquido dos `COMPLETED` pelo `released_at`, no mês corrente, no fuso de Brasília; "Repasses pendentes" = pedidos com `release_failed_at` preenchido. Mesma regra do Dashboard (CCD097), que a CCD110 alinha. Daniel, 29/11/2026; validada pelo PO (Felipe Consulim, 01/12/2026) na revisão de codaqui/cromocard-workspace#91 | `111`, FP 2; R3 |
| L2 | Filtro "Período" e contagem nas abas (só no Figma)? O período afeta os totais? | Sim: 7, 30, 90 dias ou "Todos", abrindo em 30, pelo `created_at`; filtra a lista e as contagens das abas, e os 4 totais não mudam. As abas têm contagem. Daniel, 29/11/2026; validada pelo PO (Felipe Consulim, 01/12/2026) na revisão de codaqui/cromocard-workspace#91 | `111`, FP 3–4; EA-111-01; R6, R15 |
| L3 | Formato do número do pedido ("#CC-10482" aqui, "#PED-…" no site) | `#PED-00001` do ADR-076 (`formatOrderCode`, `order-code.ts`); a busca aceita com ou sem "#PED-"; o CA9 passa a buscar "PED-99999"; o frame vai de `#CC-` para `#PED-`. Daniel, 29/11/2026 (precedente da CCD109, L6); validada pelo PO (Felipe Consulim, 01/12/2026) na revisão de codaqui/cromocard-workspace#91 | ADR-076; `111`, FP 2–3; R4, R6, CA9; Telas |
| L4 | Selo "Repasse pendente" e linhas de apoio do status (só no Figma)? | Sim: o selo e as linhas "Libera em DD/MM", "Sem etiqueta há N dias", "Prazo até …", "Falha na Stripe", "Liberado em …", "Reembolsado" e "Reserva até HH:MM"; "Falha na Stripe" vem do `release_failed_at` da CCD110. Daniel, 29/11/2026; validada pelo PO (Felipe Consulim, 01/12/2026) na revisão de codaqui/cromocard-workspace#91 | `111`, FP 2; EA-111-02; R5, R16 |
| L5 | Qual id em "Pagamento na Stripe"? | O `payments.charge_id` (`ch_…`), sem coluna nova; o seed passa a preencher o `charge_id`, e o Figma vai de `pi_…` para `ch_…`. Daniel, 29/11/2026; validada pelo PO (Felipe Consulim, 01/12/2026) na revisão de codaqui/cromocard-workspace#91 | R7; Dados; Telas |
| L6 | Bloco "Comprador e vendedor" e linha "<categoria> • <álbum> • <condição>" (só no Figma)? | Sim: nome e @usuário (ou só o nome, para quem não tem nome de usuário, como na CCD077) e, do vendedor, "conta Stripe pronta" (`stripe_account_status = READY`); mais a linha da carta. Daniel, 29/11/2026; validada pelo PO (Felipe Consulim, 01/12/2026) na revisão de codaqui/cromocard-workspace#91 | `111`, FP 6; EA-111-03; R18 |
| L7 | Texto do aviso de pedido encerrado (sem frame) | "Pedido encerrado: não há ações disponíveis." no lugar dos botões, no Concluído ou Cancelado. Daniel, 29/11/2026; validada pelo PO (Felipe Consulim, 01/12/2026) na revisão de codaqui/cromocard-workspace#91 | `111`, FA 9; R12; Telas |
| L8 | Texto do sucesso de "Liberar agora" (sem frame) | "Pagamento do pedido #PED-… liberado. O vendedor foi avisado por e-mail.", no componente do aviso do frame `1157-34488`. Daniel, 29/11/2026; validada pelo PO (Felipe Consulim, 01/12/2026) na revisão de codaqui/cromocard-workspace#91 | `111`, FA 8; R11; Telas |
| L9 | No cancelamento de um pedido Enviado, a etiqueta é cancelada? A carta volta ao estoque? | Pergunta ao Melhor Envio se a etiqueta ainda pode ser cancelada (endpoint de "cancellable", depois o de cancelamento): se pode, cancela e devolve a unidade ao estoque (o `ListingPurchaseService.release` já devolve); se já foi postada, só reembolsa, sem devolver o estoque; Melhor Envio fora do ar não muda nada (`502`, o admin tenta de novo). Cancelar um Pago devolve a unidade. O `ShippingLabelProvider` ganha os métodos novos (Melhor Envio, falso e doubles), sem coluna nova; dentro da trava, a ordem é etiqueta, reembolso e gravação. Daniel, 29/11/2026; validada pelo PO (Felipe Consulim, 01/12/2026) na revisão de codaqui/cromocard-workspace#91 | `111`, FA 4, 12 e 14; R19, R20 |
| L10 | "Liberar agora" sem a conta do vendedor pronta | O botão aparece; ao confirmar, `422 STRIPE_ACCOUNT_NOT_READY` ("A conta Stripe do vendedor não está pronta") e o diálogo mostra o erro. Daniel, 29/11/2026; validada pelo PO (Felipe Consulim, 01/12/2026) na revisão de codaqui/cromocard-workspace#91 | `111`, FA 13; R21 |
| L11 | A busca é por nome de usuário, nome ou e-mail? | Pelo número (com ou sem "#PED-"), pelo nome de usuário e pelo nome do comprador e do vendedor, sem diferenciar maiúsculas. Daniel, 29/11/2026; validada pelo PO (Felipe Consulim, 01/12/2026) na revisão de codaqui/cromocard-workspace#91 | `111`, FP 3; R6 |
| L12 | Quantos pedidos por página? | 8, como no frame. Daniel, 29/11/2026; validada pelo PO (Felipe Consulim, 01/12/2026) na revisão de codaqui/cromocard-workspace#91 | `111`, FP 2; R4 |
| L13 | Problema relatado no admin (CCD110 FA 4–7) e o reembolso depois do envio | Selo "Problema relatado" na linha; aba "Problema relatado (n)" depois das de status, cruzando Enviado e Entregue; bloco no detalhe com a descrição e a data; esses pedidos ficam fora de "A liberar em 7 dias" e de "Repasses pendentes"; o Figma é ajustado depois. O admin resolve só com as ações que existem ("Liberar agora" a favor do vendedor, "Cancelar e reembolsar" a favor do comprador), e o relato fica como histórico, sem coluna nova. O reembolso é do total (carta e frete) em pedido Pago, Enviado ou Entregue; a plataforma absorve a etiqueta, e a devolução da carta fica fora da plataforma. Daniel, 29/11/2026; validada pelo PO (Felipe Consulim, 01/12/2026) na revisão de codaqui/cromocard-workspace#91 | `111`, FP 2, 3 e 6, FA 4, 12 e 15; R3, R9, R17, R19; Telas |
| L14 | Quem faz o repasse do "Liberar agora"? | A CCD110 constrói o `createTransfer` e o `PaymentReleaseService.release(orderId)` (taxa de 5%, transferência, `COMPLETED`, e-mail ao vendedor, trava, `release_failed_at`, checagem da conta) e expõe `isReleasePending`. A CCD111 sai empilhada sobre a branch da CCD110 (`feature/922-confirmar-entrega-e-liberar-pagamento` nos dois apps), e o "Liberar agora" só chama o serviço. Daniel, 29/11/2026; validada pelo PO (Felipe Consulim, 01/12/2026) na revisão de codaqui/cromocard-workspace#91 | R11; plano.md (Dependências) |
| L15 | Concorrência no cancelamento e na liberação | `SELECT … FOR UPDATE` na linha do pedido, como no ADR-080, no cancelamento e em toda liberação. A Stripe é chamada dentro da trava, com chave de idempotência (`refund-<orderId>`) e tempo-limite (`runInTransaction(work, { timeout })` com 3 × `STRIPE_TIMEOUT_MS`), no padrão do `lockForLabel` de `sales/shipping-labels.repository.ts`. Daniel, 29/11/2026; validada pelo PO (Felipe Consulim, 01/12/2026) na revisão de codaqui/cromocard-workspace#91 | ADR-080 (padrão); R20; plano.md |
| L16 | Como confirmar o reembolso? | Pela resposta da API da Stripe (`succeeded` ou `pending`); grava `CANCELED`, o pagamento `REFUNDED`, o `refunded_at` e o `cancel_reason`, e o `refundId` vai no `details` do `audit_logs`. Sem webhook. O `StripeClient` passa a incluir `'refunds'`, e o provider falso simula a recusa. Daniel, 29/11/2026; validada pelo PO (Felipe Consulim, 01/12/2026) na revisão de codaqui/cromocard-workspace#91 | R9, R22; plano.md |
| L17 | Tamanho e mensagens do motivo | De 3 a 255 caracteres (`reasonSchema.max(255)`, como o `warningReasonBodySchema`). Vazio: "O motivo é obrigatório."; com 1 ou 2 caracteres: "O motivo precisa ter pelo menos 3 caracteres.". Daniel, 29/11/2026; validada pelo PO (Felipe Consulim, 01/12/2026) na revisão de codaqui/cromocard-workspace#91 | `111`, FA 2 e 5–6; R8, R10 |
| L18 | Códigos de erro | Reaproveitar `404 ORDER_NOT_FOUND`, `422 INVALID_ORDER_STATUS` e `502 PAYMENT_PROVIDER_ERROR` (e o `502 SHIPPING_PROVIDER_ERROR` do Melhor Envio); criar só `422 ORDER_ALREADY_CLOSED` e `422 STRIPE_ACCOUNT_NOT_READY`, ou reaproveitar este da CCD110, se ela o criar. Daniel, 29/11/2026; validada pelo PO (Felipe Consulim, 01/12/2026) na revisão de codaqui/cromocard-workspace#91 | R12, R19, R21, R22; plano.md |
| L19 | O log de auditoria grava o IP? | Não: o IP fica com a CCD102; o `ip_address` sai dos Dados desta spec. Daniel, 29/11/2026; validada pelo PO (Felipe Consulim, 01/12/2026) na revisão de codaqui/cromocard-workspace#91 | Dados; Fora do escopo |
| L20 | O que o detalhe do pedido "Aguardando pagamento" mostra? | Sem ações nem aviso, como na CCD077 (L7 de lá): a linha "Reserva até HH:MM" explica. Daniel, 29/11/2026; validada pelo PO (Felipe Consulim, 01/12/2026) na revisão de codaqui/cromocard-workspace#91 | `111`, FA 9; R12 |
| L21 | De onde vem o "N dias após a entrega" do detalhe? | Da API (`PAYMENT_RELEASE_DAYS`), como na CCD109 (L7 de lá). Daniel, 29/11/2026; validada pelo PO (Felipe Consulim, 01/12/2026) na revisão de codaqui/cromocard-workspace#91 | R7 |
| L22 | Onze pontos que as decisões não cobriam, levantados no plano: componente do período, serviço na linha do Enviado, final do cartão, contagem com a busca, "A liberar em 7 dias" com vencidos e falhados, textos sem frame, ponto final do motivo curto, tempo-limite do cancelamento, `PAYMENT_CHARGE_MISSING`, segunda chamada simultânea e seed do CA3 | Como o plano propõe: seletor de período (7, 30, 90 dias, Todos) como no frame e na CCD109; o Enviado mostra o serviço; não mostra o final do cartão (ADR-066, CCD077 L3); a contagem das abas respeita o período e a busca; "A liberar em 7 dias" inclui o Entregue vencido e o com repasse falhado; os textos sem frame são os do plano; "O motivo precisa ter pelo menos 3 caracteres." com ponto; o tempo-limite do cancelamento é a soma dos tempos da Stripe e do Melhor Envio; sem cobrança, `422 PAYMENT_CHARGE_MISSING`; a segunda chamada simultânea recebe `422 ORDER_ALREADY_CLOSED` (ADR-081 alinhado); o seed ganha um pedido de R$ 1.750,00 + R$ 38,40 com vendedor `READY`. Daniel, 29/11/2026; validada pelo PO (Felipe Consulim, 01/12/2026) na revisão de codaqui/cromocard-workspace#91 | `plano.md`, "Pontos decididos depois do plano"; ADR-081 |
