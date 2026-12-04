# Guia de instalação e uso do Visual Studio Code

Professor Rodrigo Moreira dos Santos

## 1. Instalação no Windows

1. Acesse https://code.visualstudio.com/download.
2. Selecione Windows e baixe o **User Installer** adequado ao seu computador (normalmente x64; ARM64 em dispositivos ARM).
3. Abra o instalador baixado, aceite os termos e avance.
4. Mantenha o local padrão. Se disponíveis, marque Add to PATH e as opções de abrir arquivos e pastas com Code.
5. Clique em Install e depois Finish. Abra o Visual Studio Code pelo menu Iniciar.

Para macOS ou Linux, utilize o instalador correspondente no mesmo site.

## 2. Interface em português (opcional)

Abra Extensions (Ctrl + Shift + X), procure **Portuguese (Brazil) Language Pack**, publicado pela Microsoft, instale e reinicie se solicitado. [Extensão](https://marketplace.visualstudio.com/items?itemName=MS-CEINTL.vscode-language-pack-pt-BR).

## 3. Abrir os exemplos

Faça o fork e baixe o ZIP conforme o README. Extraia a pasta. No VS Code, escolha File > Open Folder (Arquivo > Abrir Pasta), selecione a pasta extraída e confirme. No Explorer (Ctrl + Shift + E), abra primeiro `index.html` na raiz; depois abra a pasta exemplos e clique em 01-estrutura-basica.html.

## 4. Criar seu primeiro arquivo

No Explorer, clique no ícone New File (Novo Arquivo) e digite `minha-pagina.html`. A extensão deve ser .html, não .txt. Digite:

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <title>Minha página</title>
</head>
<body>
  <h1>Olá, mundo!</h1>
  <p>Estou aprendendo HTML.</p>
</body>
</html>
```

Salve com Ctrl + S. Dica: em um arquivo HTML vazio, digite `!` e selecione a sugestão Emmet com Tab ou Enter para gerar uma estrutura inicial.

## 5. Visualizar no navegador

Abra a pasta no Explorador de Arquivos do Windows e dê dois cliques no arquivo HTML. Ele será aberto no navegador. Altere o título h1 no VS Code, salve e pressione F5 no navegador para ver o resultado.

## 6. Live Server (opcional)

No VS Code, abra Extensions (Ctrl + Shift + X). Procure **Live Server**, de Ritwick Dey, e clique em Install. [Extensão](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer).

Abra o arquivo HTML, clique com o botão direito no editor e selecione Open with Live Server. O navegador abrirá uma página local (normalmente localhost ou 127.0.0.1 na porta 5500). Ao salvar alterações, o navegador normalmente atualiza automaticamente. Para encerrar, clique na indicação da porta na barra inferior.

Não é obrigatório instalar a extensão para trabalhar com HTML.

## 7. Atalhos úteis

| Atalho | Função |
| --- | --- |
| Ctrl + S | Salvar |
| Ctrl + Z | Desfazer |
| Ctrl + F | Buscar no arquivo |
| Ctrl + Shift + E | Explorer |
| Ctrl + Shift + X | Extensões |
| Shift + Alt + F | Formatar documento |

## 8. Problemas comuns

- Página não atualiza: salve o arquivo e atualize o navegador.
- Código aparece como texto: verifique a extensão .html.
- Imagem não aparece: confira nome e caminho do arquivo; extraia o ZIP inteiro.
- Live Server não aparece: abra uma pasta e um arquivo HTML, ou use o navegador diretamente.
- Formulário não envia: HTML sozinho não implementa um servidor.

Nesta aula não é necessário instalar Python, Node.js, Git ou configurar um terminal. O fork é feito pelo navegador. A cópia local serve para praticar; para publicar uma alteração no fork, você pode enviar o arquivo editado pelo botão Add file > Upload files no GitHub, na pasta correspondente.
