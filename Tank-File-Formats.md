# Tank metadata File


## Examples

```yaml
    debug_logging: 
        type: bool
        description: Controls whether debug messages should be emitted to the logger
        default_value: false
    
    template_project: 
        type: template
        description: Template to use to determine where to set the maya project location

    write_nodes:
        type: list
        description: "bla bla bla"
        allows_empty: True
        values:
            type: dict
            items:
                name: { type: str }
                file_type: { type: str }
                settings: { type: dict }
                render_template:
                    type: template
                    required_fields: [name,channel,version,SEQ]
                    optional_fields: [width,height,eye]
                publish_template:
                    type: template
                    required_fields: [name,channel,version,SEQ]
                    optional_fields: [width,height,eye]
        
    movies:
        type: list
        description: bla bla
        allows_empty: True
        values:
            type: dict
            items:
                type: { type: str }
                template:
                    type: template
                    required_fields: [name,channel,version]
                    optional_fields: [width,height,eye]
        
    template_render_name:
        type: template
        description: bla bla. 
        required_fields: []
        optional_fields: [name, version, channel]
    
    template_version_name:
        type: template
        description: bla bla 
        required_fields: []
        optional_fields: [name, version, channel]
        validate_context: False
        
    template_work: 
        type: template
        description: A reference to a template which locates a work file on disk. 
        required_fields: [name, version]
    template_snapshot:
        type: template
        description: A reference to a template which defines the location where snapshot
                     backups will end up on disk.
        required_fields: [name, version, timestamp]

    # publish paths
    template_publish: 
        type: template
        required_fields: [name, version]
        description: Defines where publishes should go on disk.
    
    template_publish_name: 
        type: template
        required_fields: []
        optional_fields: [name, version]
        description: This template defines the name that will be given to the TankPublishedFile
                     entity which is created in Shotgun for a publish. No fields are required,
                     however the fields name and version are available and are typically used.
    
    
    tank_types:
        type: dict
        description: bla bla
        items:
            script:
                type: list
                values: { type: tank_type }
            renders:
                type: list
                values: { type: tank_type }
    
    input_templates_to_look_for:
        type: list
        description: bla
        allows_empty: True
        values:
            type: template
            required_fields: [version]
            optional_fields: "*"

    # hooks    
    hook_publish_file:
        type: hook
        description: Called when a file is published, e.g. copied from a work area to a publish area.
        parameters: [source_path, target_path]
        
    hook_generate_movie:
        type: hook
        description: bla bla                     
        parameters: [source_path, targets]

```

## Data Types

The following data types are supported for Tank parameters

* str
* int
* float
* bool


### tank_type
Value is a string matching TankType.code, but giving it a type allows for UI goodness / validation.

### shotgun_entity_type
Value is a string that’s a Shotgun entity type like Task, Sequence, Shot. Useful for UI purposes to know that this is a special string.

### shotgun_permission_group
Value is a string that’s the display name of a Shotgun permission group like Admin, Artist. Useful for UI purposes to know that this is a special string.

### template
Value is a string matching an entry in templates.yml. In info.yml, optionally supply “required_fields” and “optional_fields” as lists for validation purposes. optional_fields can also be “*” which means that we want to validate that the required fields are present, but no further validation is required.

```yaml
type: template
required_fields: [name, version]
optional_fields: [eye]
```

### hook

Value is a string, we’ll append “.py” to it and then look for the file in the hooks directory.

Info info.yml, optionally supply “parameters” (list of param names) and “returns” (a written description of the expected result).

### list

Value is a list, all values in the list must be of the same data type.

In info.yml, must supply “values” dict that describes the data type of the list items. Needs to be a dict so it can support types w/ options (like dict inside a list, or list inside a list). Optionally provide “allows_empty” to say that zero entries is a valid result (default is false).

```yaml
type: list
values: { type: string }

type: list
allows_empty: true
values:
    type: list
    values: { type: integer }
```

### dict

Value is a dictionary, keys are always strings, values can be of mixed types.

In info.yml, optionally provide “items” dict. Used to mark what keys must be in the config, default values, and type info for the values which will be used for validation. 

For these keys, you can optionally provide a display_name that’ll be used in the UI. Otherwise, we’ll apply some predictable logic like converting underscores to spaces and capitalize the first letter of each word.

In an engine/app config, any keys provided that do not have a corresponding entry in the “items” dict will be passed through to the engine/app but will not be validated. The UI will assume all the values are strings?

```yaml
type: dict
items:
    fun: 
type: str
default_value: Fun
    times:
type: int
display_name: Tank is Awesome
```












# Tank Templates File



The `templates.yml` file contains definitions for templates and their keys. The file is divided into three sections: keys, paths and strings.

## The Keys Section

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

## The Paths Section 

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

## The Strings Section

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
