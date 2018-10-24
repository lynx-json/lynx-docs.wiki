Partials are reusable template content that can be included by referencing their name. Partials reduce duplication by encapsulating template content in a central location. To reference and include the content of a partial, the `>` character is used in a tag name.

## Examples

### Simple partial reference

Template content:
```yaml
example>text:
``` 

Partial content:
```yaml
spec: 
  hints: ['text']
value: Some text
```

Result content:
```json
{ 
  "example": { 
    "spec": { "hints": [ "text" ] }, 
    "value": "Some text" 
  } 
}
```

## Resolving partials
Partials can be represented as `*.yml|js|json` files in a `_partials` folder or they can be files with a `*.partial.yml|js|json` pseudo extension. When a partial reference is found in a template, the partial is searched for starting in the directory of template containing the partial reference. If a matching partial name is not found lynx-docs moves up the directory hierarchy one level and scans again. This process of walking the hierarchy continues until the directory where lynx-docs was launched from is reached. If the partial is still not found, then lynx-docs scans its partial directory for [base partials](./lynx-partials).