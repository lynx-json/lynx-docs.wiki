Outputting different content based on simple conditions can be accomplished with section tokens. The `#` character is used to indicate positive sections (truthy conditions) while the `^` character is used to indicate negative sections (falsey conditions). 

## Examples

### Conditional content based on presence or absence of URL value

Template content: 
```yaml
option:
  "#optionURL>link":
    href<optionURL:
    label>: Review option
  "^optionURL>text": 
    spec.visibility: hidden
    value: null
```

Data content:
```yaml
optionURL: /the/option/url/
```
