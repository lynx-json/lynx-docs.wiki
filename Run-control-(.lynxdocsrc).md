You may create a run control file named .lynxdocsrc that defaults parameters lynx-docs uses for processing. Lynx-docs will look for a file named .lynxdocsrc in the current working directory and apply the values found in this file as defaults for command line switches that are not set. Explicitly setting command line switches when calling `lynx-docs` will override values in the .lynxdocsrc file.

The .lynxdocsrc file is a YAML file that has the following format and keys:

```
root: #path string or array of path strings
log: # error|warn|info|debug|trace
export:
  output: # output directory for templates
  format: # output template format
  log: # overrides log.level at rc root for export.
start:
  port: # port to listen for requests on
  log: # overrides log.level at rc root for start.
spec:
  dir: # directory to place specs in. If relative value, relative to process.cwd()
  url: # base uri to use when generating spec urls
```