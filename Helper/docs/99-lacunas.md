# 99 — Lacunas e observações do crawl Helper

## Cobertura

- Documentos REST API capturados: **364**.
- Categorias principais detectadas: **28**.
- Documentos na aba APIs: **128**.

## Limitações

- Conteúdo foi extraído do HTML renderizado salvo no WordPress REST API; vídeos, iframes, imagens e embeds podem aparecer apenas como texto parcial ou não aparecer.
- Os links retornados pela API vinham no host legado `myplan.airsmart.com.br`; foram normalizados para `help.resolv.chat` nos Markdown.
- A extração automática de endpoints identifica URLs, métodos e campos por regex; quando um artigo usa imagem/print para explicar um payload, pode faltar detalhe textual.
- Nenhum endpoint foi chamado e nenhum teste externo foi disparado.

## Próxima verificação recomendada

1. Abrir manualmente os artigos críticos de API que ficarem sem URL/método detectado.
2. Conferir os artigos que dependem de vídeo/imagem.
3. Validar contra a plataforma de teste antes de usar endpoints em produção.
