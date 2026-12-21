<p align="center">
  <img src="icon.png" alt="Logo JavaScript Docstrings" width="128">
</p>

<h1 align="center">JavaScript Docstrings</h1>

<p align="center">Insere comentários JSDoc prontos em JavaScript.</p>

<p align="center">
  <a href="https://marketplace.visualstudio.com/items?itemName=EstevamSouza.snippets-js-docstrings"><img alt="Visual Studio Marketplace" src="https://img.shields.io/badge/Marketplace-0.0.9-0078D4"></a>
  <a href="https://github.com/estevam5s/snippets-js-docstrings/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/estevam5s/snippets-js-docstrings/actions/workflows/ci.yml/badge.svg"></a>
  <img alt="VS Code" src="https://img.shields.io/badge/VS%20Code-1.41.0%2B-2C2C32">
  <img alt="Licença MIT" src="https://img.shields.io/badge/licen%C3%A7a-MIT-2C2C32">
</p>

<p align="center">
  <a href="https://marketplace.visualstudio.com/items?itemName=EstevamSouza.snippets-js-docstrings">Marketplace</a> ·
  <a href="https://lojaextensoes.sysresearch.com.br/itens/EstevamSouza.snippets-js-docstrings">Encaixe</a> ·
  <a href="CHANGELOG.md">Mudanças</a> ·
  <a href="https://github.com/estevam5s/snippets-js-docstrings/issues">Problemas</a>
</p>

Coloque o cursor na função, classe ou variável, rode um comando e o bloco JSDoc aparece logo acima, com as marcações certas para preencher.

## Índice

- [Instalação](#instalação)
- [Demonstração](#demonstração)
- [Como usar](#como-usar)
- [Comandos](#comandos)
- [Extensão irmã](#extensão-irmã)
- [Desenvolvimento](#desenvolvimento)
- [Publicação e CI](#publicação-e-ci)
- [Problemas e sugestões](#problemas-e-sugestões)
- [Licença](#licença)

## Instalação

No VS Code, abra o painel de extensões (`Ctrl+Shift+X`), procure por **Snippets em JavaScript Docstrings** e clique em **Instalar**. Pelo terminal:

```bash
code --install-extension EstevamSouza.snippets-js-docstrings
```

Também dá para baixar o `.vsix` nas [releases](https://github.com/estevam5s/snippets-js-docstrings/releases) ou na [página da extensão na Encaixe](https://lojaextensoes.sysresearch.com.br/itens/EstevamSouza.snippets-js-docstrings) e usar **Instalar do VSIX** no menu do painel de extensões.

## Demonstração

![JavaScript Docstrings em uso](demo.gif)

## Como usar

1. Abra a pasta do projeto.
2. Abra a paleta de comandos com `Ctrl+Shift+P` (no Mac, `Cmd+Shift+P`).
3. Rode `JSDocs: Class` ou outro comando da lista.

## Comandos

| Comando | Identificador |
|---|---|
| JSDocs: Class | `extension.class` |
| JSDocs: Function | `extension.function` |
| JSDocs: Author | `extension.author` |
| JSDocs: Constant variable | `extension.constantVariable` |
| JSDocs: Header | `extension.header` |
| JSDocs: Deprecated item | `extension.deprecated` |
| JSDocs: Generator function | `extension.generator` |
| JSDocs: Global variable | `extension.globalVariable` |
| JSDocs: Read-Only item | `extension.readOnly` |
| JSDocs: this Keyword | `extension.thisKeyword` |
| JSDocs: To-Do | `extension.toDo` |
| JSDocs: Data types notations | `extension.dataTypes` |
| JSDocs: Object | `extension.object` |
| JSDocs: Version | `extension.version` |
| JSDocs: Link | `extension.link` |
| JSDocs: Experimental | `extension.experimental` |
| JSDocs: Suppress | `extension.suppress` |
| JSDocs: Default value | `extension.defaultVal` |
| JSDocs: Summary | `extension.summary` |
| JSDocs: Tutorial | `extension.tutorial` |
| JSDocs: InheritDoc | `extension.inheritDoc` |
| JSDocs: Override | `extension.override` |
| JSDocs: Variation | `extension.variation` |
| JSDocs: Template | `extension.template` |
| JSDocs: Example | `extension.example` |
| JSDocs: Throws | `extension.throws` |
| JSDocs: Package | `extension.package` |
| JSDocs: Public | `extension.public` |
| JSDocs: Private | `extension.private` |
| JSDocs: Interface | `extension.interface` |
| JSDocs: Enum | `extension.enumVariable` |
| JSDocs: Mixin | `extension.mixin` |
| JSDocs: Namespace | `extension.namespace` |
| JSDocs: Typedef | `extension.typedef` |
| JSDocs: Callback | `extension.callback` |
| JSDocs: Constructor | `extension.constructor` |
| JSDocs: Event | `extension.event` |
| JSDocs: Static setter | `extension.staticSetter` |
| JSDocs: Static getter | `extension.staticGetter` |
| JSDocs: Setter | `extension.setter` |
| JSDocs: Method | `extension.method` |
| JSDocs: Async static method | `extension.asyncStaticMethod` |
| JSDocs: Static method | `extension.staticMethod` |

## Extensão irmã

[TypeScript Docstrings](https://github.com/estevam5s/snippets-ts-docstrings): Insere comentários JSDoc prontos em TypeScript.

## Desenvolvimento

```bash
git clone https://github.com/estevam5s/snippets-js-docstrings.git
cd snippets-js-docstrings
node scripts/verificar.mjs   # confere arquivos, JSON, comandos e chaves esquecidas
npm run empacotar             # gera o .vsix
```

Para testar no editor, abra a pasta no VS Code e aperte `F5`, ou instale o `.vsix` gerado com `code --install-extension snippets-js-docstrings-0.0.9.vsix`.

## Publicação e CI

Cada envio para a `main` passa pelo [GitHub Actions](.github/workflows/ci.yml): confere a extensão e gera o pacote.

Uma tag de versão publica:

```bash
npm version patch            # sobe a versão e cria a tag
git push --follow-tags
```

Se a versão do `package.json` ainda não saiu, crie só a tag: `git tag v0.0.9 && git push origin v0.0.9`.

O fluxo envia o `.vsix` e o código para a [Encaixe](https://lojaextensoes.sysresearch.com.br), que publica no Visual Studio Marketplace, e cria a release aqui com o pacote anexado. O repositório não guarda senha: a loja confere a identidade que o próprio GitHub assina em cada execução e só aceita a extensão deste repositório. Antes de criar a tag, escreva a versão nova no [CHANGELOG.md](CHANGELOG.md).

## Problemas e sugestões

Abra uma [issue](https://github.com/estevam5s/snippets-js-docstrings/issues) com a versão do VS Code, o que você fez e o que esperava ver. O que mudou em cada versão está no [CHANGELOG.md](CHANGELOG.md).

## Licença

[MIT](LICENSE). O código parte do projeto JavaScript Docstrings, de Massi Faqiri (MIT). O aviso original está no arquivo de licença.
