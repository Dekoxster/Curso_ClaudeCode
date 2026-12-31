# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Projeto

Duas landing pages estáticas e independentes (sem links entre si), em um projeto de curso: "Minha Jornada com Claude" (`Index.html`) e "CanineCat Pet Hotel" (`pet-hotel.html`). Responda ao usuário e escreva o conteúdo das páginas em português do Brasil.

## Comandos

Não há build, lint, testes nem dependências. Para ver as páginas no navegador (macOS):

```sh
open Index.html
open pet-hotel.html
```

## Arquitetura

Cada página fica em um único arquivo: HTML e CSS embutido no `<style>`, sem JavaScript nem recursos externos. Não há CSS compartilhado entre elas.

Nas duas páginas:

- As cores são variáveis CSS em `:root`; use-as em vez de repetir valores. Cada página tem a própria paleta.
- Os emojis são escritos como entidades HTML numéricas (ex.: `&#127919;`).

### `Index.html` (com `I` maiúsculo)

- O botão do topo aponta para a âncora `#aprendizados`; mantenha os dois em sincronia.
- O título aparece em três lugares: `<title>`, `<h1>` e rodapé.

### `pet-hotel.html`

- O menu e o botão do topo apontam para as âncoras `#cuidados`, `#rotina` e `#reserva`; mantenha-os em sincronia.
- O nome "CanineCat Pet Hotel" aparece em três lugares: `<title>`, cabeçalho e rodapé.
- `logo-caninecat.png` é usado no cabeçalho e como favicon.
- O número do WhatsApp (`5500000000000`) é um exemplo, marcado com o comentário `TROCAR`.
- Em telas de até 720px, o menu mostra apenas o último link.
- Contraste: para texto laranja em fundo claro, use `--destaque-texto`; `--destaque` fica para fundos e bordas.

## Ambiente do Claude Code (`.claude/`)

Os hooks, registrados em `.claude/settings.json`, exigem `node` (as páginas continuam sem dependências):

- `SessionStart` (`hooks/init.js`): informa data, branch e último commit.
- `Stop` (`hooks/session-stop.js`): bloqueia o primeiro encerramento para pedir uma revisão do que foi feito.

O subagente `revisor-de-codigo` (`agents/revisor-code.md`) revisa o código sem modificar arquivos; use-o depois de escrever ou alterar código.

A pasta fica em um disco externo, onde o macOS pode criar arquivos `._*` de metadados; ignore-os.


## Git Commits
NEVER run git commit directly. Always use the commit skill for every git commit in this project, regardless of how the user requested it.
This applies to:

Explicit requests: "faz o commit", "commita", "commit das mudanças"
Implicit requests: "salva", "finaliza a feature", "pode subir"
Any situation where you would naturally run git commit

The commit skill enforces Conventional Commits specification and ensures consistent commit history across the project.