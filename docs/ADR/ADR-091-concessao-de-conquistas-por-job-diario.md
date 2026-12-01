# ADR-091 — Concessão das conquistas por job diário, com o emoji em `achievements.icon_url`

- **Status:** Proposto (aguardando validação do PO)
- **Data:** 2026-12-01
- **Decisores:** Gabriel Nascimento (proposta, na CCD049, L1 e L5); validação do PO pendente

## Contexto

A vitrine de conquistas (CCD049) mostra as linhas de `user_achievements`, mas nenhum caso de uso gravava essas linhas: o
caso de uso 49 só dizia que o sistema "identifica as conquistas obtidas". As cinco conquistas da plataforma (caso de uso
49, FP 2) dependem de dados de módulos diferentes: álbuns e cartas da coleção (`user_albums`, `collection_cards`),
grupos (`group_members`) e o tempo de conta (`users.created_at`, para o "Veterano", que depende só da passagem do tempo).

O Figma (frames `1160-37708` e `1160-1396`) desenha os ícones como emojis (🏁 🏆 🃏 👥 ⭐), e o DBML guarda
`achievements.icon_url` (`varchar(255)`, opcional).

## Decisão

1. **Job diário.** Um job do ADR-010 (em `src/jobs/`, a pasta atual dos jobs, `node-cron`, só na instância com `JOBS_ENABLED=true`) chama
   `AchievementsService.grantEarned()` uma vez por dia. A regra fica na service do domínio `users/achievements`; o job só
   agenda e registra no log o início, o fim, a duração e as conquistas concedidas.
2. **Critérios.** A service confere, para cada usuário ativo (`users.status = ACTIVE` e `users.deleted_at` nulo), os
   critérios das conquistas ativas que ele ainda não tem. Só contam registros ativos cujo pai também está ativo (ADR-015,
   item 6): a coleção, o álbum do catálogo (`albums`), a carta do catálogo (`cards`) e o grupo (`groups`). "100 cartas"
   conta linhas de `collection_cards`, não a soma de `quantity`:

   | Conquista | Critério |
   |---|---|
   | Primeiro álbum | ao menos 1 `user_albums` ativo na coleção |
   | Álbum completo | ao menos 1 `user_albums` ativo com `progress_percentage = 100` |
   | 100 cartas | ao menos 100 `collection_cards` ativos com `status` `OWNED` ou `DUPLICATE` |
   | Primeiro grupo | ao menos 1 `group_members` ativo, com qualquer `role` (`MEMBER` ou `ADMIN`), então quem administra o grupo também ganha |
   | Veterano | `users.created_at` há 1 ano ou mais |

   O texto do critério vai em `achievements.criteria`, e cada conquista é ligada à regra pelo `name` (único), com as
   cinco regras numa tabela da service.
3. **Conceder e não retirar.** Atingido o critério, a service grava a linha em `user_achievements` (idempotente pela PK
   `(user_id, achievement_id)`). A conquista concedida não é retirada quando o usuário deixa de atender ao critério
   (caso de uso 49, FA 3).
4. **Leitura direta, sem eventos.** A service lê as tabelas dos outros módulos por consultas próprias do repository de
   conquistas, só leitura. Não há chamadas nem eventos entre os módulos de coleção, comunidade e usuários.
5. **Ícone.** O emoji do Figma vai em `achievements.icon_url`, sem mudar o DBML, e a tela o mostra como texto. A coluna
   continua aceitando uma URL de imagem se um dia as conquistas ganharem desenho próprio.

## Alternativas consideradas

- **Conceder na hora, dentro de cada ação** (adicionar álbum, marcar carta, entrar em grupo). A conquista aparece na hora,
  mas a regra se espalha pelas services de coleção, comunidade e usuários, e o "Veterano" precisaria de um job do mesmo
  jeito.
- **Só pelo seed**, deixando a concessão para outra user story. É o menor escopo, mas nenhum usuário real ganharia
  conquista no MVP.
- **Coluna `icon` no lugar de `icon_url`.** Mais correto para um emoji, mas muda os três `.dbml`, o diagrama de classes e a
  rastreabilidade do DER, sem ganho para o MVP.

## Consequências

- A conquista aparece até um dia depois de o critério ser atingido. A vitrine não avisa quando a conquista é nova.
- O job percorre todos os usuários ativos uma vez por dia: com o volume do projeto é barato, e o repository usa uma
  consulta por critério para os usuários que ainda não têm a conquista, em vez de uma por usuário.
- O job entra na lista de jobs previstos do ADR-010 quando ele for revisto (o ADR-010 é aceito e não é editado).
- O "Veterano" pede 1 ano de conta, e a plataforma é nova: por enquanto só aparece nos dados do seed, e os testes do job
  (CA13) usam uma data de criação de conta forjada.
- `icon_url` guarda um texto que não é URL; o frontend mostra o valor como texto.

## Referências

- `docs/Casos-De-Uso/49-exibir-vitrine-de-conquistas.md` (FP 2, FA 3)
- `specs/CCD049-exibir-vitrine-de-conquistas/spec.md` (L1, L5)
- `docs/Diagramas/DER/03-der-completo.dbml` (`achievements`, `user_achievements`, `user_albums`, `collection_cards`, `group_members`)
- ADR-010 (jobs agendados), ADR-015 (soft delete), ADR-001 (monólito modular)
