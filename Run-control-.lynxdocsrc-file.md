You may create a run control file named .lynxdocsrc that defaults parameters `lynx-docs` uses for processing. `lynx-docs` will look for a file named .lynxdocsrc in the current working directory and apply the values found in this file as defaults for command line switches that are not set. Explicitly setting command line switches when calling `lynx-docs` will override values in the .lynxdocsrc file.

The .lynxdocsrc file is a YAML file that has the following format and keys:

```
root:
log: 
config:
export: 
  output: 
  format: 
  log:
start: 
  port: 
  log: 
  flatten:
  linting:
    json:
    lynx:
      baseHints:
  handlers:
  mime:
spec:
  dir: 
  url: 
  size:
handlebars:
  allowBindToZeroAndEmptyString:
```

* `root` - path string or array of path strings that are the root realm(s) for the application. If the value(s) are relative, the absolute value(s) will be resolved relative to process.cwd(). The default value is `.`.

* `log` - values are `error` | `warn` | `info` | `debug` | `trace`. The value chosen includes all logging messages at higher levels. The default value is `error`. 

 * `config` - if the value is present, it should be a `string` or an array of `string`. Each value is the name of a module that conforms to the rules defined in [runtime configuration with custom modules](./runtime-configuration-with-custom-modules). Each module value starting with a ".", is resolved relative to the process working directory(`process.cwd()`). If the module does not start with a ".", it will be passed to `require` unmodified. There is no default value. 

* `export.output` - directory to export templates to. If the value is relative, the absolute value will be resolved relative to process.cwd(). The default is to export the templates to stdout.

* `export.format` - the format to export the templates to. The default value is `handlebars`.

* `export.log` - overrides `log` value for `export`.

* `start.port` - the port for `lynx-docs` to listen for requests. The default value is `3000`.

* `start.log` - overrides `log` value for `start`.

* `start.flatten` - turns flattening on or off. Flattening is the process of rolling up specification objects to the farther ancestor possible and condensing the value/spec pairs where possible. The default value is `false`.

* `start.linting.json` - turns JSON linting on or off. Default value is `true`

* `start.linting.lynx` - turns Lynx linting on or off. Default value is `true`

* `start.linting.lynx.baseHints` - array of strings that are domain specific base hints. This is needed when linting Lynx documents that have base hints that are not Lynx [base hints](http://lynx-json.org/specification/#base-hint).

* `start.handlers` - array of paths to modules that export a function with the following interface `function (req, res, next)`. Each path will be resolved relative to `process.cwd()` and each handler will be called for every request. Remember to call `next()` within your custom handler if you want subsequent handlers, including the core handlers, to be called.

* `start.mime` - a typeMap that is passed to `mime.define()` for defining custom mime types when serving static files. A typeMap is a map of type -> extensions. Details can be found at [https://github.com/broofa/node-mime#mimedefinetypemap-force--false](https://github.com/broofa/node-mime#mimedefinetypemap-force--false).

* `spec.dir` - the directory to write specification files into. If the value is relative, the absolute value will be resolved relative to process.cwd(). Default is to not extract specification objects from the document.

* `spec.url` - this value will be prepended to a file name calculated during processing. For example a `spec.url` value of `/specs/` and a calculated filename of `default-md5hash.lnxs` will result in `/specs/default-md5hash.lnxs`. Default is to not extract specification objects from the document.

* `spec.size` - the minimum size (in bytes) of a specification file to extract. Specifications that are smaller than this size will not be extracted, but will be embedded in the template file and any Lynx JSON document created with the template.

* `handlebars.allowBindToZeroAndEmptyString` - controls whether to generate handlebars syntax that allows binding to `0` or `""`. The default behavior is to treat `0` and `""` as falsey which results in `null` being emitted in simple binding scenarios. Set to `true` in order to allow binding to `0` and `""` instead of considering them falsey.