# CCD067 — Buscar por Vendedor

- **Status:** Em implementação
- **Fase:** MVP (era Futuro Marketplace; o filtro foi desenhado no Figma em 22/11/2026, ADR-069)
- **User story:** #1335 `CCD067 - Buscar por Vendedor` (criada em 22/11/2026)
- **Caso de uso:** [67-buscar-por-vendedor.md](../../docs/Casos-De-Uso/67-buscar-por-vendedor.md) · a CCD033, que duplicava este caso de uso, foi removida em 22/11/2026 (L1, ADR-069)
- **Atores:** Visitante e Cliente (L7) · **Pré-condições:** na listagem de cartas do marketplace, que é pública
- **Data:** 2026-11-21 · **Autor:** Daniel Andrade
- **Aprovação:** Felipe Consulim (PO), em 28/11/2026; de novo em 30/11/2026, com a L6 revista

## Objetivo

> Como Cliente preciso buscar cartas por vendedor para visualizar os anúncios disponibilizados por um usuário específico.

(`user-stories.md` tem uma linha só de "Buscar por Vendedor", marcada `***`; a finalidade do `67` diz "para localizar
anúncios de um vendedor específico na plataforma".)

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
| R1 | A busca por vendedor fica na seção de busca da listagem de cartas do marketplace | Tela | `67`, Pré-condições e FP 1 (L4) |
| R2 | O cliente seleciona a opção de busca por vendedor | Ação | `67`, FP 2 (L4) |
| R3 | O cliente informa o nome do vendedor, e o sistema busca os vendedores que correspondem ao nome | Ação | `67`, FP 3–4 (L5, L6) |
| R4 | O cliente escolhe o vendedor na lista, mesmo quando ela tem um só, e o sistema localiza e exibe os anúncios ativos dele (`listings.status = ACTIVE`) | Regra | `67`, FP 5–7 (L6) |
| R5 | Sem vendedor encontrado, a tela mostra “Nenhum vendedor encontrado.” | Mensagem | `67`, FA 1 |
| R6 | Vendedor sem anúncios ativos: a tela mostra “Este vendedor não possui anúncios ativos.” | Mensagem | `67`, FA 2 |
| R7 | Só aparecem na lista usuários com papel `SELLER`, `status = ACTIVE`, sem `deleted_at` e com pelo menos um anúncio ativo com estoque | Regra | `67`, FP 4 (L6); DBML `user_role`, `user_status`, `listings` |
| R9 | O filtro é público: o visitante usa a busca por vendedor sem login, e a API não exige autenticação | Regra | `67`, Atores e Pré-condições (L7); Figma `1112-3281` |
| R8 | Cada tela desta user story fica igual ao seu frame do Figma (seção **Telas (Figma)**): layout, medidas, espaçamentos, cores, tipografia, ícones, imagens, textos e estados. | Fidelidade | Figma (frames da seção Telas); ADR-060, itens 1 e 5; `CLAUDE.md`, Figma |

## Critérios de aceite

- **CA1** (R1–R4) — **Dado** o vendedor "tiago_trocas" com um anúncio ativo e um pausado, **quando** o cliente escolhe a
  busca por vendedor, digita "tiago" e seleciona "tiago_trocas", **então** vê só o anúncio ativo.
- **CA2** (R5) — **Dado** nenhum vendedor com "zzz" no nome, **quando** o cliente busca "zzz", **então** a tela mostra “Nenhum
  vendedor encontrado.”
- **CA3** (R6) — **Dado** um vendedor escolhido na lista, **quando** os anúncios dele deixam de estar ativos antes de a lista
  de anúncios carregar, **então** a tela mostra “Este vendedor não possui anúncios ativos.”
- **CA4** (R7) — **Dado** um `CUSTOMER` chamado "tiago", **quando** o cliente busca "tiago", **então** esse usuário não aparece
  entre os vendedores.
- **CA5** (R8 de Fidelidade) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print
  da lista de vendedores aberta no filtro "Vendedor" é comparado lado a lado com o frame `1226-1280`, **então** não há
  diferença de layout, medida, espaçamento, cor, fonte, texto, ícone ou imagem; e em 375, 768 e 1024 px o mesmo design se
  adapta sem quebra, corte nem rolagem horizontal.
- **CA6** (R8 de Fidelidade) — Idem ao CA5, com o Explorar e o filtro "Vendedor: Todos" na linha de filtros e o frame
  `1112-3281` (e `1112-3674`, sem resultados).
- ~~**CA7**~~ removido em 22/11/2026: a L4 escolheu o filtro no Explorar, não o caminho da busca global.
- ~~**CA8**~~ removido em 22/11/2026: a L4 escolheu o filtro no Explorar, não o caminho do perfil público.
- **CA9** (R8) — Idem ao CA5, com os frames `1226-1576` ("Nenhum vendedor encontrado."), `1226-1862` (anúncios do vendedor,
  com o chip "Vendedor: tiago_trocas ✕") e `1226-2142` ("Este vendedor não possui anúncios ativos.").

- **CA10** (R4) — **Dado** um único vendedor com "trocas" no nome de usuário, **quando** o cliente busca "trocas", **então**
  a lista mostra esse vendedor e os anúncios só são filtrados depois que o cliente o seleciona.
- **CA11** (R7) — **Dado** os vendedores "tiago_trocas" (`ACTIVE`), "tiago_susp" (`SUSPENDED`), "tiago_bloq" (`BLOCKED`) e
  "tiago_excl" (excluído), **quando** alguém busca "tiago", **então** só "tiago_trocas" aparece.
- **CA12** (R9) — **Dado** um visitante sem login, **quando** ele abre o filtro "Vendedor" e busca "tiago", **então** vê a
  lista de vendedores e os anúncios do escolhido, sem ser mandado para o login.
- **CA13** (R7) — **Dado** os vendedores ativos "tiago_trocas" (com anúncio ativo) e "tiago_novo" (só com anúncio pausado),
  **quando** alguém busca "tiago", **então** só "tiago_trocas" aparece.

## Dados

| Tabela | Colunas e enums usados | Observação |
|---|---|---|
| `users` | `name`, `username`, `role` (`user_role.SELLER`), `status`, `deleted_at` | `username` único (L5) |
| `listings` | `seller_id`, `card_id`, `condition_id`, `price`, `status` (`listing_status.ACTIVE`), `deleted_at` | só ativos |
| `cards` | `name`, `front_image_url`, `album_id` | cartão do anúncio |

## Telas (Figma)

O filtro "Vendedor" foi desenhado no Explorar marketplace em 22/11/2026 (L4).

| Tela | Frame | Requisitos | Veredito |
|---|---|---|---|
| Público - Explorar marketplace, com o filtro "Vendedor: Todos" | [1112-3281](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1112-3281) · sem resultados [1112-3674](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1112-3674) | R1, R2 | ✅ Bate |
| Público - Explorar marketplace - buscar vendedor (lista com cidade e anúncios ativos) | [1226-1280](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1226-1280) | R3, R7 | ✅ Bate |
| Público - Explorar marketplace - nenhum vendedor encontrado | [1226-1576](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1226-1576) | R5 | ✅ Bate |
| Público - Explorar marketplace - anúncios do vendedor | [1226-1862](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1226-1862) | R4 | ✅ Bate |
| Público - Explorar marketplace - vendedor sem anúncios | [1226-2142](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1226-2142) | R6 | ✅ Bate |

- **Diferenças com o Figma:** nenhuma.
- **Só no Figma:** o chip "Vendedor: <nome> ✕" nos filtros ativos, para desfazer o filtro (incluído no caso de uso, FP 6).

## Fora do escopo

- Busca global — CCD002; perfil público do vendedor — CCD080 (EA-080-01).
- Detalhe do anúncio — CCD079, CCD080 e CCD072.
- Explorar marketplace, filtros e ordenação — CCD078 e CCD068.

## Lacunas e decisões

| ID | Pergunta | Decisão | Onde foi registrada |
|---|---|---|---|
| L1 | **Duplicidade:** "Buscar por Vendedor" está no `67` e no `33` (CCD033, #166). Diferenças: o `33` exige login e traz os anúncios "cadastrados", com a mensagem "Nenhum resultado encontrado"; o `67` não exige login, traz os anúncios ativos, lista os vendedores antes e tem duas mensagens. Qual caso de uso fica? (proposta: manter o `67` e cancelar o `33`) | A CCD033 foi removida do projeto em 22/11/2026 e esta spec fica com a funcionalidade | ADR-069 |
| L2 | O caso de uso não tem user story no board. Criar a user story ou usar a #166 da CCD033 (que no board se chama "Ordenar Coleção")? | Criada a user story #1335 `CCD067 - Buscar por Vendedor` em 22/11/2026 | cabeçalho desta spec |
| L3 | O arquivo `67` não tem marcador de fase, mas a linha "Buscar por Vendedor" de `user-stories.md` está marcada `***` e a CCD067 não está na fatia mínima do ADR-027. A fase é Futuro Marketplace? | MVP desde 22/11/2026: o filtro foi desenhado no Figma | ADR-069; `user-stories.md` |
| L4 | O Figma não tem a opção de busca por vendedor no Explorar. O caminho é a busca global → "Ver perfil" → anúncios ativos no perfil público (`1112-3970`, `1160-1396`), ou uma opção nova no Explorar (falta o desenho)? (proposta: o caminho que o Figma já tem) | Opção nova no Explorar: o filtro "Vendedor" na linha de filtros, desenhado em 22/11/2026 (`1112-3281`, `1226-1280`, `1226-1576`, `1226-1862`, `1226-2142`) | `67`, FP 2–6; Figma |
| L5 | "Nome do vendedor" é o nome de usuário ou o nome completo (`users.name`)? O perfil público nunca mostra o nome completo (EA-080-01). (proposta: só `username`) | Só o nome de usuário (`username`), como mostra a lista do Figma | `67`, FP 4; Figma `1226-1280` |
| L6 | Entre o FP 4 (vendedores encontrados) e o FP 5 (anúncios "do vendedor selecionado") falta o passo em que o cliente escolhe o vendedor. Com um vendedor só, a lista abre direto? Vendedor suspenso aparece? (proposta: o cliente escolhe na lista; só `status = ACTIVE`) | O cliente sempre escolhe na lista, mesmo com um só vendedor, como no Figma `1226-1280`; só aparecem `SELLER` com `status = ACTIVE` e sem `deleted_at`. Decisão do PO (Felipe, 28/11/2026). Revista em 30/11/2026: a lista também exige pelo menos um anúncio ativo com estoque; "Este vendedor não possui anúncios ativos." fica para os anúncios que acabam entre a busca e a escolha. Decisão do PO (Felipe, 30/11/2026) | `67`, FP 4–6 |
| L7 | Os frames do filtro são do Explorar marketplace público (topo com "Entrar" e "Criar conta grátis"), mas o ator do `67` era só o Cliente. O visitante pode usar o filtro? | Sim: o filtro é público e a API não exige login. Decisão do PO (Felipe, 28/11/2026) | `67`, Atores e Pré-condições |
