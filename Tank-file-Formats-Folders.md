This document contains specifications for the various file formats that Tank uses for its 
configuration and settings. 




# Tank Templates File

The Tank templates file is one of the hubs of the Tank configuration. There is always one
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
* `choices: [choice1, choice2, etc]` - An enumeration of possible values for this key.
* `exclusions: [bad1, bad2, etc]` - An enumeration of forbidden values for this key. If
  key is of type sequence, frame spec values cannot be invalidated with this setting.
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
* `shotgun_entity_type` - When used in conjunction with the `shotgun_field_name` option, will
  cause contexts to query shotgun directly for values. This allows using values from fields not
  seen in the folder structure to be used in file names.
* `shotgun_field_name` - Only used in conjunction with `shotgun_entity_type`.
* `abstract` - Denotes that the field is abstract. Abstract fields are used when a pattern is
  needed to describe a path - for example image sequences (%04d) or stereo (%V). Abstract fields
  require a default value.

### Example - An alphanumeric name

A name that defaults to "comp" and that is alphanumeric

```yaml
name:
    type: str
    default: "comp"
    filter_by: alphanumeric
```

### Example - Version number

A version number that would match numbers such as 002, 102, 034, 12341

```yaml
version:
    type: int
    format_spec: "03"
```

### Example - A stereo eye

A typical stereo eye setup. The eye field is either L or R, but when used in software, it is 
often referred to in a generic, abstract fashion as %V. Since %V does not really refer to a file
name but rather a collection of files, we set the *abstract* flag. Abstract fields need to have a
default value that is pulled in whenever the abstract representation is being requested.

```yaml
eye:
    type: str
    choices: ["L", "R", "%V"]
    default: "%V"
    abstract: true
```

### Example - Image sequences

Image sequences are abstract by definition and they have a default value set to %0Xd unless
otherwise specified. The below sequence spec would identify frame numbers such as 0001, 1234
and 12345.

```yaml
SEQ:
    type: sequence
    format_spec: "04"
```


### Example - Two fields both named 'version' via an alias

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

### Example - Shotgun mappings

A definition that will map to a Project field (Project.sg_short_name) not used in a directory name:

```yaml
project_short_name:
    type: str
    shotgun_entity_type: Project
    shotgun_field_name: sg_short_name
```

### Example - String field with two valid values

A string value with two valid values:

```yaml
maya_file_extension:
    type: str
    choices: ["ma", "mb"]
```

### Example - Disallowing a value

A string field for which the value "assets" is not allowed. This is useful if you for example have two
a folder which contains folders for all the sequences for a project alongside with a single "assets"
folder where all the assets are kept:

```
project
  |--- sequence1
  |--- sequence2
  |--- sequence3
  \--- assets 
```

In order for tank to correctly understand that the assets folder 
is not just another sequence, we can define that "assets" is not a valid value for 
the sequence template. 

```yaml
sequence:
    type: str
    exclusions: ["assets"]
```

The exclusions field above allows us to define two templates that both correctly resolves:

```yaml
sequence_work_area: {sequence}/{shot}/work
asset_work_area: assets/{asset}/work 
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
particular engine or app. Unless validate_with is specified, no validation will take
place for string templates. 

```yaml
validate_with: name_of_path_template
```

## Using Optional Keys in Templates
Optional sections can be defined using square brackets:

```yaml
shot_work: sequences/{Shot}/work/{Shot}.[v{version}.]ma
```

The optional section must contain at least one key. If the path is resolved with no value
for the key(s) in an optional section, the path will resolve as if that section did not
exist in the definition. The example above can be thought of as two templates baked into 
a single definition;

```yaml
shot_work: sequences/{Shot}/work/{Shot}.v{version}.ma
shot_work: sequences/{Shot}/work/{Shot}.ma
```

As you pass in a dictionary of fields, Tank will choose the right version of the template 
depending on the values:

```python
>>> template = tk.templates["shot_work"]
>>> template.apply_fields({"Shot":"ABC_123", "version": 12}
/project/sequences/ABC_123/work/ABC_123.v12.ma
>>> template.apply_fields({"Shot":"ABC_123"}
/project/sequences/ABC_123/work/ABC_123.ma
```

# Tank Environments

A tank environment file contains the configuration settings for a collection of engines and apps.
Such a collection is called an Environment. Tank launches different environments for different files
or different people. You can for example have an environment for Shot production and environment 
for Rigging. Each environment is a single yaml file.

The yaml file has the following basic format:

```yaml
engines:
    tk-maya:
        location
        engine settings

        apps:
            tk-maya-publish:
                location
                app settings

            tk-maya-revolver:
                location
                app settings

    tk-nuke:
        location
        engine settings

        apps:
            tk-nuke-setframerange:
                location
                app settings

            tk-nuke-nukepub:
                location
                app settings
```


Each app and engine defined a bunch of settings. These settings need to correspond with the list of
settings that the app expects. This list is defined in the app metadata file called info.yml.

In addition to the various app and engine specific settings that needs to be defined, each app
and engine also needs to define where its code is located. This is done using a special location 
parameter.


## Code Locations

Tank currently supports app installation and management using the following sources:

<center>
![configuration](images/folder_location.png)
![configuration](images/git_location.png)
![configuration](images/github_location.png)
![configuration](images/app_store_location.png) 
</center>
 
Each of the above has a slightly different Location definition in the environment file.

### Apps in the local file system

Pointing tank to an app that resides in the local file system is typically something you do 
when you do development. Use the following syntax:

```yaml
location: {"type": "dev", "path": "/path/to/app"}
```

The above syntax means that tank will look for the app in the location specified by path.
This normally works fine, however, if you need to do development on multiple platforms
at the same time, you need to specify the path in a platform specific fashion. In that case,
use the following syntax:

```yaml
location: {"type": "dev", 
           "windows_path": "c:\\path\\to\\app", 
           "linux_path": "/path/to/app", 
           "mac_path": "/path/to/app"}
```

You can also include environment variables in the syntax -- this is handy if you want to set up a generic dev area for a small team. Typically, it would look something like this:

```yaml
location: {"type": "dev", "path": "${HOME}/dev/tank/tk-nuke-myapp"}
```

For production configurations, we recommend one of the other location specifiers.


### Apps in git

If you manage your apps in a local git repository, this location syntax will let you 
work with multiple versions of an app in Tank easily! Use the following syntax in the environment
file:

```yaml
location: {"type": "git", "path": "/path/to/repo.git", "version": "v0.2.1"}
```

Typically, you point tank to your master repository (the one usually suffixed with .git), but
any git repository will work. The version number corresponds to a tag that is defined in the 
repository. 

When you install and app with this location, tank will look for a repository in the path 
specified and download the tag version specified into its local app storage. Note that you only
need access to the git repository when you perform app maintenance such as updates and 
installation. During normal tank operation, tank will load the app from a local app storage.
When looking for updates, tank will retrieve all tags from the repository and run a version 
comparison, trying to determine the highest number.


### Apps in github

You can also point tank to look at a github repository for apps. Note that this currently
only works for public repositories. Use the following syntax:

```yaml
location: {"type": "github", "vendor": "shotgunsoftware", "repo": "tk-nuke", "version": "v0.2.1"}
```

Similar to the git location, tank will locate the repository, download the specified tag into a 
local app storage and execute the code from there.


### Apps in the Tank App Store

We also provide a special app store for Tank Apps and Engines. If you want to use an app
from the app store, use the following syntax:

```yaml
location: {"type": "app_store", "name": "tk-nukepublish", "version": "v0.5.0"}
```

Similar to the git location, tank will locate the repository, download the specified tag into a 
local app storage and execute the code from there.


## Disabling Tank Apps and Engines

Sometimes it can be useful to temporarily disable an app or an engine. The recommended way of doing
this is to to add a `disabled: true` parameter to the location dictionary that
specifies where the app or engine should be loaded from. This syntax is supported by all the different
location types. It may look like this for example:

```yaml
location: {"type": "app_store", "name": "tk-nukepublish", "version": "v0.5.0", "disabled": true}
```





# Tank App Metadata File (info.yml)

Apps and engines each have a metadata file. It always resides in the root of the app or engine
and is always named **info.yml**. This metadata file contains important information about the item:

* All the settings that the app or engine expects to have been specified in any environment
  where the item is loaded.
* All custom Shotgun fields that are required by the app or engine code.
* An optional field defining a display name for the app.
* An optional field to specify which engines this app works with.


Below is an example of what such a file may look like:

```yaml
# sample metadata file
configuration:
    # Configuration settings definitions

requires_shotgun_fields:
    # Shotgun fields that this app expects

# The app name, formatted for use in UIs (optional)
display_name: "App Name"

# List of engines with which this app works (optional)
supported_engines: ["tk-nuke", "tk-maya"]

```


## Display name
The optional display_name field defines the name that the user will see for the app.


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

## Supported Engines
Normally, for apps that are designed to run in a single engine, this parameter can be omitted. 
However, if your app supports multiple engines, you can specify them as a list and Tank will 
validate that the engine which is loading the app is supported. 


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

### A note about default values
In the configuration you can define default value for the various app parameters that you define. Please note that these default values are not being read at run-time, but only used to populate the environment configuration when an app is being installed or upgraded. Tank's configuration files are non-sparse, meaning that all parameters need to be populated in the configuration. A default value effectively means a value which will be set at install or upgrade time in case no other value is provided.


### Simple Data Types

A number of simple data types are supported. These do not have any special options.

* str - a string value
* int - an integer
* float - a floating point value
* bool - a boolean, expecting values true or false

An example declaration for a simple data type may look like this:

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
```


### template
Value is a string matching an entry in templates.yml. Using the two options
**optional_fields** and **required_fields** you can tell Tank to check that 
the template that is being used in a configuration has the fields that the 
code expects.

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

Value is a string. Tank will automatically append the py extension to it and then look for the 
file in the hooks directory. Hook settings need to specify a list of parameters that need to
be defined by the hook which is being specified in the configuration.

```yaml
hook_publish_file:
    type: hook
    description: Called when a file is published, e.g. copied from a work area to a publish area.
    parameters: [source_path, target_path]
```


### list

Value is a list, all values in the list must be of the same data type.
You must supply values dict that describes the data type of the list items. 
Optionally you can also specify an allows_empty option if an empty list is a valid value.

```yaml
entity_types:
    type: list
    values: {type: shotgun_entity_type}
    default_value: [Sequence,Shot,Asset,Task]
    description: "List of Shotgun entity types where this 
                 tank action should be visible on the Actions menu." 
```

### dict

Value is a dictionary, keys are always strings, values can be of mixed types.

In info.yml, optionally provide an **items** dict. Used to mark what keys must be in the config, 
default values, and type info for the values which will be used for validation. 

```yaml
write_nodes:
    type: list
    description: "A list of dictionaries in which you define the Tank write nodes that 
                 are supported in this configuration. Each dictionary entry needs to have
                 the following keys: name - a descriptive name for this node. file_type -
                 the file type to use for the renders (exr, cin, dpx etc). This will be 
                 passed to the Nuke write node when rendering. settings - configuration
                 settings for the given file type, as a dictionary. This too will be 
                 passed to the write node when rendering. Lastly, you need two entries 
                 named render_template and publish_template 
                 - these control the locations where data is written to at various stages 
                 of the workflow. These templates need to include the fields 
                 name, channel and version, and can optionally include the fields width and
                 height which reflect the image resolution of the render. If you are doing
                 stereo rendering and want to use Nuke's %V flag, include an eye field. 
                 This will be replaced by %V in the paths when the tank write node 
                 computes them."
    allows_empty: True
    values:
        type: dict
        items:
            name: { type: str }
            file_type: { type: str }
            settings: { type: dict }
            tank_type: { type: tank_type }
            render_template:
                type: template
                required_fields: [name,channel,version,SEQ]
                optional_fields: [width,height,eye]
            publish_template:
                type: template
                required_fields: [name,channel,version,SEQ]
                optional_fields: [width,height,eye]
```

### Complex Examples

A list of dictionaries, each with keyes **type**, **tank_type**, **template**

```yaml
movies:
    type: list
    description: list of dictionaries. This list should contain one entry for every type
                 of movies that needs to be rendered at publish time. Each list item
                 should be a dictionary with the keys type and template, defining the name
                 of the movies to make and the template to base its path on. This template
                 should have a subset of the fields available to the render template.
    allows_empty: True
    values:
        type: dict
        items:
            type: { type: str }
            tank_type: { type: tank_type }
            template:
                type: template
                required_fields: [name,channel,version]
                optional_fields: [width,height,eye]
```

A valid setting could look like this:

```yaml
movies:
- {tank_type: Quicktime, template: shot_quicktime_full_res, type: standard}
- {tank_type: Quicktime, template: shot_quicktime_half_res, type: half_res}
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

# only create for values which are used in this project.
skip_unused: True

# the shotgun field to use for the folder name
field_name: "sg_asset_type"
```

* Set type **type** field to be **shotgun_list_field**
* The **entity_type** field should be set to the Shotgun entity from which we want to pull data.
* The **field_name** field should be set to the shotgun field from which we should pull the data.
  This shotgun field must be of type list.
* The optional **skip_unused** will prevent the creation of directories for list field values 
  which are not used.


## Ignoring files and folders
Files that are placed in the schema scaffold will be copied across into the target
area as part of the folder creation. This copy process is handled by a core hook
so for example permissions handling can be customized for a project or studio.

Sometimes it can be useful to exclude certain files and folders from being copied across as 
part of the folder creation. For example, if you store your folder creation configs
in git or svn, you will have `.git` and `.svn` folders that you don't want to copy
to each shot or asset folder. If there are files which you do not want to have copied, a file named
`ignore_files` can be placed in the root of the schema. This file should contain glob style
patterns to define files not to copy. Each pattern should be on a seperate line.

```
# comments start with a '#'

*.py  # * is any number of character wildcard
r?.px # ? is single character wildcard

.svn
.git
.DS_Store

```
