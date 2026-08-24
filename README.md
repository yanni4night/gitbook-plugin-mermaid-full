# gitbook-plugin-mermaid-full
[![NPM version][npm-image]][npm-url] [![Downloads][downloads-image]][npm-url]

Mermaid plugin for gitbook.

>Safe [mermaid](https://github.com/knsv/mermaid) plugin for gitbook. It won't conflict with other plugins.

```js
// book.json
{
    "plugins": [
        "mermaid-full@>=0.5.1"
    ]
}

```

## Usage

Use `graph` (not `mermaid` or `{% mermaid %}`) as the code block language:

```graph
graph TD;
    A-->B;
```

This will render the diagram in GitBook.

[npm-url]: https://npmjs.org/package/gitbook-plugin-mermaid-full
[downloads-image]: http://img.shields.io/npm/dm/gitbook-plugin-mermaid-full.svg
[npm-image]: http://img.shields.io/npm/v/gitbook-plugin-mermaid-full.svg
