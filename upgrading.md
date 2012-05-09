# Upgrading your Tank Installation

Once you have installed Tank and set up your projects, you will need to upgrade the code base
regularly with new versions of Engines, Apps and core components such as the API. This is simple
and straight forward in Tank.

Every upgrade comes in the form of a bundle, often a zip file. The bundle contains an install 
script that will handle the upgrade for you. The install script will automatically look at all
your installed content and compare version numbers against the code contained in the bundle. 
Code which is out of date will be upgraded.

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
    
The upgrade app will make backups of any apps that it upgrades, to make it easy to roll back.

