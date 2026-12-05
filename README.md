# Portal Ford com conformidade LGPD — Sprint 6

Portal completo da Ford com navegação dinâmica, interatividade, comparação de veículos e conformidade com a Lei Geral de Proteção de Dados (LGPD) no formulário de contato.

> **Contexto:** Ford <Enter> — curso de Programação Front-end da Ford em parceria com o SENAI CIMATEC (Sprint 6)
> **Demo / site:** https://erickrochanascimento.github.io/LGPD-SPRINT6/

## Sobre

Este projeto foi desenvolvido como parte do Ford <Enter> (curso de Programação Front-end da Ford em parceria com o SENAI CIMATEC). O site apresenta um portal completo da Ford, com foco em navegação dinâmica, interatividade, comparação de veículos e, crucialmente, na conformidade com a Lei Geral de Proteção de Dados (LGPD) no formulário de contato.

O projeto é composto por três páginas principais, integradas entre si e complementadas por scripts que adicionam funcionalidades dinâmicas, como carrossel automático de imagens, comparador de veículos e formulário de contato com controle de consentimento LGPD.

## Funcionalidades

| Funcionalidade | Descrição | Status | Arquivo(s) |
| :--- | :--- | :--- | :--- |
| Página Inicial (Home) | Exibe o carrossel de imagens com botões de navegação e títulos clicáveis. | Completa | `index.html`, `carousel.js` |
| Página Lançamento | Mostra os modelos da Ford com vídeo promocional e opção de comparar dois veículos simultaneamente. | Completa | `lancamento.html`, `compare.js` |
| Página de Contato (Foco LGPD) | Contém formulário com validação de campos e controle de envio baseado na aceitação dos Termos e Condições (LGPD). | Completa | `contato.html`, `form.js` |
| Design Responsivo | Layout ajustável a diferentes resoluções de tela (desktop, tablet e mobile). | Completo | `style.css`, `form.css`, `lancamento.css` |
| Interatividade com JavaScript | Carrossel automático, botões de navegação e comparação dinâmica de veículos. | Completo | `carousel.js`, `compare.js`, `form.js` |
| Rodapé Social | Ícones e links para redes sociais (Facebook, YouTube, Instagram). | Completo | Todos |

## Tecnologias

- HTML5: estruturação semântica das páginas
- CSS3: estilização, layout e responsividade
- JavaScript: funcionalidades dinâmicas e interativas
- Google Fonts e Material Icons: ícones e tipografia moderna
- YouTube Embed: integração de vídeo promocional

## Pré-requisitos

- Nenhum — basta abrir no navegador

## Como rodar / visualizar

Acesse a demo online em https://erickrochanascimento.github.io/LGPD-SPRINT6/ ou abra o arquivo `index.html` no navegador.

## Estrutura

```
projeto-ford
│
├── index.html              # Página inicial (carrossel interativo)
├── lancamento.html         # Página de modelos e comparação de veículos
├── contato.html            # Página de formulário de contato (com controle LGPD)
│
├── js/
│   ├── carousel.js         # Lógica do carrossel de imagens
│   ├── compare.js          # Comparador de veículos
│   └── form.js             # Processamento, validação e lógica LGPD do formulário
│
├── css/
│   ├── style.css
│   ├── lancamento.css
│   └── form.css
│
└── img/
    └── ... (arquivos de imagem)
```

## Aprendizados / Contexto acadêmico

Durante o desenvolvimento deste projeto foram aplicados e aprimorados conceitos fundamentais de Front-End:

- **Conformidade Legal (LGPD):** implementação de um sistema de bloqueio do botão de envio (função `bloquear` em `form.js`) até que o usuário aceite explicitamente os Termos e Condições, simulando uma exigência legal de consentimento.
- Organização modular de CSS e JavaScript.
- Manipulação de DOM e eventos em JavaScript.
- Criação de classes e métodos para controle dinâmico de conteúdo.
- Uso de `setInterval`, `addEventListener` e métodos estáticos de classe.
- Comparação de objetos e atualização de conteúdo dinâmico via DOM.

## Autor

**Erick Rocha Luciano Nascimento** — Análise e Desenvolvimento de Sistemas (IFBA)
- GitHub: https://github.com/ErickRochaNascimento
- LinkedIn: https://www.linkedin.com/in/erickrochanascimento
