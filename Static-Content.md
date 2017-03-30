# Static Content
Static content is embedded in the template and does not change.

Static content scenarios
- [Text Value](#static-text-value)
- [Object Value](#static-object-value)
- [Array Value](#static-array-value)

## <a name="static-text-value"></a>Text Value
Simple text value example
```yaml
title: Fletch
```

Text values with special characters need to be quoted.
```yaml
message: "{{braces need quotes}}"
```

## <a name="static-object-value"></a>Object Value
Simple object value example
```yaml
golfer:
  name: Ty
  handicap: 0
caddy:
  name: Danny
```

## <a name="static-array-value"></a>Array Value
Array example with text values
```yaml
movies:
  - Fletch
  - Christmas Vacation
```

Array example with object values
```yaml
movies:
  - title: Fletch
    yearReleased: 1985
  - title: Christmas Vacation
    yearReleased: 1989
```
