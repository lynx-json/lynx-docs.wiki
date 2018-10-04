The YAML based templating language was created to simplify the authoring of JSON documents that result from combining static and dynamic content. Since application/lynx+json documents are JSON documents, we wanted an easy and declaritive way to create them. We looked for a YAML based JSON templating language and didn't find what one that fit our needs so we created this one. 

The syntax is minimal with only 6 concepts used when authoring templates and 2 additional concepts used when authoring partials.

The YAML document is parsed, interpreted, and then transformed into a Handlebars template. The Handlebars template is executed with a data context, resulting in a JSON document.

The interpreter looks at YAML tags for any of the following tokens:

| Token      | Meaning                                                 |
|------------|--------------------------------                         |
| >          | [include partial content](./syntax-partial-referencing) |
| <          | [data bind (escaped)](./syntax-databinding)             |
| =          | [data bind (literal)](./syntax-databinding)             |
| #          | [positive section (bind object)](./syntax-sections)     |
| ^          | [negative section](./syntax-sections)                   |
| @          | [iterate over items](./syntax-iterating)                |
| ~          | placeholder (partial syntax)                            |
| *          | wildcard  (partial syntax)                              |

A YAML tag name must conform to the rules of YAML. Additionally, if the tag name contains any of the token characters listed above, it must be expressed as: 

```
[name][>][partial-name][<|=|#|^|@][binding-name]
```

- `name` (optional) The name of the member in the resulting JSON document.
- `>` (optional) Partial reference. A tag may have 0 or 1 partial reference. If a partial reference exists, then either `name` or `partial-name` are required to identify the partial reference.
- `partial-name` (optional) Name of the partial reference. If a partial reference is included and there no value for `partial-name` then `name` is used to identify the partial reference.
- `<|=|#|^|@` (optional) Binding reference. A tag may have 0 or 1 binding reference. If it exists, then either `name` or `binding-name` are required are required to identify the binding reference.
- `binding-name` (optional) Name of the binding reference. If a binding reference is included but there is no value for `binding-name` then `name` is used to identify the binding reference.

Example:

`key>text<firstName:`
