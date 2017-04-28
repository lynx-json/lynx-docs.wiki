Welcome to the lynx-docs wiki!

Lynx-docs provides a static server and template export capability used to author templates that are transformed into application/lynx+json documents that represent a dynamic process. Lynx-docs assists in the creation of these templates and their variants in a static environment. This allows for the discovery and understanding all states and transitions of a dynamic application before needing to integrate with back end systems. An entire application can be modeled without having to work with anything other than a file system. After the templates, their variations, and connections are fully understood, the templates can be migrated directly to a dynamic server for integrating with back end systems that provide the real data and behavior.

There are four main concepts to consider when authoring using lynx-docs. These concepts are realms, templates, data, and variants.

## Realms
Realms are described in the lynx-json specification at [http://lynx-json.org/specification/realm/](http://lynx-json.org/specification/realm/).

Folders in the lynx-docs static server represent realms. Realms may contain template file(s), data file(s), static content file(s), other realm(s) or a .meta.realm.yml file. The .meta.realm.yml file can provide additional metadata for a realm but is not required.

## Templates
Lynx templates are authored using YAML. For details on YAML syntax see [http://yaml.org/](http://yaml.org/). Lynx templates are transformed to a template format that can to be bound to data in order to create the final document. In the lynx-docs static server templates are transformed to handlebars and then bound to static data files. In a dynamic server, the same handlebars templates are bound to dynamic data to create a dynamic application.

### Template Files
Lynx templates files use the naming convention of `<template-name>.lynx.yml` (e.g. default.lynx.yml). The <template-name> value must not contain a dot/period character (`.`).

Templates are bound to data files resulting in variants (representations) of a resource. The combination of a template file and a data file results in a named variant.

## Data 
The lynx-docs static server uses files to provide structured data to bind with templates. Data files can be YAML (.yml), JSON (.json) or JavaScript (.js) files. They are discovered as sibling files to the template file or as a sibling folder to the template file.

### Sibling Data Files
Sibling data files use the naming convention of `<template-name>.<variant>.data.(yml|json,js)` (e.g. default.invalid.data.yml)

### Sibling Data Folders
Sibling data folders use the naming convention of `<template>.data` (e.g. default.data). Each file within the folder is a data file used to create a variant. The naming convention of the data files is `<variant>.(yml|json|js)` (e.g. invalid.yml).

## Variants
Variants result from binding a data file to a template file which results in a final document. Variants are analogous to representations.
