# Configuring for Project with multiple roots
It is possible to configure a project to have more than one root path. To so one must create a roots.yml file, add alternative project directories to the schema and add root_name attributes to templates which represent paths not in the primary root. 

## Primary root
One project root must be chosen as primary. This will be the root containing the tank project level configuration and will be the path used when instantiating the tank api.

## Schema 
At the top level of the schema definition a directory for each project root should be created, each with an accompanying configuration file. 

The configuration file should have the same name as the project directories (with the extension ".yml") and should contain keys for type and root_name. 

example:

    type: project

    root_name: primary

## Templates
Templates for paths which are not in the primary root must have a root_name field with the name of the root as it's value.

example:

    alt_work_path:
        definition: work/{definition}/of/somesort
        root_name: alternate_root_1 

## Roots file
A roots.yml file should be added to the project configuration area (where the schema and tempalte.yml file are located). This file contains the key value pairs of root name to root paths for each platform.

example:

    primary: 
        mac_path: /project/root/path
        linux_path: /project/root/path
        windows_path: c:\project\root\path


