# Exemplos usando a sintaxe básica do Markdown

Markdown é escrito em um arquivo de texto puro. Esse texto é convertido para HTML para visualização. Este, por exemplo, é um parágrafo.

Um novo parágrafo é criado com uma linha em branco entre dois blocos de texto. 

Terceiro parágrafo, etc...

# Título de nível 1
## nível 2
### nível 3

E assim por diante até o nível 6

## Listas 

Para criar uma lista não-ordenada:

- primeiro
- segundo
- terceiro item da lista...

Para criar uma lista ordenada:

1. primeiro
1. segundo
1. terceiro item da lista

## Para criar blocos de código

Um bloco de código pode ser de texto simples, formatado usando uma fonte monoespaçada (é como um PRE no HTML)

```
Este é um bloco de texto pré-formatado. Ótimo para escrever código.

function oioioi() {
    console.log("Oi, oi, oi!!!");
}

```

Mas o mais legal é usar a "iluminação de sintaxe".

```javascript
/*
Este é um bloco de texto pré-formatado. Ótimo para escrever código.
*/
function oioioi() {
    console.log("Oi, oi, oi!!!");
}

```

Exemplo com HTML

```html
<body>
    <template hx-load="index.php"
            hx-target="#index"
            hx-trigger="load">
</body>
```

## Links

Um link tem as mesmas propriedades de um link em HTML. Ele tem uma referência e um texto.

```
Sintaxe:

[texto do link](referência)
```

[vá para a página 2](pagina2.md)


## Imagens

A diferença entre a sintaxe do link e da imagem é a exclamação na frente.
```
Sintaxe:

![texto alternativo](referência)
```
![Imagem Robo 1](imagemrobo1.png)

Assim carregamos a imagem e inserimos no texto.

## Blocos de citação

Blocos de citação são usados para citações e também como "caixas de destaque" para chamar atenção do leitor.

Exemplo, como citação:

> Se as coisas são difíceis<br>
> não é razão para não querê-las<br>
> Que tristes os caminhos<br>
> não fosse a presença distante das estrelas
>
> -- Mario Quintana

Ou como destaque:

> Este texto é importante. Você deveria ler com mais atenção!

Pode ser usada para observações, referências, etc...

## Formatação inline

Podemos usar negrito, italico, sublinhado, etc...

Um texto *em itálico* é escrito entre asteriscos.

Um texto negritado é escrito **entre dois** asteriscos.

Um trecho de código na mesma linha do texto que está sendo escrito pode ser inserido entre crases `desta forma` para ganhar destaque.

## Dá pra misturar HTML com Markdown

O próximo parágrafo usa HTML.

<figure style="text-align:center">
    <img src="imagemrobo1.png" width="50px">
    <figcaption>Imagem do robô</figcaption>
</figure>


## Tabelas - sintaxe extendida

| Syntax    | Description | Ok  
| ------    | ----------- | -- 
| Header    | Title       | abc
| Paragraph | Text        | xyz

