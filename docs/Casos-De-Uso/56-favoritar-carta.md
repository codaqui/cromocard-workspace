| Nome do Caso de Uso | Favoritar Carta |
|---|---|
| Finalidade/Objetivo | Permitir que o usuário favorite uma carta para facilitar seu acesso e acompanhamento dentro da plataforma. |
| Atores | Cliente |
| Pré Condições | O usuário deve estar autenticado como cliente ou vendedor e a carta deve estar disponível para visualização. O administrador não vê a opção "Favoritar". |

### Fluxo Principal

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O usuário acessa a carta que deseja favoritar, pelo perfil da carta ou pelo detalhe de um anúncio dela. |  |
|  | 2. O sistema apresenta a opção "Favoritar". |
| 3. O usuário seleciona a opção "Favoritar". |  |
|  | 4. O sistema registra a carta como favorita para o usuário. No detalhe do anúncio, a favorita é a carta do anúncio. |
|  | 5. O sistema mostra a opção como "♥ Favoritada" e confirma a ação com "Carta adicionada aos favoritos." |
| 6. O usuário acessa "Meus Favoritos" > "Cartas". |  |
|  | 7. O sistema lista as cartas favoritadas, das mais recentes para as mais antigas, 20 por vez, com "Carregar mais" no fim, cada uma com imagem, nome, coleção e número, o menor preço entre os anúncios ativos, com estoque e de vendedor ativo (ou "Sem anúncios", e aí sem a opção "Comprar"), e a opção "Comprar", que abre os anúncios no perfil da carta. |

### Fluxo Alternativo

| Ações do Ator | Ações do Sistema |
|---|---|
| 1. O usuário seleciona novamente a opção de favorito em uma carta já favoritada, ou o ♥ da carta em "Meus Favoritos". |  |
|  | 2. O sistema remove a carta da lista de favoritos, atualiza o indicador visual e confirma com "Carta removida dos favoritos." |
| 3. O usuário tenta favoritar uma carta indisponível. |  |
|  | 4. O sistema impede a operação e informa "Esta carta não está disponível para ser favoritada." |
| 5. O usuário digita parte do nome em "Buscar nos favoritos...". |  |
|  | 6. O sistema mostra só as cartas favoritadas cujo nome contém o texto digitado, sem diferenciar maiúsculas e acentos. Se nenhuma corresponde, mostra "Nenhuma carta favoritada encontrada." |
|  | 7. Se o usuário não tem cartas favoritadas, o sistema mostra "Você ainda não favoritou nenhuma carta." e o link "Explorar o Marketplace", que abre a pesquisa do Marketplace. |
