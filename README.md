# Sensorial MDC — Website

Website estático da Sensorial MDC, preparado para publicação no Netlify e GitHub Pages.

## Estrutura

```text
sensorial-mdc-website/
├── index.html
├── assets/
│   └── logo.svg
├── netlify.toml
└── README.md
```

## Netlify

1. Selecione este repositório em **Add new project → Import an existing project**.
2. Configuração:
   - Build command: *(vazio)*
   - Publish directory: `.`
3. Publique a branch `main`.

O ficheiro `netlify.toml` já contém as definições de publicação e cabeçalhos de segurança.

## Notas

- A página principal é `index.html`.
- O logótipo está em `assets/logo.svg`.
- O site usa Google Fonts; a tipografia personalizada depende de ligação à Internet.
- O formulário abre uma conversa no WhatsApp através do número configurado no código.
