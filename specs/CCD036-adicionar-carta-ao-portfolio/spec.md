# CCD036 — Adicionar Carta ao Portfólio

- **Status:** Em implementação
- **Fase:** MVP
- **User story:** #139 `CCD036 - Adicionar Carta ao Portfólio`
- **Caso de uso:** [36-adicionar-carta-ao-portfolio.md](../../docs/Casos-De-Uso/36-adicionar-carta-ao-portfolio.md)
- **Atores:** Cliente · **Pré-condições:** cliente autenticado (a exigência de ter um álbum saiu: L1)
- **Data:** 2026-11-21 · **Autor:** Daniel Andrade
- **Aprovação:** Daniel Andrade, em 01/12/2026, com as decisões de Lucca Rocha; sem a validação do PO, por falta de tempo

## Objetivo

> Como Cliente preciso pesquisar e adicionar cartas soltas ao meu portfólio para controle pessoal.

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
| R1 | Adicionar à coleção exige login: sem token, `401`; o `ADMIN` recebe `403` | Permissão | `36`, Pré-condições; ADR-005, item 4; ADR-011 (L9) |
| R2 | O cliente chega à busca pela tela do álbum, em "+ Adicionar carta", que abre o modal "Adicionar carta" | Ação | `36`, FP 1; Figma `1160-23696`, `1160-28449` (L2) |
| R3 | O cliente localiza a carta por pesquisa (regras da CCD021) | Ação | `36`, FP 2; `21`, FP 1–4 |
| R4 | Cada carta encontrada mostra nome, número, coleção (álbum) e imagem | Tela | `36`, FP 3; Figma `1160-28449` |
| R5 | Cada resultado do modal tem um campo de quantidade (padrão 1, inteiro de 1 a 999) ao lado do botão "Adicionar"; valor fora disso é recusado com "Informe um número inteiro de 1 a 999." | Ação | `36`, FP 3 e FP 4 (L3, L4) |
| R6 | A carta entra na coleção com status `OWNED` e a quantidade informada; com 2 ou mais unidades, `DUPLICATE` (CCD014, L4) | Regra | `36`, FP 5; DBML `collection_cards.status`, `quantity` |
| R7 | O progresso do álbum da carta é recalculado e a tela mostra o aviso "Carta adicionada à sua coleção" | Regra | `36`, FP 6; `19`, FP 2 (L6) |
| R8 | Carta que já está na coleção como possuída ou repetida mostra o selo "JÁ ESTÁ NA COLEÇÃO" com a ação "Atualizar quantidade"; ao salvar, a tela mostra "Quantidade atualizada para <n>" | Regra | `36`, FA 1 (L5) |
| R9 | O link "Solicitar cadastro da carta" (CCD023) fica sempre no rodapé do modal e aparece também junto da mensagem de vazio quando a busca não encontra nada | Ação | `36`, FA 2; Figma `1160-28449` ("Não encontrou a carta?" / "Solicitar cadastro da carta →") (L7) |
| R10 | Carta removida antes da coleção volta pelo mesmo registro, restaurado com o status e a quantidade novos | Regra | ADR-015, item 7 |
| R11 | Cada tela desta user story fica igual ao seu frame do Figma (seção **Telas (Figma)**): layout, medidas, espaçamentos, cores, tipografia, ícones, imagens, textos e estados | Fidelidade | Figma (frames `1160-23696`, `1160-28449`); ADR-060, itens 1 e 5; `CLAUDE.md`, Figma |
| R12 | Se o álbum da carta não está na coleção, ele entra (ou é restaurado) em `user_albums`; a carta avulsa entra sem progresso | Regra | `36`, FP 5 (L8; CCD022, L5) |

## Critérios de aceite

- **CA1** (R2–R7) — **Dado** o detalhe da Copa do Mundo 2026 e a carta "Kylian Mbappé (Prizm Ouro)" fora da coleção,
  **quando** o cliente seleciona "+ Adicionar carta", busca "mbappé", informa a quantidade 2 e seleciona "Adicionar",
  **então** a carta é gravada como `DUPLICATE` com quantidade 2, o progresso do álbum sobe e a tela mostra "Carta
  adicionada à sua coleção".
- **CA2** (R8) — **Dado** uma carta já na coleção com quantidade 1, **quando** o cliente a encontra na busca, **então** ela
  aparece com o selo "JÁ ESTÁ NA COLEÇÃO" e "Atualizar quantidade"; **quando** ele atualiza para 3, **então** a quantidade
  gravada passa a 3, sem outro registro.
- **CA3** (R9) — **Dado** um termo sem nenhuma carta no catálogo, **quando** o cliente busca, **então** vê a oferta
  "Solicitar cadastro da carta", que abre o formulário da CCD023.
- **CA4** (R10) — **Dado** uma carta removida antes da coleção, **quando** o cliente a adiciona com quantidade 1, **então** o
  registro antigo é restaurado como `OWNED` com quantidade 1.
- **CA5** (R5) — **Dado** a quantidade 0 ou negativa, **quando** o cliente confirma, **então** a tela recusa o valor com
  "Informe um número inteiro de 1 a 999." e a API responde `400 VALIDATION_ERROR` (ADR-011).
- **CA6** (R1) — **Dado** um visitante sem login, **quando** chama a rota de adicionar ao portfólio, **então** recebe `401`.
- **CA7** (R11) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é
  comparado lado a lado com o print do frame `1160-23696`, **então** não há diferença de layout, medida, espaçamento, cor,
  fonte, texto, ícone ou imagem no botão "+ Adicionar carta" e na barra de progresso; e em 375, 768 e 1024 px o mesmo
  design se adapta sem quebra, corte nem rolagem horizontal.
- **CA8** (R11) — **Dado** a tela implementada aberta em 1280 px com os mesmos dados do frame, **quando** o print dela é
  comparado lado a lado com o print do frame `1160-28449`, **então** não há diferença de layout, medida, espaçamento, cor,
  fonte, texto, ícone ou imagem; e em 375, 768 e 1024 px o mesmo design se adapta sem quebra, corte nem rolagem
  horizontal.
- **CA9** (R5, R6) — **Dado** o modal aberto, **quando** o cliente informa 3 na quantidade de uma carta e seleciona "Adicionar", **então** a carta entra com 3 unidades e o selo "2 REPETIDAS"; **quando** informa 0, **então** vê "Informe um número inteiro de 1 a 999." e nada é salvo.
- **CA10** (R8) — **Dado** uma carta já na coleção com 1 unidade, **quando** o cliente seleciona "Atualizar quantidade" e salva 2, **então** vê "Quantidade atualizada para 2".

## Dados

| Tabela | Colunas e enums usados | Observação |
|---|---|---|
| `collection_cards` | `collection_id`, `card_id`, `status` (`OWNED`, `DUPLICATE`), `quantity`, `deleted_at` | `quantity` obrigatória, default 1; único por (`collection_id`, `card_id`), restaura ao re-adicionar (ADR-015) |
| `cards` | `name`, `number`, `album_id`, `front_image_url`, `status`, `deleted_at` | `album_id` nulo = carta avulsa; o portfólio é a coleção inteira, não só as avulsas (L1) |
| `albums` | `title` | coleção da carta |
| `user_albums` | `collection_id`, `album_id`, `progress_percentage`, `deleted_at` | progresso recalculado (R7); o álbum que falta entra ou é restaurado (L8) |

## Telas (Figma)

| Tela | Frame | Requisitos | Veredito |
|---|---|---|---|
| Álbuns - detalhe do álbum ("+ Adicionar carta") | [1160-23696](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1160-23696) | R2, R7 | ✅ Bate no que esta story muda (a carta entra com a quantidade e as contagens das abas mudam); a barra de progresso é da CCD019 (CCD022, L10) |
| Álbuns - adicionar carta | [1160-28449](https://www.figma.com/proto/43K7rTPJQNIOroQ4j09YTP/CromoCard?node-id=1160-28449) | R3, R4, R5, R8, R9 | ⚠️ Bate com as decisões de 30/11/2026, mas o frame ainda não tem o campo de quantidade ao lado de "Adicionar" nem o "Atualizar quantidade" no selo (L4, L5): o Gabriel ajusta o frame; até lá, seguem o estilo da tela. Implementado em 01/12/2026: o campo de quantidade tem a cor e a borda do campo de busca do modal, e "Salvar" e "Cancelar" ficam ao lado dele; o resto bate com o frame em 1280 px |

- **Diferenças com o Figma** (decisão em Lacunas e decisões): modal — o FP 4 antigo pedia "Adicionar ao
  Portfólio" e a quantidade; o Figma tem só "Adicionar" (L3, L4). O FA 1 pede oferecer atualizar a quantidade; o Figma
  mostra "JÁ ESTÁ NA COLEÇÃO" sem ação (L5). O FA 2 antigo oferecia solicitar só quando a carta não era encontrada; o Figma
  mostra o link sempre (L7).
- **Só no Figma** (faz sentido implementar? decisão em Lacunas e decisões): nenhum.
- **O que falta no Figma** (implementar mesmo assim, no estilo da tela): R5 o campo de quantidade e o erro "Informe um número
  inteiro de 1 a 999." (L4); R7 o aviso "Carta adicionada à sua coleção" (L6); R8 o "Atualizar quantidade" e o aviso
  "Quantidade atualizada para <n>" (L5); R9 o link junto da mensagem de vazio (L7). A "tela Cadastro de Carta" saiu do
  caso de uso (L2).

## Fora do escopo

- Escanear a carta por imagem ou código (FP 2) — fase Futuro ("Escanear Carta ou Código", `**`).
- O formulário de solicitar a carta — CCD023.
- Mudar a quantidade na grade do álbum — CCD017.

## Lacunas e decisões

| ID | Pergunta | Decisão | Onde foi registrada |
|---|---|---|---|
| L1 | "Portfólio" é a coleção inteira (`collection_cards`) ou só as cartas avulsas (`cards.album_id` nulo, "carta avulsa / portfólio" no DBML)? A story fala em "cartas soltas", mas a Pré-condição exige um álbum e o FP 6 recalcula o progresso do álbum | A coleção inteira (`collection_cards`): o caso de uso 36 passa a dizer "coleção", e a pré-condição de ter álbum sai, porque adicionar põe o álbum (CCD022, L5). Lucca Rocha, 30/11/2026 | `36`, Finalidade e Pré-condições |
| L2 | O FP 1 cita a "tela Cadastro de Carta", que não existe no Figma nem em outro caso de uso. Tirar do caso de uso ou desenhar a tela? | Sai do caso de uso: a entrada é o "+ Adicionar carta" do detalhe do álbum (modal); o perfil da carta fica com a CCD022. Lucca Rocha, 30/11/2026 | `36`, FP 1; R2 |
| L3 | A CCD022 faz a mesma ação com quantidade 1 e incremento automático; a CCD036 pede a quantidade e oferece atualizar. Qual regra vale? Juntar as duas numa spec só (decisão do usuário)? | Duas specs com o mesmo endpoint: a CCD022 adiciona com 1 unidade; esta acrescenta o campo de quantidade e o "Atualizar quantidade" (CCD022, L3). Lucca Rocha, 30/11/2026 | R5, R8; CCD022 |
| L4 | Onde o cliente informa a quantidade, se o modal só tem "Adicionar"? E o botão diz "Adicionar" (Figma) ou "Adicionar ao Portfólio" (FP 4)? | Cada resultado ganha um campo de quantidade (padrão 1, de 1 a 999, como a CCD017 L4) ao lado do botão "Adicionar", que mantém o rótulo do Figma; o Gabriel ajusta o frame. Lucca Rocha, 30/11/2026 | `36`, FP 3 e FP 4; R5 |
| L5 | Carta já no portfólio: o Figma mostra "JÁ ESTÁ NA COLEÇÃO" sem ação; o FA 1 oferece atualizar a quantidade. Como fica o controle? | O selo "JÁ ESTÁ NA COLEÇÃO" do Figma com a ação "Atualizar quantidade"; ao salvar, o aviso "Quantidade atualizada para <n>". Lucca Rocha, 30/11/2026 | `36`, FA 1; R8 |
| L6 | Texto e forma da mensagem de sucesso (FP 6), que o Figma não desenha | Aviso padrão (`Toast`): "Carta adicionada à sua coleção". Lucca Rocha, 30/11/2026 | `36`, FP 6; R7 |
| L7 | O link "Solicitar cadastro da carta →" aparece sempre (Figma) ou só quando a busca não encontra nada (FA 2)? | Sempre, no rodapé do modal, como no Figma; sem resultado, aparece também junto da mensagem de vazio. Lucca Rocha, 30/11/2026 | `36`, FA 2; R9 |
| L8 | Adicionar uma carta de outro álbum (o modal mostra "Copa do Mundo 2022 • Nº 21") põe esse álbum na coleção? (mesma pergunta da L5 da CCD022) | Sim: o álbum da carta entra (ou é restaurado) na coleção; a carta avulsa entra sem progresso (CCD022, L5). Lucca Rocha, 30/11/2026 | `36`, FP 5; R12 |
| L9 | "Cliente" são os papéis `CUSTOMER` e `SELLER`? E o `ADMIN`? (proposta: `CUSTOMER` e `SELLER`; `ADMIN` recebe `403`, como na CCD103, L8) | `CUSTOMER` e `SELLER`; o `ADMIN` recebe `403`, como na CCD103 (L8). Lucca Rocha, 30/11/2026 | R1 |
| L10 | Como o cliente informa a nova quantidade depois de "Atualizar quantidade", e que aviso aparece se salvar ou adicionar falha? O FA 1 só diz "ao salvar", e o Figma não desenha. | O selo dá lugar ao campo de quantidade (com a quantidade atual) e aos botões "Salvar" e "Cancelar", no estilo do "Adicionar"; se a API falha, `Toast` de erro "Não foi possível atualizar a quantidade. Verifique a conexão e tente novamente." (ou o de adicionar da CCD022, L12). Proposta de Daniel Andrade, 01/12/2026, aguardando o PO | R5, R8 |
| L11 | A carta avulsa (sem álbum) na coleção tem "Atualizar quantidade"? O `PATCH` da CCD014/CCD017 só aceita carta de álbum da coleção (CCD014, L11) e responde `404` para a avulsa. | Não, por enquanto: a carta avulsa já na coleção mostra só o selo "JÁ ESTÁ NA COLEÇÃO", até a quantidade da carta avulsa ganhar uma rota. Proposta de Daniel Andrade, 01/12/2026, aguardando o PO | R8 |
| L12 | O CA1 diz que o progresso do álbum sobe, mas a barra é da CCD019 e ainda não aparece no detalhe (CCD022, L10). | O mesmo da CCD022, L10: mudam na hora a carta e as contagens das abas, e a API grava e devolve o `progress_percentage`. Proposta de Daniel Andrade, 01/12/2026, aguardando o PO | CA1; R7 |
