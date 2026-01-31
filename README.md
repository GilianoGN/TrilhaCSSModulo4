# 🎮 Construindo um Layout Responsivo Para o Site do Discord Com CSS

Este projeto é uma reprodução da página inicial do Discord, desenvolvida para consolidar conhecimentos avançados em CSS, com foco em responsividade, manipulação de filtros e organização de layout com Flexbox.



## 🚀 Tecnologias e Conceitos Aplicados

Neste projeto, explorei técnicas modernas de desenvolvimento front-end:

* **Custom Properties (Variáveis CSS)**: Centralização da paleta de cores e tipografia usando `:root`, facilitando a manutenção e consistência visual.
* **Design Responsivo (Mobile First)**: O layout foi estruturado para ser fluido em dispositivos móveis e se adaptar a telas de desktop através de Media Queries complexas.
* **Flexbox Avançado**: Utilização de `flex-direction: row-reverse` para criar a alternância visual das seções (imagem à direita/texto à esquerda), característica marcante do design do Discord.
* **CSS Filters**: Transformação dinâmica de ativos visuais via código, convertendo logotipos coloridos em versões monocromáticas para o rodapé usando `filter: invert()`.
* **Tipografia Externa**: Integração de fontes do Google Fonts (`Luckiest Guy`) para replicar a identidade visual lúdica da marca.

## 🛠️ Como o projeto foi estruturado

O desenvolvimento seguiu uma arquitetura de seções independentes:
1.  **Header**: Hero section com imagem de fundo responsiva e botões de call-to-action.
2.  **Main Content**: Seções de benefícios que alternam sua ordem visual em telas maiores para melhor escaneabilidade.
3.  **Footer**: Rodapé minimalista com foco em contraste e alinhamento centralizado.

## 📁 Estrutura de Pastas

```text
├── Assets/
│   ├── Image/       # Ativos visuais e ícones
│   └── Style/       # Arquivos CSS organizados
├── index.html       # Estrutura semântica do projeto
└── README.md        # Documentação