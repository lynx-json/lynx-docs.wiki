# Specification Properties
Lynx content is comprised of value/spec pairs where the value is the data and the spec (specification) provides metadata that describes the value. For details review the [application/lynx+json specification](http://lynx-json.org/specification/content/).

In order to add information to the specification you can either create the value/spec pair explicitly or you can reference partials and use short hand syntax. Below are examples of both approaches for each of the properties that may be added to the specification.

## Visibility
[Reference](http://lynx-json.org/specification/specifications/properties/visibility.html)

Without partials
```yaml
greeting:
  spec:
    hints: [text] #hints are required
    visibility: hidden
  value: Hello
```

Using Partials
```yaml
greeting>text: #partial adds the hints
  spec.visibility: hidden
  value: Hello
````

## Name
[Reference](http://lynx-json.org/specification/specifications/properties/name.html)

Without partials
```yaml
greeting:
  spec:
    hints: [text] #hints are required
    name: greeting
  value: Hello
```

Using Partials
```yaml
greeting>text: 
  spec.name: greeting
  value: Hello
````

## Hints
[Reference](http://lynx-json.org/specification/specifications/properties/hints.html)

Without partials
```yaml
greeting:
  spec:
    hints: [text] 
  value: Hello
```

Using Partials
```yaml
greeting>lynx: 
  spec.hints: [text]
  value: Hello
````

## Labeled By
[Reference](http://lynx-json.org/specification/specifications/properties/labeled-by.html)

Without partials
```yaml
firstNameSection:
  spec:
    hints: [container] #hints are required
  value:
    label: First Name
    firstName:
      spec:
        hints: [text] #hints are required
        input: true
        labeledBy: label
      value: John
```

Using Partials
```yaml
firstNameSection>section:
  label>: First Name
  firstName>text:
    spec.labeledBy: label
    spec.input: true
    value: John
````

## Input
[Reference](http://lynx-json.org/specification/specifications/properties/input.html)

Without partials
```yaml
firstName:
  spec:
    hints: [text] #hints are required
    input: true
  value: John
```

Using Partials
```yaml
firstName>text:
  spec.input: true
  value: John
````

## Validation
[Reference](http://lynx-json.org/specification/specifications/properties/validation.html)

Without partials
```yaml
firstNameRequiredMessage: 
  spec:
    hints: [text] #hints are required
  value: First Name is Required
firstName:
  spec:
    hints: [text] #hints are required
    input: true
    validation:
      required:
        invalid: firstNameRequiredMessage
  value: John
```

Using Partials
```yaml
firstNameRequiredMessage>text: First Name is Required
firstName>text:
  spec.input: true
  spec.validation:
    required:
      invalid: firstNameRequiredMessage
  value: John
````

### Required
[Reference](http://lynx-json.org/specification/specifications/properties/validation/required.html)

See examples in the Validation section above.

### Text
[Reference](http://lynx-json.org/specification/specifications/properties/validation/text.html)

Without partials
```yaml
firstNameMessage: 
  spec:
    hints: [text] #hints are required
  value: First Name must have at least 3 characters
firstName:
  spec:
    hints: [text] #hints are required
    input: true
    validation:
      text:
        minLength: 3
        invalid: firstNameMessage
  value: John
```

Using Partials
```yaml
firstNameMessage>text: First Name must have at least 3 characters
firstName>text:
  spec.input: true
  spec.validation:
    text:
      minLength: 3
      invalid: firstNameMessage
  value: John
````

### Number
[Reference](http://lynx-json.org/specification/specifications/properties/validation/number.html)

Without partials
```yaml
ageMessage: 
  spec:
    hints: [text] #hints are required
  value: You must be at least 18
age:
  spec:
    hints: [text] #hints are required
    input: true
    validation:
      number:
        min: 18
        invalid: ageMessage
  value: 12
```

Using Partials
```yaml
ageMessage>text: You must be at least 18
age>text:
  spec.input: true
  spec.validation:
    number:
      min: 18
      invalid: ageMessage
  value: 12
````
