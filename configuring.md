# Configuring Tank

Setting up Tank and its engines and apps is an agile, incremental process. Rather than Taking over
the pipeline Tank and its tools will try to gradually blend with any existing workflows you may have.
The goal of Tank is to assist and to make workflows and processes more consistent, quicker and 
easier. There is always the option to do things manually in the file system and not go via Tank -
Tank is able to understand manually created content most of the time.

### The structure of a Tank installation

Before getting into the details of the documentation, it may be useful to explain a bit about
the structure of tank and where things go in the file system. For an overview of this, please
check out [the file system overview](installing.html#fs_structure).


### Starter Configuration

When a new project is created, a *starter configuration* is always used. This means that you never start a
new project with a blank canvas, but always start with a bunch of configuration already in place.
This simplifies the configuration process since it is often easier to reconfigure than to set
everything up from scratch.

### What options are required for an App or Engine?

For an overview of what configuration options are required for an App or engine, head over 
to the technical documentation for that app or engine - the documentation contains information
about all the various parameters and hooks that are needed.

### Configuration workflow

We recommend the following workflow when configuring Tank:

1. [Create a new project](installing.html#new_project) based on a starter config
1. (re)configure the Folder Configuration file until you are happy with your high-level 
   folder structure scaffold.
1. Decide on an environment to configure (for example Shot Lighting in Maya)
    1. Set up all the apps that you want to be part of that environment
    1. Some apps will write to disk - set up the paths for these items by adding
       templates to the master template file (unless already there)
1. Repeat the environment configuration process for each workflow you want to configure.

Of course you can always go back later and add or reconfigure apps and engines. 


<a name="schema_configuration"></a>
# Configuring the Tank Folder Creation 

The folder configuration controls the high level folder scaffold that Tank creates via its
create folder functionality. (Either via an App in Shotgun or via the API). 

**The configuration resides in the folder PROJECT_ROOT/tank/config/core/project**

This configuration basically maps entities in Shotgun to locations on disk. Rather than
using a configuration file, the configuration is in the form of a "mini file system" which is 
expanded for each unit which is configured. Some folders in this mini file system represents
a static folder on disk, that is essentially just copied across into the target area as 
folders are created. But more importantly, some folders represent a shotgun query, and therefore
multiple folders on disk.

<center>
![configuration](images/folders.png) 
</center>

The above image shows the configuration. It always starts with a folder named **project**. 
This always represents the connected project in Shotgun. Below this level we have static 
folders which the folder creator will automatically create, for example the **assets** folder.

However, inside the assets folder, there is an **asset** folder and a **asset.yml** file. Whenever
Tank detects a yml file with the same name as a folder, it will read the contents of the yml file
and add the desired dynamic behaviour. Note that files and folders starting with a . character are 
currently ignored and not copied across.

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



### Previewing the folder structure

When designing the folder structure, it is handy to be able to preview the folder output of a 
given configuration without actually creating any folders on disk. The script 
`preview_folder_structure.py`, residing in the scripts location of the Tank install will handle this.

Passing a Shotgun entity type to this script (e.g. `Shot`, `Asset` etc) will cause it to 
output all folder that would be created for all entities of that type belonging to the 
given project. 

Or, practically speaking, running the preview 
script with a `Shot` parameter is the same as going into shotgun, selecting all shots for your
project and run the Create Folders action. Except the preview script doesn't actually create the 
folders, it just prints out the paths on screen.




<a name="environment_configuration"></a>
# Apps & Engines: The Environment Configuration

Once the high level file structure has been defined, you can start creating the folder scaffold
on disk from Shotgun! This is also a good time to start thinking about what apps to run.

Since the configuration in Tank is agile, this means that rather than starting with configuring
everything and then trying things out, the approach is much more piece-meal. First, decide 
which application platform you want to start with. Now, decide on 
what pipeline operation or working you want to implement. Now, find a suitable app that can 
help you achieve this. Finally, configure this app in an *environment* and test it.

Tank allows for multiple configurations. Each configuration is called an *environment*. Environments
are organised per engine (e.g. maya, nuke etc) and there may be multiple maya environments. A 
simple pipeline typically has an asset and a shot environment. 

At startup, the engine determines which environment to load. This decision affects which apps to 
load and which configuration to use for those apps. The logic for this decision is contained in a
hook, a simple python script, which is executed.

* For more details on how the environment is chosen at startup, read about the 
  [environment hook](launch_engine.html#choose_environment).
* For more information about the environment, read about the 
  [environment config](launch_engine.html#environment_configuration) here.

### Deciding which environments to use

So how do you decide which environments you need? This too can be an agile process where you 
redefine the environments as you refine your pipeline setup. 

The basic rule is to try to find the right scope for your applications. If you are setting up
a publish app for publishing and working with files in Maya, you may ask yourself which 
part of the pipeline shares the same disk location patterns. This will define the scope of 
the environment. If for example your paths are on the form `/{sequence}/{shot}/{department}/work` 
then you may be able to create an environment which is the same for all shots and all departments.

However, if you have special rules for particular rules in some departments, you may have to create
specific environments for each department.

### Configuring an App

Once you have your environment set up and ready to go next step is to add an app to the setup.

Currently we don't have a tool for adding an app - so you need to add it manually to the environment
configuration file.

If you navigate to the technical documentation for a particular app, it will show which parameters
and hooks are required and optional for that particular app.

<a name="template_configuration"></a>
### Template configuration

Some App and Engine configuration options are of type `template`, which means that they are 
*references to the master template file*. For example, the configuration docs for an app may 
look like this:

<br/><br/>
<div style="border: 1px gray solid; padding: 10px; background-color:#AEDDF5">

##### Required Configuration Options
*    `template` **template_publish** -- Defines where publishes should go on disk. The template that 
     is being referenced need to contain the following fields: `name, version`.
*    `template` **template_work** -- A reference to a template which locates a work file on disk. 
     The template that is being referenced need to contain the following fields: `name, version`.

</div>
<br/><br/>

The app documentation tells us that we need to specify two paths on disk, one where we store the 
publish files and one where we store the template files. In addition to this, it also states
that certain fields (`name` and `version`) need to be special fields for the paths we specify.

So let's decide that we put our publish files in locations which follow the pattern 
`%(seq)s/%(shot)s/pub/%(name)s.v%(version)03d.ma`. The seq and shot fields will be supplied by 
the context that the environment executes in and the name and the version are required by the app.

Now we need to add this item to the main templates file, `core/templates.yml`. We add it as a 
name-value pair. Let's call it maya shot publish:

    :::text
    maya_shot_publish: %(seq)s/%(shot)s/pub/%(name)s.v%(version)03d.ma
    
**A word of warning! Make sure all your templates have different names!
If you create multiple templates in your config and they have the same name, tank will use the 
last one defined and ignore the others!** 
    
Now that it is present in the templates file, the Tank API can for example resolve these paths.
We can also use this path in the configuration of our publish app. In the app configuration, we
create a *reference* to the path by using its name:

    :::text
    sg_mayapub:
        template_work: 
        template_publish: maya_shot_publish
    
App configurations never contain any paths, only *references* to path patterns defined in the main 
templates file. This means that the templates file becomes the one point in the configuration where
all paths are stored. This gives a nice overview of all location that Tank knows about. Also, it 
is common that two apps will share the same path - for example a breakdown tool may also need
to know about all publish locations in the system and will therefore have `maya_shot_publish` as
part of its config.

### Template configuration Syntax

As mentioned above, entries in the template configuration form are on the following form:

    :::text
    maya_shot_publish: %(seq)s/%(shot)s/pub/%(name)s.v%(version)03d.ma

They consist of the following elements:

* A **name** that we use to identify them with in the app configurations (e.g. `maya_shot_publish`)
* A project centric **file system path pattern**, using the / character as a path separator 
  (even if you are using windows!), consisting of a mix of static and dynamic parts.
* Each **dynamic element** is on the form %( **field name** ) **format**, for example `%(shot)s`

The dynamic elements have some options to help you chop up a file system path into relevant bits.

The **format** can be either:

* **s** for a string value - e.g. `%(shot)s`
* **d** or **i** for an integer value - e.g. `%(version)03d` for a zero padded three digit
  integer and `%(version)d` for a non-padded one.

The **field name** can have various options to help narrow down valid values for that field:

* **fieldname** with no other options means that there is no validation - any path would do!
* **fieldname = default** indicates that there is a default value *default* that the system knows about.
  This means that when the tank API is constructing paths, it doesn't need input for this 
  particular field, but can construct it automatically if it is not provided by the user.
* **fieldname: left, right, mono** indicates that the field can only a have a few different values,
  in this case *left*, *right* and *mono*. Other values are not recognised.

### Image Sequences

Image sequences are handled in Tank via a special SEQ field which has some special properties.

If you want to define a template which represents an image sequence, use the following syntax

    :::text
    nuke_shot_render: %(seq)s/%(shot)s/renders/%(name)s_v%(version)03d.%(SEQ)04d.exr
    
The special `SEQ` field tells Tank to match this field against various patterns (such as 
%04d, @@@@, # etc). The `04d` part at the end works just like any other field, and informs Tank
that the file is a four digit, zero padded sequence number. 

# Creating your own Starter Configuration

In order to create a new project, you need a starter configuration. Tank comes with built in 
starter configurations. You can also create your own starter configurations for your studio.
This is useful and means that all projects will share the same file naming rules and application 
settings.

A starter configuration is basically just the contents of the `PROJECT/tank/config folder`. 
For a studio workflow, this means that the following approaches could be used:

* Whenever a new project is created (via `setup_project.py`), the starter configuration is 
  simply the configuration for another existing project. When you run the `setup_project` script,
  just point it at another project's `tank/config` folder. This means that the configuration will
  naturally evolve and improvements are carried from project to project.
* A special starter configuration is maintained in a special location and this is always used
  when a new project is created.

Two special files in the starter configuration are worth a special mention:

If the starter config has a file named README, its content will be 
displayed by the setup script. This may contain some further instructions about things 
that need manual configuration.
  
If the starter config has a python module named `after_project_create.py` it will try to load it 
and run a method called `create()`. This will happen after the configuration has been copied into 
place. You can use this script to add data dynamically to the system or to Shotgun. Sometimes this
is useful, especially if you want to ensure that key pieces of data exist in Shotgun for the project.

