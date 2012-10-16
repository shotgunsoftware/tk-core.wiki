This document describes how to develop your own apps using the Tank Platform.
The first section describes how to get up and running initially with a Hello World-style
app and how extend such an app into doing something useful.


# Kickstarting Development

This section describes how to get started with App Development. In a nutshell, all you need to 
do is to create a class that derives from an application class. The following sections describes
how to do that and how to implement basic app functionality.



## Get Tank up and running

First step before you can start doing development is to setup your development environment.
This is relatively simple in Tank, just do the following:

First of all, [install Tank](Tank-Setup-and-Configuration) and set up a project.

Now make sure that you can start an engine, such as nuke or maya. This may be done either via
Shotgun, or by launching the engine directly via the `tank.platform.start_engine()` command.

## Hello, World!

Now we can go ahead and add the beginnings of an App. 

Decide a name for your app. We recommend that you name it **tk-enginename-appname**, but it is 
completely up to you.

Create a folder with that name on disk (e.g. `/path/to/tk-nuke-myapp`)

Add an `app.py` file containing the following scaffold:

```python

from tank.platform import Application

class MyApp(Application):
    
    def init_app(self):
        self.log_warning("Hello, World!") 

    def destroy_app(self):
        self.log_warning("Goodbye, World!")
```

Add an `info.yml` file to describe which configuration parameters this app expects.
This file should have the following structures:
  
```yaml
# expected fields in the configuration file for this app
configuration:

# the Shotgun fields that this app needs in order to operate correctly
requires_shotgun_fields:
```

All done! You now have a Hello World Tank app! Not very exciting, but a first step. Now we need
to hook it up with an environment file so that it gets loaded whenever the engine is started.
For example, if your app is named **tk-nuke-myapp** and we want to add it to our shot environment,
add the following to your **shot.yml** environment file:

```yaml
engines:                    
    tk-nuke:
        apps:
            tk-nuke-myapp:
                location: {"type": "dev", "path": "/path/to/tk-nuke-myapp"}
```

Some scaffold structure has been added above to indicate the location of the configuration 
entries. Now start your engine (tk-nuke) and you should see the app starting and stopping.


## Add Configuration 

Great, so we now got an app that is loaded by the Tank engine and that prints out Hello World.
Now, how can we make it do something useful?

The first step is usually to add some configuration parameters. We do this by adding entries to
the `info.yml` file. Each of these entries needs to be mirrored by a corresponding entry in
your environment file where the app is installed, otherwise the App initialization will fail.

For example, if you want to add the parameters width and height to your app, add the following
to your **info.yml**:

```yaml

# expected fields in the configuration file for this app
configuration:

    width:
        type: int
        description: The output resolution width

    height:
        type: int
        description: The output resolution height

```

The description part is important and will be automatically extracted into the documentation
build, and also used in various UIs.

Now, in the `shot.yml` environment file, add some corresponding settings


```yaml
engines:                    
    tk-nuke:
        apps:
            tk-nuke-myapp:
                location: {"type": "dev", "path": "/path/to/tk-nuke-myapp"}
                width: 1080
                height: 740
```

Finally, in order to use these values in your code, use the `get_setting()` method:

```python

from tank.platform import Application

class MyApp(Application):
    
    def init_app(self):
        w = self.get_setting("width")
        h = self.get_setting("height")
        self.log_warning("Width: %d, Height: %d" % (w, h)) 

    def destroy_app(self):
        self.log_warning("Goodbye, World!")
```

A number of formats are supported and Tank supports both simple and more complex data types.
For more information about what configuration options are available, see   
[File Formats](Tank-File-Formats) for an overview. The most powerful type is probably
the `template`, which lets you work with generic paths. You can also configure
which type of template an app requires and which fields should be included.

## Add menu

Once you have your configuration nailed down, it is time to add some items to the menu.
Each application has a different concept here - some applications have toolbars and panes,
others have right click menus. So each engine implements things slightly differently.

For documentation on how the engine you work with functions, please see its documentation.

For example, menu code may look like this:

```python
class MyApp(Application):
    
    def init_app(self):
        self.engine.register_command("Hello, world!", self._hello)
        
    def _hello(self):
        w = self.get_setting("width")
        h = self.get_setting("height")
        self.log_warning("Width: %d, Height: %d" % (w, h)) 

```

This will register a menu item called **Hello, World** and print the greeting once it is clicked.


## Add Submodules

For more complex apps, we need a lot more code. Typically, `app.py` merely functions as a boot
strapper which registers commands, sets up paths etc. The actual payload normally resides inside a 
`python` folder:

```
tk-nuke-myapp
    |
    |- app.py
    |- info.yml
    |
    |- python
          |- __init__.py   <-- 'from . import tk_nuke_myapp'
          \- tk_nuke_myapp
                     |- __init__.py
                     \- hello_world.py
```

If you create a `python` folder, this can easily be accessed from inside the app.
The convention is to call the module inside the `python` folder the same name as the
app itself, with dashes replaced with underscores, but it is entirely up to you.
Note that the `python` folder also needs to contain a `__init__.py` file and this needs to contain
a relative import statement referring to the module that is to be imported.

Once you have set up the above structure, with the `python` folder, your module (or modules) inside
and an `__init__.py` file which does a local import (`from . import module_name`), you can 
import it into your app using Tank's special `app_object.import_module()` method.

You can now put your app's business logic inside of the `tk_nuke_myapp` module rather than in `app.py`: 

```python
class MyApp(Application):
    
    def init_app(self):
        tk_nuke_myapp = self.import_module("tk_nuke_myapp")
        self.engine.register_command("Hello, world!", tk_nuke_myapp.hello_world.greeting)        
```

A more realistic example would look like this:


```python

# hello_world.py
class Greeter(object):
    
    def __init__(self, app):
        self._app = app
    
    def hello(self):
        w = self._app.get_setting("width")
        h = self._app.get_setting("height")
        self._app.log_warning("Width: %d, Height: %d" % (w, h)) 


# app.py
class MyApp(Application):
    
    def init_app(self):
        tk_nuke_myapp = self.import_module("tk_nuke_myapp")
        # instantiate object
        self._greeter = tk_nuke_myapp.hello_world.Greeter(self)
        # add to menu
        self.engine.register_command("Hello, world!", self._greeter.hello)        

```

Note that this engine setup also often makes it easy to port existing code across to Tank.

## Beyond the basics - Shotgun

* The app object has a shotgun handle API handle which lets you issue queries to Shotgun.
* The tank.util API has a number of convenience methods to make it easy to read and write
  to Shotgun.
* The context object (`applicaton_obj.context`) contains a description of what the current
  shotgun association is. Via the context object you can request items such as the project,
  the current entity, task or step.

## Beyond the basics - Hooks

Hooks are special configuration parameter that can be handy. Rather than representing a value
such an int or a string, they represent a small piece of code that gets executed. Configuring your
app to use hooks can be quite powerful and you can run things such as pre-publish validation,
post-event scripts, customizable I/O operations. All via hooks. 

## Beyond Development

Once you get to the point where you want to start formally track development, Tank natively
supports a number of source control setups. Tank can check for updates automatically and 
gracefully upgrade your projects when you want to release a new version of the code.

This is basically all handled by the **location** key in the config. Currently, we have 
it set to **dev** which means that tank will read the app code from a folder on disk. 

Once you are ready to use the app in production, the workflow is typically to tag up a version
in source control and point Tank to this specific version. For more information about 
how this works, see the [File Format Section](Tank-File-Formats).

# Multi Engine Apps

It is sometimes useful to create an app that runs in multiple engines. For example, there may be extensive shared functionality and only a tiny bit of host app-specific code. In order to avoid code duplication, it may in that case be better to write an App that can run in more than one engine.

Doing this is straight forward. We recommend that these Apps are prefixed with tk-multi, so for example
tk-multi-setframerange. In the `info.yml` manifest file, just add a new section:

```yaml
supported_engines: [tk-nuke, tk-maya]
```

This will validate that the app is executed in a supported engine at runtime.

Finally, in the app code you can use the engine name to branch the code:

```python
if self.engine.name == "tk-maya":
    # import maya libs
    # do maya stuff
elif self.engine.name == "tk-nuke":
    # do more stuff...
```



