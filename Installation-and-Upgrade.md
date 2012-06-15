# Installing Tank

This section contains information about how to get up and running with Tank!

Every Tank install is connected to a single Shotgun Instance. A tank installation is basically
a location on disk where tank stores all its data:

<center>
![Overview](images/install_overview.png) 
</center>

A Tank install includes a number of Engines and Apps. However, all *configuration* is on a 
per project basis. Each project is configured individually and independently. In summary, 
this means that managing a Tank installation involves the following steps:

* First, we need to hook up a shotgun site with a point on disk where we later are going to 
  install tank.
* Once we have set up our tank install location, we can deploy engines and apps to this location.
  This can happen in the form of a large bundle, containing a collection of engines and apps, or
  on a per-app basis. We can also for example upgrade any app at any point.
* Once we have apps and engines installed, we can set up a Tank project. A tank project is 
  connected to a shotgun project and always resides on disk at a point below the Tank install root.
  Whenever we set up a new project, we base the initial configuration on a *starter configuration*. 
  This may be external (e.g. provided by Shotgun Software) or may be a configuration copied from another
  project. 
  
  
### The Tank Install bundle

Whenever a new version of engines or apps are distributed, we do this in the form of a **Tank 
Bundle**. A bundle may consist of one or more apps or engines. It may also contain an update
to the Tank core APIs. It always contain an update script which handles the installation.

The scripts that are used to handle the bundle installation and maintenance are located in the 
`install` folder install the bundle.

  
# Activating Tank

The first step is to set up a location for Tank. This is all done inside of Shotgun. On your 
Shotgun server, navigate to the Preferences and create a local file storage named `Tank`:

<center>
![Storage](images/install_storage.png) 
</center>

If you are using tank on multiple platforms, specify the install location for all of them.
Also make sure that the folder exists.

**Note! It is very important that this storage is named Tank (with a capital T) - otherwise
the tank installer scripts wont be able to locate it!**

Also, create an API Script that Tank can use to communicate with Shotgun. This needs to have 
`API Admin` credentials. We recommend that you name it `Tank`:

<center>
![Script](images/install_tank_script.png) 
</center>



The next step is to run the Tank Activation script. This is located in the install bundle.
You need to pass shotgun connection settings to this script:

    :::text
    > python BUNDLE/install/activate_tank.py --help

    Usage: activate_tank.py OPTIONS
    
    Activates Tank. This script sets up the initial structures and scaffolds
    required by Tank. You only need to run this script the very first time a
    Shotgun installation is being hooked up with a Tank location on disk. Prior to
    executing this, ensure that the Shotgun installation you want to activate has
    Tank enabled and has a Local file storage named 'Tank' set up.
    
    Options:
      -h, --help            show this help message and exit
      -u SG_URL, --sg-url=SG_URL
                            URL of Shotgun server, including http or https prefix.
      -s SG_SCRIPT, --sg-script=SG_SCRIPT
                            Shotgun API script name. This will be used by Tank for
                            all its Shotgun communication.
      -k SG_KEY, --sg-key=SG_KEY
                            Shotgun API script key.
      -p SG_PROXY, --sg-proxy=SG_PROXY
                            Optional. Proxy Server to use when connecting to
                            shotgun. The proxy string should be on the forms
                            123.123.123.123, 123.123.123.123:8888 or
                            username:pass@123.123.123.123:8888
    
Running this script yields the following output:

    :::text
    > python BUNDLE/install/activate_tank.py -u http://myurl -s Tank -k API_KEY
    
    INFO 
    INFO Welcome to the Tank activation!
    INFO 
    INFO Trying to connect to to Shotgun at 'http://myurl' using script 'Tank'...
    INFO 
    INFO Ready to activate Tank.
    INFO This will connect your Shotgun Service at http://myurl with the file system root point /mnt/projects
    INFO This script will create the folder: /mnt/projects/tank
    INFO 
    Proceed with activation? [y/N]y
    INFO 
    INFO Tank will need to know the python interpreter to use on all platforms
    INFO where it will be used. If you don't plan to use Tank on a platform, just
    INFO press ENTER for that platform.
    INFO 
    Interpreter for Windows: [c:\Python26\Python.exe]
    Interpreter for Mac: [/usr/bin/python]
    Interpreter for Linux: [/usr/bin/python]
    INFO
    INFO Creating folders on disk...
    INFO Creating Tank configuration files...
    INFO 
    INFO 
    INFO Activation complete!
    INFO 
    INFO The next step is to install the Tank Code.
    INFO You do this by executing the upgrade_tank script:
    INFO 
    INFO > /usr/bin/python BUNDLE/install/upgrade_tank.py /studio.08
    INFO 
    INFO 
    
Tank is now activated! Nothing has been installed at this point, so the next step is to run the 
installer for the first time.
    
# Installing and Updating the Tank code

Managing apps are handled via the `BUNDLE/install/upgrade_tank.py`:

    :::text
    > python BUNDLE/install/upgrade_tank.py
    
    Syntax: upgrade_tank.py install_root
    
    Upgrades Tank. 
    
    This script will upgrade a given Tank installation. 
    All apps, engines and components which are out of date will be updated. 
    Once the upgrade is complete, documentation for the installed components 
    will be generated. 
    
    Set the install_root option to the root folder of your Tank installation.
    (This path is the same as the Tank Local Storage in Shotgun.)
    

This script will

* Install tank for the first time if it was just activated
* Compare the version number of an installed app with an up in the Tank bundle and if the 
  tank bundle has a more recent version it will upgrade the installed app
* Generate documentation for the collection of installed items

All existing items are backed up to aid a quick and painless rollback.

In order to upgrade, we need to tell the upgrade script which tank install to operate on:

    :::text
    > python BUNDLE/install/upgrade_tank.py /mnt/projects    
        



# Recommended tweaks to the Shotgun UI

Some things cannot be automatically configured as part of the Tank install and need to be 
manually handled. The areas where it is difficult to automate setup and modifications are typically
Shotgun UI setup - The UI Setup in Shotgun may have been modified locally by the studio installing
Tank, so there is no way of easily automating this process.

The recommended tweaks for Tank are straight forward: Tank introduces a new Shotgun Entity, called 
a **Tank Published File**, which is automatically enabled when the Shotgun *Enable Tank* preference is turned 
on. This entity needs to be made visible in Shotgun - in particular on the detail pages for 
Entities that are being operated on. Typically this means adding a "Files" tab to the detail pages
for Shot, Asset and Sequence. Just go into the design mode of those pages and add the tab:

<center>
![Design](images/sg_design.png) 
</center>
 
The recommended final result looks like this:

<center>
![Detail](images/sg_detail.png) 
</center>






<a name="new_project"></a>
# Create a new Tank Project

Once the Tank code has been successfully installed, we can set up a project in Tank. In order to do
that, we need to existing items:

* An existing Shotgun Project that we need to extend into the file system using Tank.
* A tank configuration template which holds configuration settings for the various apps and engines 
  we want to use for the project.
  
Shotgun Software will provide configs, however it is also possible to base your new project
on an existing project. 

The Tank Project config template is a folder, zip file, or url containing at least
a `core` and an `engines` folder. When a new tank project is created, this structured will be copied
across into the new project area. In addition to this, the install process will ensure that you 
configuration and setup is up to date by running migrations and install events.

All project maintenance scripts are located in the `scripts` folder in your Tank Install area.
In our example, the complete path to the scripts folder would be `/mnt/projects/tank/install/scripts`.

    :::text
    > python /mnt/projects/tank/install/scripts/setup_project.py /path/to/my/config

    INFO 
    INFO Welcome to the Tank Setup Project tool!
    INFO Connected to target Shotgun server http://myurl (v3.2.0.Dev)
    INFO 
    INFO 
    INFO The following Shotgun projects have not yet been set up with Tank:
    INFO 
    INFO [4] Demo Project - The standard Shotgun demo project
    INFO 
    Please type in the id of the project to connect to or ENTER to exit: 4
    INFO 
    INFO 
    INFO Now you need to choose a name for your project on disk.
    INFO This will be the name of the root project folder.
    INFO Please stick to alphanumerics, underscore and dash.
    INFO Press ENTER to go with the suggested name.
    INFO 
    Enter project root folder name: [demo_project] 
    INFO 
    INFO 
    INFO The project will be created in the root point /mnt/projects/demo_project
    INFO 
    INFO Attempting to create this folder.
    INFO Updated shotgun (Project.tank_name) with the project disk name.
    INFO Now copying template across into project location.
    INFO Now running custom installation scripts for all apps and engines in the template...
    INFO Processing environment /mnt/projects/demo_project/tank/config/engines/sg_nuke/env/nuke.yml...
    INFO Processing environment /mnt/projects/demo_project/tank/config/engines/sg_maya/env/maya_asset.yml...
    INFO Processing environment /mnt/projects/demo_project/tank/config/engines/sg_maya/env/maya_shot.yml...
    INFO Processing environment /mnt/projects/demo_project/tank/config/engines/sg_shotgun/env/shotgun.yml...
    INFO A Shotgun Tank Action for launching Maya was registered.
    INFO A Shotgun Tank Action for launching Nuke was registered.
    INFO A Shotgun Tank Action for folder creation has been registered in Shotgun. The action is currently not 
         restricted in any way - if you want to for example tighten up the permissions of the action, 
         you can always edit it by hand in Shotgun. For more information about how to do this, 
         see the technical documentation for this app.
    INFO A Shotgun Tank Action for launching Folders was registered.
    INFO 
    INFO Tank Project Creation Complete.
    INFO 
    INFO Tank after project script located
    INFO Creating tank type 'Rendered Image'
    INFO Creating tank type 'Stereo Rendered Image'
    INFO Creating tank type 'Maya Rig'
    INFO Creating tank type 'Nuke Script'
    INFO Creating tank type 'Maya Model'
    INFO Creating tank type 'Maya Lighting Scene'
    INFO 
    INFO README file for template:

            [omitted from docs]

    INFO 
    INFO 
    INFO Tank Project Script exiting.

The script will look for projects which don't have the `Project.tank_name` field populated yet and assume that these have not been 
configured for Tank. Select a project and then type in a project disk name. This disk name will be the name of the root 
folder for the project on disk.        

The create project script will run the appropriate install scripts for all apps and engines that are present in the environment.

<a name="fs_structure"></a>
# The file system structure of a Tank install

The file system structure of a tank install is relatively straight forward. In this section
we'll explain where the various tank components are located. Things can be split into two broad
sections: Either things are located on the **Tank Install Level** or things are on the **Project 
Level**. 

<center>
![Hierarchy](images/hierarchy.png) 
</center>

### The Tank Install Level

The install level corresponds to the `Tank` Storage in Shotgun. There one such location per 
shotgun server. All the tank content is located in a `tank` folder. The rest of the folders at
this level are typically project folders.

<center>
![Studio Level](images/studio_level.png) 
</center>

In the Tank folder, we see the following important locations:

* The **backup** location is used by Tank's installer script. Whenever something is updated by 
  the installer, the previous version will be put in the backup area rather than being deleted.
* The **config** location contains high level configuration. The most important configuration 
  here is the config file which tells tank which Shotgun url and script to use when communicating
  with shotgun. All files in this location are auto generated by the install scripts and are 
  normally never updated by hand.
* The **doc** folder contains auto generated documentation for all your currently installed
  engines and apps. Every time you run the upgrade script, the documentation will be automatically
  generated.
* The **install** location contains the source code for all installed items.

Taking a closer look at the **install location**, we can see how it is split up into Core, Engines and 
Apps:

<center>
![Install Level](images/install_directory.png) 
</center>
 
* The **Core** and **scripts** folders contain the core Tank API. The `tank` module is located in 
  the `core/python` folder, so this typically needs to be in the `PYTHONPATH`.
* All engines are in the `engines` folder. 
* Each engine has an `apps` folder containing all apps for that folder.
  
### The Tank Project Level

Each project also has a Tank folder where various tank specific data is kept. The configuration
folder is particularly interesting, since it holds all the configuration for a project:

<center>
![Project Level](images/project_level.png) 
</center>
  
The config folder contains the following items:

* The **core** folder contains the global configuration items:
    * `project` is the root folder for the tank folder configuration
    * `templates.yml` is the configuration file for the Tank API

* For each engine there are two folders:
    * The `env` folder contains all the environment files that are available for the engine.
      An environment file contains all the configuration for a particular workflow setup.
    * The `hooks` folder contains all the little script snippets (called hooks) that are used
      by the engine or its apps. 
      
      
       
