# Introduction to Tank Apps

Developing new apps for Tank is easy! This page should contain the basic information
you need to get you started. In addition to this documentation, we also recommend that you look
at some existing apps - sometimes the best way of learning is by looking at examples.

[[Home]]
[[developer]]

Below is a summary of what an App is:

* An app is a folder containing a set of particular files.
* An app always belongs to a particular engine and is stored in that engines apps directory.
* An app has an `app.py` file which contains the core app code.
* This `app.py` file contains a class which derives from a base `Application` class.
* Hand in hand with the app files goes `info.yml` which contains important metadata about the app.
* Tank also supports documentation for all apps - if an app has documentation it is located in a 
  `doc` folder. 
* Tank will look for a `python` folder in the app root and if this exists add it to the PYTHONPATH.
* For larger apps, we recommend putting the application logic in a module, residing in the python 
  folder, and use app.py as a bootstrap for this app. In that case, we recommend that the module
  is named the same as the app.

# Kickstarting your app development

## Using an App Starter Template

If you want to get started quickly, the easiest way to create a brand new app from scratch is to 
copy across the sample app scaffold. This is located in the **tank/install/core/app_template**. 
area. Follow the simple steps below to get started:

1. Copy the `my_app` folder across into the `apps` folder in the desired engine.
1. Decide what parameters you need for your app and edit the info.yml accordingly.
1. Set up a test environment for your app, which includes the app and all its required 
   paramater settings.

For more information about the various aspects of app development, just keep reading!

## App Examples

For a more extensive reference of the App API, see below. For a quick example, see the following 
code:

    :::python
    from tank.system import Application
    
    class MayaSetFrameRange(Application):
    
        def init_app(self):
            # add to menu
            self.engine.register_command("Sync Frame Range with Shotgun", self._set_frame_range)
    
        def _set_frame_range(self):
            # do some stuff

The example above shows a very simple app. In its init method, it registers a menu item. When the 
user clicks that item, a method is being executed.


Alternatively, a separate python module may be used rather than having the business logic
inline with the app code. In that case it would look something like this:

    :::python
    from tank.system import Application
    
    class MayaPublish(Application):
        
        def init_app(self):
    
            # import from local python module
            from sg_mayapub import Snapshot
            
            # Snapshot commands
            snapshot = Snapshot(self)
            
            self.engine.register_command("Snapshot", snapshot.snapshot)        
    
        def destroy_app(self):
            self.engine.log_debug("Destroying sg_mayapub")
    
**Note how we pass the app object to the Snapshot object that we are creating. This is important
so that you can access app and engine commands easily inside your code!**
    

# Setting up your dev environment

So how do you test an app using your production or staging installation? How do you get your 
favourite TD involved in the testing once you have something that works and can be evaluated?

It is relatively straight forward. In order to test your app in Tank, do the following.

#### Set up a dev environment

Take an existing environment configuration file for the environment which your apps executes in and copy it
and suffix it with something like **_dev**. For example, if you environment is called **shot.yml**,
we suggest you call your dev environment **shot_dev.yml**. (or another name if you feel that 
is more appropriate).

#### Make sure you source the dev environment

Now we need to make sure that Tank chooses your dev environment rather than the normal environment
when it starts up. In order to do this, we need to take a closer look at the hook that decides 
what environment to use when an engine starts up. This hook is called `pick_environment.py` and 
typically looks something like this:

    :::python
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
 
 We now want to make sure that the right group of people is rerouted to use the dev environment 
 instead. Since you are executing python code, there are many ways to do this:
 
 * Check if a special environment variable is set and in that case use dev environment.
 * Look at the currently logged in user or group and determine the environment based on that.
 * Use the `self.engine.shotgun` property to do some shotgun query to determine the environment
 
 A simple setup, where we choose environment based on user could look something like this:
 
 
    :::python
    class PickEnvironment(Hook):
        
        def execute(self, params):
            context = params["context"]
            curr_user = pwd.getpwuid(os.geteuid())[0]

            if self.engine.name == 'sg_shotgun':
                return "shotgun"
            else:
                # must have an entity
                if context.entity is None:
                    return None
                # end if

                if context.entity["type"] == "Shot":
                    if curr_user in ["john", "paul", "dave"]:
                        return "shot_dev"
                    else:
                        return "shot"
                elif context.entity["type"] == "Asset":
                    return "asset"
                # end if
            # end if

            return None
        # end def execute
    # end class PickEnvironment
 
#### Fine tuning the dev environment

The last step is to edit the configuration file **shot_dev** so that it loads up the 
code that is being developed. This is done via an **app_location_override** config statement,

A full dev environment file may look like this:

    :::yaml
    engines:
        sg_maya:
            debug_logging: 0
            template_project: "maya_shot_project"
            
            apps:
                sg_mayapub:
                    template_work: "maya_shot_work"
                    template_snapshot: "maya_shot_snapshot"
                    template_publish: "maya_shot_publish"
                    template_publish_name: "maya_shot_publish_name"
                    validation_hooks: []
                sg_set_frame_range:

If we want to use our **sg_mayapub** app to be picked up from an alternative path, 
we just add an override statement:

    
    :::yaml
    engines:
        sg_maya:
            debug_logging: 0
            template_project: "maya_shot_project"
            
            apps:
                sg_mayapub:
                    app_location_override: /path/to/dev/version/of/sg_mayapub
                    template_work: "maya_shot_work"
                    template_snapshot: "maya_shot_snapshot"
                    template_publish: "maya_shot_publish"
                    template_publish_name: "maya_shot_publish_name"
                    some_new_param_which_was_added: 123
                    validation_hooks: []
                sg_set_frame_range:
    

In the example above we tell Tank to load the app from an external locaton. Also note how 
we have added an additonal parameter *some_new_param_which_was_added*.
    
    
# Configuration & Metadata

Every app needs to have a metadata file at the root level. This file needs to be named `info.yml` 
and should be in yaml format. The metadata file contains various pieces of information about the 
app that the system needs in order to validate configuration, install and upgrade the app etc.

    :::yaml
    # General metadata
    display_name: Maya Snapshot and Publish
    author:       Shotgun Software
    description:  Publishing and snapshotting in Maya.
    version:      0.8
    maturity:     dev # dev, beta, testing, mature
    
    # expected fields in the configuration file for this app
    configuration:
        optional:
        required: 
            template_work: 
                type: template
                description: A reference to a template which locates a work file on disk. 
                required_fields: [name, version]
                optional_fields: None
            template_publish: 
                type: template
                required_fields: [name, version]
                optional_fields: None
                description: Defines where publishes should go on disk.                              
    
    # expected hooks in the configuration file for this engine
    hooks:
        sg_create_folders:
            description: Called when a folder on disk needs to be created.
            parameters: [path]
            returns:  
        
    # the Shotgun fields that this app needs in order to operate correctly
    requires_shotgun_fields:
        Project:
            - { "system_name": "tank_name", "type": "text" }
    
In the following sections, each part of the above file is explained more in detail.    

## Metadata

The general metadata is used by Tank to create documentation, menus and other metadata 
that is presented to the user. You need the following fields:

* **display_name** The name of your app. For example "Maya Breakdown". We recommend that the 
  application it executes in is included in the name. 
* **author** The author. This may be a company or an individual.
* **description** A description of what the app does. We recommend one or two paragraphs at 
  the most.
* **version** The version of the app. Tank will recognize the first three sections in the 
  version number, e.g. `a.b.c`.
* **maturity** The code maturity rating -- see below.

#### Code Maturity

Each item also has a **Code Maturity Rating** which indicates what sort of maturity 
is to be expected from an item. The following ratings are typically used:

* **Dev** -- This item is currently being developed. It has not been heavily tested and its 
  interfaces, behaviour and API may change at any point.
* **Beta** -- This item has been developed and the author is now looking for feedback from
  studios and other stakeholders to ensure that the item is behaving in a satisfactory way. 
  Using the beta rating is a way to be able to share code at an early stage with various
  interestees in order go gather information and in order to aid collaboration. Expect minor
  changes to behaviour and API. Also expect bugs in the code at this stage.
* **Testing** -- This item is considered ready for use, however is still being tested in 
  a production environment. At this point, the API and behaviour should be stable, however
  the item has still not been thoroughly battle tested.
* **Mature** -- This item has been tested in production and is considered stable and ready 
  to be used by in a real life scenario.


## Required and Optional Configuration Parameters

These are parameters that are required in order for the app to execute. At startup, Tank will
look for these parameters and if they haven't been defined, the app or engine will not load.
The parameters are defined inside the *environment configuration* file for an environment in 
which the app or engine should be present. Each parameter is defined with the following syntax:

    :::yaml
    template_work: 
        type: template
        description: A reference to a template which locates a work file on disk. 
        required_fields: [name, version]
        optional_fields: 

The above defines a configuration entry named `template_work`. Inside the app environment, it will
be available as `self.config["template_work"]`. 

You can use standard python types like `str`, `float` and `int`. In addition to this, you can also
use `template` which represents a pointer to a template definition in the master template file.
This means that tank needs a reference
to a template defined in the main template configuration file for the project. For example,
if you are setting up maya publishing for your shot workflow, you may start by defining your shot 
publish location in the main template configuration file:

    :::yaml
    maya_shot_publish: sequences/%(Sequence)s/%(Shot)s/%(Step)s/publish/%(name)s.v%(version)03d.ma

Note the special fields `%(Shot)` etc. used in the syntax above. These fields are provided by 
the system and depending on the situation, different fields may be included:

* The current **context** in Tank informs tank about where the current work is taking place, and
  this includes things like entity and task information. In the case of our shot configuration,
  the context contains fields such as `Sequence`, `Shot` and `Step`, so we can use then when we
  describe where we want our shot publishes to go.
* The app may also define additional fields that either can or must be used when defining the 
  template location. This is highlighted in the summary below, for example it may say that 
  *The template that is being referenced need to contain the following fields: `name, version`.*
  This means that you must include those two fields into your template path. It may also indicate
  optional fields that can be used if they are available, but are not required.
  
Finally, once the `maya_shot_publish` has been defined in the man template configuration, 
all you need to do is to refer to it from the app's configuration file. 
Paths are never defined directly in the configuration files for apps or engines, 
but instead you always reference them from the main template configuration. 


## Hooks

Hooks are small chunks of code that can be overridden. For example, it may be useful for an app
to have a hook for creating directories on disk -- this way, a studio can implement the specific, 
desired behaviour with regard to for example permissions management easily.

Hooks are located in the hooks folder inside of the configuration area for an engine. 
They are python files and they look like this:

    :::python
    from tank.system import Hook
    
    class MyHook(Hook):
        
        def execute(self, params):
            my_setting = params["some_setting"]
            # do stuff
            return some_value

When we refer to a hook named `my_hook`, it means that there needs to be a python file named
`my_hook.py` located in the `hooks` folder in the configuration area. This is what Tank 
will be looking for. (The name of the class in the code above is not relevant). The file name for a 
hook file can be overridden by adding a key value pair of hook name and file name to the hooks section of
an app or engine in environment configuration file. This allow for apps and engines have custom 
implementations of hooks for different environments. Example environment configuration file with a hook file
override:

    :::yaml
    engines:
        sg_maya:
            debug_logging: 0
            template_project: "maya_shot_project"
            
            apps:
                sg_mayapub:
                    template_work: "maya_shot_work"
                    template_snapshot: "maya_shot_snapshot"
                    template_publish: "maya_shot_publish"
                    template_publish_name: "maya_shot_publish_name"
                    validation_hooks: []
                    hooks: 
                        sg_create_folders: sg_mayapub_create_folders
                sg_set_frame_range:

Parameters are passed in via the params dictionary and different hooks will have different params.

When writing your hook code, you have access to the following properties and methods:

* **engine** - contains a handle so you can access the current engine. This is handy if you need
  to report progress or access shotgun or tank API handles. 


In the metadata file you need to specify all the hooks that your app will call. In addition to 
the name and a description, you also need to specify which parameters that are passed as part
of the params dictionary. For example

    :::yaml
    sg_create_folders:
        description: Called when a folder on disk needs to be created.
        parameters: [path]
        returns:  

The returns parameter is a string and is used for documentation purposes.


# Documenting your app

We encourage that you provide high quality documentation with any app! Tank provides some 
systems that makes the documentation process easy and the final documentation seamless 
and well integrated. When you develop an 
engine or app, documentation is a natural part of the final product. In Tank, documentation is split
into two separate areas:

* **User Documentation** is documentation aimed at the end user. Depending on the type of App, the end
  user may be an artist, a producer or someone else.
* **Developer Documentation** is more technical documentation aimed at Pipeline TDs, System 
  Administrators or Developers.
  
For the Tank documentation, we use **[Markdown](http://en.wikipedia.org/wiki/Markdown)** as the 
documentation format. This is simple yet powerful and well-known. In case you don't know how to 
write mark down docs, it it quick to learn!

### Generating Documentation

When Tank is upgraded and new software is installed, all the documentation is generated.
This means that the documentation installed in your Studio reflects the current set of Apps
installed. 

### Special Files

Tank will look for a file called `doc/developer.md` and assume this is the developer docs and another
file called `doc/user.md` and use that for the user documentation. There is nothing stopping you from
using more files than that! All items in the doc folder will be (recursively) copied across to the 
final doc location and any .md file will be converted to html as part of this process.

### Special fields

Tank can automatically generate fields for your convenience when you write developer documentation.
At doc generation, Tank will look for certain patterns and substitute then with dynamic data.

The following fields are recognized:

* **&#123;&#123;title}}** will be substituted with the display name of the app.
* **&#123;&#123;metadata_summary}}** will be substituted with a summary for the metadata, including app/engine
  author, version, maturity rating etc.
* **&#123;&#123;config_summary}}** will be substituted with an overview of all config options and hooks 
  associated with this app/engine. 

Typically, the *developer* documentation for an app would start like this 

<p style='font-family: courier;border: 1px gray solid; padding: 10px; background-color:#AEDDF5'>
# &#123;&#123;title}}<br/>
&#123;&#123;metadata_summary}}<br/>
<br/>
### Configuration<br/>
&#123;&#123;config_summary}}<br/>
<br/>
### Introduction<br/>
User written docs start here...<br/>
</p>

# Development cycle

While developing your app, we recommend that you use a test environment, such as a Shotgun
staging server. While this is not strictly necessary, it will prevent you from filling your
production server with test publishes for example.

Another alternative is to have a test project on your production server and develop from there -
in that case you need to copy or symlink your app code into the tank production install location
and then add it to the environment for the test project.

For testing, it is fine to just manually copy the app into the target location. However, when 
installing it properly, you should use a deploy script. 

# Install and distribution

Once your app is ready to be distributed you should bundle it into an install bundle. This will 
contain an installer that will manage upgrades and installs for you. Each install bundle
contains at least a single app, but can be a combination of different code upgrades.

<center>
![Bundle](images/install_bundle.png) 
</center>

Contact us if you need to bundle your app in an installer!


Sometimes it is useful to do stuff in conjunction with the install. For example, your app may 
use a special shotgun field and you need to ensure that this exists prior to anyone using the app.
In this case, you can add special install hooks that help manage this in a nice structured way.
Just create a file named **project_admin.py** next to the app.py file and add a 
ProjectAdministrator class to this file:

    :::python
    from tank.system import ProjectAdministrator
    
    class CreateFoldersAdmin(ProjectAdministrator):
        
        def add_to_project(self):
            # gets executed when this app is added to a project

Tank will then take care of running your event code at the right point in the deploy cycle.

When writing your event code, you have access to the following properties and methods:

* **shotgun** - contains a shotgun API handle connected to the appropriate server. 
* **config** - dictionary containing the environment configuration.
* **shotgun_project** - shotgun dictionary containing the shotgun project that the project
  is associated with. (e.g. `{'type':'Project', 'id':123}`)
* log_exception/error/warning/debug() - methods for reporting things back to the installer
        
Note: Right now Tank only supports the **add_to_project** event. 
Later on, we will add additional events.

# Testing Your App
## Test Directory
Your app should contain a tests directory, which will hold your test modules. If you started
from the App Starter Template, you will already have this directory with a test module inside. 

## Writing Tests
Tests cases for your app should inherit from it's engines's test base class. This class 
will provide an instantiated engine from which an instantiated copy of your app can be
accessed.

    :::python
    from test_my_engine import *
    
    class TestMyApp(MyEngineTestBase):
        def setUp(self):
            super(TestMyApp, self).setUp()
            self.app_name = "my_app"
            # Get instantiated app from engine
            self.app = self.engine.apps.get(self.app_name)

        def test_something(self):
            expected = "something"
            self.assertEquals(expected, self.app.some_attribute)


The engine base class inherits from the tank test base class which offers 
methods for creating fixture data and mocking of a shotgun connection.
The base class for the engine and app tests offers an extended version of the unittest2 
TestCase class, so all TestCase methods and attributes are available. It is important
if defining your own setUp method to call the parents setUp method, otherwise the 
fixture and engine set up will not occur:

    :::python
    super(TestMyApp, self).setUp()

If you choose to use the supplied example test module, just rename it to reflect your app's
name, rename references to 'my_app' in the code to your apps name and rename the reference to
the engine's test base class to reflect the engine containing your app. A simple test testing
the type of the app is included as an example.


##  Running Your Tests
The tests directory of the engine for your app will contain a run_engine_tests.py module. To run all
tests for the engine and it's apps, first insure that tank is in python path and then invoke
the run_engine_tests.py module using the python interpretor specified in your engine's info file.

    :::bash
    python tests/run_engine_tests.py

To run just the tests for your app, specify the app name as an argument to the test runner.

    :::sh
    python tests/run_engine_tests.py my_app

# The Tank Engine Object

From inside your app instance, you can access the engine via the `self.engine` property. The 
Engine contains many useful methods that you can use to access various aspects of the system:

* Logging of warnings, errors and debug
* Access to menus and shelves
* Tank and Shotgun API handles
* The current Context
* ...and lots of other functionality!

Below is a API reference for the engine class.

### name property
The name of the engine. This is the same as the name of the folder in which the engine resides.

    :::python
    >>> self.engine.name
    'sg_nuke'


### context property
The current context of the engine. The current context describes what the current Shot or Asset 
(or other Entities) may be - it may also be empty if the engine is associated with a non-tank
environment. For information about the context, see the 
[Context API docs](launch_engine.html#context_api).

    :::python
    >>> self.engine.context
    <Tank Context: /studio.08/demo_project {'type': 'Project', 'name': 'Demo Project', 'id': 4} 
                                           {'type': 'Shot', 'name': 'shot_010', 'id': 2} 
                                           {'type': 'Step', 'name': 'Anm', 'id': 5}
                                           {'type': 'Task', 'id': 8, 'name': 'Animation'} 
                                           {'Sequence': {'type': 'Sequence', 'id': 2, 'name': 'Sequence_1'}}>
    
### apps property
Dictionary of all apps currently active in this engine. Dictionary is keyed by app name.

    :::python
    >>> self.engine.apps
    {'sg_breakdown': <Tank App 0x127b8d710: sg_breakdown, env: maya_shot>,
     'sg_mayapub': <Tank App 0x127b89e90: sg_mayapub, env: maya_shot>,
     'sg_set_frame_range': <Tank App 0x127b8fcd0: sg_set_frame_range, env: maya_shot>}


### metadata property
A dictionary holding all the metadata for this engine. The metadata comes mostly from the `info.yml`
file.

    :::python
    >>> self.engine.metadata
    {'author': 'Shotgun Software',
     'configuration': {'optional': {'debug_logging': {'description': 'Controls whether debug messages should be emitted to the logger',
                                                      'type': 'int'}},
                       'required': {'template_project': {'description': 'Template to use to determine where to set the maya project location',
                                                         'required_fields': None,
                                                         'optional_fields': None,
                                                         'type': 'template'}}},
     'description': 'Enables the integration of Tank Apps inside of Maya.',
     'display_name': 'Maya Engine',
     'hooks': {'pick_environment': {'description': 'Given a context dictionary, choose which environment to use.',
                                    'parameters': ['context'],
                                    'returns': 'The name of an environment to use. If no environment could be associated with the passed context parameter (for example because it may be missing a Project or an Entity), return None.'}},
     'maturity': 'beta',
     'requires_shotgun_fields': None,
     'version': 0.8}


### config property
A dictionary containing the engine-specific parts of the currently loaded environment.

    :::python
    >>> self.engine.config
    {'debug_logging': 1,
     'environment': 'maya_shot',
     'template_project': 'maya_shot_project'}


### shotgun property
A shotgun API handle.

    :::python
    >>> self.engine.shotgun
    <shotgun_api3.shotgun.Shotgun object at 0x1240db050>
    
### tank property
A tank API handle.

    :::python
    >>> self.engine.tank
    <tank.api.Tank object at 0x12783b410>


### documentation property
Provides links and metadata related to documentation. The return data may for example look
like this:

    :::python
    >>> self.engine.documentation
    {
     'engine': {'apps': {'sg_breakdown':       {
                                                'display_name': 'Maya Scene Breakdown',
                                                'user': '/studio.08/tank/doc/engines/sg_maya/apps/sg_breakdown/user.html'},
                         'sg_mayapub':         {
                                                'display_name': 'Maya Snapshot and Publish',
                                                'user': '/studio.08/tank/doc/engines/sg_maya/apps/sg_mayapub/user.html'},
                         'sg_set_frame_range': {
                                                'display_name': 'Maya Sync Scene Frame Range',
                                                'user': '/studio.08/tank/doc/engines/sg_maya/apps/sg_set_frame_range/user.html'}},
                'developer':    '/studio.08/tank/doc/engines/sg_maya/developer.html',
                'display_name': 'Maya Engine',
                'user':         '/studio.08/tank/doc/engines/sg_maya/user.html'},
     
     'core': '/studio.08/tank/doc/core/developer.html',
     
     'index': '/studio.08/tank/doc/index.html'}


## log_debug/info/warning/error/exception()

Logging to the native applications console or reporting mechanism.


* `None` **log_debug**( `str` **message**)
* `None` **log_info**( `str` **message**)
* `None` **log_warning**( `str` **message**)
* `None` **log_error**( `str` **message**)
* `None` **log_exception**( `str` **message**)

The log_exception will output a standard error message (`using log_error()`) containing an error
message and a standard python callstack.

#### Parameters 

*   `str` **message** -- Message to emit

#### Returns

* No return value.


## destroy()

Destroys all apps, then destroys the engine. `tank.platform.current_engine()` will return `None` once this 
call has been executed.

* `None` **destroy**()

#### Returns

* No return value.



## register_command()

Registers a menu command with the engine. Depending on the engine implementation, this command
will be added to a menu, shelf, toolbar or similar.

* `None` **register_command**( `str` **name**, `function` **callback**, `dict` **properties**)

#### Parameters 

*   `str` **name** -- The name of the command
*   `function` **callback** -- The method to execute when the user clicks the command item
*   `dict` **properties** -- engine specific properties to pass. 

#### Returns

* No return value.





## execute_hook()

Execute a hook, a code snippet that can be customized by the user. 

* `obj` **execute_hook**( `str` **hook_name**, `dict` **options**)

Note that each hook that an application calls needs to be registered in the info.yml metadata
file. Otherwise Tank cannot validate that the configuration is correct and this may result in 
your code crashing half-way, if for example a required hook is not found. If you register 
your hooks in the `info.yml`, Tank will automatically check for you at startup and 
disable any app which has an incomplete configuration.

#### Parameters 

*   `str` **hook_name** -- The name of the hook file to execute
*   `dict` **options** -- parameters to pass to the hook

#### Returns

*   Depends on the hook.




## add_to_queue/execute_queue()

Easy access to a synchronous command queue in an application. This is useful if you for example
want to batch up a series of commands (e.g. load 12 references) and provide feedback to the user
while this is happening. The engine provides three commands for this:


* `None` **add_to_queue**( `str` **name**, `function` **method**, `dict` **args**)
* `None` **execute_queue**()

For example, imagine that we have a slow processing function which we tend to execute in 
batches. If we want to use the queue framework, you need to make sure that there is a 
*progress_callback* parameter as part of the function's parameters

    :::python
    def slow_processor(filename, progress_callback):
        f = open(filename)
        while not done:
            do_some_processing(f)
            progress_callback(percent_complete)

Now in order to batch up a series of these calls and leave the reporting to Tank, you 
can pass execution via the add_to_queue call:

    :::python
    # queue up
    self.engine.add_to_queue("Parse Foo", slow_processor, {"filename": path_to_foo})
    self.engine.add_to_queue("Parse Bar", slow_processor, {"filename": path_to_bar})
    self.engine.add_to_queue("Parse Baz", slow_processor, {"filename": path_to_baz})
    # execute!
    app.engine.execute_queue()

The **execute_queue** call will execute the entire queue until complete. Progress
will be reported back to the user automatically.


# The Tank Application Class

All apps derive from the **Application** class and this class contains a number of useful
methods that make it easier to do app development.

## Quick summary of useful app commands

* Perhaps the most important item is the **engine property**, `self.engine` which lets you 
  access the engine from inside your app code.
* You can access the **Tank API** instance from your app via the `self.engine.tank` property.
* You can access a **Shotgun API** instance from your app via the `self.engine.shotgun` property.
* You can **log messages** via the `self.engine.log_info/warning/debug/error()` method.
* You can **get an app config setting** from the `self.config` dictionary.
* You can **get a config template** using the `self.get_template()` method.


## All Application properties and methods

Below is a complete reference of all the application methods and properties.

### name property
The name of the app. This is the same as the name of the folder in which the app resides.

    :::python
    >>> app_obj.name
    'sg_nukepub'

### engine property
The engine that this app is connected to.

    :::python
    >>> app_obj.engine
    <Tank Engine 0x127829610: sg_maya, env: maya_shot>

### metadata property
A dictionary holding all the metadata for this app. The metadata comes mostly from the `info.yml`
file.

    :::python
    >>> app_obj.metadata
    {'author': 'Shotgun Software',
     'configuration': {'optional': {'validation_hooks': {'description': 'A list of hooks to run prior to publish. The parameters passed to these hooks are the publish comment and the Shotgun Task selected in the publish UI. By raising an exception you indicate a validation failure. The exception message will be passed back to the user.',
                                                         'type': 'list'}},
                       'required': {'template_publish': {'description': 'Defines where publishes should go on disk.',
                                                         'required_fields': ['name',
                                                                    'version'],
                                                         'optional_fields': [],
                                                         'type': 'template'},
                                    'template_publish_name': {'description': 'This template defines the name that will be given to the TankPublishedFile entity which is created in Shotgun for a publish. No fields are required, however the fields name and version are available and are typically used.',
                                                              'required_fields': [],
                                                              'optional_fields': []
                                                              'type': 'template'},
                                    'template_snapshot': {'description': 'A reference to a template which defines the location where snapshot backups will end up on disk.',
                                                          'required_fields': ['name',
                                                                     'version',
                                                                     'timestamp'],
                                                          'optional_fields': [],
                                                          'type': 'template'},
                                    'template_work': {'description': 'A reference to a template which locates a work file on disk.',
                                                      'required_fields': ['name',
                                                                 'version'],
                                                      'optional_fields': []
                                                      'type': 'template'}}},
     'description': 'Publishing and snapshotting in Maya.',
     'display_name': 'Maya Snapshot and Publish',
     'hooks': [],
     'maturity': 'dev',
     'requires_shotgun_fields': None,
     'version': 0.8}


### config property
A dictionary containing the app-specific parts of the currently loaded environment.

    :::python
    >>> app_obj.config
    {'template_publish': 'shot_maya_publish',
     'template_publish_name': 'shot_maya_publish_name',
     'template_snapshot': 'shot_maya_snapshot',
     'template_work': 'shot_work_maya',
     'validation_hooks': ['validate_comment', 'validate_year']}    

### disk_location property
The folder on disk that this app is located in

    :::python
    >>> app_obj.disk_location
    '/studio/tank/install/engines/sg_nuke/apps/sg_nukepub'

## init_app()

This method is called by the engine as part of the init process. This is a good place 
to add commands to the engine menu, instantiate any objects, etc. 

## destroy_app()

This method is called by the engine when the environment is torn down. Anything initialized
in init_app() should typically be torn down here. Expect this method to be called in the middle 
of a session - for example if a new file is loaded into the application, the context may change,
and this in turn may trigger a recreation of the entire environment, meaning that apps get
torn down and (possibly) recreated.

## get_template()

* `Template` **get_template**( `str` **config_name**)

Convenience method which returns a template object matching a particular name in the config.
Retrieves a config parameter and then looks for the config value in the templates repository
and returns the matching template object.

This method is very handy when you need to get a configuration setting which is of type template.

For example, you may have put the following in the **info.yml** file for your app:

    :::yaml
    configuration:
        required: 
            publish_file:
                type: template
                description: A published file.
                required_fields: [name, version]
     
The above configuration means that an environment which includes this app needs to include
a configuration parameter called **publish_file**.

Now, in the environment, a name of a template must be defined for the **publish_file** parameter:

    :::yaml
    apps:
        my_app:
            publish_file: maya_shot_pub

Lastly, we define the details of the template in the **templates.yml** file:

    :::yaml
    maya_shot_pub: sequences/%(Sequence)s/%(Shot)s/%(Step)s/pub/%(name)s.v%(version)03d.ma    
        
Now, when writing the app code, we typically don't care which environment or configuration 
a template comes from, we just want to access the template object. This is where the 
**get_template()** call comes in handy. We can write the following code:

    :::python
    >>> self.get_template("publish_file")
    <Tank Template maya_shot_pub: sequences/%(Sequence)s/%(Shot)s/%(Step)s/pub/%(name)s.v%(version)03d.ma>

Effectively, this is the same as executing

    :::python
    >>> cfg = self.config["publish_file"]
    >>> self.engine.tank.templates[cfg]
    <Tank Template maya_shot_pub: sequences/%(Sequence)s/%(Shot)s/%(Step)s/pub/%(name)s.v%(version)03d.ma>

    


# Utility methods and helpers

In addition to the Core APIs and the App scaffolds, Tank also contains a number of utility 
methods. These methods are typically not very complex, essentially helpers to make it easier
to do things. Tank developers can focus on the business logic and reduce the amount of boiler 
plate required in an App.


## tank.util.append_path_to_env_var()

Convenience method for manipulating environment variables. It is often the case that a path needs
to be appended to an environment variable which holds a list of paths. Examples include the 
`PYTHONPATH`, `MAYA_SCRIPT_PATH`, `NUKE_PATH` etc. Using this utility method will provide you
with a multi platform version that appends a new path at the end of the existing path list.

* **tank.util.append_path_to_env_var**( `str` **env_var_name**, `str` **path**)

#### Parameters 

*   `str` **env_var_name** -- Name of environment variable to append to.
*   `str` **path** -- Path to append

#### Returns

*   Does not return a value.

#### Example

    :::python
    # make sure my gizmos folder inside the app gets added to the nuke path
    gizmos_path = os.path.join(self.disk_location, "gizmos")
    tank.util.append_path_to_env_var("NUKE_PATH", gizmos_path)


## tank.util.register_publish()

Creates a new **TankPublishedFile** entity in Shotgun.

* `dict` **tank.util.register_publish**( `SG_API` **sg**, `Context` **context**, `str` **path**, 
  `int` **version_number**, *optional_params*)

This will create a Shotgun entity that represents a file in the file system. This is typically
something that takes place as part of a publishing or sharing process when you want content on 
disk to be available inside of Shotgun.

This method will associate the created entity with shots, assets, tasks -- whatever is appropriate
-- based on the context object that is passed in.  

#### Parameters 

*   `SG_API` **sg** -- A shotgun API handle. If you are writing app code, you can retrieve this
    handle from the **self.engine.shotgun** property.
*   `Context` **context** -- The context to associate with the publish. If you are writing app code,
    this would typically be **self.engine.context**.
*   `str` **path** -- The path to the file or image sequence you wish you publish. In the case of an 
    image sequence, use the "pseudo" path including the sequence marker (e.g. %04d, ####, etc).
*   `int` **version_number** -- The version number associated with the path.

#### Optional Parameters

The following parameters are optional:

*   `dict` **task** -- A shotgun Task dictionary (e.g. `{"type": "Task", "id": 123}`). If this
    parameter is not specified, the method will attempt to retrieve the task from the context.
*   `str` **comment** -- A string containing a comment or description of the publish.
*   `str` **thumbnail_path** -- A path to an image on disk which should be used as a thumbnail 
    for this publish. This image will be uploaded to shotgun and should be a **png** or **jpeg**
    file.
*   `dict` **tank_type** -- A shotgun TaskType dictionary (e.g. `{"type": "TankType", "id": 123}`). If this 
    parameter is not specified, then no TankType will be set for the publish.
*   `list` **dependency_paths** -- A list of paths that the publish file is dependent on. Each path will be matched
    against any current TankPublishedFiles if there is a match, then a TankDependency will be created connecting 
    the publish file and the matched TankPublishedFile. If no matching TankPublishedFile is found for a path it is skipped.

#### Returns

*   A shotgun dictionary representing the created object. 

#### Example

    :::python
    # get shotgun API handle and context from engine
    sg = self.engine.shotgun
    ctx = self.engine.context
    version = 123
    path = "/path/to/file.txt"
    tank.util.register_publish( sg, ctx, path, version)
    





