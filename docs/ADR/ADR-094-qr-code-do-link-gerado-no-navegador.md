# ADR-094 — QR Code do link público gerado no navegador com a biblioteca `qrcode`

- **Status:** Proposto (aguardando validação do PO)
- **Data:** 2026-12-01
- **Decisores:** Daniel Andrade (proposta, no plano da CCD020); validação do PO pendente

## Contexto

O modal "Compartilhar progresso do álbum" (CCD020, frame `1160-25301`) tem o bloco "QR Code Rápido", com
"Escaneamento em encontros e ligas." e "Ampliar QR". A decisão L3 da CCD020 (Lucca Rocha, 30/11/2026) pede o QR do link
público do álbum (`/u/<nome de usuário>/albuns/<id do álbum>`) **gerado no navegador**, e "Ampliar QR" mostra o código
maior num modal (R13).

O frontend não tem nada que gere QR Code: as dependências são React, React Router, TanStack Query, React Hook Form, Zod,
axios e Socket.IO (ADRs 039, 041 e 042), e os estilos não usam biblioteca de componentes (ADR-044). Codificar um QR à
mão (Reed-Solomon, máscaras, níveis de correção) é trabalho grande e fácil de errar, e não é o foco da disciplina.

## Decisão

1. **Usar a biblioteca `qrcode`** (npm, versão `^1.5.4`, licença MIT; os tipos vêm do `@types/qrcode` `^1.5.6`, MIT, em
   `devDependencies`) no frontend, só no navegador. A `create()` da biblioteca devolve a matriz do código, que o
   `ShareQrCode` desenha como SVG no React, com as cores dos tokens (sem `<canvas>` e sem `innerHTML`). O link nunca sai
   do navegador para um serviço de terceiros.
2. **Um componente só** (`ShareQrCode`, em `src/features/collection/album-share/`) encapsula a biblioteca: o resto do app
   não importa `qrcode` direto. Se outra tela precisar de QR (a CCD012, por exemplo), o componente sobe para
   `src/components/` e passa a ser compartilhado.
3. **Nível de correção `M`** e margem padrão; o tamanho do QR pequeno e do ampliado segue o frame.
4. Os testes do componente (Vitest + Testing Library, ADR-046) conferem que o QR codifica o link recebido, sem depender
   do desenho pixel a pixel.

## Alternativas consideradas

- **Serviço externo de QR (uma URL de imagem com o link na query).** Não pede dependência, mas manda o link a um
  terceiro, depende de rede e quebra a L3 ("gerado no navegador").
- **Gerar o QR no backend** e devolver a imagem pela API. Tira a dependência do frontend, mas cria rota e processamento
  para algo que o navegador faz sozinho, e o link já é montado no navegador (plano da CCD020).
- **Componente React de QR (`qrcode.react` e afins).** Faz o mesmo com uma camada de React a mais; a `qrcode`
  embrulhada no `ShareQrCode` basta e deixa um só ponto do app falando com a biblioteca.
- **Codificar o QR à mão.** Sem dependência, mas grande e arriscado para o prazo, e o resultado seria pior testado que a
  biblioteca.

## Consequências

- Uma dependência nova no `package.json` do frontend (`qrcode`) e o pacote de tipos (`@types/qrcode`, a versão 1.5 não
  traz os seus), carregada só quando o modal abre (import dinâmico, para não pesar o bundle inicial).
- O QR funciona offline e sem expor o link a terceiros.
- A CCD020 (T12) registra a decisão antes do código; a T15 cria o `ShareQrCode`.
- Se o PO recusar, o bloco "QR Code Rápido" sai do modal até outra decisão, e o R13 volta para a spec como lacuna.

## Referências

- CCD020: `specs/CCD020-compartilhar-progresso/spec.md` (R13, L3) e `plano.md` (Decisões técnicas).
- Figma: frame `1160-25301` (modal "Compartilhar progresso do álbum").
- ADRs 039, 044 e 046.
