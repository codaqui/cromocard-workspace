# ADR-087 — Upload de imagem pelo cliente, na mesma rota e com os mesmos limites

- **Status:** Proposto (aguardando validação do PO)
- **Data:** 2026-11-30
- **Decisores:** Lucca Rocha (proposta, na CCD010, L6, e na CCD023, L4); Daniel Andrade (item 4, na CCD023, L21); validação do PO pendente

## Contexto

O ADR-050 criou o `POST /api/v1/uploads` para o BackOffice, com `multer`, PNG, JPG ou WEBP até 4 MB, e hoje a rota
aceita `ADMIN` e `SELLER`. As solicitações de cadastro do cliente precisam de imagem: a foto da frente (obrigatória) e
do verso da carta (CCD023) e a capa opcional do álbum (CCD010). O Figma das duas telas diz "até 15 MB".

## Decisão

1. O `POST /api/v1/uploads` passa a aceitar também o papel `CUSTOMER`, com os mesmos tipos e o mesmo limite de 4 MB do
   ADR-050. Acima disso, a resposta continua `413`.
2. A tela de solicitação envia a imagem por essa rota e grava só a URL devolvida nos dados da solicitação
   (`catalog_requests.data`), como o BackOffice já faz com a capa sugerida (CCD103).
3. O texto "até 15 MB" do Figma passa a "até 4 MB" nas duas telas.
4. As imagens das solicitações vão para a pasta `requests`, separada por usuário (`requests/<id do usuário>/`), que
   aceita `CUSTOMER` e `SELLER` (o vendedor também é cliente, CCD023, L13) e não exige o tamanho mínimo das imagens de
   carta do catálogo (1200×1600 px, CCD106): a foto serve para o administrador conferir a carta. As pastas do catálogo
   (`cards`, `albums`, `banners`) continuam só do `ADMIN`, e `listings` do `SELLER`.

## Alternativas consideradas

- **Mandar a imagem junto da solicitação (`multipart` no `POST /catalog-requests`).** Duplicaria a validação de
  arquivo que a rota de upload já tem e deixaria a solicitação sem a prévia da imagem antes do envio.
- **Aceitar 15 MB, como no Figma.** Exige mudar o ADR-050, já aceito, e aumenta o custo de armazenamento sem pedido de
  nenhum caso de uso.

## Consequências

- Qualquer cliente autenticado pode subir imagens; o limite de tamanho e de tipo segura o abuso, e a imagem só aparece
  no catálogo depois da aprovação do administrador (CCD064).
- Uma imagem aprovada entra no catálogo como veio, mesmo abaixo de 1200×1600 px; o administrador troca na Gestão de
  Catálogo se precisar.
- Imagens de solicitações recusadas ficam no armazenamento; a limpeza delas fica para uma decisão futura.

## Referências

- ADR-050 (upload), ADR-009 (`StorageProvider`), ADR-011 (envelope de erro)
- `specs/CCD010-solicitar-album/spec.md`, L6; `specs/CCD023-solicitar-cadastro-da-carta/spec.md`, L4
