| Nome do Caso de Uso | Marcar Carta Repetida |
|---|---|
| Finalidade/Objetivo | Permitir que o cliente marque uma carta como repetida para identificar itens duplicados. |
| Atores | Cliente |
| Pré Condições | O cliente deve estar autenticado e possuir pelo menos uma unidade da carta. |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O cliente localiza uma carta que já possui e marca a opção 'Repetida'. |  |
|  | 2. O sistema valida se o status atual permite a ação. |
|  | 3. O sistema passa a carta para 'Repetida' com 2 unidades e mostra o selo '<n> REPETIDAS', em que as repetidas são as unidades além da primeira. |

### Fluxo Alternativo

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O cliente tenta marcar como repetida uma carta que consta como faltante. |  |
|  | 2. O sistema converte automaticamente o status inicial para 'Possuo' antes de contabilizar a repetição. |
|  | 3. O sistema mantém a opção 'Repetida' selecionada e desabilitada se a carta já estiver repetida; mais unidades entram pelo controle de quantidade (CCD017). |
