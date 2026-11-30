# CCD048 — Editar Dados do Perfil

- **Status:** Rascunho
- **Fase:** MVP
- **User story:** #1242 `CCD048 - Editar Dados do Perfil` (criada em 22/11/2026)
- **Caso de uso:** [48-editar-dados-do-perfil.md](../../docs/Casos-De-Uso/48-editar-dados-do-perfil.md)
- **Atores:** Cliente · **Pré-condições:** autenticado e com perfil cadastrado
- **Data:** 2026-11-21 · **Autor:** Daniel Andrade · **Atualizada:** 2026-11-29, Gabriel Nascimento (documentação de 29/11 e Figma conferido de novo)
- **Aprovação:** —

## Objetivo

> Como Cliente preciso editar minhas informações, alterar minha foto (avatar) e gerenciar meus endereços cadastrados.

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
| R1 | O perfil exige login (`401` sem token); o usuário só lê e altera os próprios dados e endereços (endereço de outra pessoa responde `404`) | Permissão | `48`, Pré-condições; ADR-005, item 4 |
| R2 | Página "Perfil" (item "Perfil" no menu), com o topo "MINHA CONTA", "Perfil" e "Seus dados, sua foto, os endereços de entrega e a acessibilidade." | Tela | `48`, FP 1; Figma `1160-37708` (L1) |
| R3 | O cartão do usuário mostra a foto (ou as iniciais), o nome, o @, o link "cromocard.com.br/u/<nome de usuário>", "Alterar Foto" e "Recomendado 500x500px (PNG ou JPG até 4MB)", "STATUS" e "MEMBRO Desde <ano de criação da conta>" | Tela | `48`, FP 2; user story (foto); DBML `profiles.avatar_url`, `users.created_at`; Figma `1160-37708` (L5, L11) |
| R4 | "Informações pessoais" com os dados atuais: "Nome Completo *" (`users.name`, até 120), "Nome de usuário" (`users.username`), "E-mail" com o selo "Verificado" quando `email_verified`, "Celular" (`users.phone`) e "Conte um pouco sobre você" (`profiles.bio`) com o contador "<n> / 300 caracteres" | Campo | `48`, FP 2–3; DBML `users`, `profiles`; Figma `1160-37708` (L3, L4) |
| R5 | O sistema valida os dados: dado inválido ou incompleto impede salvar e o rótulo do campo indica o erro (no frame, "Nome completo • informe o nome" em vermelho) | Mensagem | `48`, FP 4 e FA 1–2; Figma `1160-38269` |
| R6 | Nome de usuário repetido responde `409` com o campo `username` | Regra | DBML `users.username` (único); `03`, FP 4 (disponibilidade) (L3) |
| R7 | "Salvar alterações" grava os dados e mostra o aviso "Perfil atualizado" com "Suas alterações foram salvas." | Ação | `48`, FP 5–7; Figma `1160-38711` |
| R8 | "Descartar" desfaz as alterações não salvas e volta aos dados anteriores | Ação | `48`, FA 3–4 |
| R9 | "Alterar Foto" abre o modal "Alterar Foto do Perfil" ("A foto aparece no seu perfil público, nos grupos e nas mensagens."), com a área "Clique ou arraste um novo arquivo aqui", "Cancelar" e "Aplicar e Salvar Foto"; a foto vai para o storage público do `StorageProvider` e a URL para `profiles.avatar_url` | Ação | user story (alterar foto); ADR-050, item 1; ADR-009; ADR-068, item 1 (o privado é só para arquivo sem URL pública); Figma `1160-39158` |
| R10 | A foto aceita PNG, JPG ou WEBP até 4 MB; arquivo maior a API recusa com `413` e outro tipo com `400`, e a tela avisa | Regra | ADR-050, item 1 e Consequências (L5) |
| R11 | "Endereços de entrega" ("Usados para calcular o frete e receber as compras.") lista os endereços não excluídos: selo "Endereço Principal (Padrão)" ou "SECUNDÁRIO", identificação, logradouro, número, complemento, bairro, cidade - UF e CEP, com editar, remover e, no secundário, "Tornar Padrão" | Tela | user story (gerenciar endereços); DBML `addresses`; Figma `1160-37708` (L7) |
| R12 | "+ Adicionar Novo Endereço" abre "Novo endereço" com "CEP (CÓDIGO POSTAL) *", "LOGRADOURO (RUA, AVENIDA, ALAMEDA) *", "NÚMERO *", "COMPLEMENTO (OPCIONAL)", "BAIRRO *", "CIDADE *", "ESTADO (UF) *", "IDENTIFICAÇÃO / RÓTULO DO ENDEREÇO" e "Definir como Endereço Principal" ("Vem escolhido no checkout."); obrigatórios como no DBML; o X, "Cancelar" e "Salvar Endereço" | Ação | user story; DBML `addresses` (obrigatórias: `label`, `zip_code`, `street`, `number`, `neighborhood`, `city`, `state`); Figma `1160-39672` (L7, L8) |
| R13 | O editar abre "Editar Endereço" com os mesmos campos preenchidos (os rótulos do frame diferem dos do "Novo endereço": L9), "Remover este Endereço", o X, "Cancelar" e "Salvar Alterações" | Ação | user story; DBML `addresses`; Figma `1160-40220` (L9) |
| R14 | Só um endereço é o principal: "Tornar Padrão" ou "Definir como Endereço Principal" marca `is_primary` nele e tira do anterior | Regra | `48`, FA 6; DBML `addresses.is_primary`; ADR-067, item 3 (o principal do vendedor é a origem do frete); `84`, FA 5 (L10, L19) |
| R15 | Remover pede confirmação no modal "Remover este endereço de entrega?" ("Tem certeza de que deseja remover o endereço cadastrado da sua conta?"), com "Cancelar" e "Remover endereço"; confirmar preenche `addresses.deleted_at` | Ação | user story; ADR-015, itens 1 e 2; Figma `1160-40789` |
| R16 | O endereço principal não é removido: a tela pede que outro seja escolhido como principal antes ("Se este for o seu endereço principal, escolha outro como principal antes de remover."); a API recusa com `422` | Regra | `48`, FA 5–6; ADR-011 (`422` para regra de negócio); Figma `1160-40789` (L10) |
| R17 | Cada tela desta user story fica igual ao seu frame do Figma (seção **Telas (Figma)**): layout, medidas, espaçamentos, cores, tipografia, ícones, imagens, textos e estados | Fidelidade | Figma (`1160-37708`, `1160-38269`, `1160-38711`, `1160-39158`, `1160-39672`, `1160-40220`, `1160-40789`); ADR-060, itens 1 e 5; ADR-070; `CLAUDE.md`, Figma |
| R18 | O nome de usuário pode ser trocado nesta página e segue as regras do cadastro: de 3 a 30 caracteres, só letras minúsculas, números, ponto e `_`; fora disso, a API responde `400` com o campo `username` | Regra | `04`, FP 6 (o @ provisório do login com Google é trocado no perfil); `03`, FP 4; `98`, FA 7–8 (L3) |

## Critérios de aceite

- **CA1** (R2–R4, R7) — **Dado** Ana logada, **quando** abre "Perfil", troca o texto de "Conte um pouco sobre você" e seleciona "Salvar alterações", **então** `profiles.bio` é gravado e aparece o aviso "Perfil atualizado" com "Suas alterações foram salvas.".
- **CA2** (R5) — **Dado** "Nome Completo" vazio, **quando** Ana seleciona "Salvar alterações", **então** nada é gravado, o rótulo mostra "Nome completo • informe o nome" em vermelho e a API responde `400` com o campo `name`.
- **CA3** (R6) — **Dado** o @ `elisa.raras` já usado por outra conta (seed), **quando** Ana salva com ele, **então** a API responde `409` com o campo `username` e a tela indica o campo.
- **CA4** (R8) — **Dado** alterações não salvas, **quando** Ana seleciona "Descartar", **então** os campos voltam aos valores gravados.
- **CA5** (R9, R10) — **Dado** o modal "Alterar Foto do Perfil", **quando** Ana envia um JPG de 2 MB e seleciona "Aplicar e Salvar Foto", **então** `profiles.avatar_url` é gravado e a foto nova substitui a atual no cartão; **quando** envia um GIF, **então** a API responde `400`, e **quando** envia um JPG de 6 MB, **então** responde `413`; nos dois, a tela avisa e a foto não muda.
- **CA6** (R12, R14) — **Dado** o principal "Casa" da Ana (seed), **quando** Ana cria um endereço novo com "Definir como Endereço Principal" marcado, **então** o novo é gravado com `is_primary = true` e o anterior passa a `false`.
- **CA7** (R12) — **Dado** o modal "Novo endereço" sem número, **quando** Ana seleciona "Salvar Endereço", **então** nada é gravado e o campo "Número" indica o erro.
- **CA8** (R13) — **Dado** o endereço "Studio Campinas", **quando** Ana o edita, troca o complemento e seleciona "Salvar Alterações", **então** o endereço é atualizado na lista.
- **CA9** (R14) — **Dado** o endereço secundário, **quando** Ana seleciona "Tornar Padrão", **então** ele recebe o selo "Endereço Principal (Padrão)" e o outro passa a "SECUNDÁRIO".
- **CA10** (R15) — **Dado** um endereço secundário, **quando** Ana seleciona remover e confirma "Remover endereço", **então** `addresses.deleted_at` é preenchido e o endereço some da lista; com "Cancelar", nada muda.
- **CA11** (R16) — **Dado** o endereço principal, **quando** Ana tenta removê-lo, **então** ele não é removido, a tela pede que outro seja escolhido como principal e a API responde `422`.
- **CA12** (R1) — **Dado** um visitante sem login, **quando** chama as rotas do perfil, **então** recebe `401`; **dado** Ana, **quando** edita o endereço "Casa" do Bruno (seed), **então** recebe `404`.
- **CA13** (R17) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é comparado lado a lado com o print do frame `1160-37708` (meu perfil), **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA14** (R17) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é comparado lado a lado com o print do frame `1160-38269` (erros de validação), **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA15** (R17) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é comparado lado a lado com o print do frame `1160-38711` (alterações salvas), **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA16** (R17) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é comparado lado a lado com o print do frame `1160-39158` (alterar foto), **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA17** (R17) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é comparado lado a lado com o print do frame `1160-39672` (novo endereço), **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA18** (R17) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é comparado lado a lado com o print do frame `1160-40220` (editar endereço), **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA19** (R17) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é comparado lado a lado com o print do frame `1160-40789` (remover endereço), **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA20** (R18) — **Dado** Ana na página Perfil, **quando** salva o nome de usuário `Ana Colecionadora!` (maiúscula, espaço e `!`), **então** nada é gravado, o campo indica o erro e a API responde `400` com o campo `username`; **quando** salva `ana.tcg`, **então** o @ e o link `cromocard.com.br/u/ana.tcg` mudam no cartão.

## Dados

| Tabela | Colunas e enums usados | Observação |
|---|---|---|
| `users` | `name`, `username`, `email`, `email_verified`, `phone`, `role`, `created_at` | `name` obrigatório (120); `username` único (30); `phone` até 20 |
| `profiles` | `bio`, `avatar_url` | 1:1 com `users`; `bio` é `text`, sem limite no DBML (L4) |
| `addresses` | `label`, `zip_code`, `street`, `number`, `complement`, `neighborhood`, `city`, `state`, `is_primary`, `deleted_at` | obrigatórias todas menos `complement`; `state` `char(2)`; `zip_code` 9; `is_primary` default `false`; só um `label` (L7) |

## Telas (Figma)

| Tela | Frame | Requisitos | Veredito |
|---|---|---|---|
| Perfil - meu perfil | [1160-37708](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1160-37708) | R2–R4, R11 | ❌ Não bate: sem "Editar perfil" (L1); dois rótulos no endereço (L7) |
| Perfil - erros de validação | [1160-38269](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1160-38269) | R5 | ✅ Bate |
| Perfil - alterações salvas | [1160-38711](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1160-38711) | R7 | ✅ Bate |
| Perfil - alterar foto | [1160-39158](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1160-39158) | R9, R10 | ❌ Não bate: limite de 5 MB e 800x800 contra os 4 MB do ADR-050 e o 500x500 do cartão (L5); zoom e remover foto só no Figma (L6) |
| Perfil - novo endereço | [1160-39672](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1160-39672) | R12, R14 | ❌ Não bate: "Buscar CEP" só no Figma (L8); identificação "Casa / Empresa" (L7) |
| Perfil - editar endereço | [1160-40220](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1160-40220) | R13, R14 | ❌ Não bate: estilo diferente do "Novo endereço", "LOGÍSTICA SEGURADA", "Validado pelos Correios", "Casa / Trabalho" (L7–L9) |
| Perfil - remover endereço | [1160-40789](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1160-40789) | R15, R16 | ❌ Não bate: mostra a remoção do principal com o botão ativo, e o `48`, FA 5–6, não remove (L10) |

- **Diferenças com o Figma** (decisão em Lacunas e decisões): meu perfil — o `48`, FP 1–2, tem a opção "Editar perfil"
  que abre o modo de edição; no Figma, a página já está editável, com "Descartar" e "Salvar alterações" (L1). Alterar
  foto — "PNG, JPG ou WEBP (Resolução recomendada 800x800, máx. 5MB)" no modal e "Recomendado 500x500px (PNG ou JPG até
  4MB)" no cartão; o ADR-050 diz PNG, JPG ou WEBP até 4 MB (L5). Remover endereço — o frame remove o "ENDEREÇO PADRÃO"
  com "Remover endereço" ativo (L10).
- **Só no Figma** (faz sentido implementar? decisão em Lacunas e decisões): "AJUSTE DE ESCALA & ZOOM", "Enquadramento
  1:1 Circular", "Remover Foto Atual" e a lixeira do cartão (L6); "Buscar CEP", "Preenche a rua pelo CEP" e "Atualizar
  CEP" (L8); "LOGÍSTICA SEGURADA" e "Validado pelos Correios" (L9); "STATUS Colecionador" (L11); limite de 300 caracteres
  na bio (L4).
- **Conferido de novo em 29/11/2026** (Playwright, modo protótipo): nada mudou nos 7 frames desde 21/11, e os vereditos
  continuam. Também estão no Figma, sem requisito próprio: o texto auxiliar "cromocard.com.br/u/" ao lado de "Nome de
  usuário"; o "IMPORTAR NOVO ARQUIVO" e o selo "115%" do zoom (L6); no "Editar Endereço", o subtítulo "Atualize os seus
  dados de endereço", a faixa "Editando: <identificação> (Endereço Principal)" e a bandeira no "Definir como Endereço
  Principal", sem "Vem escolhido no checkout." (L9); no remover, "ENDEREÇO •", o aviso "Atenção", os selos "ENDEREÇO
  PADRÃO" e "Residencial" e o país "Brasil" (L21). No frame de erro, a borda do campo não muda e "Salvar alterações"
  continua ativo.
- **O que falta no Figma** (implementar mesmo assim, no estilo da tela): R5 erros dos outros campos e dos modais de
  endereço; R10 aviso de arquivo recusado; R16 o bloqueio da remoção do principal; R18 o erro de formato do @.

## Fora do escopo

- Seção "Conquistas" — CCD049. Seção "Acessibilidade" — CCD038.
- Alterar e-mail e senha, privacidade da coleção e cidade no perfil público — CCD051.
- Página pública do usuário (`cromocard.com.br/u/<nome de usuário>`) — CCD080 (EA-080-01) e CCD049.
- Editar perfil pelo Painel do vendedor — CCD091 (L2).
- CPF: não aparece nesta página. Ele é "visível só no BackOffice" (DBML `users.cpf`) e pedido no checkout (`72`, ADR-067).

## Lacunas e decisões

| ID | Pergunta | Decisão | Onde foi registrada |
|---|---|---|---|
| L1 | O `48`, FP 1–2, abre o modo de edição por "Editar perfil"; o Figma (`1160-37708`) já mostra os campos editáveis, sem esse botão. Qual vale? (proposta: o Figma, ajustando o caso de uso) | pendente | — |
| L2 | O ator é Cliente: o `SELLER` usa esta página ou a do Painel do vendedor (CCD091, `675-4627`)? A CCD098 diz que editar @ e telefone pelo cliente é da CCD091. E o `ADMIN`? A documentação já responde uma parte: o vendedor cadastra o endereço principal pelo Perfil (`84`, FA 5; `05`), então ele chega pelo menos aos endereços desta página | pendente | — |
| L3 | A troca do @ e o formato já vêm da documentação (R18: `04`, FP 6; `03`, FP 4). Ficam: o link público antigo deixa de funcionar ou redireciona? O @ repetido usa a mensagem do cadastro, "Este nome de usuário já está em uso" (`03`, FA 2)? O celular segue a CCD098 ("com DDD", `98`, FP 6 e FA 3–4)? O e-mail é só leitura aqui (a troca fica em "Alterar e-mail", CCD051)? | pendente | — |
| L4 | Só no Figma: limite de 300 caracteres na bio ("162 / 300 caracteres"); o DBML não limita (`text`). Faz sentido? | pendente | — |
| L5 | Foto: o cartão diz "PNG ou JPG até 4MB" e 500x500; o modal diz "PNG, JPG ou WEBP", 800x800 e 5 MB; o ADR-050 diz PNG, JPG ou WEBP até 4 MB. Qual vale? (proposta: o ADR-050, ajustando os textos do Figma) | pendente | — |
| L6 | Só no Figma: zoom ("AJUSTE DE ESCALA & ZOOM"), recorte circular 1:1, "Remover Foto Atual" e a lixeira do cartão. Faz sentido implementar? | pendente | — |
| L7 | O DBML tem um só `label` por endereço; o Figma mostra um nome ("Apartamento Bela Vista") e um tipo ("Residencial", "Escritório" no cartão; "Casa / Empresa" no novo; "Casa / Trabalho" no editar), e os modais não têm campo para o nome. O que é o `label`? Precisa de coluna nova (ADR e DER)? | pendente | — |
| L8 | Só no Figma: "Buscar CEP" que preenche o endereço. Precisa de serviço externo (provider, ADR-009) que nenhum ADR escolhe. Faz sentido implementar? | pendente | — |
| L9 | O "Editar Endereço" tem outro estilo (rótulos, ícones, "LOGÍSTICA SEGURADA", "Validado pelos Correios") que o "Novo endereço". Qual é o contrato? Pedir ao Gabriel que alinhe os dois modais | pendente | — |
| L10 | Remover o principal: o botão fica desabilitado ou a tela avisa depois do clique (e o "Remover este Endereço" do editar)? O primeiro endereço vira principal sozinho? Quem tem um endereço só nunca consegue removê-lo? | pendente | — |
| L11 | Só no Figma: "STATUS Colecionador". O que mostra (o papel: Colecionador para `CUSTOMER`, Vendedor para `SELLER`)? | pendente | — |
| L12 | A cidade do perfil público (`profiles.city`, EA-080-01) não tem campo nesta página. Onde o usuário a informa (campo novo aqui ou a cidade do endereço principal)? E o estado, que a CCD080 também mostra (`80`: "cidade e estado") e que `profiles` não tem? | pendente | — |
| L13 | A T1 (tabela `profiles` e o seed) pode entrar antes da spec ser aprovada? | Sim: só a T1, copiada do DER, que nenhuma lacuna muda; da T2 em diante, só com a spec aprovada. Decisão do PO na revisão do backend #46 (26/11/2026) | `tarefas.md` (T1) |
| L14 | O plano pedia o seed do "Gabriel", que não existe no seed | Vale a **Ana** (`ana@cromocard.dev`), com o principal "Casa" e o secundário "Studio Campinas"; o rótulo definitivo depende da L7. Decisão do PO na revisão do #46 | CA1–CA12; `plano.md` (Dados); `tarefas.md` (T1) |
| L15 | O seed também traz `city`, os perfis da Elisa e da Gabriela e o portfólio `PRIVATE`, que nenhum requisito pede | Mantém, como dados de exemplo em colunas do DER. Decisão do PO na revisão do #46 | `plano.md` (Dados) |
| L16 | Endereço já usado como entrega de um pedido pode ser editado ou excluído no lugar? (`orders.shipping_address_id` aponta para a linha) | Não: a edição grava um endereço novo e a remoção é soft delete, para o pedido manter o endereço original. A CCD072 cria o `GET` e o `POST /me/addresses`, que esta story reaproveita. Decisão do Daniel, 28/11/2026, na CCD072 (L21), validada pelo PO (Felipe Consulim, 30/11/2026) na revisão de codaqui/cromocard-workspace#77 | `48`, FA 7 |
| L17 | `users.username` é opcional no DBML, e no seed Bruno, Carla, Diego, Igor e Gabriela não têm @. O que o cartão mostra no lugar do @ e do link `cromocard.com.br/u/…`? O usuário pode apagar o @ depois de ter um? | pendente | — |
| L18 | O endereço que o comprador cadastra no checkout (`72`, "escolhe ou cadastra") é gravado em `addresses` e aparece nesta lista? Ele vira o principal quando é o primeiro? | pendente | — |
| L19 | O vendedor pode remover ou trocar o principal com anúncios ativos ou pedidos a enviar? O principal é a origem do frete e o remetente da etiqueta (ADR-067, item 3; `109`) | pendente | — |
| L20 | O @ de uma conta excluída continua ocupado (`UNIQUE` vale para as linhas excluídas, ADR-015, item 7)? Isso define se o CA3 responde `409` também para o @ de uma conta excluída | pendente | — |
| L21 | Só no Figma: o modal de remover mostra o país "Brasil", e `addresses` não tem coluna de país. Fica fixo na tela? Faz sentido? | pendente | — |
| L22 | Conflito na documentação: o ADR-015, item 4, diz que `profiles` não tem `deleted_at` (segue o pai), e o DBML e o Prisma têm. Qual vale? | pendente | — |
| L23 | O diagrama de atividades (`ccd048_editar_dados_perfil`) só tem "Editar perfil" e os dados, sem a foto e os endereços da user story. Atualizar a view com as decisões desta spec | pendente | — |
