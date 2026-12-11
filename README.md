# Gerenciador Telegraph

Página em HTML para criar, editar e acompanhar suas postagens no [Telegraph](https://telegra.ph), direto do navegador, sem instalar nada.

**Acesse:** https://rubenbruno89.github.io/gerenciador-de-telegra.ph/

## Recursos

- **Postagens:** lista todas as suas páginas com o número de visualizações. Dá para editar, abrir ou copiar o link de cada uma.
- **Editor:** escreva em texto simples e a página converte para o formato do Telegraph. Publica uma postagem nova ou atualiza uma existente.
- **Conta:** crie uma conta do Telegraph na própria página ou use o token de uma conta que você já tenha.

## Como usar

1. Abra o link acima.
2. Na aba **Conta**, crie uma conta nova ou cole o seu token de acesso e clique em **Salvar token**.
3. Clique em **Nova postagem**, escreva o título e o conteúdo e clique em **Publicar**.
4. Para alterar uma postagem, vá em **Postagens** e clique em **Editar**.

## Como escrever no editor

| Para fazer isso | Escreva assim |
| --- | --- |
| Novo parágrafo | Deixe uma linha em branco |
| Título | `# Título` |
| Subtítulo | `## Subtítulo` |
| Citação | `> texto` |
| Lista com marcadores | `- item` |
| Lista numerada | `1. item` |
| Linha divisória | `---` |
| Negrito | `**texto**` |
| Itálico | `*texto*` |
| Código | `` `texto` `` |
| Link | `[texto](https://link)` |
| Imagem | `![legenda](https://url-da-imagem.jpg)` |

## Observações

- O token de acesso fica salvo apenas no seu navegador. Guarde-o em local seguro: quem tem o token consegue editar as suas páginas.
- As imagens precisam estar em um endereço público (URL). O envio de arquivos não está incluído.
- A API do Telegraph não permite excluir páginas. Para "apagar" uma postagem, edite e esvazie o conteúdo.
- O conteúdo de cada página tem limite de 64 KB.

## Tecnologias

HTML, CSS e JavaScript puro em um único arquivo, usando a [API do Telegraph](https://telegra.ph/api).
