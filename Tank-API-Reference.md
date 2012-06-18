

# Tank Core API 

### tank.tank_from_path()

Factory method that constructs and returns a Tank API object.

`Tank` *tank*.**tank_from_path**( `str` **path** )

**Parameters & Return Value** 

* `str` **path** - A path for which we want to retrieve a suitable Tank API object.
  Typically this is the project path, but it can be also be a path that goes deeper
  into the file system, alternatively points to an entirely different file tree or 
  drive in the case of multiple roots being associated with the project.
* **Returns:** Tank API Object. 



<a name="tank"></a>
## The Tank Object

The Tank object is the main object in the Tank API and the starting point for all operations.
You don't instantiate it via its constructor, but instead use the **tank_from_path()** factory method
to create a Tank object.




### project_path property

Path to the primary root directory for a project.

### shotgun property

A Shotgun API Handle that is connected to the shotgun server 
associated with this Tank API instance.

### version property

The version of the tank Core API (e.g. 'v0.2.3').

### documentation_url property

Return the relevant documentation url for this app. May return None
if no documentation exists.





### template_from_path()

Attempts to resolve a file system path into a `Template` object. 

`Template` *tank_api_obj*.**template_from_path**( `string` **input_path** )

**Parameters & Return Value** 

* `string` **input_path** -- The file path to try to find a template for.
* Returns a [Template Object](#template).
* Returns `None` if no object could be found.

**Example**

```python
>>> import tank
>>> tk = tank.tank_from_path("/studio/project_root")    
>>> tk.template_from_path("/studio/my_proj/assets/Car/Anim/work")
<Tank Template maya_asset_project: assets/%(Asset)s/%(Step)s/work>
```

### paths_from_template()

Finds paths that match a template using field values passed. This is useful if you want to get a
list of files matching a particular template and set of fields. One common pattern is when 
you are dealing with versions, and you want to retrieve all the 
different versions for a file. In that case just resolve all the fields for the file you want 
to operate on, then pass those in to the *paths_from_template()* method. By passing version
to the skip_keys parameter, the method will return all the versions associated with your 
original file.

`list` *tank_api_obj*.**paths_from_template**(`Template` **template**, `dict` **fields**, `list` **skip_keys**=None)

**Parameters & Return Value** 

* `Template` **template** -- The [template object](#template) to look for.
* `dict` **fields** -- Fields to constrain the search by.
* `list` **skip_keys** -- keys inside the *fields* dictionary that you want to ignore.
* Returns a matching list of file paths.




### paths_from_entity()

Finds paths associated with a Shotgun entity.

`list` *tank_api_obj*.**paths_from_entity**(`str` **entity_type**, `int` **entity_id**)

**Parameters & Return Value** 

* `str` **entity_type** -- The Shotgun Entity type to look for. 
* `int` **entity_id** -- The Shotgun Entity id to look for.
* Returns a matching list of paths.



### context_empty()

Factory method that constructs an empty Context object.

`Context` *tank_api_obj*.**context_empty()**

**Parameters & Return Value** 

* Returns a [Context](#context) object.



### context_from_path()

Factory method that constructs a context object from a path on disk.

`Context` *tank_api_obj*.**context_empty(`str` **path**)**

**Parameters & Return Value** 

* `str` **path** -- Path to a file or a folder for which we want to create a Context.
* Returns a [Context](#context) object



### context_from_entity()

Factory method that constructs a context object from a Shotgun entity. 

`Context` *tank_api_obj*.**context_empty(`str` **entity_type**, `int` **entity_id**)**

**Parameters & Return Value** 

* `str` **entity_type** -- The Shotgun Entity type to look for. 
* `int` **entity_id** -- The Shotgun Entity id to look for.
* Returns a [Context](#context) object




### create_filesystem_structure()

Create folders and associated data on disk to reflect branches in the project tree
related to a specific entity.

`int` *tank_api_obj*.**create_filesystem_structure(`str` **entity_type**, `int` **entity_id**)**
    
**Parameters & Return Value** 

* `str` **entity_type** -- The Shotgun Entity type to create folders for. 
* `int` **entity_id** -- The Shotgun Entity id to create folders for.
* Returns a the number of folders that were processed.
    



### preview_filesystem_structure()

Preview what folders the folder creation method would create on disk.

`int` *tank_api_obj*.**preview_filesystem_structure(`str` **entity_type**, `int` **entity_id**)**
    
**Parameters & Return Value** 

* `str` **entity_type** -- The Shotgun Entity type to create folders for. 
* `int` **entity_id** -- The Shotgun Entity id to create folders for.
* Returns a list of folders and files that would be created on disk if the 
  *create_filesystem_strcture()* method was to be executed.
    


### execute_hook()

Executes a core level hook, passing it any any keword arguments supplied.

`data` *tank_api_obj*.**execute_hook(`str` **hook_name**, `**kwargs`)**

**Parameters & Return Value** 

* `str` **hook_name** -- The file name of the core hook with no extension. 
* `**kwargs** -- all the parameters expected by the hook.
* Returns the return value returned by the hook





<a name="context"></a>
## The Context Object


The context method is used to collect a set of key fields describing the current Context.
Typically this would be the current shot or asset that someone is working on.

Context objects are not constructed by hand but are fabricated by the methods
`tank_obj.context_from_entity()` and `tank_obj.context_from_path()`.

### tank property

Returns the tank API object associated with this Context object.

### project property

A property which holds the project associated with this context. If the context is incomplete,
it is possible that the property is `None`.

```python
>>> import tank
>>> tk = tank.tank_from_path("/studio.08/demo_project")
>>> ctx = tk.context_from_path("/studio.08/demo_project/sequences/AAA/ABC/Lighting/work")
>>> ctx.project
{'type': 'Project', 'id': 4, 'name': 'demo_project'}
```

### entity property

A property which holds the entity associated with this context. If the context is incomplete,
it is possible that the property is `None`.

```python
>>> import tank
>>> tk = tank.tank_from_path("/studio.08/demo_project")
>>> ctx = tk.context_from_path("/studio.08/demo_project/sequences/AAA/ABC/Lighting/work")
>>> ctx.entity
{'type': 'Shot', 'id': 2, 'name': 'shot_010'}
```
    
### step property

A property which holds the step associated with this context. If the context is incomplete,
it is possible that the property is `None`.

```python
>>> import tank
>>> tk = tank.tank_from_path("/studio.08/demo_project")
>>> ctx = tk.context_from_path("/studio.08/demo_project/sequences/AAA/ABC/Lighting/work")
>>> ctx.step
{'type': 'Step', 'id': 1, 'name': 'Client'}
```

### task property

A property which holds the task associated with this context. If the context is incomplete,
it is possible that the property is `None`.

```python
>>> import tank
>>> tk = tank.tank_from_path("/studio.08/demo_project")
>>> ctx = tk.context_from_path("/studio.08/demo_project/sequences/AAA/ABC/Lighting/first_pass_lgt/work")
>>> ctx.task
{'type': 'Task', 'id': 212, 'name': 'first_pass_lgt'}
```

### additional_entities property

### entity_locations property

A property which holds a list of paths on disk which correspond to the entity which this context
represents. If no folders have been created for this context yet, the value of this property will
be an empty list. 
    
```python
>>> import tank
>>> tk = tank.tank_from_path("/studio.08/demo_project")
>>> ctx = tk.context_from_entity("Task", 8)
>>> ctx.entity_locations
['/studio.08/demo_project/sequences/AAA/ABC']    
```

### as_template_fields(self, template)

Returns the context object as a dictionary of template fields. This is useful if you want to 
use a Context object as part of a call to the Tank API. In order for the system to pass suitable
values, you need to pass the template you intend to use the data with as a parameter 
to this method.

`dict` **as_template_fields**( `Template` **template_obj** )

**Parameters & Return Value** 

* `Template` **template_obj** - A template for which suitable values should be returned.
* **Returns:** Dictionary of template files representing the context. The dictionary is matched to the 
  specified template and can be used for example as an input to the `apply_fields()` method. 

**Example**

```python
>>> import tank
>>> tk = tank.tank_from_path("/studio.08/demo_project")
>>> ctx = tk.context_from_path("/studio.08/demo_project/sequences/AAA/ABC/Lighting/work")
>>> 
>>> templ = tk.templates["maya_publish_file"]
>>>
>>> fields = ctx.as_template_fields(templ)
>>> fields
{'Step': 'Lighting', 'Shot': 'ABC', 'Sequence': 'AAA'}
```

















<a name="template"></a>
## The Template Object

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


### missing_keys(self, fields, skip_defaults=False)


### apply_fields(self, fields)


### validate(self, path, fields=None, skip_keys=None)


### get_fields(self, input_path, skip_keys=None)


<a name="templatekeyk"></a>
## TemplateKey Object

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


### name property

### default property

### choices property

### str_from_value(self, value=None, ignore_type=False)

### value_from_str(self, str_value)

### validate(self, value, messages=None)
















# The App and Engine Platform

## Launching and accessing the platform

### start_engine(engine_name, tk, context)

### current_engine()





<a name="app"></a>
## Application Base Class



### name property

### display_name property

### version property

### documentation_url property

### disk_location property

### engine property

### tank property

### shotgun property

### context property


### init_app()

### destroy_app()

### get_setting(key, default=None)

### get_template(self, key)

### get_template_by_name(self, template_name)

### execute_hook(self, key, **kwargs)

### execute_hook_by_name(self, hook_name, **kwargs)

### log_debug(self, msg)

### log_info(self, msg)

### log_warning(self, msg)

### log_error(self, msg)

### log_exception(self, msg)




<a name="engine"></a>
## Engine Base Class

### name property

### display_name  property

### version property

### instance_name property

### disk_location property

### context property

### apps property

### shotgun property

### tank property

### commands property

### documentation_url property



### init_engine()

### destroy()

### destroy_engine()



### register_command(self, name, callback, properties=None)

### get_setting(self, key, default=None)

### execute_hook(self, key, **kwargs)

### execute_hook_by_name(self, hook_name, **kwargs)


### add_to_queue(self, name, method, args)

### report_progress(self, percent)

### execute_queue(self)






<a name="util"></a>
# Utility Functions


### get_shotgun_user(sg)



### find_publish(tk, list_of_paths, filters=None, fields=None)
 


### register_publish(tk, context, path, name, version_number, **kwargs)


