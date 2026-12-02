# ADR-099 — Carga do seed de demonstração no servidor por workflow

- **Status:** Proposto
- **Data:** 2026-12-02
- **Decisores:** Daniel Andrade; validação: Felipe Consulim (PO)
- **Relacionado:** ADR-055 (topologia: o banco de produção não tem acesso de fora), ADR-056 (runner de deploy por
  repositório), ADR-013 (git e PRs)

## Contexto

A primeira publicação em produção foi em 02/12/2026, com o banco vazio: só as tabelas das migrations. A apresentação
do projeto mostra o sistema de produção funcionando, então ele precisa de dados em todas as telas e de contas de cada
papel (administrador, cliente e vendedor).

O seed (`database/seeds`) já cobre as telas, mas tem duas travas de propósito:

- recusa `NODE_ENV=production`;
- num banco que não é local, exige a `SEED_USER_PASSWORD`, que não pode ser a senha do README.

O banco de produção não tem acesso pela VPN nem por outro caminho (ADR-055, sem sidecar do Tailscale). O `deploy.yml`
era o único workflow no runner self-hosted.

## Decisão

1. **Workflow `seed.yml` no backend:**
   - só `workflow_dispatch`, com a escolha do ambiente (`hml` ou `prod`) e a confirmação "carregar seed";
   - roda no runner `[self-hosted, cromocard-deploy]`, no Environment do ambiente. Em `prod`, um revisor que não
     disparou aprova.
2. **Container descartável:**
   - as dependências se instalam num `node:24-alpine` na rede padrão do Docker;
   - o seed (`npx tsx database/seeds/index.ts`) roda noutro container na rede `cromocard-<env>_data`, com o `.env`
     que o deploy gravou em `/srv/cromocard/<env>`;
   - só esse container usa `NODE_ENV=development`. A trava do código continua valendo para a API.
3. **Senha dos usuários do seed:** secret `SEED_USER_PASSWORD` do Environment. Nunca vai para o repositório, os logs,
   os PRs ou os vídeos.
4. **Imagens das cartas:** URLs absolutas das fontes públicas de cada jogo (por exemplo, pokemontcg.io e Scryfall),
   gravadas nos campos de imagem, sem upload no storage do ambiente.
5. **Idempotência:** o seed grava por upsert, com ids fixos pelas chaves dos JSON. Rodar de novo atualiza os dados do
   seed sem apagar nada, e o seed para se um e-mail do seed já for de outra conta.

## Alternativas consideradas

- **Abrir o banco de produção pelo Tailscale por um tempo:** desfaz a regra do ADR-055 que fecha o banco de produção.
- **Rodar à mão no servidor por SSH:** depende de quem tem acesso ao servidor e não deixa registro no Actions.
- **Gravar o vídeo em homologação:** rejeitado pelo Daniel, porque a apresentação mostra a produção.

## Consequências

- O runner self-hosted passa a ter um segundo workflow. Ele só tem `workflow_dispatch`, nunca `pull_request`, porque o
  repositório é público.
- A produção passa a ter os usuários de teste do seed, com e-mails públicos (`@cromocard.dev`) e a senha do secret. Quem
  souber a senha entra como administrador. Depois da apresentação, troque a senha ou desative essas contas.
- As fotos das cartas dependem dos sites de origem. Se um deles sair do ar, a carta aparece sem foto.
- O runbook ganha a seção "Seed de demonstração".
