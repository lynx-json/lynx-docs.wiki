Welcome to the lynx-docs wiki!

There are four main concepts to consider when authoring a static server that servers application/lynx+json documents using lynx-docs. Those concepts are realms, templates, data, and variants.

# Realms
Realms are described in the lynx-json specification at [http://lynx-json.org/specification/realm/](http://lynx-json.org/specification/realm/).

When authoring a the server folders are used to represent realms. Realms are analogous to resources. 

# Templates
Lynx templates are authored using YAML. For details on YAML syntax see [http://yaml.org/](http://yaml.org/).

## Template Files
Lynx templates files are in the form of `<template>.lynx.yml` (e.g. default.lynx.yml). The <template> value must not contain a dot/period character (`.`).

Templates are combined with data files to create variants of a resource. A single combination of a template and a data files results in a named variant.

# Data 
Data is represented as files that provide structured data that will bind to templates to create the final application/lynx+json document. They can be YAML (.yml), JSON (.json) or JavaScript (.js) files. Data files are discovered in two ways. As sibling files to the template file or as a sibling folder to the template file.

## Sibling Data Files
Sibling data file names are in the form of `<template>.<variant>.data.(yml|json,js)` (e.g. default.invalid.data.yml)

## Sibling Data Folders
Sibling data folder names are in the form of `<template>.data` (e.g. default.data). Each file within the folder is a data file used to create a variant. The names are in the form of `<variant>.(yml|json|js)` (e.g. invalid.yml).

# Variants
Variants are the result of combining a template with a specific data file resulting in a single application/lynx+json document. Variants are analogous to representations.
