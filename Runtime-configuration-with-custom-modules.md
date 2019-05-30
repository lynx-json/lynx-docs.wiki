In addition to the configuration options provided by [command line parameters](./command-line-parameters) and the [.lynxdocsrc](./Run-control-(.lynxdocsrc)) run control file, you my configure a running `lynx-docs` server instance with a node module(s). The module(s) is called after the [command line parameters](./command-line-parameters) and the [.lynxdocsrc](./Run-control-(.lynxdocsrc)) run control file are processed. The module(s) are specified by the `--config` [command line parameter](./command-line-parameters) or the `config` [run control](./Run-control-(.lynxdocsrc)) value and will be resolved relative to the process working directory (`process.cwd()`).

A configuration module must export a function that will be called with the running `lynx-docs` server instance and the options it was configured with. For example:

```javascript
//custom partial resolution example
module.exports = exports = function customizePartialResolution(options, lynxDocs) {
  var pattern = new RegExp("\\w+_\\w+");
  var originalResolver = lynxDocs.jsonTemplates.partials.resolving.resolvePartialFromName;

  lynxDocs.jsonTemplates.partials.resolving.resolvePartialFromName = function(basePath, partialName) {
    return pattern.test(partialName) ? 
      customResolver(basePath, partialName) :
      originalResolver(basePath, partialName);
  }
}
```

### `lynxDocs`
* `jsonTemplates` - Reference to module used for converting template content to an expanded format that is transformed to handlebars content. When the handlebars content is bound to data, the result is a JSON document.
* `export` - Reference to module that exports template content to handlebars or `application/lynx+json` (Lynx) content. When exporting Lynx documents, templates are processed according to the [application/lynx+json specification](http://lynx-json.org/specification/), they are converted to handlebars, and data is bound to the handlebars content to create a Lynx document.

### `lynxDocs.jsonTemplates`
* `partials` - Module responsible for resolving and processing partials
* `expandTokens` - Function that creates an expanded template object from the input template object.
  * `function(template)` - Returns expanded template object that has NOT had partial processing applied.
  * `template` - The template to expand.
* `toHandlebars` - Function that converts an expanded template to handlebars content.
  * `function(template, options)` - Returns string representing handlebars content.
  * `template` - Template to convert to handlebars content.
  * `options` - Handlebars options that were configured using command line parameters or run control file. 
* `templateKey` - Module used to process the keys in template content.
* `validators` - Module containing functions to validate template content.
* `process` - Function that runs all of the json templates pipeline against a template source.
  * `function(source, resolvePartialStartPath, options)` - Returns expanded template object with partial processing applied.
  * `source` - The template source to process.
  * `resolvePartialStartPath` - The path where to begin resolving partials included in the template content.
  * `options` - The options the server was configured with.

### `lynxDocs.jsonTemplates.partials`
* `expanding` - Module responsible for expanding the partial template syntax.
* `key` - Module that parses key names with partial syntax rules
* `resolving` - Module responsible for resolving partials.
* `applyParameters` - Function that applies the parameters to a partial.
  * `function(partial, parameters)` - Returns result of applying parameters to partial object.
  * `partial` - The partial object to apply the parameters to.
  * `parameters` - The parameters to apply to the partial.

### `lynxDocs.jsonTemplates.partials.expanding`
* `calculatePartialUrl` - Function that calculates a URL object containing the path where to begin resolving partials as well as the name of the partial to resolve. URL is the form of `/{resolvePartialStartPath}?partial={partialName}`.
  * `function(resolvePartialStartPath, partialName)` - Returns calculated URL object.
  * `resolvePartialStartPath` - Path to begin partial resolution from.
  * `partialName` - The name of the partial to search for.
* `expand` - Function that expands partial content
  * `function(source, resolvePartial, resolvePartialStartPath, options)` - Returns expanded partial object.
  * `source` - The partial object to be expanded.
  * `resolvePartial` - Function that resolves a partial from a partial url calculated using `calculatePartialUrl`.
  * `resolvePartialStartPath` - The location where to begin walking the directory structure when resolving partials.
  * `options` - The options the server was configured with.

### `lynxDocs.jsonTemplates.partials.resolving`
* `resolve` - Function that resolves a partial and returns a function that accepts parameters to apply to the partial.
  * `function(partialUrl)` - Returns `function(parameters)` that is called to apply parameters to the partial.
  * `partialUrl` - URL that is return from `lynxDocs.jsonTemplates.expanding.calculatePartialURL`
* `resolvePartialFromName` - Function that resolves a partial with a `partialName` starting at a `basePath`.
  * `function(basePath, partialName)` - Returns the partial object that was resolved.
  * `basePath` - The location to begin searching for partial.
  * `partialName` - The name of the partial to search for.
* `calculateSearchDirectories` - Function that calculates an ordered set of directories to search for partials.
  * `function(startPath)` - Returns array of directory locations to search for partials.
  * `startPath` - The path to begin deriving array of search paths to search for partials.
* `scanDirectoryForPartial` - Function that scans the directory and a sub directory with the value of `partialFolder` for a partial with the name `partialName`.
  * `function(directory, partialName, partialFolder)` - Returns the path of the file if found, otherwise `null`.
  * `directory` - The directory to search for the partial.
  * `partialName` - The name of the partial to search for.
  * `partialFolder` - A sub folder of the `directory` to search for partials, if it exists.
* `convertJsPartialToFunction` - Function that takes the path to a JavaScript partial file and returns a function that accepts parameters and applies them to the partial.
  * `function(partialFile)` - Returns `function(parameters, options)` that is called to apply parameters to the partial.
  * `partialFile` - The path to the JavaScript partial file.
* `convertYamlPartialToFunction` - Function that takes the path to a YAML partial file and returns a function that accepts parameters and applies them to the partial.
  * `function(partialFile)` - Returns `function(parameters)` that is called to apply parameters to the partial.
  * `partialFile` - The path to the YAML partial file.
* `partialDirectory` - String value that is a well known name of a directory to scan for partials. Default value is "`_partials`".
* `lynxDocsPartialDirectory` - String value that is the path of a partial directory that the server owns. This is the last location that a partial is search for.

### `lynxDocs.jsonTemplates.partials.key`
* `parse` - Function that parses a key according to partial key naming rules.
  * `function(key)` - Returns a metadata representation of the key.
  * `key` - The name of the key to parse.

### `lynxDocs.jsonTemplates.templateKey`
* `parse` - Function that parses a key in the template file. Returns on object that contains metadata derived from parsing the text of the key.
  * `function(key, partialSyntax)` - Returns a metadata representation of the key.
  * `key` - The text of the key to parse
  * `partialSyntax` - a truthy value. True to parse using partial key syntax when parsing.

### `lynxDocs.jsonTemplates.validators`
* `validateCompatibleSections` - Function that compares negative and positive template sections to ensure that they are compatible.
  * `function(metas)` - Returns object with a `valid` key that is a boolean value indicating whether the sections were compatible.
  * `metas` - The meta objects that result from calling `templateKey.parse`.

### `lynxDocs.export`
* `toHandlebars` - Module that provides functions for converting a template object to handlebars content.
* `variantsToLynx` - Module that provides functions for converting a variant (template + data) to Lynx content.
* `lynx` - Modules that provides functions for applying Lynx content rules to template objects.
* `exportRealms` - Function that accepts an array of realms and options. Export logic is applied to the realms based on the desired export format. Default format is `handlebars`.
  * `function(realms, options)` - Returns a stream of Vinyl file objects representing the exported content.
    * `realms` - The realm objects that contain the templates to be exported.
    * `options` - The options the server was configured with.
* `processTemplate` - Function that applies the processing logic to a template.
  * `function(pathOrTemplate, options, createFile)` - Returns the template object result from applying all processing logic.
    * `pathOrTemplate` - The path to a YAML template file, or a template object.
    * `options` - The options the server was configured with.
    * `createFile` - `function(path, contents)` that is called when a file should be emitted to the output stream.
* `templateData` - Function that resolves a data file for data binding to handlebars content when the export format is `lynx`.
  * `function(dataOrFile, options)` - returns an object representing the data to bind to the template.
  * `dataOrFile` - An existing data object to process or a path to a file to process. Files extensions that are known and supported are `.yml`, `.json`, and `.js`.
    * `options` - The options used for locating the data file.

### `lynxDocs.export.toHandlebars`
* `all` - Function that converts all templates in the provided realm to handlebars content.
  * `function(realms, createFile, options)` - No return value.
  * `realms` - An array of realm objects that contain references to templates to be exported.
  * `createFile` - Function that emits a file to an output stream when invoked.
  * `options` - The options the server was configured with.
* `one` - Function that converts a single template to handlebars content
  * `function(pathOrTemplate, options, createFile)` - Returns a string representing the handlebars content.
  * `pathOrTemplate` - A template object or a path to a template file.
  * `options` - The options the server was configured with plus a reference to the `realm` the template exists in.

### `lynxDocs.export.variantsToLynx`
* `all` - Function that converts all variants to Lynx content.
  * `function(realms, createFile, options)` - No return value.
  * `realms` - An array of realm objects that contain references to variants to be exported.
  * `createFile` - Function that emits a file to an output stream when invoked.
  * `options` - The options the server was configured with.
* `one` - Function that converts a single variant to Lynx content.
  * `function(variant, options, createFile)` - Returns a string representing the Lynx content.
  * `variant` - The variant object to convert to Lynx content.
* `handlebarsEscapeExpression` - Function that called by handlebars execution engine when a values needs to be escaped.
  * `function(toEscape)` - Returns the escaped value.
  * `toEscape` - The value to escape.
* `handlebarsIsEmpty` - Function that is called by the handlebars execution engine to determine if a value is "empty".
  * `function(value)` - Return `true` if the value is "empty", otherwise `false`.

### `lynxDocs.export.lynx`
* `getLynxParentNode` - Function that finds the Lynx parent node of the current node.
  * `function(traverseNode)` - Returns the parent node or null.
  * `traverseNode` - A node that is created using an npm package called [traverse](https://www.npmjs.com/package/traverse).
* `isLynxValue` - Function that evaluates whether a JavaScript value is a Lynx node.
  * `function(jsValue)` - Returns true if the value is a Lynx node, otherwise false.
  * `jsValue` - The JavaScript value to evaluate.
* `isLynxOrResultsInLynx` - Function that evaluates whether a JavaScript value is a Lynx node or results in a Lynx node.
  * `function(jsValue)` - Returns true if the value is a Lynx node or results in a Lynx node, otherwise false.
  * `jsValue` - The JavaScript value to evaluate.
* `resultsInLynxNode` - Function that evaluates whether a JavaScript value results in a Lynx node (value / spec pair).
  * `function(jsValue)` - Returns true if the value results in a Lynx node, otherwise false.
  * `jsValue` - The JavaScript value to evaluate.
* `accumulateLynxChildren` - Function that walks a JavaScript value and calculates the Lynx children for the value.
  * `function(lynxJsValue)` - Returns an array of objects that contain the metadata representation of the children, the value of the children, and a function for updating the child value.
  * `lynxJsValue` - The JavaScript value, that is a Lynx node, to walk and calculate children for.
* `getValuePortionOfLynxValue` - Function that returns the value portion of a Lynx node.
  * `function(lynxJsValue)` - Returns the value component of a Lynx node.
  * `lynxJsValue` - The JavaScript value that is a Lynx node to return the value component for.
* `containsDynamicContent` - Function that evaluates whether a JavaScript value contains dynamic content.
  * `function(value)` - Returns true if the value contains dynamic content, otherwise false.
  * `value` - The JavaScript value to check for dynamic content.
* `calculateChildren` - Function that calculates the `spec.children` values for a template.
  * `function(template)` - Returns a template representation with `spec.children` calculated for all Lynx nodes.
  * `template` - The template object to walk and calculate children for.
* `resolveRelativeUrls` - Function that looks for relative URLs in a template and resolves them to absolute URLs using the realm of the template.
  * `function(realm)` - Returns a `function(template)` that walks the template content and resolves relative URLs to absolute URLs using the `realm` value.
  * `realm` - The realm URI to use for absolute URL calculations against the relative URLs in the template.
* `flatten` - Function that walks a template and changes Lynx nodes to their ["condensed"](http://lynx-json.org/specification/content/) format when possible.
  * `function(template)` - Returns a template representation with condensed Lynx nodes.
  * `template` - The template to flatten.
* `extractSpecs` - Function that extracts the `spec` content of a Lynx node so that it can be dereferenced as a URI rather than remaining as content in the document.
  * `function(template, options, createFile)` - Returns a template representation with the `spec` content converted to a URI when the `spec` doesn't contain dynamic content.
  * `template` - The template to walk and extract `spec` content from.
  * `options` - The options the server was configured with plus a reference to the `realm` the template exists in.
  * `createFile` - The function to invoke with the extracted JSON `spec` content.
* `addRealm` - Function that adds a realm value to the document level Lynx node.
  * `function(realm)` - Returns a `function(template)` that attaches the `realm` value to the document level Lynx node in the `template`.
  * `realm` - The realm URI to add to the template.
* `validateDocument` - Function that validates a Lynx document, represented as a JavaScript object, and returns a validation result.
  - `function(document, domainSpecificBaseHints)` - Returns an object with a `valid` key that is true when valid, otherwise false. The return object also contains on `error` key which is an array of validation errors.
  - `document` - The JavaScript representation of a Lynx document.
  - `domainSpecificBaseHints` - An array of base hints, outside of the Lynx domain, that should be considered valid base hints for a Lynx node.