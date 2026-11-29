| Nome do Caso de Uso | Acessar Central de Ajuda (FAQ) |
|---|---|
| Finalidade/Objetivo | Permitir que o visitante acesse uma página de dúvidas frequentes para entender a plataforma. |
| Atores | Visitante |
| Pré Condições | Nenhuma |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O visitante clica em "Central de ajuda" no menu lateral. |  |
|  | 2. O sistema exibe os tópicos e as perguntas frequentes, com "Primeiros passos" selecionado e todas as perguntas fechadas. O conteúdo é fixo no site, listado no fim deste documento. |
| 3. O visitante clica em uma pergunta de seu interesse. |  |
|  | 4. O sistema expande o card revelando a resposta completa e, quando houver, um link útil. Várias perguntas podem ficar abertas ao mesmo tempo, e clicar numa pergunta aberta a recolhe. |

### Fluxo Alternativo

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O visitante digita um termo na busca da Central. |  |
|  | 2. O sistema mostra as perguntas de todos os tópicos cuja pergunta ou resposta contém o termo, sem diferenciar maiúsculas e acentos. Sem nenhuma, exibe a mensagem: “Nenhuma pergunta encontrada para “<termo>”.” |
| 3. O visitante não encontra a resposta e seleciona "Enviar e-mail" no cartão "Não encontrou o que procurava?", que informa "Nossa equipe responde em até 24h úteis." e "Seg. a sex., 9h às 18h". |  |
|  | 4. O sistema abre o e-mail do visitante com o endereço do suporte preenchido. O endereço é uma configuração do site. |

### Perguntas frequentes

Conteúdo aprovado pelo PO em 28/11/2026. As 5 perguntas de "Primeiros passos" e a resposta de "Como a CromoCard protege minha
compra?" vêm do Figma (`1112-6843`).

**Primeiros passos**

| Pergunta | Resposta | Link |
|---|---|---|
| Preciso pagar para criar conta ou anunciar? | Não. Criar conta e anunciar é grátis. A CromoCard cobra 5% do valor da carta em cada venda concluída, descontados do vendedor. Quem compra não paga taxa. | Como funciona |
| Como a CromoCard protege minha compra? | Ao comprar, o valor fica retido pela CromoCard. O vendedor envia a carta com rastreio e só recebe depois que você confirma o recebimento ou 7 dias depois da entrega. Se a carta chegar diferente do anúncio, fale com o suporte: nossa equipe analisa e pode devolver seu dinheiro. | — |
| Como o frete é calculado? | O frete é calculado pela Melhor Envio a partir do CEP do vendedor e do seu, e aparece antes de você pagar. Você escolhe a opção de entrega na hora da compra. | — |
| Posso montar meu álbum sem comprar nada? | Pode. Em Minha Coleção você adiciona os álbuns e marca cada carta como "possuo", "falta" ou "repetida", sem precisar comprar nada na plataforma. | — |
| Como sei se um vendedor é confiável? | Todo vendedor passa por uma verificação de cadastro feita pela nossa equipe antes de vender. No perfil público você vê a cidade dele, as vendas concluídas e os anúncios ativos. | — |

**Pagamentos**

| Pergunta | Resposta | Link |
|---|---|---|
| Quais formas de pagamento posso usar? | Cartão de crédito. O pagamento é feito na página segura da Stripe, e a CromoCard não guarda os dados do seu cartão. | — |
| Quando o vendedor recebe o dinheiro? | Depois que você confirma o recebimento da carta ou 7 dias depois da entrega, o que acontecer primeiro. O repasse vai para a conta de recebimento que o vendedor conectou na Stripe. | — |
| Posso pedir o dinheiro de volta? | Se a carta não chegar ou chegar diferente do anúncio, fale com o suporte antes de confirmar o recebimento. A equipe analisa o caso e pode devolver o valor. | — |
| Quanto tempo tenho para pagar? | A carta fica reservada para você por 30 minutos enquanto paga na página da Stripe. Se o pagamento não for concluído nesse tempo, o pedido é cancelado e a carta volta a ficar disponível. | — |

**Envio e entrega**

| Pergunta | Resposta | Link |
|---|---|---|
| Como acompanho a entrega da minha carta? | Quando o vendedor envia, o pedido mostra o código de rastreio. Você acompanha a entrega pelo pedido. | — |
| Preciso ter um endereço cadastrado? | Sim. Para comprar, você informa o endereço de entrega. Para vender, é preciso ter um endereço principal no perfil, que é de onde a carta sai. | — |
| O que faço se a carta chegar danificada? | Não confirme o recebimento e fale com o suporte, com fotos da carta e da embalagem. A equipe analisa e pode devolver seu dinheiro. | — |

**Álbuns digitais**

| Pergunta | Resposta | Link |
|---|---|---|
| O que é um álbum digital? | É a versão do álbum dentro da CromoCard: você vê todas as cartas da coleção e marca quais tem, quais faltam e quais estão repetidas. | — |
| Como vejo quanto falta para completar um álbum? | No detalhe do álbum aparece o progresso, com as cartas que você já tem e as que faltam. | — |
| O álbum ou a carta que procuro não existe. E agora? | Você pode pedir a inclusão ao catálogo. Outros colecionadores votam nos pedidos, e a nossa equipe analisa e publica. | — |
| Posso compartilhar meu progresso? | Pode. No álbum, use "Compartilhar" para gerar um link que mostra o seu progresso. | — |

**Vender na CromoCard**

| Pergunta | Resposta | Link |
|---|---|---|
| Como começo a vender? | Crie a conta de vendedor, envie os dados para a verificação do cadastro e conecte a sua conta de recebimento na Stripe. Com a conta pronta e um endereço principal no perfil, você já pode anunciar. | Como funciona |
| Quanto custa vender? | Anunciar é grátis. A CromoCard cobra 5% do valor da carta em cada venda concluída. Ao criar o anúncio, você já vê a taxa e quanto vai receber. | — |
| Por que não consigo criar um anúncio? | O anúncio só fica disponível com a conta de recebimento pronta na Stripe e um endereço principal no perfil. O Painel do vendedor mostra o que falta. | — |
| Quantas fotos posso colocar no anúncio? | Até 4 fotos, de até 4 MB cada. Mostre a frente, o verso e os detalhes da carta. | — |

**Segurança e denúncias**

| Pergunta | Resposta | Link |
|---|---|---|
| Como denuncio um usuário ou um anúncio? | Use "Denunciar" no perfil, no anúncio ou na conversa. A nossa equipe analisa cada denúncia. | — |
| Posso bloquear alguém no chat? | Pode. Na conversa, use "Bloquear". A pessoa bloqueada não consegue mais te mandar mensagens. | — |
| A CromoCard pede minha senha ou dados do cartão? | Nunca. Não passe senha, código ou dados do cartão por mensagem. Todo pagamento é feito dentro da plataforma. | — |
| Posso pagar o vendedor por fora da plataforma? | Não recomendamos. Fora da CromoCard, o seu dinheiro não fica protegido e a nossa equipe não consegue ajudar se der problema. | — |
