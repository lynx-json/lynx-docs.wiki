`lynx-docs` uses command line parameters to control processing. Command line parameters override any defaults that come from environment variables, or the [.lynxdocsrc](./Run-control-(.lynxdocsrc)) file.

### shared parameters

shared parameters are shared between the `start` and `export` commands

* `--root` or `-r` : path string that is a root realm for the application. May be included multiple times to indicate multiple roots. The default value is `.`.

* `--log` or `-l` : values are `error` | `warn` | `info` | `debug` | `trace`. The value chosen includes all logging messages at higher levels. The default value is `error`.

* `--config` : string that is the name of a module that conforms to the rules defined in [runtime configuration with custom modules](./runtime-configuration-with-custom-modules). May be included multiple times to indicate multiple configuration modules. Each module value starting with a ".", is resolved relative to the process working directory(`process.cwd()`). If the module does not start with a ".", it will be passed to `require` unmodified. There is no default value. 

* `--spec.dir` : the directory to write specification files to. This value is evaluated as relative to the `--output` directory described in the `export` section of this document. Default is to not extract specification objects from the template.

* `--spec.url` : this value will be prepended to a file name calculated during processing. For example a value of `/specs/` and a calculated filename of `default-md5hash.lnxs` will result in `/specs/default-md5hash.lnxs`. Default is to not extract specification objects from the template.

* `--spec.size` : the minimum size (in bytes) of a specification file to extract. Specifications that are smaller than this size will not be extracted, but will be embedded in the template file and any Lynx JSON document created with the template.

* `--handlebars.allowBindToZeroAndEmptyString` : switch to control whether to generate handlebars syntax that allows binding to `0` or `""`. The default behavior is to treat `0` and `""` as falsey which results in `null` being emitted in simple binding scenarios. Set switch to `true` in order to allow binding to `0` and `""` instead of considering them falsey.

### `start` command parameters

* `--port` or `-p` : the port for lynx-docs to listen for requests. The default value is `3000`.

* `--linting` : values are `true` | `false`. `true` to lint JSON and Lynx content and report errors. `false` to disable linting. The default value is `true`.

### `export` command parameters

* `--output` or `-o` : directory where exported templates and specification files, if extracted, are created. If the value is relative, the absolute value will be resolved relative to process.cwd(). The default is to export the templates to stdout.

* `--format` or `-f` : the format to export the templates to. The default value is `handlebars`.
