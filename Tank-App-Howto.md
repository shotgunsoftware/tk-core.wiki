This document describes 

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



# Development

This section describes how to get started with App Development. In a nutshell, all you need to 
do is to create a class that derives from an application class. The following sections describes
how to do that and how to implement basic app functionality.

## Dev Setup

First step before you can start doing development is to setup your development environment.
This is relatively simple in Tank, just do the following:

### Get Tank up and running

* First of all, install Tank and set up a project. (see 
  [Installing Tank](Tank-Setup-and-Configuration) for more details).
* Now make sure that you can start an engine, such as nuke or maya. This may be done either via
  Shotgun, or by launching the engine directly via the `tank.platform.start_engine()` command.

### Create your App

Now we can go ahead and add the beginnings of an App. 

* Decide a name for your app. We recommend that you name it **tk-enginename-appname**, but it is 
  completely up to you.
* Create a folder with that name on disk (e.g. `/path/to/tk-nuke-myapp`)
* Add an `app.py` file containing the following scaffold:


```python

from tank.platform import Application

class MyApp(Application):
    
    def init_app(self):
        self.log_warning("Hello, World!") 

    def destroy_app(self):
        self.log_warning("Goodbye, World!")
```


* Add an `info.yml` file to describe which configuration parameters this app expects.
  This file should have the following structures:

  
```yaml
# expected fields in the configuration file for this app
configuration:

# the Shotgun fields that this app needs in order to operate correctly
requires_shotgun_fields:
```


* All done! You now have a Hello World Tank app! Not very exciting, but a first step. Now we need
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
entries.

* Now start your engine (tk-nuke) and you should see the app starting and stopping.
  


### Add Configuration 


### Add menu

* engine specific

### Add sub modules


### Beyond the basics

* Hooks
* engine Queue
*  









