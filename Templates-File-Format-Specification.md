The `templates.yml` file contains definitions for templates and their keys. The file is divided into three sections: keys, paths and strings.

# The Keys Section

Keys define what values are acceptable for fields. In the template config file keys are defined in the form:

```
key_name:
   type: key_type
   <option>: option value
   <option>: option value
```

Key type is either str, int, or sequence. str keys are keys whose values are strings, int keys are keys whose values are integers, and sequence keys are keys whose values are sequences of integers. Some options are specific to certain key types, the following work for all:

```	 
default: default value # Value used if none is supplied
choices: [choice 1, choice 2,..] # An enumeration of possible values for this key
alias: new name # Provides a name which will be used by templates using this key
```

The filter_by option is currently only implemented for keys of type string. If it is given the value  “alphanumeric”, it will limits that keys possible values to alphanumeric characters.

```
filter_by: filter_name # Currently only accepts ‘alphanumeric’ or None 
```

The format_spec option is implemented for keys of type int or sequence. It represents zero padding to be applied to numbers and should be supplied in the form of a zero preceding digits wrapped in quotes.

```
format_spec: spec # Currently accepts a string in quotes of a zero followed by digits   
```

# The Paths Section 

All paths consist of at least a name and a definition. If this is all that is supplied, it may be done so in the form:

```
path_name: definition
```

Where the definition is a combination of key names in brackets intersperced with non-key values representing a path. For example, a definition for a shot work file might look like:

```
sequences/{Sequence}/{Shot}/{Step}/work/{Shot}.v{version}.ma
```

With Sequence, Shot, Step and version being keys defined in the same file.
An alternate form for paths is:

```
path_name:
  definition: path_definition
  <option>: option value
```

This form is required if any optional attributes are to be defined. 
Currently the only optional attribute root_name, which can be used to specify a project root for a path in a project that has multiple roots.

```
root_name: name of project root
```

# The Strings Section

Strings are similar to paths in that they must include a name and definition, which can be supplied in the simple form:

```
string_name: string definition
```

String definitions are templates consisting of key names and other values which together resolve to a string. An example might the name used in shotgun for a publish:

“Maya publish, {Shot}, {version}”

With Shot and version as key names defined in the same file.
If optional attributes are to be set for a string, the more complicated form is required:

```
string_name:
  definition: string definition
  <option>: option value
```

Currently the only optional attribute accepted for strings is validate_with, which is used to indicate a template path who should be used to validate a string for a particular engine or app. 

```
validate_with: name of path template
```                   
