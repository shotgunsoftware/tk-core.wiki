This document contains specifications for the various file formats that Tank uses for its 
configuration and settings. 




# Tank Folder Creation Syntax


The folder configuration basically maps entities in Shotgun to locations on disk. Rather than
using a single configuration file, the configuration is in the form of a "mini file system" which is 
expanded for each unit which is configured. Some folders in this mini file system represents
a static folder on disk, that is essentially just copied across into the target area as 
folders are created. But more importantly, some folders represent a shotgun query, and therefore
become multiple folders on disk.

<center>
![configuration](images/core_config.png) 
</center>

The above image shows the configuration. It always starts with a folder named "project". 
This always represents the connected project in Shotgun. Below this level we have static 
folders which the folder creator will automatically create, for example the **sequences** folder.

However, inside the sequences folder, there is an **sequence** folder and a **sequence.yml** file. 
Whenever Tank detects a yml file with the same name as a folder, it will read the contents of the yml file
and add the desired dynamic behaviour. In this case, the **sequence.yml** file contains the following


The structure underneath the project folder can consist of two types of items:

* Normal Folders and files - these are simply copied across to the target location.
* A folder with a yml file (having the same name as the folder) - This represents 
  dynamic content - for example, it may be **shot** and **shot.yml** and when folders
  are created, this **shot** folder is expanded into a number of folders, one folder
  per shot. 

The dynamic configuration setup expressed in the yml files currently supports the following
modes:

* Dynamic fields based on a Shotgun Database Query. For example, this mode can be used to create
  a folder for every shot in a project.
* Dynamic fields based on a Shotgun List Field. For example, this mode can be used to create a 
  folder for every value in the Shotgun List field Asset Type found on the Asset Entity.
* Deferred folders which are only executed during a second folder creation pass.
* A special folder, typically created in a second folder creation pass, which represents the current user.

## Shotgun Query Folders

When you want a dynamic folder which corresponds to a Shotgun query, use the following syntax 
in your yml file:

```yaml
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
```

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
  

### Create With Parent Folder
A shotgun_entity folder also supports an optional flag to control whether the folder creation process
should try recurse down into it:

```yaml
# recurse down from parent folder
create_with_parent: true
```

This setting is optional and set to *false* by default. If you set it to *true*, Tank will try to 
create folders for any child entities it finds. This setting is useful whenever there is nesting 
inside shotgun data structures. For example, Sequences are typically parents to Shots in the file 
system. If you want Shots to be created whenever their parent sequence is created, 
set `create_with_parent` to true for the shot. The default setting in Tank is false, 
meaning that if you create folders for a sequence, it wont create shot folders automatically.

### Optional fields
Normally when you define the folder name (e.g. `{code}_{sg_extra_field}`), Tank requires all fields
to have values in Shotgun. For example, if the `sg_extra_field` is blank, an error message will be 
generated. If you have a field that is sometimes populated and sometimes not, you can mark it as
*optional*. This means that tank will include it if it has a value, and exclude it if the value
is blank.

You define optional fields using square brackets, like this: `{code}[_{sg_extra_field}]`. 
This would generate the following folder names:

* If `code` is AAA and `sg_extra_field` is extra, the folder name will be `AAA_extra`
* If `code` is AAA and `sg_extra_field` is blank, the folder name will be `AAA`  


### Examples

Below are a collection of examples showing how to use the filters syntax:

To find all *shots* which belong to the current project and are in progress, use the syntax below.
Note that the Shotgun Shot Entity has a link field named *project* which connects a shot to a 
project. We want to make sure that we only create folders for the shots that are associated with 
the current project. Because there is a project level higher up in the configuration file 
system, we can refer to this via the $syntax - tank will automatically create this to a 
shotgun entity link reference.

```yaml
entity_type: Shot
filters: 
    - { "path": "project", "relation": "is", "values": [ "$project" ] }
    - { "path": "status", "relation": "is", "values": [ "ip" ] }  
```

If you have a Sequence folder higher up the tree and want to create folders for all shots
which belong to that sequence, you could create the following filters:

```yaml
entity_type: Shot
filters: 
    - { "path": "project", "relation": "is", "values": [ "$project" ] }
    - { "path": "sg_sequence", "relation": "is", "values": [ "$sequence" ] }
```

To find all *assets* use this syntax:

```yaml
entity_type: Asset
filters: [ { "path": "project", "relation": "is", "values": [ "$project" ] } ]
```
    

## Shotgun List Field Folders

When you want a dynamic folder which corresponds to all the items in a Shotgun list field, use the 
following syntax in your yml file:

```yaml
# the type of dynamic content
type: "shotgun_list_field"

# the shotgun entity type to connect to
entity_type: "Asset"

# only create for values which are used in this project.
# this is optional and will be set to false if not specified.
skip_unused: false

# the shotgun field to use for the folder name
field_name: "{sg_asset_type}_type"
```

* Set type **type** field to be **shotgun_list_field**
* The **entity_type** field should be set to the Shotgun entity from which we want to pull data.
* The **field_name** field should be set to the shotgun field from which we should pull the data.
  This shotgun field must be of type list. You can use expressions if you want to add 
  static text alongside the dynamic content.
* The optional **skip_unused** will prevent the creation of directories for list field values 
  which are not used.

This folder type can be useful if you for example want to create one folder for every asset type
in Shotgun. Asset types are just a list field in Shotgun, and this folder config type makes it possible
to define a layer in the file system that reflects those asset type listings.

Please note that once folders have been created on disk, we strongly advise not to change the value
(e.g. the asset type) on the associated data. 

## Pipeline Step Folder

The pipeline step folder represents a pipeline step in Shotgun. 

```yaml
# the type of dynamic content
type: "shotgun_step"

# the shotgun field to use for the folder name. This field needs to come from a step entity.
name: "short_name"    
```

Note that you can use name expressions, just like you can with the Shotgun entity described above.
The node will look at its parent, grand parent etc. until a Shotgun Entity Folder configuration is
found. This entity folder will be associated with the step and will be used to determine which 
steps to create. (If you want to create a top level folder with pipeline steps, just use 
the shotgun entity node and set the associated type to be step!).   

By default, the step folder will try to create all the relevant steps for a particular 
entity automatically. For example, if the folder creation is triggered for a shot which has a
step node associated, steps folders will automatically be created. 

You can, however, turn this off by using the following syntax:

```yaml
# recurse down from parent folder
create_with_parent: false
```

Adding this setting to the configuration means that no step folders will be created when 
a shot folder is created. Instead, only when you run the folder creation for a task,
folders will be created. This can be useful if you want to configure user sandboxes 
and other structure which is created just before work starts.





## Shotgun Task Folder

 
The task folder represents a task in Shotgun. 

```yaml
# the type of dynamic content
type: "shotgun_task"

# the shotgun field to use for the folder name. This field needs to come from a task entity.
name: "content"    
```

Note that you can use name expressions, just like you can with the Shotgun entity described above.
The node will look at its parent, grand parent etc. until a Shotgun Entity Folder configuration is
found. This entity folder will be associated with the task and will be used to determine which 
task folders to create. 

By default, the task folder will not recurse down - for example, if the folder creation is triggered 
for a shot which has a task node associated, task folders will not automatically be created. Instead,
these folders would only be created when the folder creation is executed for that task.

You can, however, turn on creation so that tasks are created with their parent entity 
by using the following syntax:

```yaml
# recurse down from parent folder
create_with_parent: true
```



## Current User Folder

The current user folder is a special construct that let's you set up user work areas for different users.
The configuration file needs to include the following options:

```yaml
# the type of dynamic content
type: "user_workspace"

name: "login"
```

* Set type **type** field to be **user_workspace**
* The **name** field is the name that should be given to a user folder. It must consist of a combination
  of fields fetched from the Shotgun `HumanUser` entity. 
    * You can use a single field, like in the example above (e.g. `name: login`). 
    * You can use multiple fields in brackets (e.g. `name: "{firstname}_{surname}"`). 
    * If you want to include fields from other linked entities,
      you can use the standard Shotgun dot syntax (e.g `name: "{sg_group.Group.code}_{login}"`).

The current user folder is created as a deferred folder by default, meaning that it will only be executed
when a second folder creation pass is requested via the optional `engine` parameter in the create folders
method in the Tank API. Typically, this method is executed by Tank's various application launchers, just
prior to starting up an application, meaning that a user folder is created on disk just before the 
application starts up.


## Workspaces and Deferred Folder Creation

Most folder types support a deferred flag, which is false by default.

```yaml
# only create this folder when maya or nuke launches
defer_creation: ["tk-maya", "tk-nuke"]

# create this folder when any application launches, but not when normal folder
# creation runs
defer_creation: true
```

This flag makes it possible to split the folder creation in half - one part that runs in a first "global" 
pass and a second pass that runs at a later point. Typically, this pass is associated with the engine
launching (although it does not happen automatically) and allows for a user to create folders just before
engine startup. This allows for two primary workflows:

* **Workspaces** - application specific folder setups - can be created just before an application launches. 
* **User folders** - a user folder is created just before application launch. The user folder config
  construct (described above) is deferred by default.

If you want a normal, static folder to be created just in time when an application (like maya) launches,
just create a config yml file named the same as the folder and add the following:

```yaml
# type of content
type: "static"

# only create this folder for maya
defer_creation: "tk-maya"

# always create this folder in the deferred pass:
defer_creation: true
```



## Ignoring files and folders
Files that are placed in the schema scaffold will be copied across into the target
area as part of the folder creation. This copy process is handled by a core hook
so for example permissions handling can be customized for a project or studio.

Sometimes it can be useful to exclude certain files and folders from being copied across as 
part of the folder creation. For example, if you store your folder creation configs
in git or svn, you will have `.git` and `.svn` folders that you don't want to copy
to each shot or asset folder. *If there are files which you do not want to have copied, a file named
`ignore_files` can be placed in `config/core/schema` folder inside the project configuration.* 
This file should contain glob style
patterns to define files not to copy. Each pattern should be on a separate line.

```
# This is a good example of a standard ignore_files file

.svn                # no svn temp files to be copied across at folder creation time 
.git                # no git temp files to be copied across at folder creation time
.DS_Store           # no mac temp files to be copied across at folder creation time
```

You can also use wild cards, for example if you need to exclude all files with the 
`tmp` extension, just add a `*.tmp` line to the file.  



## Customizing I/O and Permissions
Shot and Asset folders often need to be created with special permissions and parameters.
Sometimes this is a simple as setting permission bits during the folder creation, and sometimes
it may be as complex as sending a remote request to a special folder creation server that will 
create the folders with the appropriate credentials, groups and permissions.

It is also common that folders on different levels in the file system tree need to have different
permissions; a work area folder is typically writeable for everybody, whereas a shot folder may 
have much stricter permissions.

Tank allows for customization of the folder creation via a single hook. As the folder creation 
API call is traversing the folder configuration and deciding which folders should be created, 
it builds up a list of items that need to be created. These items can be both files and folders.
As the final step of the folder creation, this list is past into a hook to handle the actual folder
processing. Alongside, the actual file names of the items to be created, the hook also passes the 
configuration yml metadata files from the folder creation config. This is handy if you for example
want to control permissions of the created files - you can then add your own custom permissions
settings in the yml files in the folder creation config, and this configuration data will be passed
into the hook at folder creation time.

A simple folder creation hook could look something like this:

```python

class ProcessFolderCreation(Hook):
    
    def execute(self, items, preview_mode, **kwargs):
        """
        The default implementation creates folders recursively using open permissions.
        
        This hook should return a list of created items.
        
        Items is a list of dictionaries. Each dictionary can be of the following type:
        
        Standard Folder
        ---------------
        This represents a standard folder in the file system which is not associated
        with anything in Shotgun. It contains the following keys:
        
        * "action": "folder"
        * "metadata": The configuration yaml file for this item
        * "path": path on disk to the item
        
        Entity Folder
        -------------
        This represents a folder in the file system which is associated with a 
        shotgun entity. It contains the following keys:
        
        * "action": "entity_folder"
        * "metadata": The configuration yaml file for this item
        * "path": path on disk to the item
        * "entity": Shotgun entity link dict with keys type, id and name.
        
        File Copy
        ---------
        This represents a file copy operation which should be carried out.
        It contains the following keys:
        
        * "action": "copy"
        * "metadata": The configuration yaml file associated with the directory level 
                      on which this object exists.
        * "source_path": location of the file that should be copied
        * "target_path": target location to where the file should be copied.
                
        
        File Creation
        -------------
        This is similar to the file copy, but instead of a source path, a chunk
        of data is specified. It contains the following keys:
        
        * "action": "create_file"
        * "metadata": The configuration yaml file associated with the directory level 
                      on which this object exists.
        * "content": file content
        * "target_path": target location to where the file should be copied.
 
        """
        
        # set the umask so that we get true permissions
        old_umask = os.umask(0)
        folders = []
        try:

            # loop through our list of items
            for i in items:
                
                action = i.get("action")
                
                if action == "entity_folder" or action == "folder":
                    # folder creation
                    path = i.get("path")    
                    if not os.path.exists(path):
                        if not preview_mode:
                            # create the folder using open permissions
                            os.makedirs(path, 0777)
                        folders.append(path)
                
                elif action == "copy":
                    # a file copy
                    source_path = i.get("source_path")
                    target_path = i.get("target_path")
                    if not os.path.exists(target_path):
                        if not preview_mode:
                            # do a standard file copy
                            shutil.copy(source_path, target_path)
                            # set permissions to open
                            os.chmod(target_path, 0666)
                        folders.append(target_path)
    
                elif action == "create_file":
                    # create a new file based on content
                    path = i.get("path")
                    parent_folder = os.path.dirname(path)
                    content = i.get("content")
                    if not os.path.exists(parent_folder) and not preview_mode:
                        os.makedirs(parent_folder, 0777)
                    if not os.path.exists(path):
                        if not preview_mode:
                            # create the file
                            fp = open(path, "wb")
                            fp.write(content)
                            fp.close()
                            # and set permissions to open
                            os.chmod(path, 0666)
                        folders.append(path)
                    
                else:
                    raise Exception("Unknown folder hook action '%s'" % action)
        
        finally:
            # reset umask
            os.umask(old_umask)

        return folders
        
        
```





