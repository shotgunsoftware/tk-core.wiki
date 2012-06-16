This document describes how to activate Tank for the first time
and how to manage projects and configuration.

# Installing Tank for the First time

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





# Setting up a new Project


# Managing a Project

## Checking for upgrades

## Installing new items


# Configuring a Project

## Folder Creation

## Templates

## Environments

## Hooks
 
## Multiple Roots

## Code Locations



