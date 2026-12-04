# Página de Captura com SASS

Página de inscrição (landing page) para a **Jornada Python**, construída com HTML, **SASS** e JavaScript puro. O CSS segue a arquitetura **7-1** e a nomenclatura **BEM**, e passa por um pipeline de build com **PostCSS + Autoprefixer**.

🔗 **Ver online:** https://daviobl2014-hub.github.io/pagina-captura-sass/

> Projeto de estudo do curso **HTML & CSS Impressionador**: recriação de uma página de inscrição da Hashtag Treinamentos para praticar SASS e responsividade. Não é a página oficial; marca, textos e imagens pertencem à Hashtag.

![Topo da página no desktop](docs/screenshots/desktop-hero.png)

## Prévia

| Desktop | Mobile |
| :---: | :---: |
| <img src="docs/screenshots/desktop-full.png" width="480" alt="Página completa no desktop"> | <img src="docs/screenshots/mobile.png" width="300" alt="Versão mobile"> |

### Popup de inscrição

Os botões "Quero participar" abrem um popup com o formulário de cadastro. É só demonstração: o envio está desativado e nenhum dado é coletado.

![Popup de inscrição](docs/screenshots/popup.png)

## Tecnologias

- HTML5
- SASS (SCSS) com módulos `@use`
- JavaScript (vanilla)
- PostCSS + Autoprefixer
- npm-run-all

## Estrutura do SASS

```
sass/
├── abstracts/   # variáveis, mixins e placeholders (%)
├── base/        # reset e tipografia
├── components/  # aviso, botão, caixa, passo, rodapé, popup
├── layout/      # seções e containers
├── pages/       # estilos específicos da página de inscrição
└── main.scss    # importa tudo
```

## Um pouco do código

Os mixins `flex` e `respond` concentram o layout flexbox e os breakpoints em um único lugar:

![Mixins do _helpers.scss](docs/screenshots/codigo-helpers.png)

Usando o mixin em um componente:

```scss
%titulo {
  font-size: 4.88rem;
  line-height: 1;

  @include respond(small) {
    font-size: 3.98rem;
  }

  @include respond(tiny) {
    font-size: 3.32rem;
  }
}
```

Os botões são montados com placeholders e `@extend`, e a cor da borda é calculada a partir da cor de fundo com `sass:color`:

```scss
%botao--amarelo {
  background-color: $cor-amarelo-claro;
  border-color: color.adjust($cor-amarelo-claro, $lightness: -35%);
  color: color.adjust($cor-azul-escuro, $lightness: -10%);
}

.botao {
  @extend %botao;

  &--amarelo {
    @extend %botao--amarelo;
  }
}
```

## Como rodar

```bash
# instalar as dependências
npm install

# compilar o SASS em modo watch durante o desenvolvimento
npm run watch:sass

# build final: compila, aplica prefixos e minifica
npm run build:css
```

Depois é só abrir o `index.html` no navegador.

### Pipeline de build

| Script | O que faz |
| --- | --- |
| `compile:sass` | `sass/main.scss` → `css/style.comp.css` |
| `prefix:css` | adiciona prefixos de navegador com Autoprefixer → `css/style.prefix.css` |
| `compress:css` | minifica → `css/style.css` |
| `build:css` | roda os três em sequência |

## Autor

Feito por **Davi Barbosa**.
