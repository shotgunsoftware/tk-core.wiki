# Tank Quickstart

If this is your first exposure to Tank, we recommend following a few guidelines on your initial install to 
help you get a feel for the way Tank's configuration works.  This exercise will help provide a basis for in
turn mapping it into your studio's production workflow and structure. Please read the entire doc before
starting!

### Install Tank to a Temp Location

Follow the instructions on **[Installing Tank](installing.html)**, but in the [Activating 
Tank](installing.html#activating_tank) section, temporarily point Tank to a scratch area on disk for testing.

### Create a Test Project Using the Example Storage Template

Create a test project in Shotgun that can be used to validate your Tank install. When [creating the
project](installing.html#new_project), use the example storage template as your configuration directory.
This will allow you to try out the provided Tank apps without having to worry any directory mapping (which
you'll get to later).

### Remember to Create Folders Before Publishing

At the moment, entity (i.e. Sequence/Shot/Asset) folders must be created through Shotgun before publishing.
Be sure to do this before trying your first test.

<center>
![Create Folders](images/create_folders.png) 
</center>

### Test Snapshot/Publish with Maya/Nuke

Now that Tank is installed and configured, add a test Task (if one doesn't already exist), select it, and
launch Maya/Nuke through Shotgun's gear menu to set the context.

<center>
![Launch Maya](images/launch_sg_maya.png) 
</center>

Then create some test snapshots and/or publishes.

Shotgun will attempt to start the software applications based on the **[Shotgun 
Engine](../engines/sg_shotgun/sg_shotgun.html)** configuration. If you get a launch error like this:

<center>
![Create Folders](images/launch_sg_nuke_error.png) 
</center>

You will need to check out the shotgun.yml configuration file and make sure the launch path for your OS
is correct:

    :::yaml
    name: shotgun
    debug_logging : 0

    apps:
      sg_launch_nuke:
        windows_path: "C:\\Program Files\\Nuke6.3v5\\Nuke6.3.exe"
        linux_path: Nuke6.3
        mac_path: /Applications/Nuke6.3v5/Nuke6.3v5.app
        engine: sg_nuke
      ...

### Reinstall Tank to an Non-Temp Location and Customize Your Configuration

Once you've successfully created some snapshots and publishes, your initial install and configuration has been
validated and you're ready to customize it for your studio! Repeat the instructions on **[Installing 
Tank](core/installing.html)**, but go back to the [Activating Tank](installing.html#activating_tank) section
and point the install at the "official" (i.e. non-temp) location you want it to go.

Next, read up on **[Configuring Tank](configuring.html)** for more info on how to customize the templates
to match your studio's conventions.