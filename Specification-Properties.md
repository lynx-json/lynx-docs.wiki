# Specification Properties
Lynx content is comprised of value/spec pairs where the value is the data and the spec (specification) provides metadata that describes the value. For details review the [application/lynx+json specification](http://lynx-json.org/specification/content/).

In order to add information to the specification you can either create the value/spec pair explicitly or you can reference partials to reduce the amount of code you need to write. Below are examples of both approaches related to each property that may be added to the specification object.

## Visibility
[Reference](http://lynx-json.org/specification/specifications/properties/visibility.html)

Without partials
```yaml
greeting:
  spec:
    hints: [text] 
    visibility: hidden
  value: Hello
```

Using Partials
```yaml
greeting>text: 
  spec.visibility: hidden
  value: Hello
````

## Name
[Reference](http://lynx-json.org/specification/specifications/properties/name.html)

Without partials
```yaml
greeting:
  spec:
    hints: [text] 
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
    hints: [container]
  value:
    label: First Name
    firstName:
      spec:
        hints: [text]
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
    hints: [text] 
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
    hints: [text] 
  value: First Name is Required
firstName:
  spec:
    hints: [text]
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
    hints: [text] 
  value: First Name must have at least 3 characters
firstName:
  spec:
    hints: [text] 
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
    hints: [text] 
  value: You must be at least 18
age:
  spec:
    hints: [text] 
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

### Content
[Reference](http://lynx-json.org/specification/specifications/properties/validation/content.html)

Without partials
```yaml
message: 
  spec:
    hints: [text] 
  value: Must be a video smaller than 4 Mb
movie:
  spec:
    hints: [content] 
    input: true
    validation:
      content:
        type: video/*
        maxLength: 4000000
        invalid: message
  value: null
```

Using Partials
```yaml
message>text: Must be a video smaller than 4 Mb
movie>content:
  spec.input: true
  spec.validation:
    content:
      type: video/*
      maxLength: 4000000
      invalid: message
  value: null
````

## Submitter
[Reference](http://lynx-json.org/specification/specifications/properties/submitter.html)

Without partials
```yaml
label: 
  spec:
    hints: [label, text] 
  value: What did you like about the movie?
comments:
  spec:
    hints: [text]
    input: true
    labeledBy: label
    submitter: like
  value: null
dislike:
  spec:
    hints: [submit]
  value:
    action: /dislike/comments
    method: POST
like:
  spec:
    hints: [submit]
  value:
    action: /like/comments
    method: POST
```

Using Partials
```yaml
label>: What did you like about the movie?
comments>text:
  spec.input: true
  spec.labeledBy: label
  spec.submitter: like
  value: null
dislike>submit:
  action: /dislike/comments
  method: POST
like>submit:
  action: /like/comments
  method: POST
````

## Extension Properties
[Reference](http://lynx-json.org/specification/specifications/properties/)

Extension properties are a way to add custom metadata to a specification.

Without Partials
```yaml
name:
  spec:
    hints: [text]
    "http://example.com/extensions/property": someValue
  value: John
```

Using Partials
```yaml
name>text:
  "spec.http://example.com/extensions/property": someValue
  value: John
````
