This document describes how to develop your own apps using the Tank Platform.
The first section describes how to get up and running initially with a Hello World-style
app and how extend such an app into doing something useful.


# Kickstarting Development

This section describes how to get started with App Development. In a nutshell, all you need to 
do is to create a class that derives from an application class. The following sections describes
how to do that and how to implement basic app functionality.

## Dev Setup

First step before you can start doing development is to setup your development environment.
This is relatively simple in Tank, just do the following:

### Get Tank up and running

First of all, install Tank and set up a project. (see 
[Installing Tank](Tank-Setup-and-Configuration) for more details).

Now make sure that you can start an engine, such as nuke or maya. This may be done either via
Shotgun, or by launching the engine directly via the `tank.platform.start_engine()` command.

### Hello, World!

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


### Add Configuration 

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

### Add menu

Once you have your configuration nailed down, it is time to add some items to the menu.
Each application has a differnt concept here - some applications have toolbars and panes,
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

This will register a menu item called Hello, World and print the greeting once it is clicked.


### Add sub modules


### Beyond the basics

* Hooks
* engine Queue
*  








# Tank App Workflows

## Why do app development?

* easy migration between project
* configuraotn and function separated
* sharing is easier
* hooking up to other parts of the pipeline

## Basic workflow

* Create a config and the app.py
* Hook it up to a dev environment
* start iterating

## App / Logic separation

* Business logic lives in a module

## Release

* publish to git/github/app store



