# CCD072 — Comprar

- **Status:** Em implementação
- **Fase:** MVP (fatia mínima do marketplace, ADR-027)
- **User story:** #1352 `CCD072 - Comprar` (criada em 22/11/2026)
- **Caso de uso:** [72-comprar.md](../../docs/Casos-De-Uso/72-comprar.md) · decisões: ADR-066 (Stripe), ADR-067 (Melhor Envio)
- **Atores:** Cliente (vendedores também compram, como clientes) · **Pré-condições:** autenticado, com a conta ativa; anúncio ativo, com quantidade disponível e que não é do próprio cliente
- **Data:** 2026-11-21 · **Autor:** Daniel Andrade
- **Aprovação:** Daniel Andrade, 28/11/2026, com as decisões L1–L21; validada pelo PO (Felipe Consulim, 30/11/2026), com os ADR-076 e ADR-077, na revisão de codaqui/cromocard-workspace#77

## Objetivo

> Como Cliente preciso comprar uma carta para adquirir o item disponibilizado no marketplace.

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
| R1 | Comprar exige login com a conta ativa (`users.status = ACTIVE`): `401` sem token, `403` com a conta suspensa ou bloqueada. `CUSTOMER` e `SELLER` compram | Permissão | `72`, Pré-condições; ADR-005; ADR-011 |
| R2 | Só compra anúncio `ACTIVE`, com `available_quantity > 0` e de outro usuário. Anúncio inexistente, excluído (`deleted_at`) ou de vendedor `SUSPENDED`, `BLOCKED` ou excluído responde `404 LISTING_NOT_FOUND`, como se não existisse; `PAUSED`, `CLOSED` ou com `available_quantity = 0`, `422 LISTING_UNAVAILABLE`; do próprio comprador, `422 OWN_LISTING` | Regra | `72`, Pré-condições e FA 13; `30`, FP 2; ADR-011; ADR-015, item 8 (L20) |
| R3 | "Comprar" no detalhe do anúncio (`/anuncios/:id`) abre o checkout (`/anuncios/:id/checkout`) | Ação | `72`, FP 1 |
| R4 | O checkout mostra a carta, a condição, o vendedor, o endereço de entrega e as opções de frete, e um resumo com o valor da carta, o frete e o total | Tela | `72`, FP 2 |
| R5 | Cada pedido tem uma unidade de um anúncio (`orders.quantity = 1`) | Regra | `72`, FP 2 |
| R6 | O cliente escolhe um dos endereços dele (`addresses`), com o principal (`is_primary`) já escolhido ao abrir, ou cadastra um novo num modal do próprio checkout; o endereço novo já vem escolhido | Campo | `72`, FP 3 (L7, L8) |
| R7 | O bloco "2. CPF do comprador" só aparece quando o cadastro não tem CPF (`users.cpf` nulo); com CPF, o bloco some e o frete vira "2. Frete". O CPF informado tem os dígitos verificadores conferidos (`400`, "CPF inválido."), não pode ser de outra conta (`409 CPF_TAKEN`, "Este CPF já está em uso em outra conta."), fica gravado em `users.cpf` na transação do pedido e nunca vai para os logs | Campo | `72`, FP 3 e FA 11; ADR-067, item 4 e Consequências; spec CCD098, R6, R7 e R14; ADR-019 (L9) |
| R8 | O frete é cotado no Melhor Envio com o CEP do endereço principal do vendedor (`addresses.is_primary`), o CEP de entrega e o pacote padrão de uma carta (envelope de 16 × 11 × 2 cm, 100 g, valor declarado igual ao preço da carta); as opções são de Correios e Jadlog, cada uma com preço e prazo | Regra | `72`, FP 4; ADR-067, itens 1 e 3 (L10, L12) |
| R9 | O cliente escolhe o frete e seleciona "Ir para o pagamento" | Ação | `72`, FP 5 |
| R10 | Ao ir para o pagamento, o sistema cota o frete de novo (o valor nunca vem da tela), confere a disponibilidade e cria o pedido `AWAITING_PAYMENT` com `code` sequencial, `buyer_id`, `seller_id`, `listing_id`, `shipping_address_id`, `items_amount` (preço da carta), `shipping_amount`, `total_amount` (carta + frete, em reais), `shipping_method` (nome mostrado ao cliente, ex. "Correios SEDEX") e `shipping_service` (id do serviço no Melhor Envio). A reserva de 30 minutos baixa uma unidade de `available_quantity` num update condicional; zero linhas afetadas = R17 | Regra | `72`, FP 6; DBML `orders`; ADR-067, item 6; ADR-076; ADR-077 (L1, L2, L3) |
| R11 | O pagamento é só com cartão, no Stripe Checkout hospedado: o backend cria a sessão (`mode: payment`, moeda `brl`, uma linha com a carta e outra com o frete, `expires_at` de 30 minutos), grava `payments` (`method = CREDIT_CARD`, `status = PENDING`, `value` = total, `gateway_reference` = id da sessão) e leva o cliente à URL da sessão | Regra | `72`, FP 6–7; ADR-066, itens 1, 2 e 8 |
| R12 | Com o evento `checkout.session.completed`, o pedido fica `PAID` (`paid_at`), o pagamento fica `APPROVED` (`charge_id` = id da cobrança, `paid_at`), o valor fica retido no saldo da plataforma e o vendedor recebe um e-mail (R29). Não há notificação no site | Regra | `72`, FP 8; ADR-066, itens 3, 6 e 8 (L11) |
| R13 | Todo webhook da Stripe tem a assinatura conferida com o segredo do webhook (`400 INVALID_SIGNATURE`) e é processado uma vez só: cada evento de pedido é uma transição condicionada ao status `AWAITING_PAYMENT`, e o evento repetido não muda nada e responde `200`; o id do evento vai para o log | Regra | ADR-066, item 6; ADR-077 (L18) |
| R14 | Depois do pagamento, o cliente vê "Pagamento confirmado", com "Pedido #PED-<code com 5 dígitos> • <carta> • <total>", o prazo de 2 dias para o vendedor enviar, "Ver pedido" e "Continuar comprando", que leva ao Marketplace | Tela | `72`, FP 9; ADR-076 (L1, L5) |
| R15 | O visitante que seleciona "Comprar" vê o "Entre para continuar" da CCD030 (`LoginRequiredDialog`); depois do login, volta para o anúncio | Permissão | `72`, FA 1–2; spec CCD030, L11 e L19 (L13) |
| R16 | Anúncio esgotado ou pausado mostra "Indisponível" no lugar de "Comprar" e os outros anúncios da carta; no anúncio do próprio cliente, "Comprar" não aparece | Estado | `72`, FA 3 |
| R17 | Se a carta esgota antes do pagamento (passo 6), o sistema informa que ela não está mais disponível, não cria o pedido e volta ao anúncio | Mensagem | `72`, FA 4; ADR-011 (`422`) |
| R18 | Sem frete para o CEP de entrega, o checkout informa e pede outro endereço, e o cliente não segue para o pagamento | Mensagem | `72`, FA 5 |
| R19 | Se o cliente cancela na página da Stripe ou não paga em 30 minutos, o pedido fica `CANCELED` com `cancel_reason` "pagamento não concluído", o pagamento fica `REJECTED` e a carta volta ao estoque (evento `checkout.session.expired`). Quando o cliente volta da página da Stripe pelo `cancel_url`, a API expira a sessão na hora e o pedido é cancelado sem esperar os 30 minutos | Regra | `72`, FA 6–7; ADR-066, item 6; ADR-077 (L4, L14) |
| R20 | O cliente vê "Pagamento não concluído", com "Tentar de novo" (abre o checkout do mesmo anúncio, que cria outro pedido; se esgotou, vale o R17) e "Voltar ao anúncio"; o pedido cancelado continua em Meus pedidos | Tela | `72`, FA 7 (L6) |
| R21 | Cartão recusado é tratado na própria página da Stripe, que permite usar outro cartão; o pedido continua `AWAITING_PAYMENT` | Regra | `72`, FA 8 |
| R22 | A Stripe fica atrás do `PaymentProvider` e o Melhor Envio atrás do `ShippingProvider`, cada um com uma implementação falsa para os testes e o PC de cada pessoa | Regra | ADR-066, item 9; ADR-067, item 1; ADR-009 |
| R23 | Cada tela desta user story fica igual ao seu frame do Figma (seção **Telas (Figma)**): layout, medidas, espaçamentos, cores, tipografia, ícones, imagens, textos e estados | Fidelidade | Figma (frames da seção Telas); ADR-060, itens 1 e 5; `CLAUDE.md`, Figma |
| R24 | Se a cotação do frete falhar (Melhor Envio fora do ar ou com erro), a API responde `502 SHIPPING_PROVIDER_ERROR` e o checkout mostra "Não foi possível calcular o frete agora. Tente novamente em instantes.", diferente do aviso de "sem frete" (R18), e o cliente não segue para o pagamento | Mensagem | `72`, FA 9 (L12) |
| R25 | O detalhe do anúncio (`/anuncios/:id`) existe nesta story como no frame `1112-5772`: foto, etiquetas, nome, número e coleção, preço, condição, disponível, "Comprar" ou "Indisponível" com o aviso, vendedor com a cidade, dados da carta (número, coleção, categoria, raridade, idioma) e "Outros anúncios desta carta (N)" com o filtro da CCD030 (só com estoque e de vendedor ativo, menor preço primeiro) | Tela | `72`, FP 1 e FA 3; `30`, FP 2; spec CCD030, L12 (L16, L19) |
| R26 | A API lista (`GET /me/addresses`) e cadastra (`POST /me/addresses`) os endereços do cliente, com os campos obrigatórios do DBML (rótulo, CEP com 8 dígitos, rua, número, bairro, cidade, UF) e o complemento opcional; o primeiro endereço vira o principal | Regra | `72`, FP 3; DBML `addresses`; spec CCD048, R12 (L17) |
| R27 | Na volta da Stripe com o pedido ainda `AWAITING_PAYMENT`, a tela mostra "Confirmando o pagamento…" e consulta o pedido a cada 2 s por até 30 s; sem confirmação, informa que ela pode levar alguns minutos e mostra "Ver pedido" | Estado | `72`, FA 10 (L5) |
| R28 | Vendedor sem endereço principal: a cotação responde `422 SELLER_WITHOUT_ADDRESS`, o bloco do frete mostra "Este vendedor ainda não pode enviar cartas. Escolha outro anúncio desta carta." e "Ir para o pagamento" fica desabilitado | Mensagem | `72`, FA 12 (L10) |
| R29 | O e-mail ao vendedor tem o assunto "Você vendeu <carta> — envie até <DD/MM>" e traz o número do pedido, a carta, o valor da carta, o prazo de 2 dias a partir de `paid_at` e o link do pedido; sai pelo `MailProvider` (falso nos testes) | Regra | `72`, FP 8; ADR-009; ADR-059 (L11) |
| R30 | "Favoritar" (CCD056), "Entrar em contato" (CCD073) e "⚑ Denunciar anúncio" aparecem no detalhe como no frame e levam a uma tela "Em construção" das stories delas; "Entrar em contato" passa a usar o botão da CCD073 quando ela entrar | Tela | Figma `1112-5772` (L19) |

## Critérios de aceite

- **CA1** (R3–R9) — **Dado** o cliente logado no detalhe de um anúncio ativo de outro usuário, **quando** seleciona "Comprar", **então** vê o checkout com a carta, a condição, o vendedor, os endereços dele e as opções de frete de Correios e Jadlog com preço e prazo; **quando** escolhe um frete, **então** o resumo mostra carta, frete e total (carta + frete).
- **CA2** (R10, R11) — **Dado** o checkout preenchido, **quando** o cliente seleciona "Ir para o pagamento", **então** um pedido `AWAITING_PAYMENT` com `quantity = 1` e os valores do resumo é gravado, um `payments` `PENDING` com `method = CREDIT_CARD` e o id da sessão é gravado, a carta fica reservada e o navegador vai para a página da Stripe.
- **CA3** (R12, R14) — **Dado** o pedido `AWAITING_PAYMENT`, **quando** chega o `checkout.session.completed`, **então** o pedido fica `PAID` com `paid_at`, o pagamento fica `APPROVED` com `charge_id`, o vendedor recebe o e-mail e o cliente vê "Pagamento confirmado" com o número do pedido e o prazo de 2 dias.
- **CA4** (R13) — **Dado** um evento já processado, **quando** a Stripe o envia de novo, **então** nada muda e a resposta é `200`; **dado** um evento com assinatura inválida, **então** a API responde `400` e nada muda.
- **CA5** (R7) — **Dado** um cliente sem CPF, **quando** tenta ir para o pagamento sem informar, **então** o campo mostra erro e nada é gravado; **quando** informa e paga, **então** o CPF fica em `users.cpf`; **dado** um cliente com CPF, **então** o checkout não pede o CPF.
- **CA6** (R15) — **Dado** um visitante no detalhe do anúncio, **quando** seleciona "Comprar", **então** vê "Entre para continuar"; **quando** entra, **então** volta para o mesmo anúncio.
- **CA7** (R16) — **Dado** um anúncio `PAUSED` ou com `available_quantity = 0`, **quando** o detalhe abre, **então** mostra "Indisponível" no lugar de "Comprar" e os outros anúncios da carta; **dado** o anúncio do próprio cliente, **então** "Comprar" não aparece.
- **CA8** (R2) — **Dado** o próprio anúncio, um anúncio pausado ou esgotado, **quando** o cliente chama a API do checkout, **então** recebe `422` (`OWN_LISTING` ou `LISTING_UNAVAILABLE`) e nenhum pedido é criado; **dado** um anúncio excluído ou de vendedor suspenso, **então** recebe `404 LISTING_NOT_FOUND`.
- **CA9** (R17) — **Dado** o checkout aberto e a última unidade comprada por outra pessoa, **quando** o cliente seleciona "Ir para o pagamento", **então** vê que a carta não está mais disponível, volta ao anúncio e nenhum pedido é criado.
- **CA10** (R18) — **Dado** um endereço com CEP sem frete, **quando** o cliente o escolhe, **então** vê "Não há frete disponível para o CEP …" e "Escolha outro endereço ou cadastre um novo para ver as opções de frete.", o frete do resumo fica "—" e "Ir para o pagamento" não segue.
- **CA11** (R19, R20) — **Dado** um pedido `AWAITING_PAYMENT`, **quando** a sessão expira em 30 minutos ou o cliente cancela na Stripe, **então** o pedido fica `CANCELED` com `cancel_reason` "pagamento não concluído", a quantidade do anúncio volta, o cliente vê "Pagamento não concluído" com "Tentar de novo" e o pedido aparece em Meus pedidos como Cancelado.
- **CA12** (R21) — **Dado** a página da Stripe aberta, **quando** o cartão é recusado, **então** a Stripe mostra o erro e o pedido continua `AWAITING_PAYMENT`.
- **CA13** (R1) — **Dado** uma chamada sem token, **quando** pede o checkout, **então** recebe `401`; **dado** um cliente com `status = SUSPENDED`, **então** recebe `403`; **dado** um `SELLER` comprando o anúncio de outro, **então** compra normalmente.
- **CA14** (R22) — **Dado** os testes e o ambiente local, **quando** rodam o fluxo inteiro, **então** usam os providers falsos de pagamento e de frete, sem chamar a Stripe nem o Melhor Envio.
- **CA15** (R4, R8) — **Dado** o checkout abrindo, **quando** a cotação ainda não respondeu, **então** o bloco "3. Frete" mostra o carregamento e "Ir para o pagamento" não segue.
- **CA16** (R23) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é comparado lado a lado com o print do frame `1112-5772`, **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA17** (R23) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é comparado lado a lado com o print do frame `1112-6152`, **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA18** (R23) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é comparado lado a lado com o print do frame `1112-5461`, **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA19** (R23) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é comparado lado a lado com o print do frame `1112-7309`, **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA20** (R23) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é comparado lado a lado com o print do frame `1112-7631`, **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA21** (R23) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é comparado lado a lado com o print do frame `1112-7935`, **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA22** (R23) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é comparado lado a lado com o print do frame `1112-8190`, **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA23** (R24) — **Dado** o Melhor Envio fora do ar, **quando** o cliente escolhe o endereço no checkout, **então** a API responde `502 SHIPPING_PROVIDER_ERROR` e a tela mostra "Não foi possível calcular o frete agora. Tente novamente em instantes.", sem o aviso de "sem frete" e com "Ir para o pagamento" desabilitado.
- **CA24** (R27) — **Dado** o cliente de volta da Stripe com o pedido ainda `AWAITING_PAYMENT`, **quando** a tela abre, **então** mostra "Confirmando o pagamento…"; **quando** o pedido fica `PAID`, **então** mostra "Pagamento confirmado"; **quando** passam 30 s sem confirmação, **então** informa que a confirmação pode levar alguns minutos e mostra "Ver pedido".
- **CA25** (R6, R26) — **Dado** o cliente no checkout, **quando** cadastra um endereço novo no modal, **então** ele aparece na lista já escolhido e o frete é cotado para ele; **dado** um campo obrigatório vazio ou o CEP inválido, **então** o campo mostra o erro e nada é gravado.
- **CA26** (R28) — **Dado** um vendedor sem endereço principal, **quando** o cliente abre o checkout, **então** o bloco do frete mostra "Este vendedor ainda não pode enviar cartas. Escolha outro anúncio desta carta." e "Ir para o pagamento" fica desabilitado.
- **CA27** (R7) — **Dado** um cliente sem CPF, **quando** informa um CPF com dígitos verificadores errados, **então** vê "CPF inválido." e nada é gravado; **quando** informa o CPF de outra conta, **então** recebe `409 CPF_TAKEN`, vê "Este CPF já está em uso em outra conta." e nenhum pedido é criado.
- **CA28** (R29) — **Dado** o `checkout.session.completed` de um pedido, **quando** é processado, **então** o vendedor recebe um único e-mail com o assunto "Você vendeu <carta> — envie até <DD/MM>", o número do pedido e o valor.
- **CA29** (R25, R30) — **Dado** o detalhe de um anúncio ativo, **quando** abre, **então** mostra os blocos do frame `1112-5772` e os outros anúncios só com estoque e de vendedor ativo; **quando** o cliente seleciona "Favoritar", "Entrar em contato" ou "Denunciar anúncio", **então** vê a tela "Em construção" da story correspondente.

## Dados

| Tabela | Colunas e enums usados | Observação |
|---|---|---|
| `orders` | `code`, `listing_id`, `buyer_id`, `seller_id`, `shipping_address_id`, `quantity`, `items_amount`, `shipping_amount`, `total_amount`, `shipping_method`, `shipping_service`, `status` (`order_status`: `AWAITING_PAYMENT`, `PAID`, `CANCELED`), `cancel_reason`, `paid_at`, `created_at` | `shipping_address_id`, `items_amount`, `total_amount` e `shipping_method` obrigatórios; `quantity` default 1; `shipping_amount` default 0; `status` default `AWAITING_PAYMENT`; sem `deleted_at` em uso (histórico, ADR-015, item 4); `code` é coluna nova, sequencial e única (ADR-076, migration desta story); sem coluna de reserva (ADR-077) |
| `payments` | `order_id`, `method` (`payment_method`: `CREDIT_CARD`), `value`, `status` (`payment_status`: `PENDING`, `APPROVED`, `REJECTED`), `gateway_reference`, `charge_id`, `paid_at` | `order_id` único (1:1 com o pedido); `status` default `PENDING`; `REJECTED` no cancelamento por pagamento não concluído (L14) |
| `listings` | `id`, `seller_id`, `card_id`, `condition_id`, `price`, `available_quantity`, `status` (`listing_status`: `ACTIVE`, `PAUSED`, `CLOSED`), `deleted_at` | disponibilidade e reserva (R2, R10, L2) |
| `addresses` | `id`, `user_id`, `label`, `zip_code`, `street`, `number`, `complement`, `neighborhood`, `city`, `state`, `is_primary`, `deleted_at` | endereço de entrega do comprador e CEP de origem do vendedor (`is_primary`); lido e gravado pelo `/me/addresses` (R26) |
| `users` | `status` (`user_status`), `cpf`, `username`, `deleted_at` | `cpf` varchar(14), único (L9); `status` e `deleted_at` do vendedor escondem o anúncio (R2) |
| `cards`, `card_conditions` | `name`, `number`, `album_id`, `front_image_url`; `name` | resumo do checkout |

## Telas (Figma)

| Tela | Frame | Requisitos | Veredito |
|---|---|---|---|
| Público — Detalhe do anúncio | [1112-5772](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1112-5772) | R3, R25, R30 | ✅ Bate; o detalhe é criado nesta story (L16) e as ações de outras stories vão para "Em construção" (L19) |
| Público — Detalhe do anúncio — indisponível | [1112-6152](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1112-6152) | R16 | ✅ Bate |
| Público — Entre para continuar | [1112-5461](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1112-5461) | R15 | ✅ Mesmo modal da CCD030, aberto sobre o anúncio (L13) |
| Compras — Checkout | [1112-7309](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1112-7309) | R4–R9, R26 | ✅ Bate; nenhum frete vem marcado (L8), o print de comparação é tirado depois de escolher o SEDEX; o bloco do CPF some com CPF no cadastro (L9) |
| Compras — Checkout — sem frete | [1112-7631](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1112-7631) | R18 | ✅ Bate |
| Compras — Pagamento confirmado | [1112-7935](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1112-7935) | R14, R27 | ✅ Bate; o número segue o ADR-076 (`#PED-00001` no seed) |
| Compras — Pagamento não concluído | [1112-8190](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1112-8190) | R19, R20 | ✅ Bate, com "Voltar ao anúncio" (L6) |

- Detalhe do anúncio: "Comprar", "Pagamento retido pela CromoCard até você receber a carta. O frete (Correios ou Jadlog) é calculado no checkout."; indisponível: "Indisponível", "Este anúncio está esgotado ou pausado pelo vendedor. Veja os outros anúncios desta carta abaixo.", "Outros anúncios desta carta (3)", "Compare com os outros vendedores".
- Checkout: "COMPRA", "Checkout", "Confira o endereço e escolha o frete. O pagamento é feito na página segura da Stripe.", "1. Endereço de entrega", "+ Cadastrar novo endereço", "2. CPF do comprador", "O CPF vai na declaração de conteúdo do envio. Pedimos uma vez só.", "000.000.000-00", "3. Frete", "Entrega em até N dias úteis", "Resumo", "Carta", "Frete", "Total", "Ir para o pagamento", "Você paga com cartão na página segura da Stripe. A carta fica reservada por 30 minutos. O valor fica retido pela CromoCard até a entrega."
- Sem frete: "Não há frete disponível para o CEP 69900-000.", "Escolha outro endereço ou cadastre um novo para ver as opções de frete.", frete "—", "Ir para o pagamento" desabilitado e "Escolha um endereço com frete disponível para continuar."
- Pagamento confirmado: "Pagamento confirmado", "Pedido #PED-88213 • Lionel Messi • R$ 1.788,40", "O vendedor tem até 2 dias para enviar a carta. Você recebe o código de rastreio por e-mail e acompanha tudo em Meus pedidos.", "Ver pedido", "Continuar comprando".
- Pagamento não concluído: "Pagamento não concluído", "Pedido #PED-88213 cancelado: pagamento não concluído", "O pagamento foi cancelado ou os 30 minutos de reserva acabaram. A carta voltou a ficar disponível e nada foi cobrado.", "Tentar de novo", "Voltar ao anúncio".
- **Diferenças com o Figma** (decididas): com CPF no cadastro, o bloco "2. CPF do comprador" some e o frete vira "2. Frete" (L9); nenhum frete vem marcado ao abrir (L8); o número do pedido do seed é `#PED-00001`, não `#PED-88213` (L1).
- **Só no Figma** (decididos: entram): "Voltar ao anúncio" em "Pagamento não concluído" (L6); "Continuar comprando" em "Pagamento confirmado", que leva ao Marketplace (L5).
- **O que falta no Figma** (implementar mesmo assim, no estilo da tela): R7 o checkout de quem já tem CPF e os erros do CPF; R17 o aviso de carta esgotada antes do pagamento; o modal de cadastro de endereço (R26, L7); a espera pelo webhook (R27, L5); a cotação carregando (CA15); o aviso de vendedor sem endereço (R28).

## Fora do escopo

- O restante da CCD079 (galeria com várias fotos, ordenação dos outros anúncios, loja do vendedor — CCD080); fotos do anúncio — CCD074; as ações de "Favoritar" (CCD056), "Entrar em contato" (CCD073) e "Denunciar anúncio".
- Meus pedidos e o detalhe do pedido — CCD077.
- Gerar a etiqueta — CCD109; liberar o pagamento — CCD110; cancelar e reembolsar — CCD111; conectar a conta de recebimento — CCD108.
- Editar, excluir e trocar o endereço principal, e os endereços no Perfil — CCD048 (que reaproveita o `/me/addresses` e o formulário desta story).
- Notificação no site para o vendedor (só o e-mail, L11).
- Pix e boleto (ADR-066, item 1); propostas e trocas (fora do MVP, ADR-027).

## Lacunas e decisões

| ID | Pergunta | Decisão | Onde foi registrada |
|---|---|---|---|
| L1 | O Figma mostra o número "#PED-88213"; o DBML não tem coluna de número do pedido (o `id` é UUID v7). Como gerar e guardar o número? (mesma pergunta da CCD077, L1) | Coluna `orders.code` sequencial e única, exibida como `#PED-00001`; vale para a 077, 109, 110 e 111. Decisão do Daniel, 28/11/2026 | ADR-076; três `.dbml`; diagrama de classes; `72`, FP 6 e 9; R10, R14 |
| L2 | Reserva de 30 minutos: o DBML não tem coluna de reserva. Reservar = baixar `available_quantity` ao criar o pedido e devolver ao cancelar? O anúncio com 0 fica "esgotado", que não existe em `listing_status` (`ACTIVE`, `PAUSED`, `CLOSED`)? | Reservar = baixar `available_quantity` num update condicional na transação do pedido; cancelar devolve a unidade; "esgotado" = `ACTIVE` com 0 (CCD030, L12). Escolha delegada pelo Daniel ao Claude, 28/11/2026 | ADR-077; `72`, FP 6; R10 |
| L3 | `orders.shipping_method` (obrigatório) e `orders.shipping_service` (ADR-067): o que vai em cada um? (proposta: `shipping_method` = transportadora, ex. "Correios"; `shipping_service` = id do serviço no Melhor Envio, ex. SEDEX) | `shipping_method` = nome mostrado ao cliente ("Correios SEDEX"); `shipping_service` = id do serviço no Melhor Envio. Decisão do Daniel, 28/11/2026 | nota no `03-der-completo.dbml`; R10 |
| L4 | Cancelar na página da Stripe: o caso de uso cancela o pedido na hora (FA 6–7), mas a Stripe só envia `checkout.session.expired` quando a sessão expira. Expirar a sessão pela API quando o cliente volta pelo `cancel_url`? (proposta: sim) | Sim: ao voltar pelo `cancel_url`, a API expira a sessão na Stripe (`expireCheckoutSession`) e o pedido é cancelado na hora. Decisão do PO (Felipe, 25/11/2026, na revisão de codaqui/cromocard-backend#43) | `72`, FA 7; R19 |
| L5 | O cliente pode voltar da Stripe antes do `checkout.session.completed` chegar, com o pedido ainda `AWAITING_PAYMENT`. O que a tela mostra enquanto espera? Não há desenho. E "Continuar comprando" (só no Figma) leva para onde? | "Confirmando o pagamento…" com consulta a cada 2 s por até 30 s; sem confirmação, aviso e "Ver pedido". "Continuar comprando" leva ao Marketplace. Decisão do Daniel, 28/11/2026 | `72`, FP 9 e FA 10; R14, R27; CA24 |
| L6 | "Tentar de novo" cria outro pedido do mesmo anúncio (volta ao checkout)? E se o anúncio esgotou? "Voltar ao anúncio" (só no Figma) faz sentido? | "Tentar de novo" abre o checkout do mesmo anúncio (outro pedido; se esgotou, R17); "Voltar ao anúncio" entra. Decisão do Daniel, 28/11/2026 | `72`, FA 7; R20 |
| L7 | "+ Cadastrar novo endereço" no checkout: abre o formulário do Perfil (`1160-39672`, CCD048) ou um próprio do checkout? Não há desenho | Modal próprio no checkout, com o `POST /me/addresses` criado nesta story; a CCD048 reaproveita a API e o formulário. Decisão do Daniel, 28/11/2026 | `72`, FP 3; R6, R26; CA25 |
| L8 | Pré-seleção: o Figma mostra o primeiro endereço e o "Correios SEDEX" marcados. Qual endereço e qual frete vêm marcados? (proposta: o endereço principal e nenhum frete) | O endereço principal vem escolhido; nenhum frete vem escolhido. Decisão do Daniel, 28/11/2026 | `72`, FP 3 e 5; R6 |
| L9 | CPF: o Figma sempre mostra o bloco "2. CPF do comprador"; com CPF no cadastro, o bloco some (FP 3)? Qual validação (dígitos verificadores) e qual mensagem quando o CPF já é de outra conta (`users.cpf` é único)? | O bloco some com CPF no cadastro; dígitos verificadores ("CPF inválido.") e `409 CPF_TAKEN` ("Este CPF já está em uso em outra conta."), como na CCD098; fora dos logs. Decisão do Daniel, 28/11/2026 | `72`, FP 3 e FA 11; R7; CA27 |
| L10 | Vendedor sem endereço principal (sem CEP de origem): o anúncio pode estar ativo? O checkout faz o quê? | `422 SELLER_WITHOUT_ADDRESS` com aviso no bloco do frete; o seed dá endereço principal a todo vendedor com anúncio. Decisão do Daniel, 28/11/2026 | `72`, FA 12; R28; CA26 |
| L11 | Texto do e-mail ao vendedor e se ele também recebe uma notificação no site (tipo novo em `notifications.type`, ADR-051, item 2). O caso de uso só fala em e-mail | Só o e-mail (assunto "Você vendeu <carta> — envie até <DD/MM>"); notificação no site fica fora. Decisão do Daniel, 28/11/2026 | R12, R29; CA28; Fora do escopo |
| L12 | Melhor Envio fora do ar ou com erro: mostra o mesmo aviso de "sem frete" ou outro? | Outro aviso: `502 SHIPPING_PROVIDER_ERROR` com "Não foi possível calcular o frete agora. Tente novamente em instantes.", separado do "sem frete". Decisão do PO (Felipe, 25/11/2026, na revisão de codaqui/cromocard-backend#43) | `72`, FA 9; R24; CA23 |
| L13 | O "Entre para continuar" do anúncio usa o mesmo modal do perfil da carta (`1112-5461`)? Não há frame sobre o detalhe do anúncio | Mesmo `LoginRequiredDialog` da CCD030, sobre o anúncio, com a volta pelo `loginRedirect`. Decisão do Daniel, 28/11/2026 | R15 |
| L14 | Pagamento de pedido cancelado por expiração: `payments.status` fica `REJECTED` ou continua `PENDING`? | `REJECTED`. Decisão do Daniel, 28/11/2026 | `72`, FA 7; R19 |
| L15 | A T3 (PaymentProvider) e a T4 (ShippingProvider), que são só a integração com a Stripe e o Melhor Envio atrás de interfaces, podem entrar antes da aprovação desta spec? | Sim: as duas não dependem das lacunas pendentes (L1–L3, L5–L11, L13, L14). Da T5 em diante, só depois da aprovação. Decisão do PO (Felipe, 25/11/2026, na revisão de codaqui/cromocard-backend#43) | esta tabela; tarefas T3 e T4 |
| L16 | O detalhe do anúncio (CCD079) não existe na `develop`, e o "Comprar" fica nele. Como a compra começa? | Esta story cria o detalhe com o que o frame mostra (R25); a CCD079 completa o resto. Decisão do Daniel, 28/11/2026 | R3, R25; Fora do escopo |
| L17 | Não há rotas de endereço (CCD048). Como o checkout lista e cadastra endereços? | Esta story cria `GET` e `POST /me/addresses` e o modal de cadastro; editar, excluir e trocar o principal ficam na CCD048. Decisão do Daniel, 28/11/2026 | R26; Fora do escopo |
| L18 | O ADR-066, item 6, pede idempotência pelo id do evento, sem tabela no DBML | Transição condicionada ao status, com o id do evento no log, registrada em ADR. Decisão do Daniel, 28/11/2026 | ADR-077; R13 |
| L19 | O frame do detalhe mostra "Favoritar", "Entrar em contato", "Denunciar anúncio" e os dados da carta, de outras stories | Tudo aparece como no frame; as três ações levam a "Em construção" até as stories delas. Decisão do Daniel, 28/11/2026 | R25, R30; CA29 |
| L20 | O R2 não conferia o vendedor e respondia `422` para o anúncio excluído (ADR-011 pede `404`) | `404 LISTING_NOT_FOUND` para inexistente, excluído ou de vendedor suspenso, bloqueado ou excluído; `422` para pausado, encerrado, esgotado ou próprio. Decisão do Daniel, 28/11/2026 | `72`, FA 13; R2; CA8 |
| L21 | `orders.shipping_address_id` aponta para a linha de `addresses`; editar ou excluir o endereço mudaria o pedido | Endereço usado em pedido não muda no lugar: a edição grava outro e a remoção é soft delete (regra da CCD048). Nada muda no código desta story. Decisão do Daniel, 28/11/2026 | `48`, FA 7 |
