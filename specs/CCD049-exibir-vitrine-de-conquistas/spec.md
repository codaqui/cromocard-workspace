# CCD049 — Exibir Vitrine de Conquistas

- **Status:** Rascunho
- **Fase:** MVP
- **User story:** #1254 `CCD049 - Exibir Vitrine de Conquistas` (criada em 22/11/2026)
- **Caso de uso:** [49-exibir-vitrine-de-conquistas.md](../../docs/Casos-De-Uso/49-exibir-vitrine-de-conquistas.md)
- **Atores:** Cliente (dono do perfil); Visitante e Cliente veem a vitrine no perfil público · **Pré-condições:** autenticado e com perfil cadastrado (para o próprio perfil)
- **Data:** 2026-11-21 · **Autor:** Daniel Andrade · **Decisões das lacunas:** 2026-12-01, Gabriel Nascimento
- **Aprovação:** — (as decisões L1 a L13 são do Gabriel e aguardam a validação do PO; a aprovação do PR #139 pelo Lucas não é a do PO; o ADR-091 segue Proposto)

## Objetivo

> Como Cliente preciso que as medalhas/badges que eu ganhei (ex: "Colecionador Veterano") fiquem em destaque na página pública do meu perfil.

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
| R1 | A vitrine do próprio perfil exige login (`401` sem token); a vitrine do perfil público não exige login | Permissão | `49`, Pré-condições; user story (página pública); EA-080-01 |
| R2 | As conquistas obtidas são as linhas de `user_achievements` do usuário, não excluídas, cujas `achievements` não estão excluídas | Regra | `49`, FP 2; DBML `achievements`, `user_achievements` |
| R3 | Na página "Perfil" (CCD048), a seção "🏅 Conquistas" mostra a vitrine do usuário | Tela | `49`, FP 1 e FP 3; Figma `1160-37708` |
| R4 | Cada conquista aparece num cartão com ícone, nome e descrição; o ícone é o emoji guardado em `achievements.icon_url`, mostrado como texto | Tela | `49`, FP 3; DBML `achievements.icon_url`, `name`, `description`; ADR-091 (L5); Figma `1160-37708`, `1160-1396` |
| R5 | No perfil público do usuário, a seção "Conquistas" mostra só as conquistas obtidas, sem o contador | Tela | `49`, FA 4; user story (destaque na página pública); EA-080-01; Figma `1160-1396` |
| R6 | Selecionar uma conquista abre uma janela com nome, descrição, critério e a data em que foi obtida, ou "Ainda não obtida" | Ação | `49`, FP 4–5 (L6) |
| R7 | No próprio perfil, sem nenhuma conquista obtida, a seção mostra "Nenhuma conquista obtida" no lugar do contador, e as cinco continuam apagadas | Estado | `49`, FA 1 (L7) |
| R8 | Conquista que deixou de existir (`achievements.deleted_at`): a janela mostra "Os detalhes desta conquista não podem ser exibidos." | Mensagem | `49`, FA 2 (L7); ADR-015 |
| R9 | O perfil público de usuário inexistente, excluído, suspenso ou bloqueado responde "Perfil não encontrado" (`404`) e não mostra a vitrine; o perfil é achado pelo id do usuário, como na CCD080 | Regra | ADR-015, item 8; EA-080-01 (L10 da CCD080); L10 |
| R10 | Cada tela desta user story fica igual ao seu frame do Figma (seção **Telas (Figma)**): layout, medidas, espaçamentos, cores, tipografia, ícones, imagens, textos e estados | Fidelidade | Figma (`1160-37708`, `1160-1396`); ADR-060, itens 1 e 5; ADR-070; `CLAUDE.md`, Figma |
| R11 | No próprio perfil, a vitrine mostra as conquistas ativas da plataforma (as cinco, enquanto nenhuma for excluída): as obtidas em destaque, as não obtidas apagadas, e o contador "<obtidas> de <total> • aparecem no seu perfil público" | Tela | `49`, FP 3 (L3, L13); Figma `1160-37708` |
| R12 | As conquistas da plataforma são cinco, nesta ordem: "Primeiro álbum" (Adicionou o primeiro álbum), "Álbum completo" (Completou um álbum), "100 cartas" (Marcou 100 cartas como possuo), "Primeiro grupo" (Entrou num grupo da comunidade) e "Veterano" (1 ano na CromoCard), com o critério em `achievements.criteria` | Regra | `49`, FP 2 e FP 3 (L2, L9); ADR-091 |
| R13 | Uma vez por dia, o sistema concede a cada usuário ativo (status `ACTIVE` e não excluído) as conquistas cujo critério ele atingiu, contando só coleção, álbuns, cartas e grupos ativos, sem duplicar e sem retirar as já concedidas | Regra | `49`, FA 3 (L1, L11, L12); ADR-091; ADR-010; ADR-015, item 6 |
| R14 | No perfil público, sem nenhuma conquista obtida, a seção "Conquistas" não aparece | Estado | `49`, FA 4 (L4) |
| R15 | A coleção privada (CCD051) não esconde as conquistas do perfil público | Regra | `49`, FA 4 (L8) |

## Critérios de aceite

- **CA1** (R2–R4, R12) — **Dado** Gabriel com 3 conquistas obtidas, **quando** abre "Perfil", **então** a seção "🏅 Conquistas" mostra as 3 em destaque, cada uma com o emoji, o nome e a descrição.
- **CA2** (R5, R15) — **Dado** tiago_trocas com 3 conquistas obtidas e a coleção privada, **quando** um visitante abre o perfil público dele, **então** a seção "Conquistas" mostra só as 3 obtidas, sem o contador e sem login.
- **CA3** (R6) — **Dado** a vitrine com "Álbum completo" obtida em 10/11/2026, **quando** o usuário seleciona a conquista, **então** uma janela mostra o nome, a descrição, o critério e "Obtida em 10/11/2026"; **e** ao selecionar uma não obtida, a janela mostra "Ainda não obtida".
- **CA4** (R7) — **Dado** um usuário sem conquistas, **quando** ele abre "Perfil", **então** a seção mostra as cinco apagadas e "Nenhuma conquista obtida" no lugar do contador.
- **CA5** (R8) — **Dado** uma conquista excluída depois que a página abriu, **quando** o usuário a seleciona, **então** a janela mostra "Os detalhes desta conquista não podem ser exibidos.".
- **CA6** (R2) — **Dado** uma linha de `user_achievements` com `deleted_at` preenchido, **quando** a vitrine carrega, **então** essa conquista aparece como não obtida no próprio perfil e não aparece no perfil público.
- **CA7** (R1) — **Dado** um visitante sem login, **quando** chama a rota das conquistas do próprio perfil, **então** recebe `401`.
- **CA8** (R9) — **Dado** uma conta excluída, suspensa ou bloqueada, **quando** alguém abre o perfil público dela, **então** recebe "Perfil não encontrado" e a vitrine não aparece.
- **CA9** (R10) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print da seção "🏅 Conquistas" é comparado lado a lado com o do frame `1160-37708` (meu perfil), **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA10** (R10) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print da seção "Conquistas" é comparado lado a lado com o do frame `1160-1396` (perfil público do usuário), **então** não há diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem horizontal.
- **CA11** (R11, R12) — **Dado** Gabriel com "Primeiro álbum", "Álbum completo" e "100 cartas", **quando** abre "Perfil", **então** a vitrine mostra as cinco na ordem de R12, "Primeiro grupo" e "Veterano" apagadas, e o contador "3 de 5 • aparecem no seu perfil público".
- **CA12** (R13) — **Dado** um usuário com um álbum na coleção e sem conquistas, **quando** o job diário roda duas vezes, **então** ele tem uma única linha de "Primeiro álbum" em `user_achievements`; **e** se depois ele remover o álbum, a conquista continua.
- **CA13** (R13) — **Dado** um usuário com a conta criada há 366 dias, 100 cartas como possuo e membro de um grupo, **quando** o job roda, **então** ele ganha "Veterano", "100 cartas" e "Primeiro grupo"; **e** um usuário excluído não ganha nenhuma.
- **CA14** (R14) — **Dado** um usuário sem conquistas, **quando** um visitante abre o perfil público dele, **então** a seção "Conquistas" não aparece.
- **CA15** (R13) — **Dado** um usuário suspenso com um álbum na coleção e outro, ativo, cujo único álbum da coleção é de um álbum do catálogo excluído, **quando** o job roda, **então** nenhum dos dois ganha "Primeiro álbum".
- **CA16** (R11) — **Dado** a conquista "Veterano" excluída do catálogo e Gabriel com 3 obtidas, **quando** ele abre "Perfil", **então** a vitrine mostra 4 conquistas e o contador "3 de 4 • aparecem no seu perfil público".

## Dados

| Tabela | Colunas e enums usados | Observação |
|---|---|---|
| `achievements` | `id`, `name`, `description`, `icon_url`, `criteria`, `created_at`, `deleted_at` | `name` único (90); `description` (255) e `criteria` (255) obrigatórias; `icon_url` guarda o emoji (ADR-091) |
| `user_achievements` | `user_id`, `achievement_id`, `created_at`, `deleted_at` | PK composta; `created_at` = quando a conquista foi obtida |
| `users` | `username`, `status`, `created_at`, `deleted_at` | perfil público pelo id (`/profiles/:userId`, CCD080); conta excluída, suspensa ou bloqueada não aparece; `created_at` para o "Veterano" |
| `user_albums` | `collection_id`, `progress_percentage`, `deleted_at` | critérios "Primeiro álbum" e "Álbum completo" (só leitura) |
| `collection_cards` | `collection_id`, `status` (`OWNED`, `DUPLICATE`), `deleted_at` | critério "100 cartas" (só leitura) |
| `group_members` | `user_id`, `deleted_at` | critério "Primeiro grupo" (só leitura) |
| `collections` | `user_id` | liga o usuário aos álbuns e cartas (só leitura) |

## Telas (Figma)

| Tela | Frame | Requisitos | Veredito |
|---|---|---|---|
| Perfil - meu perfil (seção "🏅 Conquistas") | [1160-37708](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1160-37708) | R3, R4, R11, R12 | ✅ Bate (as não obtidas apagadas e o contador entram pela L3) |
| Público - Perfil público do usuário (seção "Conquistas") | [1160-1396](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1160-1396) | R4, R5 | ✅ Bate |

- **O que falta no Figma** (implementar mesmo assim, no estilo da tela): R6 a janela de detalhes da conquista; R7 "Nenhuma
  conquista obtida" no lugar do contador; R8 o aviso de conquista indisponível na janela; R14 o perfil público sem a seção.

## Fora do escopo

- O resto da página "Perfil" — CCD048. O resto do perfil público (dados, vendas, anúncios) — CCD080 (EA-080-01).
- Denunciar o perfil — CCD050.
- Compartilhar uma conquista no Instagram ou WhatsApp — user story "Compartilhar Conquista Externa" (fase Futuro).
- Avisar o usuário quando ganha uma conquista (notificação ou destaque de "nova"): nenhum caso de uso pede.
- Cadastro de conquistas pelo BackOffice: as cinco vêm do seed.

## Lacunas e decisões

| ID | Pergunta | Decisão | Onde foi registrada |
|---|---|---|---|
| L1 | Como e quando o usuário ganha uma conquista? O caso de uso só diz que o sistema "identifica as conquistas obtidas"; nenhum caso de uso grava `user_achievements` | Um job diário (ADR-010) confere os critérios das cinco e concede as atingidas, sem duplicar e sem retirar as já concedidas. Decisão do Gabriel, 01/12/2026 | `49`, FA 3; ADR-091; R13 |
| L2 | Quais conquistas existem? O Figma mostra 5; a user story cita "Colecionador Veterano". O que vai em `criteria`? | As 5 do Figma, com os nomes e descrições do Figma ("Veterano" cobre o exemplo da user story); `criteria` guarda a regra em texto (ADR-091, item 2). Decisão do Gabriel, 01/12/2026 | `49`, FP 2; ADR-091; R12 |
| L3 | Só no Figma (`1160-37708`): as conquistas não obtidas, apagadas, e o contador "3 de 5 • aparecem no seu perfil público". Faz sentido implementar? | Sim, como no Figma, só no próprio perfil; o perfil público mostra só as obtidas. Decisão do Gabriel, 01/12/2026 | `49`, FP 3 e FA 4; R11, R5 |
| L4 | O perfil público sem conquistas esconde a seção ou mostra "Nenhuma conquista obtida"? | Esconde a seção. Decisão do Gabriel, 01/12/2026 | `49`, FA 4; R14 |
| L5 | Ícone: emoji, como no Figma, ou imagem em `icon_url`, como no DBML? | Emoji gravado em `icon_url`, sem mudar o DBML. Decisão do Gabriel, 01/12/2026 | ADR-091, item 5; R4 |
| L6 | Quais detalhes a conquista mostra ao ser selecionada e em que formato? | Uma janela (modal) com nome, descrição, critério e "Obtida em <data>" ou "Ainda não obtida". Decisão do Gabriel, 01/12/2026 | `49`, FP 5; R6 |
| L7 | O estado "Nenhuma conquista obtida" e o aviso de conquista indisponível não têm frame, e o aviso não tem texto exato | Ficam no estilo da própria tela, sem esperar frame; o aviso é "Os detalhes desta conquista não podem ser exibidos.". Decisão do Gabriel, 01/12/2026 | `49`, FA 1 e FA 2; R7, R8 |
| L8 | Coleção privada (CCD051) esconde as conquistas do perfil público? | Não: a conquista é do perfil, não da coleção. Decisão do Gabriel, 01/12/2026 | `49`, FA 4; R15 |
| L9 | Ordem das conquistas na vitrine | A ordem fixa do seed, a mesma do Figma, nos dois perfis. Decisão do Gabriel, 01/12/2026 | `49`, FP 3 e FA 4; R12 |
| L10 | O plano previa o perfil público pelo @ (`/profiles/:username`), mas a CCD080 já implementou `GET /profiles/:userId` (PR backend #87). Qual identificador vale? | O id do usuário, como na CCD080: `GET /profiles/:userId/achievements`. Decisão do Gabriel, 01/12/2026 | R9; plano (contrato) |
| L11 | O job considera conta suspensa ou bloqueada como ativa? | Não: só status `ACTIVE` e não excluída ganha conquista; voltando a `ACTIVE`, o próximo job concede. Decisão do Gabriel, 01/12/2026 | `49`, FA 3; ADR-091, item 2; R13, CA15 |
| L12 | Álbum do catálogo, carta, coleção ou grupo excluídos contam para os critérios? | Não: só contam registros ativos com o pai ativo (ADR-015, item 6); "100 cartas" conta linhas, não `quantity`. Decisão do Gabriel, 01/12/2026 | `49`, FA 3; ADR-091, item 2; R13, CA15 |
| L13 | Conquista excluída do catálogo antes de a página abrir aparece no próprio perfil? | Não: some, e o total do contador cai (R2). Decisão do Gabriel, 01/12/2026 | `49`, FP 3; R11, CA16 |
