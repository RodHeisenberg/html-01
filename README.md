# Fundamentos do HTML5

**Professor Rodrigo Moreira dos Santos**

## Objetivo

Aprender a criar e organizar uma primeira página web com HTML5. Este material é destinado a iniciantes, sem conhecimento prévio de HTML, e reúne os exemplos utilizados na Aula 05 para consulta e experimentação.

HTML é uma linguagem de marcação: organiza o conteúdo. CSS define a aparência e JavaScript permite adicionar comportamentos. Nesta aula, o foco é HTML.

## Como utilizar este repositório

1. Crie uma conta no [GitHub](https://github.com/), caso ainda não tenha.
2. Na página deste repositório, clique em **Fork** e depois em **Create fork**. Isso cria uma cópia na sua conta.
3. No seu fork, clique em **Code > Download ZIP** e extraia os arquivos no computador. Não é necessário instalar Git para esta primeira aula.
4. Siga o [guia de instalação e uso do VS Code](GUIA-VSCODE.md).
5. Abra a pasta extraída no VS Code, escolha um exemplo e abra o arquivo HTML no navegador.
6. Experimente modificar o código, salve com Ctrl + S e atualize o navegador. Alterar arquivos locais não atualiza automaticamente o seu fork.

## Página inicial

Abra `index.html` no navegador para visualizar todos os assuntos em uma única página. Cada seção possui um link para seu exemplo individual. No VS Code, abra o mesmo arquivo para estudar a estrutura completa.

## Exemplos da aula

| Slides | Arquivo | Conteúdo |
| --- | --- | --- |
| 08 | [01-estrutura-basica.html](exemplos/01-estrutura-basica.html) | Estrutura básica |
| 10 | [02-secao-head.html](exemplos/02-secao-head.html) | Seção Head |
| 12 | [03-head-pizzaria.html](exemplos/03-head-pizzaria.html) | Head da pizzaria Bella Italia |
| 13 e 14 | [04-formatacao-textos-listas.html](exemplos/04-formatacao-textos-listas.html) | Formatação de textos e listas |
| 15 e 16 | [05-links-imagens.html](exemplos/05-links-imagens.html) | Links e imagens |
| 17 e 19 | [06-tabelas.html](exemplos/06-tabelas.html) | Tabelas |
| 17 e 18 | [07-formularios.html](exemplos/07-formularios.html) | Formulários |
| 17 e 19 | [08-audio-video.html](exemplos/08-audio-video.html) | Áudio e vídeo |
| 20 a 23 | [09-estrutura-semantica.html](exemplos/09-estrutura-semantica.html) | Estrutura semântica |

Os exemplos são adaptações dos trechos dos slides para documentos completos. Não há CSS nem JavaScript. As referências a folhas de estilo dos slides 10 e 12 foram retiradas para manter o foco em HTML. A pasta `assets` contém apenas recursos de mídia locais. O formulário foi adaptado para demonstrar validação nativa sem servidor; use dados fictícios. A aparência é a padrão do navegador. A página inicial demonstra os elementos em conjunto, sem resolver a atividade final.

## Anatomia de um elemento

```html
<p class="introducao">Meu primeiro parágrafo.</p>
```

`<p>` abre o elemento, `class` é um atributo, o texto é o conteúdo e `</p>` encerra o elemento. Elementos como `img` e `meta` não têm tag de fechamento.

## Tags HTML5 para consulta

| Tag ou declaração | Função |
| --- | --- |
| `<!DOCTYPE html>` | Declara o documento HTML moderno (não é uma tag). |
| `<html>` | Elemento raiz. |
| `<head>` | Configurações e metadados. |
| `<meta>` | Informações como charset, descrição e viewport. |
| `<title>` | Título da aba do navegador. |
| `<link>` | Referência a recursos externos, como favicon. |
| `<body>` | Conteúdo da página. |
| `<h1>` a `<h6>` | Níveis de títulos, do mais importante ao menos importante. |
| `<p>` | Parágrafo. |
| `<strong>` | Importância forte, geralmente em negrito. |
| `<em>` | Ênfase, geralmente em itálico. |
| `<ul>` | Lista não ordenada. |
| `<ol>` | Lista ordenada. |
| `<li>` | Item de lista. |
| `<a>` | Hiperlink. |
| `<img>` | Imagem. |
| `<table>` | Tabela de dados. |
| `<tr>` | Linha da tabela. |
| `<td>` | Célula de dados. |
| `<th>` | Célula de cabeçalho (complemento). |
| `<form>` | Formulário. |
| `<label>` | Rótulo de um campo. |
| `<input>` | Campo de entrada. |
| `<select>` | Lista de opções. |
| `<option>` | Opção de uma lista (complemento). |
| `<button>` | Botão. |
| `<audio>` | Áudio. |
| `<video>` | Vídeo. |
| `<header>` | Cabeçalho de página ou seção. |
| `<nav>` | Área de navegação. |
| `<main>` | Conteúdo principal. |
| `<article>` | Conteúdo independente, como uma notícia. |
| `<section>` | Seção temática. |
| `<aside>` | Conteúdo complementar. |
| `<footer>` | Rodapé de página ou seção. |
| `<div>` | Agrupamento genérico sem significado específico (complemento). |

### Atributos importantes

| Atributo | Função |
| --- | --- |
| `lang` | Idioma do documento. |
| `charset` | Codificação de caracteres. |
| `name`, `content` | Identificação e valor de metadados, entre outros usos. |
| `rel` | Relação com recurso vinculado. |
| `href` | Destino do link. |
| `src` | Caminho do recurso. |
| `alt` | Alternativa textual para imagem. |
| `id` | Identificador único de elemento. |
| `class` | Identificação de grupos de elementos. |
| `type` | Tipo do campo ou botão. |
| `placeholder` | Dica de preenchimento. |
| `for` | Associa label ao id do campo. |
| `action`, `method` | Destino e método de envio de formulário. |
| `controls` | Exibe controles de mídia. |

Comentários usam `<!-- comentário -->`.

## Atividade do slide 26

Crie um portal de notícias básico com cabeçalho, navegação, conteúdo principal com pelo menos dois artigos, seções, barra lateral com links relacionados e rodapé com copyright. Utilize `header`, `nav`, `main`, `article`, `section`, `aside` e `footer`. Crie seu próprio arquivo HTML. Não há solução pronta neste repositório.

## Referências

- [MDN Web Docs](https://developer.mozilla.org/pt-BR/docs/Web/HTML)
- [W3Schools HTML](https://www.w3schools.com/html/)
- [HTML Living Standard](https://html.spec.whatwg.org/)
- [Validador HTML](https://validator.w3.org/nu/)
