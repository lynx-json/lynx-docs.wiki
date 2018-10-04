Data values are bound to templates using either the `<` character or the `=` character. The `<` character indicates that the bound value should be escaped in the resulting document. The `=` character indicates that the bound value should be placed literally in the resulting document.

## Examples
### Binding data value

Template:
```yaml
name<firstName: No name
``` 

Data:
```yaml
firstName: John
```

Result:
```json
{ "name": "John" }
```


### Binding data value with the same name
Template:
```yaml
name<: No name
```

Data:
```yaml
name: John
```

Result:
```json
{ "name": "John" }
```

### Default value used when doesn't exist in data
Template:
```yaml
name<: No name
```

Data:
```yaml
null
```

Result:
```json
{ "name": "No name" }
```

### Binding literal value

Template:
```yaml
quantity<: 0
```

Data:
```yaml
quanitity: 42
```

Result:
```json
{ "quantity": 42 }
```

## Handlebars configuration for escaping
Handlebars was created to render HTML. Because of this it's default content escaping logic assumes HTML escaping. Since the purpose of lynx-docs generated templates are to produce JSON, the handlebars engine needs to be configured for proper escaping. The following is a sample configuration using the Handlebars JavaScript library.

```javascript
const handlebars = require("handlebars");
handlebars.Utils.escapeExpression = function (toEscape) {
  if (toEscape === null || toEscape === undefined) return "";
  if ((typeof toEscape) !== 'string') return toEscape;

  let stringified = JSON.stringify(toEscape);
  return stringified.substr(1, stringified.length - 2);
};
```

## Handlebars configuration for allowing databing to `0` (zero) and `""` (empty string)
Handlebars uses an `isEmpty` check to determine if a value is falsey when rendering a template. In order to allow databinding to `0` (zero) or `""` (empty string), Handlebars will need to have the `isEmpty` implementation overridden. The following is a sample configuration using the Handlebars JavaScript library.

```javascript
const handlebars = require("handlebars");
handlebars.Utils.isEmpty = function (value) {
  if (!value && value !== "" && value !== 0) return true;
  if (Array.isArray(value) && value.length === 0) return true;
  return false;
};
```
