# ADR-076 — Número do pedido sequencial

- **Status:** Aceito (validado pelo PO, Felipe Consulim, em 2026-11-30)
- **Data:** 2026-11-28
- **Decisores:** Daniel Andrade (proposta, na especificação da CCD072 Comprar); validação: Felipe Consulim (PO), na revisão de codaqui/cromocard-workspace#77

## Contexto

O Figma mostra o pedido como "#PED-88213" nas telas de resultado do pagamento (frames `1112-7935` e `1112-8190`), e o
caso de uso 72 (FP 9) pede "o número do pedido". O administrador busca pedidos por esse número (`111`, FP 3). A tabela
`orders` só tem o `id` UUID v7 (ADR-014), longo demais para o cliente ditar ao suporte e ruim de buscar. A mesma pergunta
estava pendente na CCD077 (L1), na CCD109 (L6) e na CCD111 (L3).

## Decisão

1. **Coluna `orders.code`.** `integer`, obrigatória e única, preenchida por uma sequência do PostgreSQL (`serial` no
   banco, `@default(autoincrement())` no Prisma). O `id` UUID v7 continua sendo a chave primária e o que vai nas URLs.
2. **Formato de exibição.** O site e o BackOffice mostram `#PED-` seguido do número com pelo menos 5 dígitos
   (`#PED-00042`). A API devolve o número cru (`code: 42`); o prefixo é só de exibição.
3. **Busca.** A busca do BackOffice (CCD111) aceita o número com ou sem `#PED-` e compara pela coluna, com o índice
   único que ela já tem.
4. **Vale para todas as telas de pedido:** CCD072, CCD077, CCD109, CCD110 e CCD111.

## Alternativas consideradas

- **Derivar do `id`** (os últimos caracteres do UUID): não muda o DER, mas o número fica longo, sem ordem, e a busca
  precisaria de `LIKE` no `id`.
- **Número aleatório curto:** exige tratar colisões e não ajuda a ordenar.

## Consequências

- Os números são previsíveis e mostram quantos pedidos a plataforma já teve. Isso não é um risco aqui, porque ver um
  pedido continua exigindo ser o comprador, o vendedor ou o administrador.
- A sequência pode pular números quando uma transação é desfeita (por exemplo, a Stripe falha ao criar a sessão). O
  número não promete continuidade.
- O `#PED-88213` do Figma vira `#PED-00001` nos dados do seed.
- Migration nova em `orders` e a coluna nos três `.dbml` e no diagrama de classes (`numero`).

## Referências

- `docs/Casos-De-Uso/72-comprar.md` (FP 9) e `111-…` (FP 3)
- `specs/CCD072-comprar/spec.md` (L1)
- ADR-014 (UUID v7)
