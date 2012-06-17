This document describes how to activate Tank for the first time
and how to manage projects and configuration.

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
**starter config**. There are two ways to supply this starter config, either you can pull it 
directly from an existing Tank Project or you can supply one via a zip file. We describe both ways
in the following sections.

## From Starter Config zip Bundle

<center>
![Storage](images/starter_config.png) 
</center>


## Cloning an existing project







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



