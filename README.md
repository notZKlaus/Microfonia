# Microfonia

Site de um festival fictício de rock independente, feito como projeto de estudo de HTML e CSS. O Microfonia acontece em dois dias, num galpão na zona leste de São Paulo, com nove bandas no line-up.

O projeto foi construído do zero, sem framework e sem JavaScript. Até o menu do celular abre e fecha só com CSS.

## O que tem na página

A página tem um cabeçalho com menu e uma abertura com o nome do festival e a data. Depois vem o line-up com as nove bandas e os horários, os ingressos com três opções (a do meio aparece em destaque) e as perguntas frequentes, que abrem e fecham ao clicar. No final ficam um formulário para avisar quando a venda abrir e o rodapé.

## Como foi feito

O site foi pensado primeiro para o celular e depois adaptado para telas grandes. A versão de desktop entra a partir de 1024px de largura, com uma media query em cada arquivo de CSS.

Algumas técnicas usadas:

- Menu hambúrguer com checkbox e o seletor `:checked`, sem nenhuma linha de JavaScript.
- Perguntas frequentes com `<details>` e `<summary>`, trocando a setinha padrão por "+" e "−".
- Flexbox para a abertura, o formulário e o rodapé, e Grid para o line-up e os ingressos.
- Nomes de classe no padrão BEM (`bloco__elemento` e `bloco--modificador`).
- Cores e fontes guardadas em variáveis no `:root`.

## Organização dos arquivos

```
festival-microfonia/
├── index.html
├── CSS/
│   ├── reset.css       zera os estilos padrão do navegador
│   ├── styles.css      variáveis, títulos e botões usados no site todo
│   ├── header.css      cabeçalho e menu
│   ├── infos.css       abertura
│   ├── lineup.css      line-up
│   ├── ingressos.css   ingressos
│   ├── perguntas.css   perguntas frequentes
│   ├── avise-me.css    formulário de aviso
│   └── footer.css      rodapé
└── img/                imagens das bandas e da abertura, em .webp
```

Cada seção tem o seu próprio arquivo de CSS, assim fica fácil achar o que precisa mudar.

## Identidade visual

| Nome | Cor |
|---|---|
| Papel | `#ECEAE4` |
| Tinta | `#1B1A1F` |
| Azul | `#3354FF` |
| Rosa | `#FF48B0` |
| Amarelo | `#FFE800` |

As fontes são a Anybody, nos títulos, e a Hanken Grotesk, nos textos. As duas vêm do Google Fonts.

## Como abrir

Baixe ou clone o repositório e abra o `index.html` no navegador. Não precisa instalar nada.

```
git clone https://github.com/notZKlaus/festival-microfonia.git
```

---

Festival fictício. Projeto de estudo de ZKlaus.
