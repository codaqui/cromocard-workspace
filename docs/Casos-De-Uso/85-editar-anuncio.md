| Nome do Caso de Uso | Editar Anúncio |
|---|---|
| Finalidade/Objetivo | Como Vendedor preciso editar meus anúncios para manter suas informações atualizadas. |
| Atores | Vendedor |
| Pré Condições | O vendedor deve possuir ao menos um anúncio ativo ou pausado na plataforma. |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O vendedor acessa "Meus Anúncios" e seleciona 'Editar' em um deles |  |
|  | 2. O sistema abre "Editar Anúncio" com os dados atuais: a carta do catálogo (só para leitura), a condição, o preço, a quantidade, a descrição e as fotos, e o rodapé "Última edição: hoje às HH:mm" ("ontem às HH:mm" na véspera e "DD/MM/AAAA às HH:mm" nos outros dias). Apagar a descrição a deixa vazia |
| 3. O vendedor modifica as informações (condição, preço, quantidade, descrição ou fotos) e seleciona "Salvar Alterações" |  |
|  | 4. O sistema atualiza o anúncio e mostra o aviso "Anúncio atualizado". Os pedidos já criados mantêm o valor da compra; o preço novo vale só para compras novas |

### Fluxo Alternativo

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O vendedor tenta salvar deixando um campo obrigatório em branco (condição, preço ou quantidade) |  |
|  | 2. O sistema impede a ação e mostra "Preencha este campo" no campo; preço zero ou negativo mostra "Por favor, insira um valor válido maior que zero" e a quantidade vai de 1 a 99, como na criação do anúncio |
| 3. O vendedor seleciona "Clique para trocar a foto" em uma das fotos |  |
|  | 4. O sistema troca aquela foto; as fotos não trocadas mostram "✓ Foto atual mantida". O anúncio tem até 4 fotos, como na criação |
| 5. O vendedor seleciona "Descartar" |  |
|  | 6. O sistema fecha o formulário sem salvar |
| 7. O vendedor seleciona "Repor estoque" num anúncio esgotado (ativo e sem estoque) |  |
|  | 8. O sistema abre "Editar Anúncio" com o foco na quantidade |

### Regras

- A carta do catálogo não pode ser trocada: para vender outra carta, o vendedor cria outro anúncio.
