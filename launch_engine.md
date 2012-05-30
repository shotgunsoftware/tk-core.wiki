# Introduction

The Tank API, which is used to resolve file system paths against the Template configuration file
can be used as an atomic, independent component. It doesn't require anything else. As long as you 
have the tank module in your `PYTHONPATH`, you can essentially do

    :::
    > python
    Python 2.7.1 (r271:86832, Jul 31 2011, 19:30:53) 
    [GCC 4.2.1 (Based on Apple Inc. build 5658) (LLVM build 2335.15.00)] on darwin
    Type "help", "copyright", "credits" or "license" for more information.    
    >>> import tank
    >>> tank_api_instance = tank.Tank("/studio/my_project")
    
With the rest of Tank, things are slightly more elaborate. All code essentially runs inside of 
apps, and apps execute inside an engine. Each engine is connected to a specific Host Application:

<center>
![Apps](images/intro_apps.png) 
</center>

In order to start up tank, we first need to launch the host application, then kick off the 
engine. The engine will then load all apps and take care of all further initialization for us. 

The first thing the engine needs to do is to try and figure out what configuration to use.
We call these configuration **environments**, and they contain a complete description of what 
the engine should do at startup and how each app should be configured. The decision which 
environment to choose is typically based on the file system location. The pipeline may be set
up in a way so that Asset Modeling may have one environment, Character rigging another etc.
Tank provides this file system location information in the form of a **Context** which makes
it easy to extract key pieces of information from a location. A context is passed to the engine
at startup so that it can figure out which environment to choose. 

For information about how to configure the environment, see 
[configuration section](configuring.html#environment_configuration).

### Engine re-init

Some engines can also re-init themselves. Practically, this means that the engine will deallocate 
itself and create a brand new engine. Such a re-init is often triggered by a file-open operation, 
to ensure that all the right apps and tools are loaded. For example, if you launch Maya for Shot, 
the shot environment may load up - if you then open up a geometry file for a model, the Engine will
re-init itself and pick up the asset modeling environment instead.    

# Starting a Tank Engine

Starting a Tank Engine needs to happen after the host application has loaded up. For example,
once maya has loaded, starting the default shotgun maya engine is then a matter of starting up
the python console and run a series of tank commands. 

For convenience, it is of course possible to automate this. Shotgun provides specific apps for this
purpose (running inside the shotgun engine), which automatically start maya and then start up
the right engine.

However, host applications do not need to launched via these specific launch apps - these are merely
there as a convenience. Feel free to launch maya in a more manual fashion, or perhaps even develop
custom studio launch apps if required!

Starting an engine is carried out via the `start_engine` command:

**tank.system.start_engine**( `str` **engine_name**, `Context` **ctx** )

#### Parameters 

*   `str` **engine_name** -- Name of the engine to start up (e.g. `sg_maya`).
*   `Context` **ctx** -- Context object representing the current context (see below).

#### Returns

* The engine which was created.

#### Raises

* Raises **tank.TankEngineInitError** in the case the context is not suitable for the 
  engine. This is possible if for example the context for an asset is passed in but
  the environment configuration only has an environment set up for shots.


## Accessing the engine object at runtime

Apps can always access their engine via the `self.engine` property. However, it may be useful
to be able to access the engine outside of an app too. When inside of an application such as 
Maya, the engine becomes an entry point into tank where you can start experimentation and 
exploration. You can access the current engine using the command

* `engine_obj` **tank.engine**()

This method will either return the current engine or None if no engine currently exists in Tank.

## Shutting down the Engine

This is typically done by the engine itself - most engines are developed so that they track
the current context by looking at which file is currently being worked on, and when this changes,
the tank engine tries to establish a context for the file location. If this context is different
from he current context (for example because the user opened a file from a different shot), the
engine typically tears itself down and restarts itself. If you need to do this explicitly, you
can always use `engine.destroy()`. 

    :::python
    curr_engine = tank.platform.current_engine()
    if curr_engine:
        curr_engine.destroy()
     
Once this method has been called, `tank.platform.current_engine()` always returns `None`.


<a name="choose_environment"></a>
## Choosing which environment to use

The first thing that will happen at engine startup is that the engine needs to choose which
configuration to use. We call such a configuration an *Environment*. This is done by the engine
calling out to a *hook*, a small python script that is controlled by the user, so that the logic
in the hook can decide what environment to load.

An environment contains all the engines, the apps, and all their settings that should be executed 
for a particular scenario. It is useful to be able to run different environments and there are often 
different environments depending on the type of content being worked on (an asset and a shot environment), 
however there may be a lot more complexity than that.

In order for the hook to make a decision which engine to choose, the engine needs to provide
some information. It does this by passing the Context (see below) to the engine. The hook is 
called `pick_environment` and needs to be provided for all engines. It could look something like
this:

    :::python
    from tank.system import Hook

    class PickEnvironment(Hook):
        
        def execute(self, params):
            context = params["context"]

            if self.engine.name == 'sg_shotgun':
                return "shotgun"
            else:
                # must have an entity
                if context.entity is None:
                    return None
                # end if

                if context.entity["type"] == "Shot":
                    return "shot"
                elif context.entity["type"] == "Asset":
                    return "asset"
                # end if
            # end if

            return None
        # end def execute
    # end class PickEnvironment   


<a name="environment_configuration"></a>
## The Environment configuration file

The environment configuration file stores the configuration for all engines and their apps in 
a single place for a particular environment. They are located in the env folder and are configured per project.

<center>
![Project Level](images/project_level.png) 
</center>

In the above example, note the `env` folder, containing three environment files and the `hooks` 
folder containing all hooks used for the project. Also note the special `pick_environment` hook 
(see above). 

An environment file is in yaml format and has a number of sections.

    :::yaml
    globals:
        debug_logging: &debug 0
        rv_path_windows: &rv_path_windows "C:\\Program Files\\RV\\RV64.exe"
        rv_path_linux: &rv_path_linux rv
        rv_path_mac: &rv_path_mac /Applications/RV64.app
        templates_to_look_for:
            maya: &maya_templates_to_look_for
                - { "publish": "maya_shot_publish", "name": "maya_shot_publish_name" }
                - { "publish": "maya_asset_publish", "name": "maya_asset_publish_name" }

    engines:
        sg_maya:
            debug_logging: *debug
            template_project: "maya_shot_project"

            apps:
                sg_mayapub:
                    template_work: "maya_shot_work"
                    template_snapshot: "maya_shot_snapshot"
                    template_publish: "maya_shot_publish"
                    template_publish_name: "maya_shot_publish_name"
                    validation_hooks: []
                    input_templates_to_look_for: *maya_templates_to_look_for
                    tank_types: 
                        scene: ["Maya Lighting Scene"]
                sg_launch_revolver:
                    rv_path_windows: *rv_path_windows
                    rv_path_linux: *rv_path_linux
                    rv_path_mac: *rv_path_mac     
                sg_set_frame_range:
                sg_breakdown:
                    templates_publish: *maya_templates_to_look_for

The globals sections holds values that are repeated in multiple places in the file, note we are using
yaml's build-in anchors and aliases to allow for referencing values throughout the file.           
The engines section holds all the engines for this environment, inside of each engine section is 
the engine configuration and the apps section of each engine holds the settings for all the apps 
that you wish to include when using this engine in this environment.
    




<a name="context_api"></a>
# The Context object

The context method is used to collect a set of key fields describing the current Context.
Typically this would be the current shot or asset that someone is working on.

Context objects are not constructed by hand but are fabricated by the class methods
`Context.from_entity()` and `Context.from_path()`.

    :::python
    >>> import tank
    >>> ctx = tank.system.Context.from_path("/studio.08/demo_project/sequences/AAA/ABC/Lighting/work")
    >>> ctx
    <Tank Context: {'type': 'Project', 'id': 4, 'name': 'demo_project'} 
                   {'type': 'Shot', 'id': 2, 'name': 'shot_010'} 
                   {'type': 'Step', 'id': 1, 'name': 'Client'} 
                   None {'Sequence': {'type': 'Sequence', 'id': 2, 'name': 'Sequence_1'}}>


### project_root property

A property which holds the project root path associated with this context. If the context is incomplete,
it is possible that the property is `None`.

    :::python
    >>> import tank
    >>> ctx = tank.system.Context.from_path("/studio.08/demo_project/sequences/AAA/ABC/Lighting/work")
    >>> ctx.project_root
    '/studio.08/demo_project'



### project property

A property which holds the project associated with this context. If the context is incomplete,
it is possible that the property is `None`.

    :::python
    >>> import tank
    >>> ctx = tank.system.Context.from_path("/studio.08/demo_project/sequences/AAA/ABC/Lighting/work")
    >>> ctx.project
    {'type': 'Project', 'id': 4, 'name': 'demo_project'}


### entity property

A property which holds the entity associated with this context. If the context is incomplete,
it is possible that the property is `None`.
    
    :::python
    >>> import tank
    >>> ctx = tank.system.Context.from_path("/studio.08/demo_project/sequences/AAA/ABC/Lighting/work")
    >>> ctx.entity
    {'type': 'Shot', 'id': 2, 'name': 'shot_010'}

### step property

A property which holds the step associated with this context. If the context is incomplete,
it is possible that the property is `None`.

    :::python
    >>> import tank
    >>> ctx = tank.system.Context.from_path("/studio.08/demo_project/sequences/AAA/ABC/Lighting/work")
    >>> ctx.step
    {'type': 'Step', 'id': 1, 'name': 'Client'}


### task property

A property which holds the task associated with this context. If the context is incomplete,
it is possible that the property is `None`.
    
    >>> import tank
    >>> ctx = tank.system.Context.from_path("/studio.08/demo_project/sequences/AAA/ABC/Lighting/first_pass_lgt/work")
    >>> ctx.task
    {'type': 'Task', 'id': 212, 'name': 'first_pass_lgt'}
    
### additional_entities property

A property which holds the additional entities associated with this context.
Additional entities are entities which indirectly relate to the context's 
main entity. For example, a Sequence may be an additional entity for a Shot.
The data is returned in the form of a list, where items early in the list 
are closer to the master entity.
    
    :::python
    >>> import tank
    >>> ctx = tank.system.Context.from_path("/studio.08/demo_project/sequences/AAA/ABC/Lighting/work")
    >>> ctx.additional_entities
    [ {'type': 'Sequence', 'id': 2, 'name': 'Sequence_1'} ]

    
### entity_locations property

A property which holds a list of paths on disk which correspond to the entity which this context
represents. If no folders have been created for this context yet, the value of this property will
be an empty list. 
    
    :::python
    >>> import tank
    >>> ctx = tank.system.Context.from_entity("/studio/my_proj", "Task", 8)
    >>> ctx.entity_locations
    ['/studio.08/demo_project/sequences/AAA/ABC']    
    
## as_template_fields()

Returns the context object as a dictionary of template fields. This is useful if you want to 
use a Context object as part of a call to the Tank API. In order for the system to pass suitable
values, you need to pass the template you intend to use the data with as a parameter 
to this method.

`dict` **as_template_fields**( `Template` **template_obj** )

#### Parameters 

*   `Template` **template_obj** - A template for which suitable values should be returned.

#### Returns

* Dictionary of template files representing the context. The dictionary is matched to the 
  specified template and can be used for example as an input to the `apply_fields()` method. 

#### Example

    :::python
    >>> import tank
    >>> ctx = tank.system.Context.from_path("/studio.08/demo_project/sequences/AAA/ABC/Lighting/work")
    >>> 
    >>> templ = tank.templates["maya_publish_file"]
    >>>
    >>> fields = ctx.as_template_fields(templ)
    >>> fields
    {'Step': 'Lighting', 'Shot': 'ABC', 'Sequence': 'AAA'}
    >>> 
    >>> fields["name"] = "master_scene"
    >>> fields["version"] = 2
    >>>
    >>> templ.apply_fields(fields)
    '/studio.08/demo_project/sequences/AAA/ABC/Lighting/publish/master_scene.v002.ma'



## Context.from_entity()

**Class Method**. Factory method that creates a Context object from a shotgun entity

`Context` **Context.from_entity**( `str` **project_root**, `str` **entity_type**, `int` **entity_id** )

#### Parameters 

*   `int` **entity_id** -- A Shotgun Entity Id.
*   `str` **entity_type** -- A Shotgun Entity Type (such as Shot, Asset, Sequence).
*   `str` **project_root** -- The project root on disk for the project to which the task belongs.

#### Returns

* A context object representing the Entity id. 

#### Example

    :::python
    >>> import tank
    >>> tank.system.Context.from_entity("/studio/my_proj", "Shot", 8)
    <Tank Context: {'type': 'Project', 'name': 'Demo Project', 'id': 4} 
                   {'type': 'Shot', 'name': 'shot_010', 'id': 8}
                   None
                   None 
                   {'Sequence': {'type': 'Sequence', 'id': 2, 'name': 'Sequence_1'}}>


## Context.from_task_id()

*This method is deprecated. Please use Context.from_entity instead.*


## Context.from_entity_id()

*This method is deprecated. Please use Context.from_entity instead.*


## Context.from_path()

**Class Method**. Factory method that creates a Context object from a path

`Context` **Context.from_path**( `str` **path** )

#### Parameters 

*   `str` **path** -- A path on disk.

#### Returns

* A context object representing the Path.

#### Example

    :::python
    >>> import tank
    >>> tank.system.Context.from_path("/studio.08/demo_project/sequences/AAA/ABC/Lighting/work")
    <Tank Context: {'type': 'Project', 'id': 4, 'name': 'demo_project'} 
                   {'type': 'Shot', 'id': 2, 'name': 'shot_010'} 
                   {'type': 'Step', 'id': 1, 'name': 'Client'} 
                   None {'Sequence': {'type': 'Sequence', 'id': 2, 'name': 'Sequence_1'}}>
    
## Context.create_empty()

**Class Method**. Factory method that creates an empty context.

`Context` **Context.create_empty**()

#### Returns

* An empty context

#### Example

    :::python
    >>> import tank
    >>> tank.system.Context.create_empty()
    <Tank Context: None, None, None, None, None>
    
