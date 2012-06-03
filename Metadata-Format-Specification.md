# Examples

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

# Data Types

The following data types are supported for Tank parameters

## Simple Data Types
* str
* int
* float
* bool

## Complex Data Types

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
