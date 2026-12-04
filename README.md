# Sensorial MDC — Website

Website estático da Sensorial MDC, preparado para publicação no Netlify e GitHub Pages.

## Estrutura

```text
sensorial-mdc-website/
├── index.html
├── assets/
├── netlify.toml
└── README.md
```

## Netlify

1. Seleccione este repositório em **Add new project → Import an existing project**.
2. Configure o deploy como:
   - Build command: *(vazio)*
   - Publish directory: `.`
3. Publicar a branch `main`.

O ficheiro `netlify.toml` já contém essas definições e cabeçalhos de segurança.

## Publicação no GitHub Pages

O mesmo ficheiro `index.html` pode ser publicado a partir da branch `main` e da pasta `/ (root)`.
