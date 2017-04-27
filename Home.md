Welcome to the lynx-docs wiki!

There are four main concepts to consider when authoring application/lynx+json documents using lynx-docs. Those concepts are realms, templates, data, and variants.

## Realms
Realms are described in the lynx-json specification at [http://lynx-json.org/specification/realm/](http://lynx-json.org/specification/realm/).

Folders in the server represent realms. Realms may contain template file(s), data file(s), static content file(s) and other realm(s).

## Templates
Lynx templates are authored using YAML. For details on YAML syntax see [http://yaml.org/](http://yaml.org/). Lynx templates are transformed to some other template syntax to be bound to data in order to create the final document. In the static server Lynx templates are transformed to handlebars and then bound to static data files. In a dynamic server, the same handlebars templates are bound to dynamic data to create a dynamic application.

### Template Files
Lynx templates files are in the form of `<template>.lynx.yml` (e.g. default.lynx.yml). The <template> value must not contain a dot/period character (`.`).

Templates are transformed to another template format to be bound with data files resulting in variants of a resource. A combination of a template file and a data file results in a named variant.

## Data 
Data in the static server is represented as files that provide the structured data to bind to templates. Data files can be YAML (.yml), JSON (.json) or JavaScript (.js) files. They are discovered in two ways. As sibling files to the template file or as a sibling folder to the template file.

### Sibling Data Files
Sibling data file names are in the form of `<template>.<variant>.data.(yml|json,js)` (e.g. default.invalid.data.yml)

### Sibling Data Folders
Sibling data folder names are in the form of `<template>.data` (e.g. default.data). Each file within the folder is a data file used to create a variant. The names are in the form of `<variant>.(yml|json|js)` (e.g. invalid.yml).

## Variants
Variants result from binding a data file to a template file resulting in a single document. Variants are analogous to representations.
