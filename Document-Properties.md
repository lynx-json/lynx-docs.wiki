# Document Properties
Lynx documents have special properties at the root of the document. These properties are `realm`, `base`, `context`, and `focus`. For details on the meaning and constraints for these values review the [application/lynx+json specification](http://lynx-json.org/specification/content/).

## Realm
Absolute `realm` example
``` yaml
realm: http://www.example.com/process/step/
>container:
  restOfDocument:  
```

Relative `realm` example. Absolute value is calculated relative to the realm of the current template.
```yaml
realm: ./process/step/
>container:
  restOfDocument:  
```

## Base
Base always needs to be an absolute URI
```yaml
base: http://www.example.com/
>container:
  restOfDocument:
```

## Context
Absolute `context` example
``` yaml
context: http://www.example.com/employees/john.doe/
>container:
  restOfDocument:  
```

Relative `context` example. Absolute value is calculated relative to the realm of the current template.
```yaml
context: ./employees/john.doe/
>container:
  restOfDocument:  
```

## Focus
Focus is used to instruct the user agent which element to set focus to when the document is displayed.
```yaml
focus: nameOfContentToFocus
>container:
  restOfDocument:
```
