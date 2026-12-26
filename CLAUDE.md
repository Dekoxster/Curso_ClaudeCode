# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Projeto

Landing page estática "Minha Jornada com Claude", em um projeto de curso. Responda ao usuário e escreva o conteúdo da página em português do Brasil.

## Comandos

Não há build, lint, testes nem dependências. Para ver a página no navegador (macOS):

```sh
open Index.html
```

## Arquitetura

Toda a página fica em `Index.html` (com `I` maiúsculo): HTML e CSS embutido no `<style>`, sem JavaScript nem recursos externos.

- As cores são variáveis CSS em `:root`; use-as em vez de repetir valores.
- O botão do topo aponta para a âncora `#aprendizados`; mantenha os dois em sincronia.
- O título aparece em três lugares: `<title>`, `<h1>` e rodapé.
- Os emojis são escritos como entidades HTML numéricas (ex.: `&#127919;`).

A pasta fica em um disco externo, onde o macOS pode criar arquivos `._*` de metadados; ignore-os.
