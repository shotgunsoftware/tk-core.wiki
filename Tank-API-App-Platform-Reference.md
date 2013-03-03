
# The Apps and Engines API

Welcome to the Apps and Engines documentation! This part of the API documentation covers
all the classes and methods used when dealing with Engines, Apps and Frameworks.

If you are interested in developing your own apps, engines or frameworks, the base classes
needed to be derived from are outlined below. The documentation also covers how to 
initialize and shut down the Tank engine platform.

## Launching and accessing the platform

The methods in this sections are used when you want to start up a Tank engine.
This typically happens first thing once a host application (e.g. Maya or Nuke) has been launched.

A running engine typically needs to be terminated before a new engine can be started. 
The method for terminating an engine can be found on the engine class itself.


### start_engine()
Creates an engine and makes it the current engine.

`Engine` *tank*.*platform*.**start_engine**( `str` **engine_name**, `Tank` **tk**, `Context` **context** )

* `str` **engine_name** -- Name of engine to start.
* `Tank` **tk** -- Tank instance.
* `Context` **context** -- Context object.
* **Returns:** The newly created engine object.

**Example**
```python
>>> import tank
>>> tk = tank.tank_from_path("/studio/project_root")    
>>> ctx = tk.context_empty()
>>> engine = tank.platform.start_engine('tk-shotgun', tk, ctx)
>>> engine
<Tank Engine 0x10451b690: tk-shotgun, env: shotgun>
```

### current_engine()
Returns the currently active engine.

`Engine` *tank*.*platform*.**current_engine**()

* **Returns:** The current engine object.

**Example**
```python
>>> import tank
>>> tk = tank.tank_from_path("/studio/project_root")    
>>> ctx = tk.context_empty()
>>> tank.platform.start_engine('tk-shotgun', tk, ctx)
>>> engine = tank.platform.current_engine()
>>> engine
<Tank Engine 0x10451b690: tk-shotgun, env: shotgun>
```

### get_engine_path()
Similar to start_engine, but instead of starting an engine, this method
returns the path to a suitable engine. This helper method is sometimes useful when initializing
Tank engines for applications that do not have a built in python interpreter.

`str` *tank*.*platform*.**get_engine_path**( `str` **engine_name**, `Tank` **tk**, `Context` **context** )

* `str` **engine_name** -- Name of engine to get the path to.
* `Tank` **tk** -- Tank instance.
* `Context` **context** -- Context object.
* **Returns:** A path string

**Example**
```python
>>> import tank
>>> tk = tank.tank_from_path("/studio/project_root")    
>>> ctx = tk.context_empty()
>>> tank.platform.get_engine_path('tk-shotgun', tk, ctx)
/studio/tank/install/engines/app_store/tk-engine/v0.1.0
```



<a name="app"></a>
## Application Base Class

Base class for an app in Tank. An App needs to derive from the App base class outlined below.

**Example**

```python
>>> import tank
>>> tk = tank.tank_from_path("/studio/project_root")    
>>> ctx = tk.context_empty()
>>> engine = tank.platform.start_engine('tk-shotgun', tk, ctx)
>>> app = engine.apps['tk-shotgun-folders']
>>> app
<Tank App 0x10451e190: tk-shotgun-folders, engine: <Tank Engine 0x10451b690: tk-shotgun, env: shotgun>>
```

### name property
The short name of the app (e.g. tk-maya-publish)

### display_name property
The displayname of the app (e.g. Maya Publish)

### description property
A short description of the app

### version property
The version of the app (e.g. v0.2.3)

### documentation_url property
Return the relevant documentation url for this app.

### support_url property
Return the relevant support url for this app.

### icon_256 property
Returns a path to the icon associated with this app. The icon is a 256px square png.

### disk_location property
The folder on disk where this app is located.

### cache_location property
A folder on disk where the app can store temporary data. The cache location is unique
to this app and will not be shared with other apps or engines and it is guaranteed to exist
on disk.

### frameworks property
The frameworks currently installed for this item. 

### engine property
The engine to which this app is connected.

### tank property
A shortcut to retrieve the Tank API instance from the current engine

### shotgun property
A shortcut to retrieve the Shotgun API instance from the current engine

### context property
A shortcut to retrieve the context from the current engine


### init_app()
Implemented by deriving classes in order to initialize the app Called by the engine as it loads the app.

### destroy_app()
Implemented by deriving classes in order to tear down the app Called by the engine as it is being 
destroyed.

### import_module()
Imports and returns a module inside the `python` subfolder in a way which is reload-friendly.

module_object *Application*.**import_module**( `str` **module_name** )

**Parameters and Return Value**
* `str` **module_name** -- The name of the module to return. The module name
  corresponds to the name of a folder in the python sub-folder.
* **Returns:** A python module object

Each Tank App or Engine can have a `python` folder which contains additional code.
In order to ensure that Tank can run multiple versions of the same app, as well as
being able to reload app code if it changes, it is recommended that this method is used
whenever you want to access code in the python location.

For example, imagine you had the following structure:

```
tk-multi-myapp
   |- app.py
   |- info.yml
   \- python
       |- __init__.py   <--- Needs to contain 'from . import tk_multi_myapp'
       \- tk_multi_myapp 
```

The above structure is common; `app.py` is a light weight wrapper and the module `tk_multi_myapp` module
contains the actual code payload. In order to import this in a Tank friendly way, you need to run the 
following when you want to load the payload module inside of `app.py`:

```python
module_obj = self.import_module("tk_multi_myapp")
```


### get_setting()
Get a value from the app's settings.

`setting type` *Application*.**get_setting**( `str` **key**, **default** )

**Parameters and Return Value**
* `str` **str key** --  settings key
* **default** --  default value to return
* **Returns:** Value for the setting.

**Example**
```python
>>> app.get_setting('entity_types')
['Sequence', 'Shot', 'Asset', 'Task']
```

### get_template()
Returns a template object for a particular template setting in the app configuration.
This method will look at the app configuration, determine which template is being referred to 
in the setting, go into the main platform Template API and fetch that particular template object.

`Template`  *Application*.**get_template**( `str` **key** )

**Parameters and Return Value**

* `str` **key** -- Settings key.
* **Returns:** A [Template Object](#template)

### get_template_by_name()
Note: This is for advanced use cases - Most of the time you should probably use **get_template()**.
Find a particular template, the way it is named in the master config file `templates.yml`.
This method will access the master templates file directly and pull out a specifically named
template without using the app config. Note that using this method may result in code which
is less portable across studios, since it makes assumptions about how templates are named
and defined in the master config. Generally speaking, it is often better to access
templates using the app configuration and the **get_template()** method.


`Template`  *Application*.**get_template_by_name**( `str` **key** )

**Parameters and Return Value**
* `str` **key** -- Name of template.
* **Returns:** A [Template Object](#template)

### execute_hook()
Shortcut for grabbing the hook name used in the settings, then calling execute_hook_by_name() on it.

*Application*.**execute_hook**( `str` **key**, **\*\*kwargs** )

**Parameters and Return Value**
* `str` **key** -- The hook as named in settings.
* **\*\*kwargs** -- Key word arguments which are passed to the hook.
* **Returns:** The return value of executing the hook.


### execute_hook_by_name()
Execute the named hook.

*Application*.**execute_hook_by_name**( `str` **hook_name**, **\*\*kwargs** )

**Parameters and Return Value**
* `str` **hook_name** -- The hook name.
* **\*\*kwargs** -- Key word arguments which are passed to the hook.
* **Returns:** The return value of executing the hook.


### ensure_folder_exists()
Make sure that the given folder exists on disk.

Convenience method to make it easy for apps and engines to create folders
in a standardized fashion. While the creation of high level folder structure
such as Shot and Asset folders is typically handled by the folder creation system
in Tank, Apps tend to need to create leaf-level folders such as publish folders
and work areas. These are often created just in time of the operation.

*Application*.**ensure_folder_exists**( `str` **path**)

**Parameters and Return Value**
* `str` **path** -- The path to ensure exists.
* **Returns:** Nothing


### log_debug()
Uses the current engines logging to log a debug message.

*Application*.**log_debug**( `str` **msg** )

**Parameters and Return Value**
* `str` **msg** -- The message to log.

### log_info()
Uses the current engines logging to log a info message.

*Application*.**log_info**( `str` **msg** )

**Parameters and Return Value**
* `str` **msg** -- The message to log.

### log_warning()
Uses the current engines logging to log a warning message.

*Application*.**log_warning**( `str` **msg** )

**Parameters and Return Value**
* `str` **msg** -- The message to log.

### log_error()
Uses the current engines logging to log a error message.

*Application*.**log_error**( `str` **msg** )

**Parameters and Return Value**
* `str` **msg** -- The message to log.

### log_exception()
Uses the current engines logging to log a exception message.

*Application*.**log_exception**( `str` **msg** )

**Parameters and Return Value**
* `str` **msg** -- The message to log.



### Using QT inside your app

You can use QT classes inside your app code. Tank will handle the import 
and gracefully manage different platform considerations in the background.
Typically, PySide is being used for QT integration, but tank may use PyQT
in certain engines. Normally, the code is pretty portable between the two
systems and it should be no problem writing code that works with both libraries.

In order to use QT, import it from Tank:

`from tank.platform.qt import QtCore, QtGui`

Tank will make sure Qt is sourced in the correct way. Keep in mind that 
many applications (for example Nuke) may not have a functional Qt that can 
be imported when they run in batch mode.

When creating a dialog, it is important to parent it properly to the host 
environment. There is nothing stopping you from managing this by yourself,
but for maximum compatibility and portabilty, we strongly suggest that you 
let Tank handle it.

When using Tank to set up your UI, just let your UI class derive from 
`QtGui.QWidget` and pass it to one of the UI factory methods that the 
engine has. For example:

```python
from tank.platform.qt import QtCore, QtGui

# derive from QtGui.QWidget for your UI components. 

class AppDialog(QtGui.QWidget):

    def __init__(self, param1, param2):
        QtGui.QWidget.__init__(self) 

# the engine is then used to correctly launch this dialog. In your app code
# you can now do create a window using the engine's factory methods.

# display widget in a modeless window:
widget_obj = self.engine.show_dialog("Dialog Title", self, AppDialog, param1, param2)

# display widget in a modal dialog - blocking call
(return_code, widget_obj) = self.engine.show_modal("Dialog Title", self, AppDialog, param1, param2)

```

What happens in the above calls is that your app widget is parented inside of a Dialog window
Tank is creating. Tank will add additional potential window constructs, menus etc. Whenever
the app widget is closed (for example using the `close()` method), the parent window that is 
used to wrap the widget will automatically close too.

If you want to run your widget as a modal dialogue, it may be useful to signal success or failure.
This is normally done in QT using the methods `QDialog.accepted()` and `QDialog.rejected()`, however
since the app widget typically derives from `QWidget`, these methods are not available. Instead, 
Tank will look for a member variable called `exit_status`. Typically, your code for a modal 
dialog could looks something like this:

```python

    def on_ok_button_clicked(self):
        # user clicked ok
        self.exit_code = QtGui.QDialog.Accepted
        self.close()
        
    def on_cancel_button_clicked(self):
        # user clicked cancel
        self.exit_code = QtGui.QDialog.Rejected
        self.close()
         
```

The call to `self.engine.show_modal()` will return the appropriate status code depending on which
button was clicked.









<a name="framework"></a>
## Framework Base Class
Base class for a framework in Tank.

Frameworks are automatically imported into the system whenever Tank
finds a framework defined in the `info.yml` for an app or an engine.
Once imported, it will be available in the `frameworks` dictionary on the host object.
For example, an app or engine (or framework) may have the following definition in its 
`info.yml`:

```yaml
frameworks:
    - {"name": "tk-framework-widget", "version": "v0.1.2"}
    - {"name": "tk-framework-tools", "version": "v0.1.5"}
```

When Tank loads the app, it will verify that the two frameworks are present in the 
environment and initialize them. Once initialized, the app that needs them can
access them via the `self.frameworks` property:

```ymal
foo_bar_module = self.frameworks["tk-framework-widget"].import_module("foo_bar")
```

In order to import a framework module into app or engine code, use the convenience method 
`module_name = tank.platform.import_framework(framework_name, module_name)`. This method
is typically executed right in the beginning of the file, before you create any methods 
or classes:

```python
import os
import sys
import tank
widgets = tank.platform.import_framework("tk-framework-widget", "widgets")

class MyBrowser(widgets.BrowserWidget):
    ...
```

Note that this only works inside of code which has been imported via the `import_module`
command - e.g. the way we recommend that Tank code is being imported into apps. For other
scenarios, use the frameworks dictionary in conjunction with the `import_module` command,
as shown above.

Frameworks are imported in an individual fashion, meaning that even though a framework
is used in two apps, each app will import its own instance of the framework. This is to 
ensure stability and encapsulation.

A framework works just like an app or an engine - it has an `info.yml` manifest, a
`framework.py` file which typically contains a class which derives from the Framework 
base class, etc.


### name property
The short name of the framework (e.g. tk-framework-widget)

### display_name property
The displayname of the framework (e.g. Widget Framework)

### description property
A short description of the framework

### version property
The version of the framework (e.g. v0.2.3)

### documentation_url property
Return the relevant documentation url for this framework.

### support_url property
Return the relevant support url for this framework.

### icon_256 property
Returns a path to the icon associated with this framework. The icon is a 256px square png.

### disk_location property
The folder on disk where this framework is located.

### cache_location property
A folder on disk where the framework can store temporary data. The cache location is unique
to this item and will not be shared with other apps or engines and it is guaranteed to exist
on disk.

### frameworks property
The frameworks currently installed for this item. 

### engine property
The engine to which this framework is connected.

### tank property
A shortcut to retrieve the Tank API instance from the current engine

### shotgun property
A shortcut to retrieve the Shotgun API instance from the current engine

### context property
A shortcut to retrieve the context from the current engine


### init_framework()
Implemented by deriving classes in order to initialize the app.
Called by the engine as it loads the framework.

### destroy_framework()
Implemented by deriving classes in order to tear down the framework. 
Called by the engine as it is being destroyed.

### import_module()
Imports and returns a module inside the `python` subfolder in a way which is reload-friendly.

module_object *Framework*.**import_module**( `str` **module_name** )

**Parameters and Return Value**
* `str` **module_name** -- The name of the module to return. The module name
  corresponds to the name of a folder in the python sub-folder.
* **Returns:** A python module object

Each Tank App, Engine or Framework can have a `python` folder which contains additional code.
In order to ensure that Tank can run multiple versions of the same framework, as well as
being able to reload framework code if it changes, it is recommended that this method is used
whenever you want to access code in the python location.

For example, imagine you had the following structure:

```
tk-framework-widget
   |- framework.py
   |- info.yml
   \- python
       |- __init__.py   <--- Needs to contain 'from . import window, button, scroll_bar'
       |- window
       |- button
       \- scroll_bar 
```

The above structure is common; `framework.py` is a light weight wrapper and the modules `window`, `button` and `scroll_bar`
contain the actual code payload. In order to import this in a Tank friendly way, you need to run the following when you 
want to load the payload module inside of `framework.py`:

```python
module_obj = self.import_module("tk_multi_myapp")
```

Note however, that typically frameworks are pulled in by *other* apps and engines, so running this 
command directly is unusual. Instead, an app or engine that wants to import a piece of a 
framework would typically go:

```python
# imports
import tank
button = tank.platform.import_framework("tk-framework-widget", "button")

# definitions
class MySpecialButton(button.TankButton):
    ...etc

```

### get_setting()
Get a value from the framework's settings.

`setting type` *Framework*.**get_setting**( `str` **key**, **default** )

**Parameters and Return Value**
* `str` **str key** --  settings key
* **default** --  default value to return
* **Returns:** Value for the setting.

**Example**
```python
>>> fw.get_setting('entity_types')
['Sequence', 'Shot', 'Asset', 'Task']
```

### get_template()
Returns a template object for a particular template setting in the Framework configuration.
This method will look at the app configuration, determine which template is being referred to 
in the setting, go into the main platform Template API and fetch that particular template object.

`Template`  *Framework*.**get_template**( `str` **key** )

**Parameters and Return Value**

* `str` **key** -- Settings key.
* **Returns:** A [Template Object](#template)

### get_template_by_name()
Note: This is for advanced use cases - Most of the time you should probably use **get_template()**.
Find a particular template, the way it is named in the master config file `templates.yml`.
This method will access the master templates file directly and pull out a specifically named
template without using the app config. Note that using this method may result in code which
is less portable across studios, since it makes assumptions about how templates are named
and defined in the master config. Generally speaking, it is often better to access
templates using the app configuration and the **get_template()** method.


`Template`  *Framework*.**get_template_by_name**( `str` **key** )

**Parameters and Return Value**
* `str` **key** -- Name of template.
* **Returns:** A [Template Object](#template)

### execute_hook()
Shortcut for grabbing the hook name used in the settings, then calling execute_hook_by_name() on it.

*Framework*.**execute_hook**( `str` **key**, **\*\*kwargs** )

**Parameters and Return Value**
* `str` **key** -- The hook as named in settings.
* **\*\*kwargs** -- Key word arguments which are passed to the hook.
* **Returns:** The return value of executing the hook.


### execute_hook_by_name()
Execute the named hook.

*Framework*.**execute_hook_by_name**( `str` **hook_name**, **\*\*kwargs** )

**Parameters and Return Value**
* `str` **hook_name** -- The hook name.
* **\*\*kwargs** -- Key word arguments which are passed to the hook.
* **Returns:** The return value of executing the hook.


### ensure_folder_exists()
Make sure that the given folder exists on disk.

Convenience method to make it easy for apps and engines to create folders
in a standardized fashion. While the creation of high level folder structure
such as Shot and Asset folders is typically handled by the folder creation system
in Tank, Apps tend to need to create leaf-level folders such as publish folders
and work areas. These are often created just in time of the operation.

*Framework*.**ensure_folder_exists**( `str` **path**)

**Parameters and Return Value**
* `str` **path** -- The path to ensure exists.
* **Returns:** Nothing


### log_debug()
Uses the current engines logging to log a debug message.

*Framework*.**log_debug**( `str` **msg** )

**Parameters and Return Value**
* `str` **msg** -- The message to log.

### log_info()
Uses the current engines logging to log a info message.

*Framework*.**log_info**( `str` **msg** )

**Parameters and Return Value**
* `str` **msg** -- The message to log.

### log_warning()
Uses the current engines logging to log a warning message.

*Framework*.**log_warning**( `str` **msg** )

**Parameters and Return Value**
* `str` **msg** -- The message to log.

### log_error()
Uses the current engines logging to log a error message.

*Framework*.**log_error**( `str` **msg** )

**Parameters and Return Value**
* `str` **msg** -- The message to log.

### log_exception()
Uses the current engines logging to log a exception message.

*Framework*.**log_exception**( `str` **msg** )

**Parameters and Return Value**
* `str` **msg** -- The message to log.









<a name="engine"></a>
## Engine Base Class


Base class for an engine in Tank.

**Example**
```python
>>> import tank
>>> tk = tank.tank_from_path("/studio/project_root")    
>>> ctx = tk.context_empty()
>>> engine = tank.platform.start_engine('tk-shotgun', tk, ctx)
<Tank Engine 0x10451b690: tk-shotgun, env: shotgun>
```

### name property
The short name of the engine (e.g. tk-maya)

### display_name  property
The displayname of the engine (e.g. Maya Engine)

### description property
A short description of the engine

### version property
The version of the engine (e.g. v0.2.3)

### instance_name property
The instance name for this engine. The instance name is the entry that is defined in 
the environment file.

### disk_location property
The folder on disk where this engine is located.

### cache_location property
A folder on disk where the engine can store temporary data. The cache location is unique
to this item and will not be shared with other apps or engines and it is guaranteed to exist
on disk.

### frameworks property
The frameworks currently installed for this item. 

### environment property
Dictionary with information about the current environment. Returns the following keys:

* `name` - the name of the environment
* `disk_location` - the location of the environment file
* `description` - a description of the environment

### context property
The current context associated with this engine.

### apps property
Dictionary of apps associated with this engine

### shotgun property
Delegates to the Tank API instance's shotgun connection, which is lazily created the first time it is 
requested.

### tank property
Returns a Tank API instance associated with this engine.

### commands property
Returns a dictionary representing all the commands that have been registered by apps in this engine. 
Each dictionary item contains the following keys:

* `callback` - function pointer to function to execute for this command.
* `properties` - dictionary with free form options - these are typically engine specific and driven 
  by convention.

### documentation_url property
Return the relevant documentation url for this engine.

### support_url property
Return the relevant support url for this engine.

### icon_256 property
Returns a path to the icon associated with this engine. The icon is a 256px square png.

### has_ui property
Indicates that the host application that the engine is connected to has a UI enabled.
This always returns False for some engines (such as the shell engine) and may vary 
for some engines, depending if the host application for example is in batch mode or
UI mode.

### init_engine()
Sets up the engine into an operational state. Executed by the system and typically 
implemented by deriving classes. This method called before any apps are loaded.

### post_app_init()
Executed by the system and typically implemented by deriving classes. 
This method called after all apps have been loaded.

### destroy()
Destroy all apps, then call destroy_engine so subclasses can add their own tear down code.
This method should not be subclassed.

### destroy_engine()
Called when the engine should tear down itself and all its apps. Implemented by deriving classes.



### import_module()
Imports and returns a module inside the `python` subfolder in a way which is reload-friendly.

module_object *Engine*.**import_module**( `str` **module_name** )

**Parameters and Return Value**
* `str` **module_name** -- The name of the module to return. The module name
  corresponds to the name of a folder in the python sub-folder.
* **Returns:** A python module object

Each Tank App or Engine can have a `python` folder which contains additional code.
In order to ensure that Tank can run multiple versions of the same app, as well as
being able to reload app code if it changes, it is recommended that this method is used
whenever you want to access code in the python location.

For example, imagine you had the following structure:

```
tk-multi-myapp
   |- app.py
   |- info.yml
   \- python
       |- __init__.py   <--- Needs to contain 'from . import tk_multi_myapp'
       \- tk_multi_myapp 
```

The above structure is common; `app.py` is a light weight wrapper and the module `tk_multi_myapp` module
contains the actual code payload. In order to import this in a Tank friendly way, you need to run the 
following when you want to load the payload module inside of `app.py`:

```python
module_obj = self.import_module("tk_multi_myapp")
```


### register_command()
Register a command with a name and a callback function. Properties can store implementation specific 
configuration, like if a tooltip is supported.  Typically called from the init_app() method of an app.

`None` *Engine*.**register_command**( `str` **name**, `function` **callback**, `dict` **properties** )

**Parameters and Return Value**
* `str` **name**
* `function` **callback**
* `dict` **properties** 

**Example**
```python
>>> engine.register_command('my new command', foo)
>>> engine.commands['my new command']
{'callback': <function __main__.foo>, 'properties': {}}
```

### get_setting()
Get a value from the engine's settings

*Engine*.**get_setting**( `str` **key**, **default** )

**Parameters and Return Value**
* **key** -- config name
* **default** -- default value to return
* **Returns:** The setting.

**Example**

```python
>>> engine.get_setting('debug_logging')
False
```

### execute_hook()
Shortcut for grabbing the hook name used in the settings, then calling execute_hook_by_name() on it.

*Engine*.**execute_hook**( `str` **key**, **\*\*kwargs** )

**Parameters and Return Value**
* `str` **key** -- The name used for the hook in settings.
* **\*\*kwargs** -- Keyword arguments to pass to the hook. 
* **Returns:** The return value from executing the hook.

**Example**
```python
>>> engine.execute_hook('hook_settings_name')
< hook return value>
```

### execute_hook_by_name()
Executes the named engine level hook. 

*Engine*.**execute_hook_by_name**( `str` **hook_name**, **\*\*kwargs** )

**Parameters and Return Value**
* `str` **hook_name** -- The name of the hook.
* **\*\*kwargs** -- Keyword arguments to pass to the hook. 
* **Returns:** The return value from executing the hook.

**Example**
```python
>>> engine.execute_hook('hook_name')
< hook return value>
```

### ensure_folder_exists()
Make sure that the given folder exists on disk.

Convenience method to make it easy for apps and engines to create folders
in a standardized fashion. While the creation of high level folder structure
such as Shot and Asset folders is typically handled by the folder creation system
in Tank, Apps tend to need to create leaf-level folders such as publish folders
and work areas. These are often created just in time of the operation.

*Engine*.**ensure_folder_exists**( `str` **path**)

**Parameters and Return Value**
* `str` **path** -- The path to ensure exists.
* **Returns:** Nothing



### show_dialog()
Displays a dialog on screen.

*Engine*.**show_dialog**( `str` **title**, `Bundle` **bundle**, `QWidget` **widget_class**, **\*args** **\*\*kwargs** )

**Parameters and Return Value**
* `str` **title** -- The title of the window
* `Bundle` **bundle** -- The app, engine or framework object associated with the UI
* `QWidget` **widget_class** -- class to instantiate. Must be derived from `QWidget`.
* **\*args** and **\*\*kwargs** -- These are passed to the class constructor 
* **Returns:** A widget object


### show_modal()
Displays a modal dialog on screen and then blocks execution until a user has closed the dialog.

*Engine*.**show_modal**( `str` **title**, `Bundle` **bundle**, `QWidget` **widget_class**, **\*args** **\*\*kwargs** )

**Parameters and Return Value**
* `str` **title** -- The title of the window
* `Bundle` **bundle** -- The app, engine or framework object associated with the UI
* `QWidget` **widget_class** -- class to instantiate. Must be derived from `QWidget`.
* **\*args** and **\*\*kwargs** -- These are passed to the class constructor 
* **Returns:** (A dialog return status, A widget object)


### _define_qt_base()

This will be called at initialisation time and will allow 
a user to control various aspects of how QT is being used
by Tank. The method should return a dictionary with a number
of specific keys, outlined below. 
        
* `qt_core` - the QtCore module to use
* `qt_gui` - the QtGui module to use
* `dialog_base` - base class for to use for Tank's dialog factory


This method can be overridden by deriving classes which want to control how 
QT is being imported. The default implementation simply imports from Pyside.
This method is called at engine init time. Any app code doing a 
`from tank.platform.qt import QtCore, QtGui` will receive 
whatever classes are being returned here.





