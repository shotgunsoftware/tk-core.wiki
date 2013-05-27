The screencast video below gives a brief introduction to how to develop Tank Apps: 

<iframe src="https://player.vimeo.com/video/53080732" width="650" height="407" frameborder="0"></iframe>

Click the below link to download the Hello World app demonstrated in the screencast: 

(The code in the sample app was updated to illustrate tank 0.12.6 and above)

 Click to Download Hello World Sample 
 

 

 

## Beyond the basics - Shotgun
The app object has a shotgun handle API handle which lets you issue queries to Shotgun.
The tank.util API has a number of convenience methods to make it easy to read and write to Shotgun.
The context object (applicaton_obj.context) contains a description of what the current shotgun association is. Via the context object you can request items such as the project, the current entity, task or step.
 
## Beyond the basics - Hooks
Hooks are special configuration parameter that can be handy. Rather than representing a value such an int or a string, they represent a small piece of code that gets executed. Configuring your app to use hooks can be quite powerful and you can run things such as pre-publish validation, post-event scripts, customizable I/O operations. All via hooks.

## Beyond Development
Once you get to the point where you want to start formally track development, Tank natively supports a number of source control setups. Tank can check for updates automatically and gracefully upgrade your projects when you want to release a new version of the code.

This is basically all handled by the location key in the config. Currently, we have it set to dev which means that tank will read the app code from a folder on disk.

Once you are ready to use the app in production, the workflow is typically to tag up a version in source control and point Tank to this specific version. See the Tank API Documentation for more details.

 
## Multi Engine Apps
It is sometimes useful to create an app that runs in multiple engines. For example, there may be extensive shared functionality and only a tiny bit of host app-specific code. In order to avoid code duplication, it may in that case be better to write an App that can run in more than one engine.

Doing this is straight forward. We recommend that these Apps are prefixed with tk-multi, so for example tk-multi-setframerange. In theinfo.yml manifest file, just add a new section:

```
supported_engines: [tk-nuke, tk-maya]
```

This will validate that the app is executed in a supported engine at runtime.

Finally, in the app code you can use the engine name to branch the code:

```
if self.engine.name == "tk-maya":
    # import maya libs
    # do maya stuff
elif self.engine.name == "tk-nuke":
    # do more stuff...
```

    
    