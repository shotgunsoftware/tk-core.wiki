
Welcome to Tank! If this is your first exposure to Tank, we recommend following a few 
guidelines on your initial install to 
help you get a feel for the way Tank's configuration works.  This exercise will help provide a basis for in
turn mapping it into your studio's production workflow and structure. Please read the entire doc before
starting!




# Setting up a Test Install

### Install Tank to a Temp Location

Follow the instructions on **[Installing Tank](Tank-Setup-and-Configuration)**, but when 
setting up the Tank Storage, temporarily point Tank to a scratch area on 
disk (like `/tmp/tank`) for testing.


### Create a Test Project

Now create a test project in Shotgun that can be used to validate your Tank install. Once you
have created the project, run the Tank project setup script and set up tank for this new test 
project. Use the standard starter config that was downloaded as part of the Tank activation.
For more instructions, see the [Tank Setup Documentation](Tank-Setup-and-Configuration).


## Create Shotgun Structure

Now go to Shotgun and set up some structure in your test project.
Make sure you have at least a Shot and that shot has an associated Sequence and 
at least one Task.

## Create Folders

Right click on your shot and create folders on disk. Tank will set up the folder 
structure on disk for this shot.

<center>
![Create Folders](images/create_folders.png) 
</center>

Please note that this structure is defined in the starter configuration. If it does not match
the structure that you normally use, you can adjust it later.

## Launch Maya/Nuke

Now nagivate to the Task you created and Launch Maya or Nuke.

<center>
![Launch Maya](images/launch_nuke.png) 
</center>

Shotgun will attempt to start the software applications based on the Shotgun 
Environment configuration. If you get a launch error like this:

<center>
![Create Folders](images/launch_sg_nuke_error.png) 
</center>

You will need to edit the shotgun.yml configuration file, which resides in the following location:

```
TEMP_LOCATION/TEST_PROJECT_FOLDER/tank/config/env/shotgun.yml
```

and make sure the launch paths for for various applications are correct. You can see 
a number of various entries on the following form, each containing default paths
to applications - but they may not match your installation path, in which case you will
need to make changes:


```yaml
      tk-shotgun-launchmaya:
        location: {name: tk-shotgun-launchmaya, type: app_store, version: v0.1.0}
        deny_permissions: []
        deny_platforms: []
        entity_types: [Task]
        engine: tk-maya
        
        linux_path: maya
        mac_path: /Applications/Autodesk/maya2012/Maya.app
        windows_path: C:\Program Files\Autodesk\Maya2012\bin\maya.exe
```

## Publish, Snapshot, Explore!

Once you have launched Nuke or Maya, try to Snapshot and Publish. Use the help menu to 
explore the documentation for the other apps that are bundled with the standard starter 
configuration!


## Next steps

Once you are up and running with Tank, you probably want to install it in a more 
permanent location rather than in a temp location. Just change the Tank storage in 
your Shotgun setup to point at your real production root and go through the activation
process described above once again. Never hesitate to drop us a line on 
[tanksupport@shotgunsoftware.com](mailto:tanksupport@shotgunsoftware.com) 
if you have any questions or need assistance!
