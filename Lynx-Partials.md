`lynx-docs` includes partials that makes it easier to author [application/lynx+json content](http://lynx-json.org/specification/content/).

## `lynx` partial 
[Specification Reference](http://lynx-json.org/specification/content/)

The `lynx` partial is the base partial the partials described below delegate to. It's core function is to place `spec.*` properties in the `spec` object and put everything else in the `value` component of the value/spec pair.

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
greeting>lynx: [ { ">lynx": Hello }, { ">lynx": John } ]
```

Taking responsibility for hints and other spec properties
```yaml
firstName>lynx:
  spec.hints: ["http://example.com/hints/name", line, text]
  spec.input: true
  value: John
```

## `text` partial
[Specification Reference](http://lynx-json.org/specification/specifications/properties/hints/text.html)

The `text` partial is used for text values. It defaults `hints` to `["text"]` on the `spec` object and delegates to the `lynx` partial for additional processing.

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

## `line` partial
[Specification Reference](http://lynx-json.org/specification/specifications/properties/hints/line.html)

The `line` partial is used for text values that do not contain breaks. It defaults `hints` to `["line", "text"]` on the `spec` object and delegates to the `lynx` partial for additional processing.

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

## `label` partial
[Specification Reference](http://lynx-json.org/specification/specifications/properties/hints/label.html)

The `label` partial is used for values that represent a distinguishing name for another value. It defaults `hints` to `["label", "text"]` on the `spec` object and delegates to the `lynx` partial for additional processing.

### Examples
Simple label value
```yaml
label>: A label
```
## `container` partial
[Specification Reference](http://lynx-json.org/specification/specifications/properties/hints/container.html)

The `container` partial is used for values that contain other values. It defaults `hints` to `["container"]` on the `spec` object and delegates to the `lynx` partial for additional processing.

### Examples
Simple object container
```yaml
greeting>container:
  message>text: Hello
  name>text: John
```

Simple array containers
```yaml
greeting>container: [ { ">text": Hello }, { ">text": John } ]
```

## `form` partial
[Specification Reference](http://lynx-json.org/specification/specifications/properties/hints/form.html)

The `form` partial is used for values that contain other values and should be interpreted as a form. It defaults `hints` to `["form"]` on the `spec` object and delegates to the `lynx` partial for additional processing.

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

## `link` partial
[Specification Reference](http://lynx-json.org/specification/specifications/properties/hints/link.html)

The `link` partial is used for values that represent a hyperlink to other content. It adds a `labeledBy` relationship if the value contains a `label`, defaults `hints` to `["link"]` on the `spec` object, and delegates to the `lynx` partial for additional processing.

### Examples
Simple link
```yaml
link>:
  label>: A link
  href: /path/to/content/
```

## `submit` partial
[Specification Reference](http://lynx-json.org/specification/specifications/properties/hints/submit.html)

The `submit` partial is used for values that defines how and where to submit form data. It adds a `labeledBy` relationship if the value contains a `label`, defaults `hints` to `["submit"]` on the `spec` object, and delegates to the `lynx` partial for additional processing.

### Examples
Simple submit
```yaml
submit>:
  label>: A Submit Control
  action: /path/to/send/form-data
  method: POST
```

## `header` partial
[Specification Reference](http://lynx-json.org/specification/specifications/properties/hints/header.html)

The `header` partial is used for values that introduce other content. It defaults `hints` to `["header","container"]` on the `spec` object and delegates to the `lynx` partial for additional processing.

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

## `complement` partial
[Specification Reference](http://lynx-json.org/specification/specifications/properties/hints/complement.html)

The `complement` partial is used for values that are secondary in nature to sibling values. It defaults `hints` to `["complement", "container"]` on the `spec` object and delegates to the `lynx` partial for additional processing.

### Examples
Simple complement
```yaml
complement>:
  content>text: Some content for the complement
```

## `group` partial
[Specification Reference](http://lynx-json.org/specification/specifications/properties/hints/group.html)

The `group` partial is used for values that contain other values that represent an idea. It defaults `hints` to `["group", "container"]` on the `spec` object and delegates to the `lynx` partial for additional processing.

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

## `list` partial
[Specification Reference](http://lynx-json.org/specification/specifications/properties/hints/list.html)

The `list` partial is used for values that contain independent values that are related to each other in some way. It defaults `hints` to `["list","container"]` on the `spec` object and delegates to the `lynx` partial for additional processing.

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

## `table` partial
[Specification Reference](http://lynx-json.org/specification/specifications/properties/hints/table.html)

The `table` partial is used for values that are a `list` of values that are comparable to each other. It defaults `hints` to `["table","list","container"]` on the `spec` object and delegates to the `lynx` partial for additional processing.

### Examples
Simple table
```yaml
table>:
  - ">group": [ "Column 1", "Column 2", "Column 3" ]
  - ">group": [ "R1 C1", "R1 C2", "R1 C3" ]
  - ">group": [ "R2 C1", "R2 C2", "R2 C3" ]
```

## `card` partial
[Specification Reference](http://lynx-json.org/specification/specifications/properties/hints/card.html)

The `card` partial is used for values that contain other values that form a small amount of discrete information about a subject that has more depth. It defaults `hints` to `["card","container"]` on the `spec` object and delegates to the `lynx` partial for additional processing.

### Examples
Simple card container
```yaml
card>:
  header>:
    label>: A Card
  something>text: Line One
  somethingElse>text: Line Two
```

## `content` partial
[Specification Reference](http://lynx-json.org/specification/specifications/properties/hints/content.html)

The `content` partial is used for values meant to be embedded. It defaults `hints` to `["image", "content"]` on the `spec` object and delegates to the `lynx` partial for additional processing.

### Examples
Simple content object
```yaml
content>:
  src: /path/to/content/to/embed/
  type: text/plain
  alt: Description of content at src location
```

## `image` partial
[Specification Reference](http://lynx-json.org/specification/specifications/properties/hints/image.html)

The `image` partial is used for values meant to embed image content. It provides default values for `src`, `type`, `width`, and `height` if they are not provided, defaults `hints` to `["image", "content"]` on the `spec` object, and delegates to the `lynx` partial for additional processing.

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
