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
* `length: 12` - This key needs to be of an exact length.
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


nuke_shot_work: sequences/{Sequence}/{Shot}/{Step}/work/nuke/{name}.v{version}.nk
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

nuke_shot_render_stereo: sequences/{Sequence}/{Shot}/{Step}/work/images/{Shot}_{name}_{eye}_v{version}.{SEQ}.exr
```

### Example - Image sequences

Image sequences are abstract by definition and they have a default value set to %0Xd unless
otherwise specified. The below sequence spec would identify frame numbers such as 0001, 1234
and 12345.

```yaml
SEQ:
    type: sequence
    format_spec: "04"

nuke_shot_render_stereo: sequences/{Sequence}/{Shot}/{Step}/work/images/{Shot}_{name}_{channel}_{eye}_v{version}.{SEQ}.exr
```


### Example - Two fields both named 'version' via an alias

Two definitions of version number that can both be used by code that expects a 
key which is named "version". This is useful if you have two Tank apps that both need a 
*version* field but you want these version field to be formatted differently.

```yaml
nuke_version:
    type: int
    format_spec: "03"
    alias: version
maya_version:
    type: int
    format_spec: "04"
    alias: version

# nuke versions are using numbers on the form 003, 004, 005
# the nuke publish app requires a field called {version}
# however {nuke_version} is a valid replacement for {version} 
# because it has an alias defined 
nuke_shot_work: sequences/{Sequence}/{Shot}/{Step}/work/nuke/{name}.v{nuke_version}.nk

# maya versions are using numbers on the form 0004, 0005, 0006
maya_shot_work: sequences/{Sequence}/{Shot}/{Step}/work/maya/{name}.v{maya_version}.ma

```

### Example - Shotgun mappings

This is useful when you want to add shotgun fields to for example a file name. For example, if you wanted
to include the user name in a file name, you could use the following definition:

```yaml
current_user_name:
    type: str
    shotgun_entity_type: HumanUser
    shotgun_field_name: login

nuke_shot_work: sequences/{Sequence}/{Shot}/{Step}/work/nuke/{current_user_name}_{name}.v{version}.nk
```

When a Tank app populates all the context fields (via the `context.as_template_fields()` method, it 
will populate the higher level fields `Shot`, `Sequence` and `Step` automatically. It will also 
scan through all fields which have `shotgun_entity_type` defined (like our `current_user_name` field
above). If the Shotgun Entity is defined in the context, it will be able to automatically resolve the 
value. The current user is always tracked in the context, and in the above example, it would also be 
possible to pull data from fields on Shot, Sequence and Step since these are defined as part of the 
higher level path and therefore part of the context. However, trying to refer to an Asset entity in 
a field wouldn't work in the above example since Tank would have no way of knowing which asset in Shotgun to pull the data from.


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
