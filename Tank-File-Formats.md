This document contains specifications for the various file formats that Tank uses for its 
configuration and settings. 




# Tank Templates File

The Tank tempalates file is one of the hubs of the Tank configuration. There is always one
of these files per project and it resides inside the **tank/config/core** folder.

<center>
![configuration](images/templates_file.png) 
</center>

This file contains definitions for *templates* and their *keys*. 

A **key** is a dynamic field we defined. It can be a name, a version number, a screen resolution,
a shot name etc. Keys are configured with types, so we can define that a key should be a string
or an int for example. They are also formatted, so we can define that a string should only 
contain alpha numeric characters, or that all integers should be padded with eight zeroes.

A **template** is a dynamic path. An example of a template is 
`shots/{shot}/publish/{name}.{version}.ma`. This template could for represent maya publishes for a
shot - the bracketed fields are keys. 

The templates file is divided into three sections: keys, paths and strings.

## The Keys Section

Keys define what values are acceptable for fields. In the template config file keys 
are defined in the form:

```yaml
key_name:
   type: key_type
   option: option_value
   option: option_value
```

Key type is either `str`, `int`, or `sequence`. Str keys are keys whose values are strings, 
int keys are keys whose values are integers, and sequence keys are keys whose values are 
sequences of integers. 

In addition to specifying the type, you can also specify additional options. The following options
exist:

* `default: default_value` - Value used if no value was supplied. This can happen if you are 
  using the Tank API and trying to resolve a set of field values into a path for example.
* `choices: choice 1, choice 2, etc` - An enumeration of possible values for this key.
* `alias: new_name` - Provides a name which will be used by templates using this key rather than
  the key_name. For example if you have two concepts of a version number, one is four zero padded
  because that is how the client wants it, and one is three zero padded because that how it is 
  handled internally - in this case you really want both keys named "version" but this is not really
  possible since key names need to be unique. In this case you can create an alias. See one of the 
  examples below for more information.
* `filter_by: alphanumeric` - Only works for keys of type string. If this option is specified,
  only strings containing alphanumeric values (a-z, A-Z and 0-9) will be considered valid values.
* `format_spec: "04"` - Only works for keys of type int or sequence. This setting means that
  the int or sequence number will be zero padded. Specifying "04" like in the example will result
  in four zeroes padding. Specifying "03" would result in three zeroes padding, etc.

### Examples

A name that defaults to "comp" and that is alphanumeric

```yaml
name:
    type: str
    default: "comp"
    filter_by: alphanumeric
```

A version number that would match numbers such as 002, 102, 034, 12341

```yaml
version:
    type: int
    format_spec: "03"
```

Two definitions of version number that can both be used by code that expects a 
key which is named "version"

```yaml
pipeline_version:
    type: int
    format_spec: "03"
    alias: version
client_version:
    type: int
    format_spec: "04"
    alias: version
```


## The Paths Section 

All paths consist of at least a name and a definition,
where the definition is a combination of key names in brackets intersperced with non-key 
values representing a path. For example, a definition for a shot work file might look like:

```yaml
shot_work: sequences/{Sequence}/{Shot}/{Step}/work/{Shot}.v{version}.ma
```

With Sequence, Shot, Step and version being keys defined in the same template file.

An alternate form for paths is:

```yaml
path_name:
  definition: path_definition
  option: option_value
```

This form is required if any optional attributes are to be defined. 
Currently the only optional attribute root_name, which can be used to specify a project 
root for a path in a project that has multiple roots.

```yaml
root_name: name_of_project_root
```

## The Strings Section

Strings are similar to paths in that they must include a name and definition, which can 
be supplied in the simple form:

```yaml
string_name: string_definition
```

String definitions are templates consisting of key names and other values which together 
resolve to a string rather than a file system path. 
An example might the name used in Shotgun for a publish:

```yaml
maya_publish_sg_name: "Maya publish, {name}, v{version}"
```

With name and version as key names defined in the same file.

If optional attributes are to be set for a string, the more complicated form is required:

```yaml
string_name:
  definition: string_definition
  option: option_value
```

Currently the only optional attribute accepted for strings is validate_with, which is 
used to indicate a template path who should be used to validate a string for a 
particular engine or app. Unless validate_with is specified, no validaton will take
place for string templates. 

```yaml
validate_with: name_of_path_template
```











# Tank App Metadata File (info.yml)

Apps and engines each have a metadata file. It always resides in the root of the app or engine
and is always named **info.yml**. This metadata file contains important information about the item:

* All the settings that the app or engine expects to have been specified in any environment
  where the item is loaded.
* All custom Shotgun fields that are required by the app or engine code.

The file therefore contains two main sections:

```yaml
# sample metadata file
configuration:
    # Configuration settings definitions

requires_shotgun_fields:
    # Shotgun fields that this app expects
```




## Shotgun fields

Shotgun fields that are required for any app are defined in the following way:

```yaml
entity_type:
    - { "system_name": "sg_xxx", "type": "sg_type" }
    - { "system_name": "sg_yyy", "type": "sg_type" }
    - { "system_name": "sg_zzz", "type": "sg_type" }
```

Tank's deploy system will ensure that these fields all exist once the app or engine has been 
installed. A real example could look like this:

```yaml
Version:
    - { "system_name": "sg_movie_type", "type": "text" }
```



## Settings Definitions

If an app requires a setting in its code, it should be defined in the info.yml. 
The Tank Platform will keep tabs on all requested settings and make sure that they 
have all been defined and are valid before apps are launched. It will also use this
metadata when performing upgrades and installations.

A configuration entry typically looks like this:

```yaml
setting_name:
    type: some_type
    description: "description of the setting"
    default_value: some_value
    option: option_value
    option: option_value
```

Data types typically have specific optional settings. All data types and their options are 
outlines in the following sections.

### Simple Data Types

A number of simple data types are supported. These do not have any special options.

* str - a string value
* int - an integer
* float - a floating point value
* bool - a boolean, expecting values true or false

```yaml
debug_logging: 
    type: bool
    default_value: false
    description: Controls whether debug messages should be emitted to the logger 
```

### tank_type
Use this when you want a setting which expects a **Tank Type** - these are typically used 
when publishing data to Shotgun. Value is a string matching TankType.code.

```yaml
published_script_tank_type:
    type: tank_type
    description: The string value of the TankType used for published Nuke scripts.
```

### shotgun_entity_type
Value is a string that represents a Shotgun entity type like Task, Sequence, Shot. 

```yaml
entity_type:
    type: shotgun_entity_type
    default_value: Shot
    description: "The entity type to attach to" 
```

### shotgun_permission_group
Value is a string that represents the display name of a Shotgun permission group like Admin, 
Artist. 

```yaml
permissions_group:
    type: shotgun_permission_group
    default_value: Artist
    description: "Permissions group to use when performing the operation" 
````


### template
Value is a string matching an entry in templates.yml. Using the two options
**optional_fields** and **required_fields** you can tell Tank to check that 
the template that is being used in a configuration has the fields that the 
code expects.

```yaml
template_work: 
    type: template
    description: A reference to a template which locates a work file on disk. 
    required_fields: [name, version]
```

```yaml
output_render:
    description: Render output location
    type: template
    required_fields: [name,channel,version]
    optional_fields: [width,height,eye]
```

In addition to the fields specified via the **optional_fields** and **required_fields** parameters,
Tank will also make sure that the template matches the current context - e.g. if you are currently
working on a Shot and your setting requires a template with a required field "name", tank will also
verify that the template has a "Shot" field because this is part of the context. This is the 
desirable behaviour most of the time since you typically operate on fields (either reading or
writing) that are associated with your current context. However, there are situations when this is 
not true. One of them is when you are handling input references to a scene - input references may
come from any part of the pipeline. In this case it is useful to be able to tell tank to skip the 
context validation that it performs. This is done by setting optional fields to the value `*`:

```yaml
input_templates_to_look_for:
    type: list
    description: List of templates to look for when scanning the scene for inputs. 
                A template listed here needs to have a field called version. This field
                will be used in the comparison to determine what is out of date.
    allows_empty: True
    values:
        type: template
        required_fields: [version]
        optional_fields: "*"
```



### hook

Value is a string, we’ll append “.py” to it and then look for the file in the hooks directory.

Info info.yml, optionally supply “parameters” (list of param names) and “returns” 
(a written description of the expected result).

### list

Value is a list, all values in the list must be of the same data type.

In info.yml, must supply “values” dict that describes the data type of the list items. 
Needs to be a dict so it can support types w/ options (like dict inside a list, or list 
inside a list). Optionally provide “allows_empty” to say that zero entries is a valid 
result (default is false).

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

In info.yml, optionally provide “items” dict. Used to mark what keys must be in the config, 
default values, and type info for the values which will be used for validation. 

For these keys, you can optionally provide a display_name that’ll be used in the UI. Otherwise, 
we’ll apply some predictable logic like converting underscores to spaces and capitalize the
 first letter of each word.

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






# Tank Folder Creation Syntax


The folder configuration basically maps entities in Shotgun to locations on disk. Rather than
using a single configuration file, the configuration is in the form of a "mini file system" which is 
expanded for each unit which is configured. Some folders in this mini file system represents
a static folder on disk, that is essentially just copied across into the target area as 
folders are created. But more importantly, some folders represent a shotgun query, and therefore
become multiple folders on disk.

<center>
![configuration](images/core_config.png) 
</center>

The above image shows the configuration. It always starts with a folder named "project". 
This always represents the connected project in Shotgun. Below this level we have static 
folders which the folder creator will automatically create, for example the **sequences** folder.

However, inside the sequences folder, there is an **sequence** folder and a **sequence.yml** file. 
Whenever Tank detects a yml file with the same name as a folder, it will read the contents of the yml file
and add the desired dynamic behaviour. In this case, the **sequence.yml** file contains the following


The structure underneath the project folder can consist of two types of items:

* Normal Folders and files - these are simply copied across to the target location.
* A folder with a yml file (having the same name as the folder) - This represents 
  dynamic content - for example, it may be **shot** and **shot.yml** and when folders
  are created, this **shot** folder is expanded into a number of folders, one folder
  per shot. 

The dynamic configuration setup expressed in the yml files currently supports two different
modes:

* Dynamic fields based on a Shotgun Database Query. For example, this mode can be used to create
  a folder for every shot in a project.
* Dynamic fields based on a Shotgun List Field. For example, this mode can be used to create a 
  folder for every value in the Shotgun List field Asset Type found on the Asset Entity.

## Shotgun Query Folders

When you want a dynamic folder which corresponds to a Shotgun query, use the following syntax 
in your yml file:

```yaml
# the type of dynamic content
type: shotgun_entity

# the shotgun entity type to connect to
entity_type: Asset

# the shotgun field to use for the folder name
name: code    

# shotgun filters to apply when getting the list of items
# this should be a list of dicts, each dict containing 
# three fields: path, relation and values
# (this is std shotgun API syntax)
# any values starting with $ are resolved into path objects
filters: [ { "path": "project", "relation": "is", "values": [ "$project" ] } ]
```

* Set type **type** field to be **shotgun_entity**
* The **entity_type** field should be set to the Shotgun entity from which we want to pull data.
* The **name** field is the name that should be given to each folder. 
    * You can use a single
  field, like in the example above (e.g. `name: code`). 
    * You can use multiple fields in brackets (e.g. `name: "{asset_type}_{code}"`). 
    * If you want to include fields from other linked entities,
      you can use the standard Shotgun dot syntax (e.g `name: "{sg_sequence.Sequence.code}_{code}"`).
* The **filters** field is a Shotgun Query. It follows the Shotgun API syntax relatively closely.
  It is a list of dictionaries, and each dictionary needs to have the keys *path*, *relation* and
  *values*. For shotgun entity links, you can use the $syntax to refer to a parent folder in the 
  configuration - this is explained more in depth in the examples below.
  
Below are a collection of examples showing how to use the filters syntax:

To find all *shots* which belong to the current project and are in progress, use the syntax below.
Note that the Shotgun Shot Entity has a link field named *project* which connects a shot to a 
project. We want to make sure that we only create folders for the shots that are associated with 
the current project. Because there is a project level higher up in the configuration file 
system, we can refer to this via the $syntax - tank will automatically create this to a 
shotgun entity link reference.

```yaml
entity_type: Shot
filters: 
    - { "path": "project", "relation": "is", "values": [ "$project" ] }
    - { "path": "status", "relation": "is", "values": [ "ip" ] }  
```

If you have a Sequence folder higher up the tree and want to create folders for all shots
which belong to that sequence, you could create the following filters:

```yaml
entity_type: Shot
filters: 
    - { "path": "project", "relation": "is", "values": [ "$project" ] }
    - { "path": "sg_sequence", "relation": "is", "values": [ "$sequence" ] }
```

To find all *assets* use this syntax:

```yaml
entity_type: Asset
filters: [ { "path": "project", "relation": "is", "values": [ "$project" ] } ]
```

There are also more complicated filter syntaxes that can be used in the Shotgun API.
For example, we may want to create a folder for every pipeline Step that we have 
in Shotgun. A step often represents a department (e.g. Lighting) and is often represented
in some form in the file system. However, it would be elegant if only *relevant* Steps
were created. For example, if a Shot does not have any Lighting Tasks, and therefore 
no Lighting Steps, we probably shouldn't create any Lighting folders. So basically, we 
want to create a Shotgun query which returns the Steps that are in some way associated 
to the current Shot. For this we can use the special **$FROM** syntax:
    
```yaml
entity_type: Step
filters: [{"path":"$FROM$Task.step.entity", "relation": "is", "values":["$shot"]}]
```
    

## Shotgun List Field Folders

When you want a dynamic folder which corresponds to all the items in a Shotgun list field, use the 
following syntax in your yml file:

```yaml
# the type of dynamic content
type: "shotgun_list_field"

# the shotgun entity type to connect to
entity_type: "Asset"

# the shotgun field to use for the folder name
field_name: "sg_asset_type"
```

* Set type **type** field to be **shotgun_list_field**
* The **entity_type** field should be set to the Shotgun entity from which we want to pull data.
* The **field_name** field should be set to the shotgun field from which we should pull the data.
  This shotgun field must be of type list.




