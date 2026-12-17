# Landing Page: App Fitness

Landing page de um aplicativo fitness, com visual limpo, fundo branco e fonte Roboto. Feita apenas com HTML e CSS, sem frameworks e sem JavaScript.

![Tela de resumo do app](images/print_1.png)

## Como abrir

Não é preciso instalar nada. Abra o arquivo `index.html` no navegador.

A fonte Roboto é carregada do Google Fonts. Sem internet, a página usa Arial no lugar.

## Seções da página

| Seção | Conteúdo |
| --- | --- |
| Header | Logo "F" em um círculo e botão de download |
| Hero | Título, print principal do app e lista de pontos-chave |
| Funcionalidades | Calorias, exercícios e amigos, alternando print e texto |
| CTA | Botão grande de download e o texto "Totalmente gratuito" |
| Rodapé | "Todos os direitos reservados" |

## Estrutura de arquivos

```
├── index.html      Conteúdo da página
├── style.css       Estilos, com comentários sobre o posicionamento
├── images/         Prints do app (print_1 a print_4)
└── docs/plan.md    Plano com os requisitos do projeto
```

## Como o layout funciona

- **Header:** Flexbox, com a logo em uma ponta e o botão na outra.
- **Hero:** CSS Grid com três colunas (`1fr auto 1fr`), o que mantém o print no centro.
- **Funcionalidades:** CSS Grid com duas colunas. No segundo bloco, `order` inverte a posição do print e do texto.
- **Celular:** até 768px de largura, tudo passa para uma única coluna.

## Como personalizar

- **Cores e margem lateral:** altere as variáveis no início do `style.css`, dentro de `:root`.
- **Textos:** edite diretamente no `index.html`.
- **Imagens:** substitua os arquivos em `images/` mantendo os nomes. Se a proporção for diferente, ajuste também `width` e `height` no `index.html`.

## Pendências antes de publicar

- [ ] Trocar o `href="#download"` do botão "Baixar o app" pelo link real do aplicativo.
- [ ] Substituir os prints, que parecem ser do app Fitness da Apple, ou confirmar a autorização de uso.
- [ ] Revisar os textos das funcionalidades.
