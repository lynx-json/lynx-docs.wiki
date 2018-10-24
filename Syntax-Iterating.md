Looping over iterable structures (arrays, lists, etc.) is done using the `@` character and referencing the value to iterate over by name.

## Examples

### Simple iteration over a list

Template content: 
```yaml
myList>table:
  - "@items>group"
      first>text:
        value<firstName:
      last>text:
        value<lastName:
```

Data content:
```yaml
items:
  - firstName: John
    lastName: Smith
  - firstName: Joe 
    lastName: Johnson
```

### List is empty or doesn't exist

Template content: 
```yaml
myList>table:
  - "@items>group":
      first>text:
        value<firstName:
      last>text:
        value<lastName:
    "^items>text": Doesn't exist
```

Data content:
```yaml
items: null
```