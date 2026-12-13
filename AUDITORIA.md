# Auditoria técnica — Um Salto no Sabor

## Escopo e preservação

- Repositório: `cristxn01/marcialanches`
- Arquivo de entrada: `index.html` da branch `main`
- Branch de trabalho: `audit/um-salto-no-sabor`
- A branch `main` não foi alterada.
- A versão atual é um site estático em um único HTML, com CSS e JavaScript embutidos e fontes/imagens externas.

## Correções aplicadas nesta etapa

- Corrigidas as mensagens de WhatsApp que ainda citavam “Casa Aurora”.
- Adicionados metadados de compartilhamento Open Graph e Twitter, instrução de indexação e favicon SVG embutido.
- Adicionados dados estruturados Schema.org do tipo `Bakery`, usando somente nome, descrição, telefone, e-mail e Instagram conhecidos.
- Imagens receberam dimensões, `decoding="async"` e carregamento lazy; a imagem principal recebe prioridade alta.
- Adicionado fallback visual para imagens externas que falharem.
- Melhorado o menu móvel: rótulos acessíveis, fechamento por Escape, seleção de link e retorno ao layout desktop.
- Filtros do cardápio agora expõem estado com `aria-pressed` e usam o atributo `hidden`.
- Adicionados estilos de foco visível e botão de compartilhamento nativo, com alternativa de cópia quando suportada e mensagens de estado.
- Links que abrem nova aba usam `rel="noopener noreferrer"`.
- Respeitada a preferência por movimento reduzido e incluído fallback quando `IntersectionObserver` não estiver disponível.

## Reformulação visual aplicada

- Atualizada a direção visual para uma composição editorial premium, com tipografia mais expressiva, hierarquia mais clara e maior respiro.
- Reequilibrado o hero com texto de apresentação, imagem em destaque, moldura visual e elementos flutuantes.
- Categorias com composição assimétrica em telas maiores e empilhamento responsivo em telas menores.
- Cards de produtos com profundidade, sombras, microinterações e zoom suave nas imagens.
- Refinados filtros, detalhes de opções, seção institucional, bloco de destaque, contato e rodapé.
- Mantida a paleta creme, cacau, caramelo e dourado da marca.
- Mantidas as funcionalidades existentes e as regras de movimento reduzido.

## Verificações estáticas executadas

Na versão da branch após as alterações:

| Verificação | Resultado |
|---|---:|
| IDs analisados | 13 |
| IDs duplicados | 0 |
| Links internos analisados | 15 |
| Destinos internos ausentes | 0 |
| Imagens analisadas | 9 |
| Imagens sem alt | 0 |
| Imagens sem width/height | 0 |
| Links target=`_blank` analisados | 13 |
| Links target=`_blank` sem proteção noopener/noreferrer | 0 |
| Referências remanescentes a “Casa Aurora” | 0 |
| Balanceamento simples de chaves CSS/JS | Sem diferença |

Após a reformulação visual, a conferência estática foi repetida: 13 IDs sem duplicidade, 15 âncoras sem destino ausente, 9 imagens com texto alternativo e dimensões, nenhum link externo em nova aba sem proteção e chaves CSS balanceadas.

Essas verificações são estáticas. Não equivalem a execução no navegador, validação completa de HTML/CSS/JavaScript, teste de acessibilidade automatizado ou medição de Core Web Vitals.

## Funcionalidades encontradas no código original

- Menu responsivo.
- Navegação por âncoras.
- Filtros de categorias do cardápio.
- Expansão/recolhimento de opções de produtos.
- Links diretos para encomenda via WhatsApp.
- Animações de entrada com IntersectionObserver.
- Ano dinâmico no rodapé.

## Funcionalidades solicitadas que NÃO existem no código atual

O arquivo original não contém implementação de carrinho, persistência de pedidos em localStorage, pesquisa, seleção estruturada de sabores, formulário de contato, FAQ ou lightbox. Não foram apresentados como se estivessem testados nem foram removidos. A implementação de carrinho exigiria definir regras de variantes, quantidades, preços e fluxo de pedido antes de alterar o modelo comercial.

## Pendências que dependem do proprietário

- URL pública definitiva do site e eventual domínio próprio (necessários para canonical, og:url e sitemap absoluto).
- Endereço comercial, horário de atendimento e área/condições de entrega, se desejar divulgá-los.
- Formas de pagamento, prazos de encomenda e política de cancelamento.
- Confirmação dos preços e disponibilidade atuais do cardápio.
- Fotografias próprias/autorizadas dos produtos; as imagens atuais são ilustrativas e vêm de serviços externos.
- Confirmar se deseja um carrinho ou se o fluxo de encomenda exclusivamente pelo WhatsApp deve ser mantido.

## Testes que ainda precisam de ambiente de navegador

- Teste funcional em larguras 320, 360, 375, 390, 430, 768, 1024, 1366, 1440 e 1920 px.
- Navegação por teclado e leitor de tela.
- Teste real do compartilhamento em navegadores/dispositivos diferentes.
- Verificação de carregamento e disponibilidade de cada imagem externa.
- Console do navegador e validação completa de HTML/CSS/JavaScript.
- Lighthouse/PageSpeed e métricas LCP, INP e CLS.

## Limitações técnicas observadas

O site é estático e depende de Google Fonts, Unsplash e uma URL externa para uma imagem de salgados. A indisponibilidade desses serviços pode afetar tipografia ou imagens. O botão de compartilhar depende das APIs disponíveis no navegador e de contexto seguro para a área de transferência. Não existe backend para processar pedidos, pagamentos ou dados pessoais.
