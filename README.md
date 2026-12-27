# Projeto 1: Landing pages estáticas (Jornada e Pet Hotel)

Projeto de curso do Claude Code com duas landing pages independentes, escritas em português do Brasil e feitas apenas com HTML e CSS.

## Páginas

| Página | Arquivo | Conteúdo |
| --- | --- | --- |
| Minha Jornada com Claude | `Index.html` | Apresentação da jornada de aprendizado, com os cartões "Conversar", "Construir" e "Evoluir". |
| CanineCat Pet Hotel | `pet-hotel.html` | Página de um hotel para cães e gatos: cuidados incluídos, rotina do dia, o que trazer e reserva pelo WhatsApp. |

As duas páginas não têm links entre si.

## Tecnologias

- **HTML5** semântico (`header`, `nav`, `main`, `section`, `article`, `footer`).
- **CSS3** embutido em cada arquivo, na tag `<style>`:
  - variáveis CSS em `:root` para as cores;
  - Grid e Flexbox para o layout;
  - `clamp()` para a tipografia fluida;
  - `@media` para telas pequenas e para quem prefere menos movimento (em `pet-hotel.html`).
- **Fontes do sistema** e **emojis** como ícones.

Não há JavaScript, frameworks, bibliotecas externas, build ou dependências.

## Como executar

Clone o repositório e abra a página no navegador:

```sh
git clone https://github.com/Dekoxster/Curso_ClaudeCode.git
cd Curso_ClaudeCode

# macOS
open Index.html
open pet-hotel.html
```

Em outros sistemas, basta dar um duplo clique no arquivo.

## Estrutura

```
.
├── Index.html          # Minha Jornada com Claude
├── pet-hotel.html      # CanineCat Pet Hotel
├── logo-caninecat.png  # Logo e favicon do pet hotel
├── CLAUDE.md           # Orientações para o Claude Code
└── README.md
```

## Pendências

- [ ] Trocar o número de exemplo do WhatsApp (`5500000000000`) em `pet-hotel.html` pelo número real, no formato 55 + DDD + telefone.
