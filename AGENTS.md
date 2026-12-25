# AGENTS.md

Este repositório existe para formatar textos em HTML para a opção **Página** do Énóis e guardar um acervo de publicações anteriores.

## Fonte de instruções

- Ao formatar ou revisar HTML para o Énóis, leia e siga integralmente [`INSTRUCOES.md`](INSTRUCOES.md).

## Independência criativa

- **Não use `posts/` como referência** visual, estrutural, tipográfica ou de CSS ao criar uma nova formatação.
- Cada post é único e deve nascer apenas do texto recebido e de `INSTRUCOES.md`. Só leia arquivos em `posts/` se o usuário pedir explicitamente (por exemplo, para consultar, comparar ou arquivar um post existente).

## Contrato técnico do Énóis

- Entregue sempre um único fragmento `<style>...</style><main class="enpj-page">...</main>`, sem `<!doctype>`, `<html>`, `<head>` ou `<body>` (o Énóis adiciona o wrapper ao publicar).
- Escopo total em `.enpj-page` (o host aplica estilos base em `body`, `h1–h6`, `p`, `a`, `img`, `table`, `pre`, `color-scheme: light dark` e `<base target="_blank">`).
- Tema claro/escuro exclusivamente com `<details class="enpj-theme-toggle"><summary>...</summary></details>` sem atributo `open` inicial e seletor `:has(.enpj-theme-toggle[open])`. Não use `<input>/<label>`, `checkbox/:checked`, `role="switch"` nem JS.
- Respeite a CSP aplicada pelo Énóis na publicação:
  `default-src 'none'; img-src https: data:; media-src https: data:; font-src data:; style-src 'unsafe-inline'; frame-src https://w.soundcloud.com; object-src 'none'; connect-src 'none'; worker-src 'none'; form-action 'none'`
  (sem scripts, fontes externas ou iframes de YouTube; preserve apenas links externos).

## Compactação

- Entregue o fragmento HTML/CSS **sempre compactado/minificado** (sem comentários desnecessários, indentação ou quebras de linha supérfluas) para ocupar menos espaço ao armazenar no Énóis e ficar com folga abaixo do limite de 100.000 caracteres.
- Preserve rigorosamente o conteúdo e a indentação interna de blocos de código (`<pre>`/`<code>`) presentes no texto original, além da validade do HTML/CSS e da acessibilidade.
- Só declare contagem de caracteres se ela tiver sido medida de verdade.

## Repositório e comunicação

- Responda em português (pt-BR).
- Não altere `INSTRUCOES.md`, `README.md` nem arquivos em `posts/` sem pedido explícito.
