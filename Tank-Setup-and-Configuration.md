This document describes how you install and configure Tank.
First, we go through the initial activation steps that you only need to do once for your 
Tank setup. Then we explain how you handle the setup of a brand new project.
Once we have explained how to get a project up and running, we can move on to 
*configuration* - how to add new apps to your project, how to set up your configuration files 
so that each department can get their own suite of apps. We also explain how to configure 
Tank to work with the studio file system and how it can be set up to automatically create folders
and files for disk for a new Shot or Asset.




<a name="activating_tank"></a>
# Installing Tank for the First time

Every Tank install is connected to a single Shotgun Instance. A tank installation is basically
a location on disk where tank stores all its data. A Tank install includes a number of 
Engines and Apps. However, all configuration is on a 
per project basis. Each project is configured individually and independently. 

<center>
![Overview](images/install_overview.png) 
</center>

Before you start using Tank, you need to activate your Shotgun installation. This is a simple,
straight forward process and the process is outlined below. 

## Step 1. Let us know!

First you need to let us know that you want to enable Tank on your Shotgun Server. We will carry 
out the necessary steps and send you a set of license keys. But if you are reading this document, 
you have probably already completed this step!

## Step 2. Check your inbox

Now, wait for us to send you an **activation bundle**. This is a zip file containing an activation 
script, and the email will contain detailed instructions what to do. Basically you need to unzip 
the activation bundle and execute the python script that is contained inside. But before doing so,
there are a couple of things to do.

## Step 3. Create a Tank Storage

Now we need to tell Shotgun and Tank where to look for its configuration files.
This is all done inside of Shotgun. On your 
Shotgun server, navigate to the Preferences and create a local file storage named `Tank`:

<center>
![Storage](images/install_storage.png) 
</center>

If you are using tank on multiple platforms, specify the install location for all of them.
Also make sure that the folder exists. **Please Note! It is very important that 
this storage is named Tank (with a capital T) - otherwise
the tank installer scripts wont be able to locate it!**

The Tank file storage should point to the folder where projects are normally created on disk.
The screenshot above reflects the following setup on disk:

```
/mnt/projects
         |---- project_x
         |---- project_y
         \---- project_z
```

If your configuration is more complex than this, for example using different or multiple roots,
we also provide funtionality to support this. In that case, please drop us a line 
on [tanksupport@shotgunsoftware.com](mailto:tanksupport@shotgunsoftware.com) 
and we'll help you out.


## Step 4. Run the activation script

Now execute the activation script that we emailed you. This will set up Tank and download 
the latest version of the platform API. Note that you need to be connected to the Internet in
order to do this step. And if you are using a proxy server to connect to the internet, the 
activation script supports that too -- just run it with a --help option to see all the
various extra options it supports. 

## Step 5. Tweak your Shotgun

Some things cannot be automatically configured as part of the Tank install and need to be 
manually handled. The areas where it is difficult to automate setup and modifications are typically
Shotgun UI setup - The UI Setup in Shotgun may have been modified locally by the studio installing
Tank, so there is no way of easily automating this process.

The recommended tweaks for Tank are straight forward: Tank introduces a new Shotgun Entity, called 
a **Tank Published File**, which is automatically enabled when the Shotgun *Enable Tank* preference is turned 
on. This entity needs to be made visible in Shotgun - in particular on the detail pages for 
Entities that are being operated on. Typically this means adding a new tab to the detail pages
for Shot, Asset and Sequence. Just go into the design mode of those pages and add the tab:

<center>
![Design](images/sg_design.png) 
</center>
 
The recommended final result looks like this:

<center>
![Detail](images/sg_detail.png) 
</center>

## Step 6. Activation Complete!

Activation is now complete! Congratulations! The next step is to set up a **project** to 
use with Tank. Keep reading for details on how to do that.

If you followed our example above, you will find the Tank Core installation located
in `/mnt/projects/tank/install/core`.

# Setting up a new Project

Once you have [activated Tank](#activating_tank), it is time to create your first Tank Project. 

<center>
![Storage](images/setup_project.png) 
</center>

In order to create a new project, you use the *setup_project.py* script shown in the image above.
This script will set up a new Tank project and do all the things you need in order to run 
Tank for that project. When you set up a new project, you need to tell tank about all the various
apps, engines and configuration parameters you want for your new project. We call this a 
**starter config**. There are two ways to supply this starter config: Either you can pull it 
directly from an existing Tank Project or you can supply one via a zip file. We describe both ways
in the following sections.

## From Starter Config zip Bundle

The very first time you set up a Tank project, you need a starter configuration to bootstrap
the configuration process. Starter configurations are typically just zip files containing all 
the Tank settings for a project. If you don't have another starter config zip that you intend
to use, we supply a standard config as part of the Tank platform installation. It is automatically
installed when you activate tank and you can find it in the configuration location:

<center>
![Storage](images/starter_config.png) 
</center>

Once you have decided what starter config to use, execute the setup_project script:

```
> python setup_project.py /mnt/projects/tank/config/starter_config_v1.0.12.zip
```

The script will guide you through the setup process, download all the apps and engines required 
in order to run the configuration and at the end there are typically instructions being displayed
telling you what the recommended next steps are. 


## Cloning an existing project

If you already have a project which is using Tank, and you simply want to create a new project 
with the same settings, it is easy! Simply point the setup_project script at the existing project,
and it will copy the configuration across to the new project:

```
> python setup_project.py old_project_name
```

## Check for updates

Last but not least, once you have your brand new project created, go ahead and run the tank updater!
New versions of apps and engines are released constantly, and it is likely that there are more
recent versions of the apps than the ones that are specified in your project starter configs!
(For details on how to do this, see the next section!)

# Managing a Project

Once you have done you initial setup of your project, you probably continue by doing some 
configuration adjustments. For smaller projects, it is probably fine to leave it at that. However,
for larger projects it may be necessary to do some smaller maintenance during production.
 
## Checking for updates

Similar to other App stores out there, The Tank app store constantly gets new versions for apps
and engines. These new versions may contain important bug fixes, or interesting new features.
Upgrading your apps and engines is completely optional. It is normally a quick process and 
the upgrade scripts will always prompt you before making any changes. Likewise, it is straight
forward to roll back, should you have acidentally installed a unsatisfactory version.

A single script handles the upgrade process. It is located in the **core/scripts** folder and is 
called **check_for_updates.py**. Each project is managed completely separately, and you run an update
check for a project by issuing the following command:

```
> python check_for_updates.py /mnt/projects/my_project
```

This will go through all the environments for the projects and check if there are more recent versions
for apps and engines. If you only want to process a single environment, you can use the following syntax:

```
> python check_for_updates.py /mnt/projects/my_project env_name
```

**Note!** Please note that the updates you make are local - if you upgrade an app for an environment,
it will only change for that environment - all other environments will still be using the old
version of the appp.

In addition to checking the app store, this script checks all other registered locations too, 
so it may query your local git, a github repository, a file on disk and the app store, depending
on where you have deployed your apps.

Please note that a new version of an app may introduce changes to the app configuration. 
For example, there may be a new feature which requires a new configuration parameter. In that case,
the tank upgrade script will prompt you to type in values for these parameters. 

## Checking for updates to the Platform

Sometimes we release new versions of the Tank Platform. A separate script is used to update the 
Tank Platform. It is located in the **core/scripts** folder and is 
called **check_for_platform_updates.py**. 

**Note!** Since the platform is shared between all the projects in a Tank installation, updating 
the platform affects all projects.

```
> python check_for_platform_updates.py /mnt/projects/my_project
```

The above command will check for updates to the Tank Platform associated with the specified
project. Note that all projects would be affected by and upgrade, not just the specified project.

## Installing new items

Installing a brand new app or engine is similar to the upgrade process. The two scripts
**install_app.py** and **install_engine.py** are located in the **core/scripts** folder just 
like the update script, and they too operate on an environment. For more information about
how to add an app to your environment, just run the install scripts mentioned above with no 
parameters specified.




# Configuring a Project

Once your project has been set up, it will contain a special **Tank** folder. This folder contains
all Tank specific things - most importantly the Tank configuration for the project.

<center>
![Storage](images/project_config.png) 
</center>

Currently, the configuration is something which is edited by hand -- we will be adding a
configuration UI later. The configuration is split into the following sections:

* The **core** folder contains project wide settings for how the file system 
  should be organized.
* The **env** folder contains a number of *environment configs*. Each environment defines
  a special set of apps and engines and a project typically has different environment for 
  shot and asset production - alternatively, for larger projects, there may be different
  environments for lighting, rigging, modeling etc.
* The **hooks** folder contains all the hooks that the project is using. A hook is a little
  code snippet that makes it possible to tailor certain aspects of an app or an engine
  to the studio pipeline requirements.


## Automatic Folder Creation

Tank makes it easy to create a consistent folder structure for Shots, Assets and other objects.
It is easy to configure and once folders on disk have been created, Tank "knows its way around"
the file system and understands that a folder named "ABC_123", is not just any other folder, but 
in fact represents a particular shot in Shotgun.

<center>
![configuration](images/core_config.png) 
</center>

The **core** configuration folder consists of three important pieces:

* The **templates.yml** is a configuration file which lists all the key file locations
  for this project.
* The **hooks** folder contains small snippets of python code for handling core
  operations such as folder creation. These can be customized to line up with the 
  studio requirements.
* The **schema** folder contains the configuraiton for Tank's automatic folder creation.

The folder configuration contained in the schema folder controls the high level 
folder scaffold that Tank creates via its
create folder functionality. You typically trigger this from inside of Shotgun, but there are 
other ways to do it too.

<center>
![configuration](images/create_folders.png) 
</center>

When designing the folder structure, it is handy to be able to preview the folder output of a 
given configuration without actually creating any folders on disk. As illustrated in the 
image above, you can do this by right clicking
on something in Shotgun and select **Preview Create Folders**.

The folder configuration basically maps entities in Shotgun to locations on disk. Rather than
using a single configuration file, the configuration is in the form of a "mini file system" which is 
expanded for each unit which is configured. Some folders in this mini file system represents
a static folder on disk, that is essentially just copied across into the target area as 
folders are created. But more importantly, some folders represent a shotgun query, and therefore
become multiple folders on disk . For a complete file format reference,
see our [Reference Documentation](Tank-File-Formats).


## Templates

Templates are a critical part of Tank's configuration. For every project, there is file
called **templates.yml** which contains all the templates for the entire project. This
file is located in the core area.

<center>
![configuration](images/core_config.png) 
</center>

Templates describe various locations in the file system, using placeholder tokens such as 
`{Shot}`, `{name}` or `{version}`. You can configure it any way you like. Different Tank apps
then use these templates to figure out where they should read or write their data. Typically, 
the output from one app may be the same as the input of another app (that's why it's called a 
pipeline!). This basically means that those two apps share the same template to describe 
the location for that shared data. The following figure tries to illustrate it:

<center>
![configuration](images/templates_yml.png) 
</center>

For a complete file format reference, see our [Reference Documentation](Tank-File-Formats).


## Environments

An **environment** is probably the most central piece of the Tank configuration. Environments
are the actual configuration files where you specify all the parameters that all apps and engines 
require. 

<center>
![configuration](images/env_location.png) 
</center>

An environment defines all the engines and apps that should run inside that environment, and 
it contains all the parameters for those items. You can organize your environments in 
many different ways, but it is likely that you have something like a shot and an asset 
environment - alternatively you may have a rigging, modeling and a surfacing environment on 
larger projects.

### Picking a suitable Environment

Before talking about the contents of the environment file, we need to take a step back and 
explain how tank starts up and how it decides what environment to use.

When we talk about Tank "starting up", we refer to the launch of an Engine. This happens inside 
an application, for example Maya or Nuke, typically by some startup script running a series
of python commands to start up tank (we provide such scripts in the form of apps!).

In order to start the engine, we need to pass a Context to it. A context is the Tank concept for
the current Shot, Asset or Task. You can get a context either from a Shotgun entity or from a path 
on disk, but this is all handled automatically behind the scenes in the launcher apps.

Once there is a context, we can start the Engine. The first thing the engine needs to do is to
figure out which environment to load - if the context is a Shot for example, it may load the 
shot environment. If the context is an asset, it will load the asset environment. If the current 
user is part of the R&D team and the context is a shot, it may load up the Shot Dev environment.
Choosing which environment to load is done inside a **hook**, a customizable piece of python 
script that you can modify as part of the configuration process. It is located in the core 
config location.

### The Environment File

The environment file will contain all the settings that an app or engine needs. If you upgrade
an app or an engine, any new settings will automatically be added to the environment. The 
environment file is easily edited by hand, however we are planning on providing an environment
editor UI at some point soon. For more specific information about the environment file, please
see the [Reference Documentation](Tank-File-Formats).

### Code Locations

All the apps and engines defined in the environment configuration files contains a special
configuration parameter which tells tank where to look for the code (and updates) for that 
app or engine. Currently we support a number of locations from which Tank can automatically
download, install and upgrade apps and engines: The Tank App Store, Github, local Git servers
or just a folder in the local file system. For more information about the syntax for these
various alternatives, see the [Reference Documentation](Tank-File-Formats).

### Environment Documentation

Each app and engine comes with documentation that describes all the various settings that needs
to be in the environment in order for the app to successfully start. 





## Hooks
Sometimes it is not enough to have configuration parameters for an app or an engine. Sometimes
you want to go a bit deeper and allow for some customisation of the behaviour of something.
Examples of this include:

* Allow a studio to configure how new folders are written to disk (with regard to for example
  permissions).
* Allow a studio to customize the way a scene inputs are detected when an app is presenting 
  a list of outdated objects in the scene.
* Allow a studio to control how to validate scenes prior to publishing them.

Tank supports a special settings type called a Hook. Instead of being a value, a Hook is a 
small python script which is being executed. There are two hook folders for each project, one
for system hooks and one for app hooks. 

### Core(System) hooks
Core hooks are supplied with the tank core code. These hooks may be overridden by placing a
file of the same name in the project core hooks directory.

### App hooks
Various apps and engines depend on hooks to function. To override the functionality of an
app or engine hook, change the hook file in the project hooks directory.

## Multiple Content Roots
It is possible to configure a project to have more than one root path. This is advanced usage of 
Tank and we highly recommend that you contact our support team prior to setting this up. 
In order to set up multiple roots for a project with Tank, you will need to 

* Create a **roots.yml** file that lists all the alternative Roots
* Add an Local File Storage for each root in Shotgun.
* Add alternative project directories to the folder creation config 
* Add **root_name attributes** to templates which represent paths not in the primary root. 

### Primary root
One project root must be chosen as primary. This will be the root containing the tank project 
level configuration and will be the path used when instantiating the Tank API.

### Folder Creation Config
At the top level of the folder creation definition, a directory for each project 
root should be created, each with an accompanying configuration file. 

The configuration file should have the same name as the project directories (with the 
extension ".yml") and should contain keys for type and root_name. 

```yaml
type: project
root_name: primary
```

### Templates
Templates for paths which are not in the primary root must have a root_name field with the 
name of the root as its value.

```yaml
alt_work_path:
    definition: work/{definition}/of/somesort
    root_name: alternate_root_1
```

### Roots file
A **roots.yml** file should be added to the project configuration area (where the schema and 
template.yml file are located). This file contains the key value pairs of root name to 
root paths for each platform.

```yaml
primary: 
    mac_path: /project/root/path
    linux_path: /project/root/path
    windows_path: c:\project\root\path
```

