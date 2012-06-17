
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


# Managing a Project

Once you have done you initial setup of your project, you probably continue by doing some 
configuration adjustments. For smaller projects, it is probably fine to leave it at that. However,
for larger projects it may be necessary to do some smaller maintenance during production.
 
## Checking for upgrades

Similar to other App stores out there, The Tank app store constantly gets new versions for apps
and engines. These new versions may contain important bug fixes, or interesting new features.
Upgrading your apps and engines is completely optional. It is normally a quick process and 
the upgrade scripts will always prompt you before making any changes. Likewise, it is straight
forward to roll back, should you have acidentally installed a unsatisfactory version.

A single script handles the upgrade process. It is located in the **core/scripts** folder and is 
called **check_for_updates.py**. Each environment is managed separately, and you run an update
check for an environment by issuing the following command:

```
> python check_for_updates.py /mnt/projects/my_project shot
```


In addition to checking the app store, this script checks all other registered locations too, 
so it may query your local git, a github repository, a file on disk and the app store, depending
on where you have deployed your apps.

Please note that a new version of an app may introduce changes to the app configuration. 
For example, there may be a new feature which requires a new configuration parameter. In that case,
the tank upgrade script will prompt you to type in values for these parameters. 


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


## Tank Templates and Folder Creation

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


### Automatic Folder Creation

The folder configuration controls the high level folder scaffold that Tank creates via its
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
become multiple folders on disk .


The above image at the beginning of this section shows the configuration. 
It always starts with a folder named "project". 
This always represents the connected project in Shotgun. Below this level we have static 
folders which the folder creator will automatically create, for example the **sequences** folder.

However, inside the sequences folder, there is an **sequence** folder and a **sequence.yml** file. 
Whenever Tank detects a yml file with the same name as a folder, it will read the contents of the yml file
and add the desired dynamic behaviour. In this case, the **sequence.yml** file contains the following

```yaml
# the type of dynamic content
type: "shotgun_entity"

# the shotgun field to use for the folder name
name: "code"

# the shotgun entity type to connect to
entity_type: "Sequence"

# shotgun filters to apply when getting the list of items
# this should be a list of dicts, each dict containing 
# three fields: path, relation and values
# (this is std shotgun API syntax)
# any values starting with $ are resolved into path objects
filters: [ { "path": "project", "relation": "is", "values": [ "$project" ] } ]
```

This file tells us that the **sequence** folder actually represents a shotgun query. 
The folder creation system will look for all sequences in shotgun belonging to the project
and create a folder for each one, using the *code* field as the name of the folder.
    
### Syntax for Folder Creation Control Files

The structure underneath the project folder can consist of two types of items:

* Normal Folders and files - these are simply copied across to the target location.
* A folder with a yml file (having the same name as the folder) - This represents 
  dynamic content - for example, it may be **shot** and **shot.yml** and when folders
  are created, this **shot** folder is expanded into a number of folders, one folder
  per shot. 






### Dynamic Configuration Options

The dynamic configuration setup expressed in the yml files currently supports two different
modes:

* Dynamic fields based on a Shotgun Database Query. For example, this mode can be used to create
  a folder for every shot in a project.
* Dynamic fields based on a Shotgun List Field. For example, this mode can be used to create a 
  folder for every value in the Shotgun List field Asset Type found on the Asset Entity.

#### A Dynamic folder representing a Shotgun Query

When you want a dynamic folder which corresponds to a Shotgun query, use the following syntax 
in your yml file:

    :::yaml
    # the type of dynamic content
    type: shotgun_entity

    # the shotgun entity type to connect to
    entity_type: Asset
    
    # the shotgun field to use for the folder name
    name: code    
    
    # shotgun filters to apply when getting the list of items
    # this should be a list of dicts, each dict containing 
    # three fields: path, relation and values
    # (this is std shotgun API syntax)
    # any values starting with $ are resolved into path objects
    filters: [ { "path": "project", "relation": "is", "values": [ "$project" ] } ]

* Set type **type** field to be **shotgun_entity**
* The **entity_type** field should be set to the Shotgun entity from which we want to pull data.
* The **name** field is the name that should be given to each folder. 
    * You can use a single
  field, like in the example above (e.g. `name: code`). 
    * You can use multiple fields in brackets (e.g. `name: "{asset_type}_{code}"`). 
    * If you want to include fields from other linked entities,
      you can use the standard Shotgun dot syntax (e.g `name: "{sg_sequence.Sequence.code}_{code}"`).
* The **filters** field is a Shotgun Query. It follows the Shotgun API syntax relatively closely.
  It is a list of dictionaries, and each dictionary needs to have the keys *path*, *relation* and
  *values*. For shotgun entity links, you can use the $syntax to refer to a parent folder in the 
  configuration - this is explained more in depth in the examples below.
  
Below are a collection of examples showing how to use the filters syntax:

To find all *shots* which belong to the current project and are in progress, use the syntax below.
Note that the Shotgun Shot Entity has a link field named *project* which connects a shot to a 
project. We want to make sure that we only create folders for the shots that are associated with 
the current project. Because there is a project level higher up in the configuration file 
system, we can refer to this via the $syntax - tank will automatically create this to a 
shotgun entity link reference.

    :::yaml
    entity_type: Shot
    filters: 
        - { "path": "project", "relation": "is", "values": [ "$project" ] }
        - { "path": "status", "relation": "is", "values": [ "ip" ] }  


If you have a Sequence folder higher up the tree and want to create folders for all shots
which belong to that sequence, you could create the following filters:

    :::yaml
    entity_type: Shot
    filters: 
        - { "path": "project", "relation": "is", "values": [ "$project" ] }
        - { "path": "sg_sequence", "relation": "is", "values": [ "$sequence" ] }


To find all *assets* use this syntax:

    :::yaml
    entity_type: Asset
    filters: [ { "path": "project", "relation": "is", "values": [ "$project" ] } ]

There are also more complicated filter syntaxes that can be used in the Shotgun API.
For example, we may want to create a folder for every pipeline Step that we have 
in Shotgun. A step often represents a department (e.g. Lighting) and is often represented
in some form in the file system. However, it would be elegant if only *relevant* Steps
were created. For example, if a Shot does not have any Lighting Tasks, and therefore 
no Lighting Steps, we probably shouldn't create any Lighting folders. So basically, we 
want to create a Shotgun query which returns the Steps that are in some way associated 
to the current Shot. For this we can use the special **$FROM** syntax:
    
    :::yaml
    entity_type: Step
    filters: [{"path":"$FROM$Task.step.entity", "relation": "is", "values":["$shot"]}]


    

#### A Dynamic folder representing a Shotgun List Field

When you want a dynamic folder which corresponds to all the items in a Shotgun list field, use the 
following syntax in your yml file:

    :::yaml
    # the type of dynamic content
    type: "shotgun_list_field"
    
    # the shotgun entity type to connect to
    entity_type: "Asset"
    
    # the shotgun field to use for the folder name
    field_name: "sg_asset_type"

* Set type **type** field to be **shotgun_list_field**
* The **entity_type** field should be set to the Shotgun entity from which we want to pull data.
* The **field_name** field should be set to the shotgun field from which we should pull the data.
  This shotgun field must be of type list.










## Templates

## Environments

## Hooks
 
## Multiple Roots

## Code Locations



