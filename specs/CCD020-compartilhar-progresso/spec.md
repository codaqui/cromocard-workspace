# CCD020 — Compartilhar Progresso

- **Status:** Em implementação
- **Fase:** MVP
- **User story:** #126 `CCD020 -Compartilhar Progresso`
- **Caso de uso:** [20-compartilhar-progresso.md](../../docs/Casos-De-Uso/20-compartilhar-progresso.md) · complemento: [escopo-adicional.md](../../docs/Casos-De-Uso/escopo-adicional.md), EA-020-01
- **Atores:** Cliente · **Pré-condições:** cliente autenticado, com um álbum com progresso registrado
- **Data:** 2026-11-21 · **Autor:** Daniel Andrade
- **Aprovação:** Daniel Andrade, em 01/12/2026, com as decisões de Lucca Rocha; sem a validação do PO, por falta de tempo

## Objetivo

> Como Cliente preciso compartilhar o progresso do meu álbum para mostrar a outras pessoas o andamento da minha coleção.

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
| R1 | Compartilhar exige login: sem token, `401`; o `ADMIN` recebe `403`. O cliente só compartilha álbuns da própria coleção: álbum fora da coleção dele responde `404` | Permissão | `20`, Pré-condições; ADR-005, item 4; ADR-011 (L11) |
| R2 | O botão "Compartilhar progresso", no cabeçalho do detalhe do álbum, abre o modal "COMPARTILHAR PROGRESSO DO ÁLBUM", com "Mostre o andamento da sua coleção para a comunidade" e "Gere o cartão para as redes sociais, compartilhe o link do álbum ou mostre o QR Code." | Ação | `20`, FP 1; Figma `1160-23696`, `1160-25301` |
| R3 | O modal gera o cartão com as estatísticas atuais do álbum: título, "Colecionador: @<nome de usuário>", "<n>% Concluído", "(<x> de <total> cartas)", "Faltam <y> cartas para completar" e os totais "<x> no álbum (<n>%)", "<y> faltantes" e "<z> repetidas" | Tela | `20`, FP 2; Figma `1160-25301` |
| R4 | O modal gera o link público do álbum, `/u/<nome de usuário>/albuns/<id do álbum>`, com "Copiar Link" e o aviso "Qualquer pessoa com o link vê o progresso do álbum." | Ação | `20`, FP 2 e FP 3; Figma `1160-25301` (L6) |
| R5 | O cliente escolhe o meio: copiar o link, WhatsApp, X ou Facebook (links de compartilhamento de cada rede numa nova aba, sem SDK) ou "Compartilhar Link Público" (compartilhamento nativo do navegador; sem suporte, copia o link) | Ação | `20`, FP 3; Figma `1160-25301` (L2) |
| R6 | Depois de copiar, o botão troca para "Link copiado" por 2 segundos; nas redes, a janela da rede abrindo confirma | Mensagem | `20`, FP 4 (L9) |
| R7 | Com o álbum em 0%, "Compartilhar progresso" abre antes o alerta "Compartilhar um álbum vazio?", com "O álbum "<título>" ainda está em 0%: nenhuma carta foi marcada como possuo. Quer compartilhar mesmo assim?"; "Cancelar" e "✕" fecham sem compartilhar, e "Compartilhar mesmo assim" abre o modal | Regra | `20`, FA 1; Figma `1160-26693` |
| R8 | A opção "Mostrar as cartas faltantes na página do link" ("Lista as <y> cartas que faltam para completar o álbum.") é salva ao mudar ("Salvo automaticamente"); ligada, quem abre o link vê a lista das faltantes | Ação | EA-020-01; Figma `1160-25301`; DBML `user_albums.show_missing_on_share` (default `true`); ADR-088 (L8) |
| R9 | Quem abre o link, mesmo sem login, vê a página pública do progresso do álbum, no estilo do site: o cartão do modal e, com a opção ligada, a lista das faltantes | Tela | `20`, FP 5; Figma `1160-25301` (L10) |
| R10 | "Fechar" e "✕" fecham o modal | Ação | Figma `1160-25301` |
| R11 | Cada tela desta user story fica igual ao seu frame do Figma (seção **Telas (Figma)**): layout, medidas, espaçamentos, cores, tipografia, ícones, imagens, textos e estados | Fidelidade | Figma (frames `1160-23696`, `1160-25301`, `1160-26693`); ADR-060, itens 1 e 5; `CLAUDE.md`, Figma |
| R12 | "Baixar imagem" gera um PNG do cartão no navegador | Ação | `20`, FP 2 e FP 3 (L1) |
| R13 | O "QR Code Rápido" mostra o QR do link público, gerado no navegador; "Ampliar QR" abre o código maior | Tela | `20`, FP 2 (L3) |
| R14 | O cartão mostra o "VALOR ESTIMADO" do álbum (regra da CCD007, L5) e os "DESTAQUES DA COLEÇÃO NO CARD": as três cartas possuídas de maior preço médio | Tela | `20`, FP 2; EA-007-01 (L4) |
| R15 | O cartão mostra "Atualizado <quando>" com a última mudança do progresso do álbum (`user_albums.updated_at`) | Tela | `20`, FP 2 (L5) |
| R16 | Com a coleção privada (`collections.is_public = false`), o link e as opções de compartilhamento ficam desabilitados com "Ligue Coleção pública para compartilhar", e o link aberto por outra pessoa responde `404`; sem nome de usuário, o modal pede para defini-lo no Perfil | Regra | `20`, Pré-condições, FA 2 e FA 3 (L7; CCD012, L10) |

## Critérios de aceite

- **CA1** (R2, R3, R4) — **Dado** um álbum com 44 de 54 cartas, **quando** o cliente seleciona "Compartilhar progresso",
  **então** o modal abre com o cartão do álbum (título, "Colecionador: @<nome de usuário>", percentual, "(44 de 54
  cartas)", "Faltam 10 cartas para completar" e os três totais) e o link público com "Copiar Link".
- **CA2** (R5, R6) — **Dado** o modal aberto, **quando** o cliente seleciona "Copiar Link", **então** o link vai para a
  área de transferência e o botão mostra "Link copiado" por 2 segundos.
- **CA3** (R5, R6) — **Dado** o modal aberto, **quando** o cliente seleciona "Compartilhar Link Público", **então** abre o
  compartilhamento nativo do navegador com o link e, sem suporte, o link vai para a área de transferência com "Link
  copiado"; **quando** seleciona WhatsApp, X ou Facebook, **então** a rede abre numa nova aba com o link.
- **CA4** (R7) — **Dado** um álbum em 0%, **quando** o cliente seleciona "Compartilhar progresso", **então** vê o alerta
  "Compartilhar um álbum vazio?" com o título do álbum; **quando** seleciona "Cancelar", **então** o alerta fecha e nada é
  compartilhado.
- **CA5** (R7) — **Dado** o alerta de álbum vazio aberto, **quando** o cliente seleciona "Compartilhar mesmo assim",
  **então** o modal de compartilhamento abre com 0%.
- **CA6** (R8, R9) — **Dado** a opção "Mostrar as cartas faltantes na página do link" ligada, **quando** um visitante sem
  login abre o link, **então** vê o progresso e a lista das cartas faltantes; **dado** a opção desligada, **então** vê só
  o progresso.
- **CA7** (R8) — **Dado** o cliente desliga a opção e fecha o modal, **quando** abre o modal de novo, **então** a opção
  continua desligada, sem precisar de botão de salvar.
- **CA8** (R10) — **Dado** o modal aberto, **quando** o cliente seleciona "Fechar" ou "✕", **então** o modal fecha e a
  página do álbum continua como estava.
- **CA9** (R1) — **Dado** um visitante sem login, **quando** chama a rota que gera o link, **então** recebe `401`; **dado**
  um cliente logado, **quando** pede o link de um álbum fora da coleção dele, **então** recebe `404`.
- **CA10** (R11) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é
  comparado lado a lado com o print do frame `1160-23696`, **então** não há diferença de layout, medida, espaçamento, cor,
  fonte, texto, ícone ou imagem no botão "Compartilhar progresso" do cabeçalho; e em 375, 768 e 1024 px o mesmo design se
  adapta sem quebra, corte nem rolagem horizontal.
- **CA11** (R11) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é
  comparado lado a lado com o print do frame `1160-25301`, **então** não há diferença de layout, medida, espaçamento, cor,
  fonte, texto, ícone ou imagem no modal de compartilhar; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra,
  corte nem rolagem horizontal.
- **CA12** (R11) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é
  comparado lado a lado com o print do frame `1160-26693`, **então** não há diferença de layout, medida, espaçamento, cor,
  fonte, texto, ícone ou imagem no alerta de álbum vazio; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra,
  corte nem rolagem horizontal.
- **CA13** (R16) — **Dado** um cliente com a coleção privada, **quando** abre "Compartilhar progresso", **então** o link e as redes estão desabilitados com "Ligue Coleção pública para compartilhar"; **dado** o link aberto por um visitante, **então** a página responde que não foi encontrada.
- **CA14** (R8, R9) — **Dado** a opção "Mostrar as cartas faltantes" desligada, **quando** um visitante abre o link, **então** vê o progresso sem a lista das faltantes.
- **CA15** (R14) — **Dado** um álbum com cartas possuídas de preços médios diferentes, **quando** o cliente abre o modal, **então** os destaques mostram as três de maior preço médio.

## Dados

| Tabela | Colunas e enums usados | Observação |
|---|---|---|
| `user_albums` | `collection_id`, `album_id`, `progress_percentage`, `show_missing_on_share`, `updated_at`, `deleted_at` | progresso do álbum (regras da CCD019); `show_missing_on_share` (default `true`) guarda a opção das faltantes (L8, ADR-088); `updated_at` dá o "Atualizado <quando>" (L5) |
| `albums` | `title`, `total_cards` | título e total no cartão |
| `collection_cards` | `card_id`, `status` (`OWNED`, `MISSING`, `DUPLICATE`), `quantity`, `deleted_at` | totais e lista das faltantes |
| `cards` | `album_id`, `name`, `number`, `front_image_url` | lista das faltantes na página do link e os destaques do cartão |
| `price_history` | `card_id`, `price`, `reference_date`, `deleted_at` | preço médio dos últimos 30 dias: valor estimado e as três cartas em destaque (regra da CCD007, L5) |
| `users` | `username` | "Colecionador: @<nome de usuário>" e o caminho do link |
| `collections` | `is_public`, `share_link` | privacidade e link da coleção (CCD012); `is_public` governa também o link do álbum (L7) |
| `profiles` | `portfolio_privacy` (`privacy`: `PUBLIC`, `PRIVATE`) | não governa o link do álbum: fica com o perfil (L7) |

O link do álbum usa o id do álbum, sem coluna nova (L6); a opção "Mostrar as cartas faltantes" fica na coluna nova
`user_albums.show_missing_on_share` (L8, ADR-088).

## Telas (Figma)

| Tela | Frame | Requisitos | Veredito |
|---|---|---|---|
| Álbuns - detalhe do álbum (botão "Compartilhar progresso") | [1160-23696](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1160-23696) | R2 | ✅ Bate |
| Álbuns - compartilhar progresso | [1160-25301](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1160-25301) | R2–R5, R8–R10, R12–R16 | ⚠️ Bate com as decisões de 30/11/2026 (link com o id do álbum, L6), mas o frame ainda não tem os botões de WhatsApp, X e Facebook e "Baixar imagem" (L1, L2) nem o estado da coleção privada (L7): o Gabriel ajusta o frame; até lá, seguem o estilo da tela |
| Álbuns - compartilhar álbum vazio | [1160-26693](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1160-26693) | R7 | ✅ Bate |

- O `EA-020-01` cita o frame `1160-6346`, que não está mais no índice; a opção "Mostrar as cartas faltantes" hoje está no
  modal `1160-25301`.
- No alerta `1160-26693`, o exemplo cita "Legend of Blue Eyes" sobre a página da Copa do Mundo 2026: é dado de exemplo; a
  tela mostra o título do álbum aberto (R7).
- **Diferenças com o Figma** (decisão em Lacunas e decisões): modal — o FP 2 pede "imagem ou link" e o FP 3 "rede social,
  link direto"; o modal não tem "Baixar imagem" nem botões de rede social, que o modal de compartilhar coleção (`1160-9616`)
  tem (L1, L2).
- **Só no Figma** (faz sentido implementar? decisão em Lacunas e decisões): modal — "QR Code Rápido", "Escaneamento em
  encontros e ligas." e "Ampliar QR" (L3); "VALOR ESTIMADO" e "DESTAQUES DA COLEÇÃO NO CARD" / "3 cartas em destaque" (L4);
  "Atualizado hoje às 14:32" (L5).
- **O que falta no Figma** (implementar mesmo assim, no estilo da tela): R5 e R12 os botões das redes e "Baixar imagem"
  (L1, L2); R6 a mensagem de sucesso (L9); R9 a página pública que o link abre (L10); R13 o QR ampliado (L3); R16 o estado
  da coleção privada e o pedido de nome de usuário (L7).
- **Onde ficou no código (01/12/2026), no estilo da tela:** WhatsApp, X, Facebook e "Baixar imagem" no rodapé do modal,
  à esquerda de "Fechar"; o aviso da coleção privada ou do nome de usuário entre o cartão e o link, com o botão para
  Configurações ou para o Perfil; a página do link usa o cartão do modal e, abaixo, a grade das faltantes (L10, L16).

## Fora do escopo

- Compartilhar a coleção inteira — CCD012.
- Ligar ou desligar "Coleção pública" — CCD051 (Configurações).
- Calcular o progresso — CCD019.
- "Comprar Faltantes" e a grade de cartas que aparecem atrás do modal — CCD013 e marketplace.

## Lacunas e decisões

| ID | Pergunta | Decisão | Onde foi registrada |
|---|---|---|---|
| L1 | O FP 2 fala em gerar "uma imagem ou link". O modal mostra o cartão, mas não tem como baixar a imagem (o de compartilhar coleção tem "Baixar imagem"). Gerar o arquivo de imagem do cartão? | Sim: "Baixar imagem" gera um PNG do cartão no navegador, sem servidor (como na CCD012, L7). Lucca Rocha, 30/11/2026 | `20`, FP 2 e FP 3; R12 |
| L2 | O FP 3 fala em "rede social, link direto". O modal só tem "Copiar Link" e "Compartilhar Link Público". O que este botão faz? (proposta: o compartilhamento nativo do navegador, com o link; sem suporte, copia o link) Acrescentar WhatsApp, X e Facebook, como no compartilhar coleção? | WhatsApp, X e Facebook pelos links de compartilhamento de cada rede numa nova aba, sem SDK; "Compartilhar Link Público" usa o compartilhamento nativo do navegador e, sem suporte, copia o link. Lucca Rocha, 30/11/2026 | `20`, FP 3 e FP 4; R5 |
| L3 | "QR Code Rápido", com "Ampliar QR", só existe no Figma: faz sentido implementar? | Sim: o QR do link público é gerado no navegador; "Ampliar QR" mostra o código maior num modal. Lucca Rocha, 30/11/2026 | `20`, FP 2; R13 |
| L4 | "VALOR ESTIMADO" (EA-007-01) e "DESTAQUES DA COLEÇÃO NO CARD" ("3 cartas em destaque") só existem no Figma: faz sentido implementar? Quais três cartas? (proposta: as três possuídas de maior preço médio) | Sim: o "VALOR ESTIMADO" do álbum com a regra da CCD007 (L5); os destaques são as três cartas possuídas de maior preço médio. Lucca Rocha, 30/11/2026 | `20`, FP 2; R14 |
| L5 | "Atualizado hoje às 14:32" só existe no Figma: é a hora da última marcação do álbum (`user_albums.updated_at`)? Faz sentido implementar? | Sim: a hora em que o progresso do álbum mudou pela última vez (`user_albums.updated_at`), como "hoje às 14:32" ou "em 28/11 às 10:05". Lucca Rocha, 30/11/2026 | `20`, FP 2; R15 |
| L6 | O link do Figma é `cromocard.com.br/u/<nome de usuário>/albuns/<slug>`, mas `albums` não tem `slug` no DBML. Usar o id do álbum ou criar a coluna (mudança no DER e ADR)? | O id do álbum: `/u/<nome de usuário>/albuns/<id do álbum>`, sem mudar o DER. Lucca Rocha, 30/11/2026 | `20`, FP 2; R4 |
| L7 | O link do álbum segue a privacidade da coleção? Configurações (`1160-41305`) diz "Coleção pública … o link de compartilhar funciona. Desligada, só você vê.", e a CCD012 (FA 1) pede torná-la pública antes. E qual coluna vale: `collections.is_public` (default `false`) ou `profiles.portfolio_privacy` (default `PUBLIC`)? O critério de aceite da coleção privada nasce com a decisão | Sim: `collections.is_public` governa a coleção e os dois links; com a coleção privada, o link e as redes ficam desabilitados com "Ligue Coleção pública para compartilhar" (CCD012, L4 e L5); `profiles.portfolio_privacy` fica com o perfil. Lucca Rocha, 30/11/2026 | `20`, FA 2; R16 |
| L8 | Onde guardar a opção "Mostrar as cartas faltantes na página do link"? O DBML não tem coluna. E começa ligada, como no Figma? | Coluna nova `user_albums.show_missing_on_share` (boolean, default `true`, ligada como no frame); entrou nos `.dbml`, no diagrama de classes e no README do DER. Lucca Rocha, 30/11/2026 | `03-der-completo.dbml`; ADR-088 (Proposto); R8 |
| L9 | Texto e forma da mensagem de sucesso (FP 4), que o Figma não desenha | O botão troca para "Link copiado" por 2 segundos; nas redes, a janela da rede abrindo já confirma (como na CCD012, L8). Lucca Rocha, 30/11/2026 | `20`, FP 4; R6 |
| L10 | A página pública que o link abre não tem frame no Figma: pedir o desenho? O que ela mostra (o cartão do modal e, com a opção ligada, as faltantes)? | Sem login, no estilo do site: o cartão do modal e, com a opção ligada, as faltantes; o Gabriel desenha a página. Lucca Rocha, 30/11/2026 | `20`, FP 5; R9 |
| L11 | "Cliente" são os papéis `CUSTOMER` e `SELLER`? E o `ADMIN`? (proposta: `CUSTOMER` e `SELLER`; `ADMIN` recebe `403`, como na CCD103, L8) | `CUSTOMER` e `SELLER`; o `ADMIN` recebe `403`, como na CCD103 (L8). Lucca Rocha, 30/11/2026 | R1 |
| L12 | (Aberta no plano de 01/12/2026.) Com a coleção privada, o que vê quem abre o link do álbum? O R16 e o CA13 dizem `404` ("não encontrado"), mas a decisão de Daniel Andrade para a L12 da CCD012 (01/12/2026) faz `/u/<nome de usuário>` mostrar o perfil público sem os álbuns; ela não cobre `/u/<nome de usuário>/albuns/<id>`. E se a conta do dono estiver suspensa ou bloqueada (`users.status`), que a documentação não cita? | O link do álbum continua respondendo "não encontrado" com a coleção privada, como no R16 (o álbum é parte da coleção, e a página do álbum não tem perfil para mostrar), e também com o dono `SUSPENDED` ou `BLOCKED` (como "usuário inexistente"). Decisão de Daniel Andrade, 01/12/2026 | R16, CA13; plano, Regras |
| L13 | (Aberta no plano de 01/12/2026.) O cartão não tem estado para o álbum sem total (`albums.total_cards = 0`, "Progresso indisponível" na CCD019, L8 e L12) nem para os destaques sem nenhuma carta possuída com venda nos últimos 30 dias. E o alerta de álbum vazio (R7) diz "ainda está em 0%", o que não vale sem total | Proposta, no estilo da tela: sem total, o cartão mostra "Progresso indisponível" no lugar do percentual e da barra, "<x> no álbum" sem o percentual, "—" em "faltantes" e no "Faltam", e o alerta do R7 não abre (só abre com total e nenhuma possuída); sem destaque, o bloco "DESTAQUES DA COLEÇÃO NO CARD" não aparece, e com menos de três mostra os que houver. Daniel Andrade, 01/12/2026; a confirmar na revisão do PR | R3, R7, R14; plano, Regras |
| L14 | (Aberta no plano de 01/12/2026.) O R15 (L5) usa `user_albums.updated_at` como "a última mudança do progresso", mas a coluna também muda ao gravar a opção das faltantes (R8, ADR-088) e ao favoritar o álbum, e só muda na marcação porque a CCD014 grava `progress_percentage`, gravação que a CCD019 (plano, Decisões técnicas) quer tirar. Usar outra fonte? | Fica o `user_albums.updated_at` do R15 (L5), aceitando que a opção das faltantes e o favoritar também o movem, e a gravação de `progress_percentage` na marcação não sai sem rever esta lacuna. Proposta para o PO, que muda o R15 e não o DER: "Atualizado" passa a ser o `updated_at` mais recente das `collection_cards` do álbum (marcar, mudar a quantidade e remover mudam a linha), ou `user_albums.created_at` sem nenhuma marcação. Daniel Andrade, 01/12/2026; a confirmar na revisão do PR | R15; plano, Regras |
| L15 | (Aberta no código de 01/12/2026.) O cartão do frame `1160-25301` tem o selo "ÁLBUM OFICIAL" e "✓ CromoCard" acima do título, que a documentação não cita. Mostrar? | Proposta, como no frame: o selo aparece em todo cartão (os álbuns são todos do catálogo global, cadastrados pelo administrador), no modal, na página do link e no PNG. Daniel Andrade, 01/12/2026; a confirmar na revisão do PR | R3; Telas |
| L16 | (Aberta no código de 01/12/2026.) Textos dos estados que o Figma não desenha (L7, L10): o aviso da coleção privada e do nome de usuário levam a "Ir para Configurações" e "Ir para o Perfil"; a página do link tem "PROGRESSO DO ÁLBUM", "CARTAS FALTANTES", "<n> cartas para completar", "Nenhuma carta faltando: o álbum está completo." e, no `404`, "Álbum não encontrado" com "O link não existe ou a coleção não está pública."; os erros dizem "Não foi possível copiar o link. Copie direto do campo.", "Não foi possível gerar a imagem. Tente novamente." e "Não foi possível salvar. Tente novamente."; o "Atualizado" de outro ano leva o ano ("em 28/11/2025 às 10:05"); o PNG traz os destaques em texto, sem as imagens das cartas | Proposta, no estilo da tela, como está no código. Daniel Andrade, 01/12/2026; a confirmar na revisão do PR | R5, R6, R9, R12, R15, R16 |
