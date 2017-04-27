#Lynx Core Partials
Lynx-docs has a set of core partials that makes it easier to author [application/lynx+json content](http://lynx-json.org/specification/content/).

## Lynx partial
[Reference](http://lynx-json.org/specification/content/)

The `lynx` partial is the base partial that all other partials forward to. It's core function is to handle `spec.*` properties and put everything else in the value component of the value/spec pair.

### Examples
Simple text values. Don't need to specify hints if just using a text value.
```yaml
message>lynx: Hello
```

Simple object containers
```yaml
greeting>lynx:
  message>lynx: Hello
  name>lynx: John
```

Simple array containers
```yaml
greeting>lynx: [ { >lynx: Hello }, { >lynx: John } ]
```

Taking responsibility for hints and other spec properties
```yaml
firstName>lynx:
  spec.hints: ["http://example.com/hints/name", line, text]
  spec.input: true
  value: John
```

## Text partial
[Reference](http://lynx-json.org/specification/specifications/properties/hints/text.html)

The `text` partial can be used for all text values. It adds a hints array to the spec containing `text` and forwards everything else to the `lynx` partial.

### Examples
Simple text values
```yaml
message>text: Hello
```

Text input
```yaml
message>text:
  spec.input: true
  value: Hello
```

## Line partial
[Reference](http://lynx-json.org/specification/specifications/properties/hints/line.html)

The `line` partial can be used for all text values that don't include line feeds or carriage returns. It adds a hints array to the spec containing `line` and `text` and forwards everything else to the `lynx` partial.

### Examples
Simple line values
```yaml
message>line: Hello
```

Line input
```yaml
message>line:
  spec.input: true
  value: Hello
```

## Label partial
[Reference](http://lynx-json.org/specification/specifications/properties/hints/label.html)

The `label` partial can be used for all text values that are meant for labeling other content. It adds a hints array to the spec containing `label` and `text` and forwards everything else to the `lynx` partial.

### Examples
Simple label value
```yaml
label>: A label
```

## Image partial
[Reference](http://lynx-json.org/specification/specifications/properties/hints/image.html)

The `image` partial can be used for all text values that are meant for embedding image content. It adds a hints array to the spec containing `image` and `content` and forwards everything else to the `lynx` partial. It also adds default values for `src`, `type`, `width`, and `height` if they are not provided.

### Examples
Image with default content
```yaml
icon>image:
```

JPEG format image
```yaml
pic>image:
  src: /path/to/image.jpeg
  type: image/jpg
  width: 200
  height: 200
  alt: Picture of something
```

## Container partial
[Reference](http://lynx-json.org/specification/specifications/properties/hints/container.html)

The `container` partial can be used for generic container values (objects or arrays). It adds a hints array to the spec containing `container` and forwards everything else to the `lynx` partial. 

### Examples
Simple object container
```yaml
greeting>container:
  message>text: Hello
  name>text: John
```

Simple array containers
```yaml
greeting>container: [ { >text: Hello }, { >text: John } ]
```

## Header partial
[Reference](http://lynx-json.org/specification/specifications/properties/hints/header.html)

The `header` partial can be used for container values meant to contain heading content. It adds a hints array to the spec containing `header` and `container` and forwards everything else to the `lynx` partial. 

### Examples
Simple header
```yaml
header>:
  label>: A label
```

Header with label and other content
```yaml
header>:
  icon>image:
    src: /path/to/icon.jpg
    type: image/jpg
    height: 50
    width: 50
    alt: Icon representing header content
  label>: A label
```

## Complement partial
[Reference](http://lynx-json.org/specification/specifications/properties/hints/complement.html)

The `complement` partial can be used for container values meant to complement other content in the document. It adds a hints array to the spec containing `complement` and `container` and forwards everything else to the `lynx` partial. 

### Examples
Simple complement
```yaml
complement>:
  content>text: Some content for the complement
```

## Group partial
[Reference](http://lynx-json.org/specification/specifications/properties/hints/group.html)

The `group` partial can be used for container values meant to convey content that is grouped together. It adds a hints array to the spec containing `group` and `container` and forwards everything else to the `lynx` partial. 

### Examples
Simple object group
```yaml
group>:
  first>text: The quick brown fox
  next>text: jumps over the lazy dog
```

Simple array group
```yaml
group>: [ "The", "quick", "brown", "fox" ]
```

## List partial
[Reference](http://lynx-json.org/specification/specifications/properties/hints/list.html)

The `list` partial can be used for container values meant to convey content that is related but distinct. It adds a hints array to the spec containing `list` and `container` and forwards everything else to the `lynx` partial. 

### Examples
Simple object list
```yaml
list>:
  first>text: Eggs
  next>text: Milk
```

Simple array list
```yaml
list>: [ "Eggs", "Milk", "Butter" ]
```

## Table partial
[Reference](http://lynx-json.org/specification/specifications/properties/hints/table.html)

The `table` partial can be used for container values meant to convey a `list` of `group`. It adds a hints array to the spec containing `tabel`, `list` and `container` and forwards everything else to the `lynx` partial. 

### Examples
Simple table
```yaml
table>:
  - >group: [ "Column 1", "Column 2", "Column 3" ]
  - >group: [ "R1 C1", "R1 C2", "R1 C3" ]
  - >group: [ "R2 C1", "R2 C2", "R2 C3" ]
```

## Card partial
[Reference](http://lynx-json.org/specification/specifications/properties/hints/card.html)

The `card` partial can be used for containers that contain a small amount of discreet information. It adds a hints array to the spec containing `card` and `container` and forwards everything else to the `lynx` partial. 

### Examples
Simple card container
```yaml
card>:
  header>:
    label>: A Card
  something>text: Line One
  somethingElse>text: Line Two
```

## Form partial
[Reference](http://lynx-json.org/specification/specifications/properties/hints/form.html)

The `form` partial can be used for containers that are a boundary for a set of inputs to be submitted. It adds a hints array to the spec containing `form` and forwards everything else to the `lynx` partial. 

### Examples
Simple form container
```yaml
form>:
  header>:
    label>: My Form
  firstName>container:
    label>: First Name
    input>text:
      spec.input: firstName
      spec.labeledBy: label     
      value: John
  lastName>container:
    label>: Last Name
    input>text:
      spec.input: lastName
      spec.labeledBy: label     
      value: Doe
  submit>:
    label>: Submit this form
    action: .
    method: POST
```

## Link partial
[Reference](http://lynx-json.org/specification/specifications/properties/hints/link.html)

The `link` partial can be used for values that are hyperlinks to other content. It adds a hints array to the spec containing `link` and adds a `labeledBy` relationship if it contains a `label`. The remaining content is forwarded to the `lynx` partial. 

### Examples
Simple link
```yaml
link>:
  label>: A link
  href: /path/to/content/
```

## Submit partial
[Reference](http://lynx-json.org/specification/specifications/properties/hints/submit.html)

The `submit` partial can be used for values that describe how and where to submit `form` data. It adds a hints array to the spec containing `submit` and adds a `labeledBy` relationship if it contains a `label`. The remaining content is forwarded to the `lynx` partial. 

### Examples
Simple submit
```yaml
submit>:
  label>: A Submit Control
  action: /path/to/send/form-data
  method: POST
```
