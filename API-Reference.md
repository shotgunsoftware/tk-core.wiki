# Tank Platform API Reference


# Tank Platform Stuff 

## The Tank Object



tank.tank_from_path()




project_path

shotgun

version

documentation_url



template_from_path(self, path)


paths_from_template(self, template, fields, skip_keys=None)

paths_from_entity(self, entity_type, entity_id)

context_empty(self)


context_from_path(self, path)


context_from_entity(self, entity_type, entity_id)



create_filesystem_structure(self, entity_type, entity_id)


preview_filesystem_structure(self, entity_type, entity_id)

execute_hook(self, hook_name, **kwargs)


## The Context Object


project

entity

step

task

additional_entities


entity_locations

tank


as_template_fields(self, template)




## The Template Object


definition


keys

parent


missing_keys(self, fields, skip_defaults=False)


apply_fields(self, fields)


validate(self, path, fields=None, skip_keys=None)


get_fields(self, input_path, skip_keys=None)


# Exceptions


tank.TankError()


## TemplateKey Object

name

default

choices




str_from_value(self, value=None, ignore_type=False)

value_from_str(self, str_value)


validate(self, value, messages=None)



# Utility Functions


get_shotgun_user(sg):
    """
    Retrieves a shotgun user dict (with keys for id and type)
    for the current user. Returns None if the user is not found in shotgun.
    
    This method connects to shotgun.



def find_publish(tk, list_of_paths, filters=None, fields=None):
    """
    Finds publishes in Shotgun given paths on disk.
    This method is similar to the find method in the Shotgun API,
    except that instead of an Entity type, a list of files is 
    passed into the function.
    
    In addition to a list of files, shotgun filters can also be specified.
    This may be useful if for example all publishes with a certain status
    should be retrieved.
    
    By default, the shotgun id is returned for each successfully identified path.
    If you want to retrieve additional fields, you can specify these using
    the fields parameter. 
    
    The method will return a dictionary, keyed by path. The value will be 
    a standard shotgun query result dictionary, for example
    
    {
        "/foo/bar" : { "id": 234, "code": "some data" },
        "/foo/baz" : { "id": 23,  "code": "some more data" }
    }
    
    Fields that are not found, or filtered out by the filters parameter,
    is not returned in the dictionary.
    
    :param tk: Tank API Instance
    :param list_of_paths: List of full paths for which information should be retrieved
    :param fields: Optional list of shotgun filters to apply.
    :param fields: Optional list of fields from the matched entities to 
                   return. Defaults to id.
    :returns: dictionary keyed by path
    """
 


def register_publish(tk, context, path, name, version_number, **kwargs):
    """
    Creates a Tank Published File in Shotgun.
    
    Required parameters:
    
        tk - a Tank API instance
        
        context - the context we want to associate with the publish
        
        path - the path to the file or sequence we want to publish
        
        name - a name, without version number, which helps distinguish 
               this publish from other publishes. This is typically
               used for grouping inside of Shotgun so that all the
               versions of the same "file" can be grouped into a cluster.
               For example, for a maya publish, where we track only
               the scene name, the name would simply be that: the scene
               name. For something like a render, it could be the scene
               name, the name of the AOV and the name of the render layer.
               
        version_number - the verison numnber of the item we are publishing.
    
    Optional arguments:
    
        task - a shotgun entity dictionary with id and type (which should always be Task).
               if no value is specified, the task will be grabbed from the context object.
    
        comment - a string containing a description of the comment
        
        thumbnail_path - a path to a thumbnail (png or jpeg) which will be uploaded to shotgun
                         and associated with the publish.
        
        dependency_paths - a list of file system paths that should be attempted to be registered
                           as dependencies. Files in this listing that do not appear as publishes
                           in shotgun will be ignored.
        
        tank_type - a tank type in the form of a string which should match a tank type
                    that is registered in Shotgun.
        
    Future:
    - error handling
    - look at a project level config to see if publish should succeed if Shotgun is down?
    - if Shotgun is down, log to sqlite and try again later?
    """























The Tank API is responsible for manipulating paths to files on disk. As far as Tank is concerned,
this kind of functionality sits at the very heart of an asset management system.

Most of the other business logic and functionality in Tank is naturally integrated in the 
App / Engine infrastructure, but the File resolution is separated out in a separate API.
This is what we normally refer to when we talk about the "Tank API".

From a high level perspective, the Tank API does the following:

* Based on a set of rules, it can create folders on disk representing Shots, Assets and other 
  Shotgun entities. Tank can effectively create the high level scaffold that help giving users
  and scripts the "big picture" about where things should go in the file system. 
  
* Based on a collection of file patterns, the Tank API can be used to *resolve* and *produce* 
  paths. Basically, the collection of patterns tells Tank about all the file patterns that are
  relevant in the pipeline. We use special tokens to denote variable parts of the path - 
  `sequences/%(Sequence)s/%(Shot)s/work/%(name)s.v%(version)03d.ma` is an example of such a pattern.
  Based on such a pattern, Tank can either split an existing path into its dynamic tokens (e.g 
  Sequence, Shot etc), or alternatively generate a path from a set of tokens.

The figure below shows a high level view of the Tank APIs

<center>
![Apps](images/core_overview.png) 
</center>


# Creating Folders on Disk

In order for Tank to know its way around the file system, all major folders such as Shots, 
Assets, Sequences and Tasks need to be created by Tank. Basically, any folder in the file system
which has a shotgun equivalent needs to be created by Tank in order for tank to be aware of that
connection.

The mapping between Shotgun and Tank is stored in a configuration file. **There is one such file 
for every project in Tank.** The file format for this file is similar to the API filter syntax
that is used in the Shotgun API. Effectively, it is a set of Shotgun queries, so you can use
the complex filtering and querying which exists inside of shotgun to build your scaffold hierarchy
on disk.

For more information about how to configure the folder structure, go to the 
[configuration section](configuring.html#schema_configuration).

The folder creation process is normally handled by the Shotgun Folder Creation App, meaning that 
an artist or producer selects a series of Shots or Assets in Shotgun and selects *Create Folders* 
on the action menu. In addition, when starting work using the Maya, Nuke or Houdini engines, 
folders that make up an artist's work area will be created. These are not the only way to do it.
For flexibility, we expose the folder creation API so that it can be easily integrated into other
apps and tools.

The following method will create folders for a particular shotgun entity type. It will recurse 
down and create all static structure it can find, and it will also create Step and Task folders
for all steps and tasks that are related to this entity -- if these are part of the configuration.

`int` **tank.create_filesystem_structure**( `Shotgun` **sg**, `str` **project_root**, `str` **entity_type**, `List` **ids**, `function` **debug_logger** )

#### Parameters 

*   `Shotgun` **sg** -- A shotgun API instance. If you are running inside an app, 
     just use `self.engine.shotgun`.
*   `str` **project_root** -- The project root for the project to operate on.
*   `str` **entity_type** -- The shotgun entity type to create folders for.
*   `list of int` **ids** -- List of shotgun ids to create folders for.
*   `function` **debug_logger** -- A callback which is called when debug information is generated

The callback should have the following form:

    :::python
    def debug_logger(msg)

#### Returns

* Returns how many entities were processed. Note that this is usually more than the number of ids
  passed in, since folders for steps and tasks are often also created as part of the 
  folder creation.


# Resolving Paths and Templates

Once we have created folders based on Shotgun data, we can start using the Tank API. **The Tank  
API reads a template configuration file and helps you match locations on disk against this 
template file.**

The template file is a yml file and contains entries on the following form:

    :::yaml
    # The location of WIP files
    maya_shot_work: sequences/%(Sequence)s/%(Shot)s/%(Step)s/work/%(name)s.v%(version)03d.ma
    #
    # The location of backups of WIP files
    maya_shot_snapshot: sequences/%(Sequence)s/%(Shot)s/%(Step)s/work/snapshots/%(name)s.v%(version)03d.%(timestamp)s.ma
    #
    # The location of published maya files
    maya_shot_publish: sequences/%(Sequence)s/%(Shot)s/%(Step)s/publish/%(name)s.v%(version)03d.ma

When a Tank API object is instantiated, it reads this file from disk and resolves it into a 
dictionary. Each value gets converted into a `Template` object. Note that the templates file 
contains patterns such as `%(Shot)s`. For a complete reference of what
patterns are available, see the [configuration section](configuring.html#template_configuration).

The Tank API let's you carry out operations such as

* See if a file system path matches any template
* Given a template and a path, extract the various fields
* Given a set of fields and a template, construct a path
* Search for items in the file system which match a particular template.

The Tank API is a class that gets instantiated. This class represents a particular tank configuration
that it is connected to. Similar to Shotgun, you typically begin your session by creating a new 
Tank instance and then keeping that object around throughout your session. Note that if you are 
inside of an app, you can always just use `self.engine.tank` rather than creating your own instance.

    :::python
    import tank
    tk = tank.Tank("/studio/project_root")

### templates property   

The `templates` property on a tank instance provides you with access to all the templates defined
in the master template file. The `templates` property is a dictionary keyed by template name and 
with [Template](#template) objects as values.

    :::python
    >>> pprint.pprint(tk.templates)
    {'maya_asset_project': <Tank Template maya_asset_project: assets/%(Asset)s/%(Step)s/work>,
     'maya_asset_publish_name': <Tank Template maya_asset_publish_name: %(name)s.v%(version)03d>,
     'maya_shot_project': <Tank Template maya_shot_project: sequences/%(Sequence)s/%(Shot)s/%(Step)s/work>,
     'maya_shot_publish_name': <Tank Template maya_shot_publish_name: %(name)s.v%(version)03d>}





## tank.resolve() - Resolving a file system path  

Attempts to resolve a file system path into a `Template` object. 

`Template` *tank_api_obj*   .**resolve**( `string` **input_path** )

#### Parameters 

*   `string` **input_path** -- The file path to try to find a template for.

#### Returns

* Returns a [Template Object](#template).
* Returns `None` if no object could be found.

#### Example

    :::python
    >>> import tank
    >>> tk = tank.Tank("/studio/project_root")    
    >>> tk.resolve("/studio/my_proj/assets/Car/Anim/work")
    <Tank Template maya_asset_project: assets/%(Asset)s/%(Step)s/work>


## tank.find_files() - Searching the file system

Finds files whose paths match a particular template. This is a powerful search function which 
effectively lets you query the file system. You can just specify a Template, in this case 
you will get all paths matching this template returned back to you.

You can also constrain the search by specifying one or more fields. This is useful if you for 
example want to find all versions of a particular file.

`List of Strings` *tank_api_obj*.**find_files**( `Template` **template**, `dict` **fields**, `list` **skip_keys** )

#### Parameters 

*   `Template` **template** -- A template to search for.
*   `dict` **fields** -- A dictionary of fields to match against.
*   `list` **skip_keys** (optional) -- Keys whose values should be ignored from the fields parameter.

#### Returns

* Returns a list of matching file paths.

#### Example

    :::python
    >>> import tank
    >>> tk = tank.Tank("/studio/project_root")        
    >>> t = tk.templates["maya_publish"]
    >>> tk.find_files(t, {"version": 1})
    ['/studio/project/sequences/Sequence_1/shot_010/Anm/work/untitled.v001.ma',
    '/studio/project/sequences/Sequence_1/shot_020/Anm/work/untitled.v001.ma' ]

If you for example want to find all versions of a particular file, the `skip_keys` parameter is
handy:

    :::python
    publish_path = "/proj/shot_ABC/Lighting/pub/my_scene.002.ma"
    
    # get the template
    template = tank.resolve(publish_path)
    
    # get the fields for this path
    f = template.get_fields(publish_path)
    
    # now get all versions (we are assuming there is a version field)
    tank.find_files(template, f, ["version"])



## tank.get_paths_for_entity() - Get the paths for a Shotgun entity

Return all the locations on disk which corresponds to an entity in Shotgun.

`List of Strings` **tank.get_paths_for_entity**( `str` **project_root**, `dict` **entity** )

This will use Tank's built in database to return the locations on disk which correspond
to a particular entity. It is typical that there are more than one path for an entity.

#### Parameters 

*   `str` **project_root** -- The tank project root for the project to search.
*   `dict` **entity** -- A Shotgun entity dictionary (e.g. `{"type": "Shot", "id": 123}`)

#### Returns

* Returns a list of matching file paths.

#### Example

    :::python
    >>> import tank
    >>> entity = {"type": "Shot", "id": 123}
    >>> tank.get_paths_for_entity("/studio/project", entity)
    ['/studio/project/sequences/Sequence_1/shot_010']


<a name="template"></a>
# The Template Object

The template class represents a particular file system pattern, as defined in the 
templates configuration file. An example of a template might be

    :::yaml
    sequences/%(Sequence)s/%(Shot)s/%(Step)s/work/%(name)s.v%(version)03d.ma
    
A template is always project specific and therefore all paths definitions are project
centric. The template class provides methods and accessors to make it easy to compare
paths against a template pattern, to break a path into different fields according to the 
template definition etc.

### definition property

A property which holds the string definition of the current template

    :::python
    >>> t = tk.resolve("/studio.08/demo_project/sequences/Sequence_1/shot_010/Client/work")
    >>> t.definition
    'sequences/%(Sequence)s/%(Shot)s/%(Step)s/work'


### parent property

The Template instance for parent directory of current Template.

    :::python
    >>> t = tk.resolve("/studio.08/demo_project/sequences/Sequence_1/shot_010/Client/work")
    >>> t.parent
    <Tank Template None: sequences/%(Sequence)s/%(Shot)s/%(Step)s>


### keys property

All the keys for this template, in dictionary form. They keys are the dynamic fields.

    :::python
    >>> t = tk.resolve("/studio.08/demo_project/sequences/Sequence_1/shot_010/Client/work")
    >>> t.keys
    {'Step': <Tank TemplateKeyString Step>, 'Shot': <Tank TemplateKeyString Shot>, 'Sequence': <Tank TemplateKeyString Sequence> }

For more information on how to use the returned objects, see the [Template Keys](#template_key)
Documentation.

## missing_keys() - Testing your fields dictionary

Determines keys required for use of template which do not exist in a given set of fields.
This method lets you test an existing fields dictionary to see if all fields needed in order
to create a path are present. Values which have 

`list` **missing_keys**( `dict` **fields**, `bool` **skip_defaults**=True )

#### Parameters 

*   `dict` **fields** -- Fields to test
*   `bool` **skip_defaults** (optional) -- If true, do not treat keys with default values as missing.

#### Returns

* Returns a list of the fields needed by template which are not in inputs keys

#### Example

    :::python
    >>> t = tk.resolve("/studio.08/demo_project/sequences/Sequence_1/shot_010/Client/work")
    >>> t.definition
    'sequences/%(Sequence)s/%(Shot)s/%(Step)s/work'
    >>> t.missing_keys( {"Shot": "ABC"} )
    ['Step', 'Sequence']


## apply_fields()

Creates a file system path from a set of fields.

`str` **apply_fields**( `dict` **fields**, `bool` **prepend_tank_project**=True)

#### Parameters 

*   `dict` **fields** -- Fields to test
*   `bool` **prepend_tank_project** (optional) -- Option to prepend tank root to returned path

#### Returns

* Returns a file system path

#### Example

    :::python
    >>> t = tk.resolve("/studio.08/demo_project/sequences/Sequence_1/shot_010/Client/work")
    >>> t.definition
    'sequences/%(Sequence)s/%(Shot)s/%(Step)s/work'
    >>> t.apply_fields( {"Shot": "ABC", "Sequence": "AAA", "Step": "Lighting"})
    '/studio.08/demo_project/sequences/AAA/ABC/Lighting/work'



## validate()

Validates that a path fits with a template.

`bool` **validate**( `str` **path**, `dict` **fields**, `list` **skip_keys** )

#### Parameters 

*   `str` **path** -- Path to validate
*   `dict` **fields** (optional) -- Optional mapping of key/values with which to validate.
    Effectively this means that the path does not need to contain these fields as long as
    they are registered in this dictionary. This is useful if you for example know that you
    will append a section containing these fields later on in your code and you want to validate
    that a path contains all items except these. This is useful if you for example have a 
    tool which takes a path as input and then asks the user for some additional data 
    (for example a name and a version) via a UI. You can then validate the path + the fields
    against a template before generating a path based on those values.
*   `list` **skip_keys** (optional) -- Field names that should be ignored in the validation. 
    If you for example want to validate all parts of a path *except* a particular field, this 
    can be handy. For example, if you know that the version number is missing from a path you
    just add *version* to the ignore list and everything else will be validated.

#### Returns

* Returns a boolean value indicating if the validation was successful or not.

#### Example

Simple validation

    :::python
    >>> t = tk.resolve("/studio.08/demo_project/sequences/Sequence_1/shot_010/Client/work")
    >>> t.definition
    'sequences/%(Sequence)s/%(Shot)s/%(Step)s/work'
    >>> t.apply_fields( {"Shot": "ABC", "Sequence": "AAA", "Step": "Lighting"})
    '/studio.08/demo_project/sequences/AAA/ABC/Lighting/work'
    >>> t.validate('/studio.08/demo_project/sequences/AAA/ABC/Lighting/work')
    True
    >>> t.validate('/studio.08/demo_project/sequences/AAA/ABC/Lighting/work/foo')
    False

Publishing from a work path

    :::python
    # get the work path
    >>> work_path = "/studio.08/demo_project/sequences/Sequence_1/shot_010/Client/work"
    >>> work_templ = tk.resolve(work_path)
    >>> work_templ.definition
    'sequences/%(Sequence)s/%(Shot)s/%(Step)s/work'
    
    # get the publish template
    >>> pub_templ = tk.templates["publish"]
    >>> pub_templ.definition
    'sequences/%(Sequence)s/%(Shot)s/%(Step)s/publish/%(name)s.%(version)03d.ext'
    
    # get some inputs
    >>> name = "my_name"
    >>> version = 123
    
    # validate against publish template
    >>> pub_templ.validate(work_path, {"name":name, "version":123} )
    True
    
    # alternatively, this can be done via the missing.keys() method:
    # 
    # get the fields from the work path 
    >>> fields = work_templ.get_fields("/studio.08/demo_project/sequences/Sequence_1/shot_010/Client/work")
    
    # update with name and version
    >>> fields["name"] = "my_name"
    >>> fields["version] = 123
    
    # and check that there are no missing fields
    >>> pub_templ.missing_keys(fields) == []
    True
    

## get_fields()

Given a path, return mapping of key values based on template.

`dict` **get_fields**( `str` **input_path**, `list` **skip_keys** )

#### Parameters 

*   `str` **input_paths** -- Source path for values
*   `list` **skip_keys** (optional) -- Optional keys to skip

#### Returns

* Values found in the path based on keys in template

#### Example

    :::python
    >>> t = tk.templates["maya_shot_project"]
    >>> t.definition
    'sequences/%(Sequence)s/%(Shot)s/%(Step)s/work'
    >>> t.get_fields('/studio.08/demo_project/sequences/AAA/ABC/Lighting/work')
    {'Step': 'Lighting', 'Shot': 'ABC', 'Sequence': 'AAA'}


<a name="template"></a>
# Image Sequence Templates

Image sequences (collection of files, often, renders or other files that are generated per frame),
are handled as a single file in Tank. Tank uses the special field name `SEQ` to denote an image 
sequence frame number, and this field can represent both a frame number and a sequence identifier 
such as %04d, #, @@@@ etc.

### Defining an Image Sequence Template

In the template configuration file, a template identifying an image sequence may be defined like
this:

    :::text
    nuke_shot_render: %(seq)s/%(shot)s/renders/%(name)s_v%(version)03d.%(SEQ)04d.exr

This template would be returned by **tank.resolve()** in all the following cases:

* `/root/project/AA/AA_001/renders/name_v002.0123.exr`
* `/root/project/AA/AA_001/renders/name_v002.@@@@.exr`
* `/root/project/AA/AA_001/renders/name_v002.%04d.exr`

### Checking if an object is an Image Sequence Template

The object returned by **tank.resolve()** is an instance of class **SequenceTemplate** rather
than just **Template**. In order to check if a returned value from resolve is a sequence, you 
can check the class:

    :::python
    >>> import tank
    >>> tk = tank.Tank("/studio/project_root")         
    >>> path = "/root/project/AA/AA_001/renders/name_v002.%04d.exr"
    >>> t = tk.resolve(path)
    >>> is_sequence = isinstance(t, tank.SequenceTemplate)    
    
### Examples

Other than the **SEQ** field being a sort of catch-all field, 
which can match against not only integers, but also
against common sequence markers, it works mostly like a normal field.

For example, to get all files in a sequence, you can do:

    :::python
    >>> path = "/root/project/AA/AA_001/renders/name_v002.%04d.exr"
    >>> seq_template = tk.resolve(path)
    >>> fields = seq_template.get_fields(path)
    # get all files in this sequence that exist on disk
    >>> all_files = tk.find_files(seq_template, fields, ["SEQ"])
    # resolve the frame numbers for that list of files (as ints)
    >>> all_frame_numbers = [ seq_template.get_fields(x).get("SEQ") for x in all_files ]
    
To get a particular frame in a sequence, you can do:

    :::python
    >>> path = "/root/project/AA/AA_001/renders/name_v002.%04d.exr"
    >>> seq_template = tk.resolve(path)
    >>> fields = seq_template.get_fields(path)
    # resolve path for frame 12
    >>> fields["SEQ"] = 12
    >>> seq_template.apply_fields(fields)



<a name="template_key"></a>
# The Template Key Object

A TemplateKey object contains the details for a dynamic field in a template. It allows a user to 
take a closer look at how it has been defined in the configuration and can be used for example
when doing validation or other more introspective tasks.

    :::text
    nuke_shot_render: %(seq)s/%(shot)s/renders/%(name)s_v%(version)03d.%(SEQ)04d.exr

The configuration line above shows how several dynamic fields have been defined along with
data type definitions (s for string, 03d for zero padded 3 digit integer). In addition to the
forms shown  in the example above, other features such as enums and default values are also
supported. All the properties and data around a dynamic field is captured in a **TemplateKey**
object.

The normal way to retrieve a **TemplateKey** object is via the **template.keys** property.
    

## apply_value()
    
Creates a string representation of an inputed value.

`str` **apply_value**( value, ignore_type )

#### Parameters 

*   **value** -- Value from which to construct a string
*   **ignore_type** -- (Optional)If true will allow the use of a invalid type for the value. Defaults to False.


#### Returns

* Returns a string representation of the value.

#### Example

    :::python
    >>> template 
    <Tank Template nuke_shot_work: sequences/%(Sequence)s/%(Shot)s/%(Step)s/work/%(mode:work,publish)s.v%(version)03d.nk>
    >>> tk = template.keys["version"]
    >>> tk
    <Tank TemplateKeyInt version>
    >>> tk.apply_value( 3 )
    '003'
    >>> tk.apply_value( 'a', ignore_type=True )
    'a'


## validate()

Validates that a value is valid for use with the TemplateKey

`bool` **validate**( value )

#### Parameters 

*   **value** -- Value to validate.

#### Returns

* Returns a boolean value indicating if the validation was successful or not.

#### Example


    :::python
    >>> template 
    <Tank Template nuke_shot_work: sequences/%(Sequence)s/%(Shot)s/%(Step)s/work/%(mode:work,publish)s.v%(version)03d.nk>
    >>> tk = template.keys["version"]
    >>> tk
    <Tank TemplateKeyInt version>
    >>> tk.validate("not a int")
    False
    >>> tk.validate(3)
    True
### name property

The field name.

    :::python
    >>> template 
    <Tank Template nuke_shot_work: sequences/%(Sequence)s/%(Shot)s/%(Step)s/work/%(name)s.v%(version)03d.nk>
    >>> tk = template.keys["Shot"]
    >>> tk
    <Tank TemplateKeyString Shot>
    >>> tk.name
    'Shot'    
    
### type_str property

The data type defined in the configuration. Currently supported types are string ("s"), integer ("d"), and 
alphanumeric ("w").

    :::python
    >>> template 
    <Tank Template nuke_shot_work: sequences/%(Sequence)s/%(Shot)s/%(Step)s/work/%(name)s.v%(version)03d.nk>
    >>> tk = template.keys["Shot"]
    >>> tk
    <Tank TemplateKeyString Shot>
    >>> tk.type_str
    's'
    
### format_str property

The format string defined in the configuration. Returns an empty string if no formatting options
were provided. Currently formating options are only available for TemplateKeyInt (TemplateKey class
for integer types).

    :::python
    >>> template 
    <Tank Template nuke_shot_work: sequences/%(Sequence)s/%(Shot)s/%(Step)s/work/%(name)s.v%(version)03d.nk>
    >>> tk = template.keys["version"]
    >>> tk
    <Tank TemplateKeyInt version>
    >>> tk.format_str
    '04'

### default property

A default value, if such has been provided for the field. If no default value has been provided,
`None` is returned.

    :::python
    >>> template 
    <Tank Template nuke_shot_work: sequences/%(Sequence)s/%(Shot)s/%(Step)s/work/%(name=comp)s.v%(version)03d.nk>
    >>> tk = template.keys["name"]
    >>> tk
    <Tank TemplateKeyString name>
    >>> tk.default
    'comp'

### enum property

Possible enum values, if such have been defined. If no enum values have been defined, an empty
list is returned.

    :::python
    >>> template 
    <Tank Template nuke_shot_work: sequences/%(Sequence)s/%(Shot)s/%(Step)s/work/%(mode:work,publish)s.v%(version)03d.nk>
    >>> tk = template.keys["mode"]
    >>> tk
    <Tank TemplateKeyString mode>
    >>> tk.enum
    ['work', 'publish']
    
