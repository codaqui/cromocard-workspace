# CCD048 — Editar Dados do Perfil

- **Status:** Em implementação
- **Fase:** MVP
- **User story:** #1242 `CCD048 - Editar Dados do Perfil` (criada em 22/11/2026)
- **Caso de uso:** [48-editar-dados-do-perfil.md](../../docs/Casos-De-Uso/48-editar-dados-do-perfil.md)
- **Atores:** Cliente e Vendedor (L2) · **Pré-condições:** autenticado e com perfil cadastrado
- **Data:** 2026-11-21 · **Autor:** Daniel Andrade · **Atualizada:** 2026-11-30, Gabriel Nascimento (decisões das lacunas L1–L12 e L17–L23)
- **Aprovação:** 2026-11-30, Felipe Consulim (PO), com as decisões das lacunas propostas pelo Gabriel Nascimento ("ok em tudo")

## Objetivo

> Como Cliente ou Vendedor preciso editar minhas informações, alterar minha foto (avatar) e gerenciar meus endereços cadastrados.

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
| R1 | O perfil exige login (`401` sem token) e é do `CUSTOMER` e do `SELLER`: alterar os dados, a foto e os endereços e buscar o CEP respondem `403` ao `ADMIN`, e só a leitura dos próprios dados (`GET /users/me`) continua aberta a todo papel; o usuário só lê e altera os próprios dados e endereços (endereço de outra pessoa responde `404`) | Permissão | `48`, Atores e Pré-condições; ADR-005, item 4 (L2, L24) |
| R2 | Página "Perfil" (item "Perfil" no menu), já aberta em modo de edição, sem um botão "Editar perfil", com o topo "MINHA CONTA", "Perfil" e "Seus dados, sua foto, os endereços de entrega e a acessibilidade." | Tela | `48`, FP 1–2; Figma `1160-37708` (L1) |
| R3 | O cartão do usuário mostra a foto (ou as iniciais), o nome, o @, o link "cromocard.com.br/u/<nome de usuário>", "Alterar Foto" e "Recomendado 500x500px (PNG, JPG ou WEBP até 4MB)", a lixeira (R19), "STATUS" com o papel ("Colecionador" para `CUSTOMER`, "Vendedor" para `SELLER`) e "MEMBRO Desde <ano de criação da conta>". Sem @ definido, o cartão esconde o @ e o link | Tela | `48`, FP 2; user story (foto); DBML `profiles.avatar_url`, `users.role`, `users.created_at`; Figma `1160-37708` (L5, L11, L17) |
| R4 | "Informações pessoais" com os dados atuais: "Nome Completo *" (`users.name`, até 120), "Nome de usuário" (`users.username`), "E-mail" só para leitura, com o selo "Verificado" quando `email_verified`, "Celular" (`users.phone`, com DDD, como na CCD098) e "Conte um pouco sobre você" (`profiles.bio`, até 300) com o contador "<n> / 300 caracteres" | Campo | `48`, FP 2–3; `98`, FP 6; DBML `users`, `profiles`; Figma `1160-37708` (L3, L4) |
| R5 | O sistema valida os dados: dado inválido ou incompleto impede salvar e o rótulo do campo indica o erro (no frame, "Nome completo • informe o nome" em vermelho) | Mensagem | `48`, FP 4 e FA 1–2; Figma `1160-38269` |
| R6 | Nome de usuário já usado por outra conta, inclusive uma conta excluída, responde `409` com o campo `username`, e a tela mostra "Este nome de usuário já está em uso" | Regra | `48`, FA 8–9; DBML `users.username` (único); ADR-015, item 7; `03`, FA 2 (L3, L20) |
| R7 | "Salvar alterações" grava os dados e mostra o aviso "Perfil atualizado" com "Suas alterações foram salvas." | Ação | `48`, FP 5–7; Figma `1160-38711` |
| R8 | "Descartar" desfaz as alterações não salvas e volta aos dados anteriores | Ação | `48`, FA 3–4 |
| R9 | "Alterar Foto" abre o modal "Alterar Foto do Perfil" ("A foto aparece no seu perfil público, nos grupos e nas mensagens."), com a área "Clique ou arraste um novo arquivo aqui", "Remover Foto Atual" (R19), "Cancelar" e "Aplicar e Salvar Foto"; a foto vai para o storage público do `StorageProvider` e a URL para `profiles.avatar_url` | Ação | user story (alterar foto); `48`, FA 10–11; ADR-050, item 1; ADR-009; ADR-068, item 1 (o privado é só para arquivo sem URL pública); Figma `1160-39158` (L6) |
| R10 | A foto aceita PNG, JPG ou WEBP até 4 MB; arquivo maior a API recusa com `413` e outro tipo com `400`, e a tela avisa | Regra | `48`, FA 11; ADR-050, item 1 e Consequências (L5) |
| R11 | "Endereços de entrega" ("Usados para calcular o frete e receber as compras.") lista os endereços não excluídos: selo "Endereço Principal (Padrão)" ou "SECUNDÁRIO", a identificação (`label`), logradouro, número, complemento, bairro, cidade - UF, CEP e "Brasil" fixo, com editar, remover e, no secundário, "Tornar Padrão" | Tela | user story (gerenciar endereços); DBML `addresses`; Figma `1160-37708` (L7, L21) |
| R12 | "+ Adicionar Novo Endereço" abre "Novo endereço" com "CEP (CÓDIGO POSTAL) *", "LOGRADOURO (RUA, AVENIDA, ALAMEDA) *", "NÚMERO *", "COMPLEMENTO (OPCIONAL)", "BAIRRO *", "CIDADE *", "ESTADO (UF) *", "IDENTIFICAÇÃO / RÓTULO DO ENDEREÇO" (texto livre, como "Casa" ou "Studio Campinas", até 60) e "Definir como Endereço Principal" ("Vem escolhido no checkout."); obrigatórios como no DBML; o X, "Cancelar" e "Salvar Endereço" | Ação | user story; DBML `addresses` (obrigatórias: `label`, `zip_code`, `street`, `number`, `neighborhood`, `city`, `state`); Figma `1160-39672` (L7) |
| R13 | O editar abre "Editar Endereço" com os mesmos campos preenchidos, no mesmo estilo do "Novo endereço", "Remover este Endereço", o X, "Cancelar" e "Salvar Alterações" | Ação | user story; DBML `addresses`; Figma `1160-40220` (L9) |
| R14 | Só um endereço é o principal: "Tornar Padrão" ou "Definir como Endereço Principal" marca `is_primary` nele e tira do anterior, a qualquer momento, também para o vendedor; pedidos e envios já gerados continuam com o endereço deles | Regra | `48`, FA 6 e FA 14–15; DBML `addresses.is_primary`; ADR-067, item 3 (o principal do vendedor é a origem do frete); `84`, FA 5 (L19) |
| R15 | Remover pede confirmação no modal "Remover este endereço de entrega?" ("Tem certeza de que deseja remover o endereço cadastrado da sua conta?"), com "Cancelar" e "Remover endereço"; confirmar preenche `addresses.deleted_at` | Ação | user story; `48`, FA 7; ADR-015, itens 1 e 2; Figma `1160-40789` |
| R16 | O endereço principal não é removido: no cartão, no modal de remover e no "Remover este Endereço" do editar, o botão fica desabilitado, com o aviso "Se este for o seu endereço principal, escolha outro como principal antes de remover."; com um endereço só, ele não é removido; a API recusa com `422` | Regra | `48`, FA 5–6; ADR-011 (`422` para regra de negócio); Figma `1160-40789` (L10) |
| R17 | Cada tela desta user story fica igual ao seu frame do Figma (seção **Telas (Figma)**): layout, medidas, espaçamentos, cores, tipografia, ícones, imagens, textos e estados | Fidelidade | Figma (`1160-37708`, `1160-38269`, `1160-38711`, `1160-39158`, `1160-39672`, `1160-40220`, `1160-40789`); ADR-060, itens 1 e 5; ADR-070; `CLAUDE.md`, Figma |
| R18 | O nome de usuário pode ser trocado nesta página e segue as regras do cadastro: de 3 a 30 caracteres, só letras minúsculas, números, ponto e `_`; fora disso, a API responde `400` com o campo `username`. O link público antigo deixa de funcionar, sem redirecionar | Regra | `48`, FA 8–9; `04`, FP 6 (o @ provisório do login com Google é trocado no perfil); `03`, FP 4; `98`, FA 7–8 (L3) |
| R19 | "Remover Foto Atual" (modal) e a lixeira (cartão) apagam a foto: `profiles.avatar_url` volta a nulo e o cartão mostra as iniciais | Ação | `48`, FA 10–11; Figma `1160-37708`, `1160-39158` (L6) |
| R20 | No "Novo endereço" e no "Editar Endereço", "Buscar CEP" consulta o CEP pelo `ZipCodeProvider` (ViaCEP, com o BrasilAPI de reserva) e preenche logradouro, bairro, cidade e UF; CEP inexistente avisa e deixa os campos para preencher à mão; serviço fora do ar responde `503` e não impede o cadastro | Ação | `48`, FA 12–13; ADR-009 (CEP e erro `503`); Figma `1160-39672` (L8) |
| R21 | O primeiro endereço da conta vira o principal, mesmo sem "Definir como Endereço Principal"; vale também para o endereço cadastrado no checkout, que entra nesta mesma lista | Regra | `48`, FA 13; `72` (escolhe ou cadastra o endereço) (L10, L18) |
| R22 | Editar um endereço já usado como entrega de um pedido (`orders.shipping_address_id`) grava o endereço alterado como um endereço novo, com o mesmo `is_primary`, e preenche `deleted_at` no original, que continua no pedido; endereço sem pedido é atualizado no próprio registro | Regra | `48`, FA 7; DBML `orders.shipping_address_id`; ADR-015, item 1 (L16) |
| R23 | O nome de usuário já definido não pode ficar em branco: a API responde `400` com o campo `username` | Regra | `48`, FA 9; DBML `users.username` (L17) |

## Critérios de aceite

- **CA1** (R2–R4, R7) — **Dado** Ana logada, **quando** abre "Perfil", troca o texto de "Conte um pouco sobre você" e seleciona "Salvar alterações", **então** `profiles.bio` é gravado e aparece o aviso "Perfil atualizado" com "Suas alterações foram salvas.".
- **CA2** (R5) — **Dado** "Nome Completo" vazio, **quando** Ana seleciona "Salvar alterações", **então** nada é gravado, o rótulo mostra "Nome completo • informe o nome" em vermelho e a API responde `400` com o campo `name`.
- **CA3** (R6) — **Dado** o @ `elisa.raras` já usado por outra conta (seed), **quando** Ana salva com ele, **então** a API responde `409` com o campo `username` e a tela mostra "Este nome de usuário já está em uso".
- **CA4** (R8) — **Dado** alterações não salvas, **quando** Ana seleciona "Descartar", **então** os campos voltam aos valores gravados.
- **CA5** (R9, R10) — **Dado** o modal "Alterar Foto do Perfil", **quando** Ana envia um JPG de 2 MB e seleciona "Aplicar e Salvar Foto", **então** `profiles.avatar_url` é gravado e a foto nova substitui a atual no cartão; **quando** envia um GIF, **então** a API responde `400`, e **quando** envia um JPG de 6 MB, **então** responde `413`; nos dois, a tela avisa e a foto não muda.
- **CA6** (R12, R14) — **Dado** o principal "Casa" da Ana (seed), **quando** Ana cria um endereço novo com "Definir como Endereço Principal" marcado, **então** o novo é gravado com `is_primary = true` e o anterior passa a `false`.
- **CA7** (R12) — **Dado** o modal "Novo endereço" sem número, **quando** Ana seleciona "Salvar Endereço", **então** nada é gravado e o campo "Número" indica o erro.
- **CA8** (R13, R22) — **Dado** o endereço "Studio Campinas", sem pedido, **quando** Ana o edita, troca o complemento e seleciona "Salvar Alterações", **então** o próprio registro é atualizado e aparece na lista.
- **CA9** (R14) — **Dado** o endereço secundário, **quando** Ana seleciona "Tornar Padrão", **então** ele recebe o selo "Endereço Principal (Padrão)" e o outro passa a "SECUNDÁRIO".
- **CA10** (R15) — **Dado** um endereço secundário, **quando** Ana seleciona remover e confirma "Remover endereço", **então** `addresses.deleted_at` é preenchido e o endereço some da lista; com "Cancelar", nada muda.
- **CA11** (R16) — **Dado** o endereço principal, **quando** Ana abre o cartão, o modal de remover ou o editar, **então** o botão de remover está desabilitado, com o aviso para escolher outro principal; **quando** a API recebe a remoção do principal, **então** responde `422` e nada muda.
- **CA12** (R1) — **Dado** um visitante sem login, **quando** chama as rotas do perfil, **então** recebe `401`; **dado** um `ADMIN`, **então** recebe `403`; **dado** Ana, **quando** edita o endereço "Casa" do Bruno (seed), **então** recebe `404`.
- **CA13** (R17) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é comparado lado a lado com o print do frame `1160-37708` (meu perfil), **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA14** (R17) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é comparado lado a lado com o print do frame `1160-38269` (erros de validação), **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA15** (R17) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é comparado lado a lado com o print do frame `1160-38711` (alterações salvas), **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA16** (R17) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é comparado lado a lado com o print do frame `1160-39158` (alterar foto), **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA17** (R17) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é comparado lado a lado com o print do frame `1160-39672` (novo endereço), **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA18** (R17) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é comparado lado a lado com o print do frame `1160-40220` (editar endereço), **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA19** (R17) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é comparado lado a lado com o print do frame `1160-40789` (remover endereço), **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA20** (R18) — **Dado** Ana na página Perfil, **quando** salva o nome de usuário `Ana Colecionadora!` (maiúscula, espaço e `!`), **então** nada é gravado, o campo indica o erro e a API responde `400` com o campo `username`; **quando** salva `ana.tcg`, **então** o @ e o link `cromocard.com.br/u/ana.tcg` mudam no cartão.
- **CA21** (R19) — **Dado** Ana com foto, **quando** seleciona "Remover Foto Atual" no modal ou a lixeira no cartão, **então** `profiles.avatar_url` fica nulo e o cartão mostra as iniciais.
- **CA22** (R20) — **Dado** o modal "Novo endereço", **quando** Ana digita o CEP `01310-100` e seleciona "Buscar CEP", **então** logradouro, bairro, cidade e UF são preenchidos; **quando** digita um CEP inexistente, **então** a tela avisa e os campos ficam livres; **quando** o serviço de CEP está fora do ar, **então** a API responde `503` e Ana ainda salva o endereço preenchendo à mão.
- **CA23** (R22) — **Dado** o endereço "Casa" da Ana, já usado em um pedido (seed), **quando** Ana troca o número e salva, **então** um endereço novo é gravado com o número novo e o mesmo `is_primary`, o original recebe `deleted_at` e o pedido continua apontando para o original.
- **CA24** (R21) — **Dado** uma conta sem endereço, **quando** o usuário cadastra o primeiro sem marcar "Definir como Endereço Principal", **então** ele é gravado com `is_primary = true`.
- **CA25** (R3, R23) — **Dado** uma conta sem @ (Bruno, seed), **quando** abre o perfil, **então** o cartão não mostra o @ nem o link; **dado** Ana com @, **quando** apaga o nome de usuário e salva, **então** a API responde `400` com o campo `username`.

## Dados

| Tabela | Colunas e enums usados | Observação |
|---|---|---|
| `users` | `name`, `username`, `email`, `email_verified`, `phone`, `role`, `created_at` | `name` obrigatório (120); `username` único (30), também para contas excluídas; `phone` até 20; `email` só leitura |
| `profiles` | `bio`, `avatar_url` | 1:1 com `users`; `bio` é `text` e o limite de 300 fica na validação (L4); tem `deleted_at` (ADR-016, L22) |
| `addresses` | `label`, `zip_code`, `street`, `number`, `complement`, `neighborhood`, `city`, `state`, `is_primary`, `deleted_at` | obrigatórias todas menos `complement`; `state` `char(2)`; `zip_code` 9; `is_primary` default `false`; `label` é a identificação livre (L7); sem coluna de país (L21) |
| `orders` | `shipping_address_id` (só leitura) | diz se o endereço já foi usado num pedido (R22) |

## Telas (Figma)

| Tela | Frame | Requisitos | Veredito |
|---|---|---|---|
| Perfil - meu perfil | [1160-37708](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1160-37708) | R2–R4, R11, R19 | ⚠️ Vale o Figma (L1). Ajustar no Figma: o texto da foto (L5) e tirar o tipo do endereço (L7) |
| Perfil - erros de validação | [1160-38269](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1160-38269) | R5 | ✅ Bate |
| Perfil - alterações salvas | [1160-38711](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1160-38711) | R7 | ✅ Bate |
| Perfil - alterar foto | [1160-39158](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1160-39158) | R9, R10, R19 | ⚠️ Ajustar no Figma: "PNG, JPG ou WEBP até 4MB" e 500x500 (L5); tirar o zoom e o recorte (L6) |
| Perfil - novo endereço | [1160-39672](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1160-39672) | R12, R14, R20 | ⚠️ Ajustar no Figma: a identificação vira texto livre, sem "Casa / Empresa" (L7) |
| Perfil - editar endereço | [1160-40220](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1160-40220) | R13, R14, R16, R20 | ⚠️ Ajustar no Figma: o estilo do "Novo endereço", sem "LOGÍSTICA SEGURADA", "Validado pelos Correios" e "Casa / Trabalho" (L7, L9) |
| Perfil - remover endereço | [1160-40789](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1160-40789) | R15, R16 | ⚠️ Ajustar no Figma: com o principal, "Remover endereço" desabilitado (L10); tirar o selo "Residencial" (L7) |

- **Ajustes no Figma (Gabriel Nascimento, dono do arquivo):** os frames marcados com ⚠️. Até o ajuste, valem os
  requisitos desta spec; no resto, o código segue o frame.
- **Conferido em 29/11/2026** (Playwright, modo protótipo): nada mudou nos 7 frames desde 21/11. Também estão no Figma,
  sem requisito próprio: o texto auxiliar "cromocard.com.br/u/" ao lado de "Nome de usuário"; no "Editar Endereço", o
  subtítulo "Atualize os seus dados de endereço", a faixa "Editando: <identificação> (Endereço Principal)" e a bandeira
  no "Definir como Endereço Principal"; no remover, "ENDEREÇO •", o aviso "Atenção" e o selo "ENDEREÇO PADRÃO". No frame
  de erro, a borda do campo não muda e "Salvar alterações" continua ativo.
- **O que falta no Figma** (implementar mesmo assim, no estilo da tela): R5 erros dos outros campos e dos modais de
  endereço; R6 a mensagem do @ repetido; R10 aviso de arquivo recusado; R16 o botão desabilitado e o aviso no cartão e
  no editar; R18 e R23 o erro do @; R20 o aviso de CEP inexistente e de serviço fora do ar; R3 o cartão sem @.

## Fora do escopo

- Seção "Conquistas" — CCD049. Seção "Acessibilidade" — CCD038.
- Alterar e-mail e senha, privacidade da coleção e a cidade (e o estado) do perfil público — CCD051 (L12).
- Página pública do usuário (`cromocard.com.br/u/<nome de usuário>`) — CCD080 (EA-080-01) e CCD049.
- Editar o perfil da loja pelo Painel do vendedor — CCD091. O `ADMIN` não usa esta página (L2).
- Zoom ("AJUSTE DE ESCALA & ZOOM", "115%") e recorte circular 1:1 da foto (L6).
- Tipo do endereço ("Residencial", "Escritório", "Casa / Empresa", "Casa / Trabalho"), "LOGÍSTICA SEGURADA" e
  "Validado pelos Correios" (L7, L9). País diferente de "Brasil" (L21).
- Redirecionar o link público antigo depois da troca do @ (L3).
- CPF: não aparece nesta página. Ele é "visível só no BackOffice" (DBML `users.cpf`) e pedido no checkout (`72`, ADR-067).

## Lacunas e decisões

As decisões de 30/11/2026 do Gabriel foram validadas pelo PO (Felipe Consulim, 30/11/2026) na aprovação desta spec, com
três observações: a troca do @ quebra os links antigos já compartilhados em grupos e no chat, o que vale para o MVP
(L3); a regra do endereço único vale para cliente e vendedor (L10); e os ajustes do texto da foto (L5) e do modal
"Editar Endereço" (L9) no Figma ficam com o Gabriel.

| ID | Pergunta | Decisão | Onde foi registrada |
|---|---|---|---|
| L1 | O `48`, FP 1–2, abre o modo de edição por "Editar perfil"; o Figma (`1160-37708`) já mostra os campos editáveis, sem esse botão. Qual vale? | Vale o Figma: a página abre editável, sem "Editar perfil". Decisão do Gabriel, 30/11/2026 | `48`, FP 1–2; R2 |
| L2 | O ator é Cliente: o `SELLER` usa esta página ou a do Painel do vendedor (CCD091, `675-4627`)? E o `ADMIN`? | `CUSTOMER` e `SELLER` usam esta página (o vendedor cadastra aqui o endereço principal, `84`, FA 5); a CCD091 é o perfil da loja; o `ADMIN` fica fora (`403`). Decisão do Gabriel, 30/11/2026 | `48`, Atores; R1; Fora do escopo |
| L3 | O link público antigo deixa de funcionar ou redireciona? O @ repetido usa a mensagem do cadastro? O celular segue a CCD098? O e-mail é só leitura? | O link antigo deixa de funcionar, sem redirecionar; o @ repetido mostra "Este nome de usuário já está em uso"; o celular segue a CCD098 (com DDD); o e-mail é só leitura (a troca é da CCD051). Decisão do Gabriel, 30/11/2026 | `48`, FP 2 e FA 8–9; R4, R6, R18 |
| L4 | Só no Figma: limite de 300 caracteres na bio. Faz sentido? | Sim: até 300, validados na API e na tela, sem mudar o DBML (`text`). Decisão do Gabriel, 30/11/2026 | `48`, FP 2; R4 |
| L5 | Foto: o cartão diz "PNG ou JPG até 4MB" e 500x500; o modal diz "PNG, JPG ou WEBP", 800x800 e 5 MB; o ADR-050 diz PNG, JPG ou WEBP até 4 MB. Qual vale? | Vale o ADR-050: PNG, JPG ou WEBP até 4 MB, recomendado 500x500; os textos do cartão e do modal mudam no Figma. Decisão do Gabriel, 30/11/2026 | `48`, FA 11; R3, R10; Telas |
| L6 | Só no Figma: zoom, recorte circular 1:1, "Remover Foto Atual" e a lixeira do cartão. Faz sentido implementar? | "Remover Foto Atual" e a lixeira entram; o zoom e o recorte ficam fora e saem do Figma. Decisão do Gabriel, 30/11/2026 | `48`, FA 10–11; R9, R19; Fora do escopo |
| L7 | O DBML tem um só `label` por endereço; o Figma mostra um nome e um tipo. O que é o `label`? Precisa de coluna nova? | O `label` é a identificação livre ("Casa", "Studio Campinas"); o tipo sai do Figma; sem coluna nova. Decisão do Gabriel, 30/11/2026 | R11, R12; Fora do escopo; Telas |
| L8 | Só no Figma: "Buscar CEP" que preenche o endereço. Faz sentido implementar? | Sim: o ADR-009 já escolheu o `ZipCodeProvider` (ViaCEP, com o BrasilAPI de reserva) para o cadastro de endereço e o `503` quando o serviço cai; não precisa de ADR novo. Decisão do Gabriel, 30/11/2026 | `48`, FA 12–13; R20 |
| L9 | O "Editar Endereço" tem outro estilo que o "Novo endereço". Qual é o contrato? | O estilo do "Novo endereço", com um formulário só; o Gabriel alinha o frame `1160-40220`. Decisão do Gabriel, 30/11/2026 | R13; Telas |
| L10 | Remover o principal: o botão fica desabilitado ou a tela avisa depois do clique? O primeiro endereço vira principal sozinho? Quem tem um endereço só nunca o remove? | Desabilitado, com o aviso, no cartão, no modal de remover e no editar (a API responde `422`); o primeiro endereço vira principal sozinho; com um endereço só, ele não é removido. Decisão do Gabriel, 30/11/2026 | `48`, FA 5–6 e FA 13; R16, R21 |
| L11 | Só no Figma: "STATUS Colecionador". O que mostra? | O papel: "Colecionador" para `CUSTOMER` e "Vendedor" para `SELLER`. Decisão do Gabriel, 30/11/2026 | R3 |
| L12 | A cidade do perfil público (`profiles.city`) não tem campo nesta página. Onde o usuário a informa? E o estado? | Na CCD051, que já tem a cidade no perfil público; o estado fica como pergunta da CCD051 e da CCD080. Decisão do Gabriel, 30/11/2026 | Fora do escopo |
| L13 | A T1 (tabela `profiles` e o seed) pode entrar antes da spec ser aprovada? | Sim: só a T1, copiada do DER, que nenhuma lacuna muda; da T2 em diante, só com a spec aprovada. Decisão do PO na revisão do backend #46 (26/11/2026) | `tarefas.md` (T1) |
| L14 | O plano pedia o seed do "Gabriel", que não existe no seed | Vale a **Ana** (`ana@cromocard.dev`), com o principal "Casa" e o secundário "Studio Campinas" (identificações livres, L7). Decisão do PO na revisão do #46 | CA1–CA12; `plano.md` (Dados); `tarefas.md` (T1) |
| L15 | O seed também traz `city`, os perfis da Elisa e da Gabriela e o portfólio `PRIVATE`, que nenhum requisito pede | Mantém, como dados de exemplo em colunas do DER. Decisão do PO na revisão do #46 | `plano.md` (Dados) |
| L16 | Endereço já usado como entrega de um pedido pode ser editado ou excluído no lugar? (`orders.shipping_address_id` aponta para a linha) | Não: a edição grava um endereço novo e a remoção é soft delete, para o pedido manter o endereço original. A CCD072 cria o `GET` e o `POST /me/addresses`, que esta story reaproveita. Decisão do Daniel, 28/11/2026, na CCD072 (L21), validada pelo PO (Felipe Consulim, 30/11/2026) na revisão de codaqui/cromocard-workspace#77 | `48`, FA 7; R22 |
| L17 | `users.username` é opcional. O que o cartão mostra sem @? O usuário pode apagar o @ depois de ter um? | Sem @, o cartão esconde o @ e o link; o @ definido não pode ficar em branco (`400`). Decisão do Gabriel, 30/11/2026 | `48`, FA 9; R3, R23 |
| L18 | O endereço do checkout (`72`) é gravado em `addresses` e aparece nesta lista? Vira o principal quando é o primeiro? | Sim aos dois: é o mesmo `GET/POST /me/addresses` que o checkout já usa, e o primeiro vira principal. Decisão do Gabriel, 30/11/2026 | R21; `plano.md` |
| L19 | O vendedor pode remover ou trocar o principal com anúncios ativos ou pedidos a enviar? | Trocar, sim, a qualquer momento: vale para os próximos envios; os já gerados não mudam (R22). Remover o principal segue bloqueado (R16). Decisão do Gabriel, 30/11/2026 | `48`, FA 14–15; R14 |
| L20 | O @ de uma conta excluída continua ocupado? | Sim: o `UNIQUE` vale para as linhas excluídas (ADR-015, item 7), e a API responde `409`. Decisão do Gabriel, 30/11/2026 | `48`, FA 9; R6 |
| L21 | Só no Figma: o modal de remover mostra o país "Brasil", e `addresses` não tem coluna de país. | "Brasil" fixo na tela (só há frete nacional), sem coluna. Decisão do Gabriel, 30/11/2026 | R11; Fora do escopo |
| L22 | Conflito: o ADR-015, item 4, diz que `profiles` não tem `deleted_at`, e o DBML e o Prisma têm. Qual vale? | Não é conflito: o ADR-016 ampliou o ADR-015 e pôs `deleted_at` em todas as tabelas; vale o DBML. Sem ADR novo | Dados |
| L23 | O diagrama de atividades (`ccd048_editar_dados_perfil`) só tem "Editar perfil" e os dados. | Atualizado com a página editável, a foto, o CEP e os endereços. 30/11/2026 | `Diagrama_Atividades.c4` |
| L24 | O `403` do `ADMIN` (R1) vale também para o `GET /users/me`, que a sessão e o menu de todo papel usam? | Não: o `GET /users/me` continua aberto a todo papel; o `403` vale para alterar os dados, a foto e os endereços e para buscar o CEP. Decisão do Gabriel, 30/11/2026, no `/cromocard-desenvolver` | R1; `plano.md` (Regras) |
| L25 | O `ZipCodeProvider` usa o serviço real ou o fake por padrão? O plano copiava o frete (fake por padrão), e o ADR-009 diz ViaCEP no desenvolvimento e fake só nos testes | Segue o ADR-009: `viacep` por padrão em todos os ambientes e `fake` só nos testes, sem ADR novo. Decisão do Gabriel, 30/11/2026, no `/cromocard-desenvolver` | R20; `plano.md` (Decisões técnicas) |
| L26 | A narrativa da user story (`user-stories.md`) dizia só "Como Cliente", e o ator agora é Cliente e Vendedor (L2) | "Como Cliente ou Vendedor preciso…" no `user-stories.md` e no `resumo-user-stories.md`; o card #1242 no Azure não muda sem pedido. Decisão do Gabriel, 30/11/2026, no `/cromocard-desenvolver` | Objetivo; `user-stories.md` |
