| Nome do Caso de Uso | Acessibilidade |
|---|---|
| Finalidade/Objetivo | Como Cliente preciso ajustar o tamanho do texto, o modo daltonismo, o alto contraste e as animações para conseguir navegar e visualizar as informações da plataforma com clareza. |
| Atores | Cliente |
| Pré Condições | O cliente deve estar logado e acessar a página Perfil. |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O cliente acessa a página Perfil e vai ao bloco 'Acessibilidade' |  |
|  | 2. O sistema exibe o Ajuste de Escala Tipográfica (Pequeno 85%, Padrão 100%, Grande 115% e Extra Grande 130%), o Filtro para Daltonismo (Nenhum, Protanopia, Deuteranopia e Tritanopia), o Modo de Alto Contraste e a Redução de Animações |
| 3. O cliente escolhe e ativa os recursos desejados, cada um de forma independente |  |
|  | 4. O sistema aplica cada alteração imediatamente em toda a área pública e do cliente, sem botão de salvar e sem recarregar a página; o BackOffice continua no tema padrão |
|  | 5. O sistema guarda as escolhas no navegador, que continuam valendo nas próximas visitas naquele aparelho, inclusive depois de sair da conta |

### Fluxo Alternativo

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O cliente opta por desativar todos os recursos de acessibilidade ativados anteriormente |  |
|  | 2. O sistema restaura o tema visual padrão da plataforma: escala em 100%, sem filtro, sem alto contraste e com as animações |
| 3. O cliente nunca escolheu a Redução de Animações e o sistema operacional pede menos movimento |  |
|  | 4. O sistema começa com a Redução de Animações ligada; a partir da escolha do cliente no bloco, vale a escolha dele |

### Observações

- O narrador de tela próprio saiu: basta a plataforma funcionar com os leitores de tela do sistema (NVDA, VoiceOver), critério de qualidade de todas as telas (decisão do PO, 01/12/2026).
- O filtro para daltonismo vale para a interface toda, embora o texto da tela cite os selos de raridade (decisões do PO e de Lucca Rocha, 01/12/2026).
- O visitante sem login não tem o bloco; as escolhas já guardadas no navegador continuam valendo para ele.
