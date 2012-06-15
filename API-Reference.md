# Tank API Reference


# Tank Core API 

## The Tank Object



tank.tank_from_path()




project_path

shotgun

version

documentation_url



template_from_path(self, path)


paths_from_template(self, template, fields, skip_keys=None)

paths_from_entity(self, entity_type, entity_id)

context_empty(self)


context_from_path(self, path)


context_from_entity(self, entity_type, entity_id)



create_filesystem_structure(self, entity_type, entity_id)


preview_filesystem_structure(self, entity_type, entity_id)

execute_hook(self, hook_name, **kwargs)


## The Context Object


project

entity

step

task

additional_entities


entity_locations

tank


as_template_fields(self, template)




## The Template Object


definition


keys

parent


missing_keys(self, fields, skip_defaults=False)


apply_fields(self, fields)


validate(self, path, fields=None, skip_keys=None)


get_fields(self, input_path, skip_keys=None)


# Exceptions


tank.TankError()


## TemplateKey Object

name

default

choices




str_from_value(self, value=None, ignore_type=False)

value_from_str(self, str_value)


validate(self, value, messages=None)
















# The App and Engine Platform

## Launching and accessing the platform

def start_engine(engine_name, tk, context):
    """
    Creates an engine and makes it the current engine.
    Returns the newly created engine object.
    
    Raises TankEngineInitError if an engine could not be started 
    for the passed context.    
    """

def current_engine():
    """
    Returns the current engine
    """



## Application Base Class



name

display_name

version

documentation_url


disk_location


engine


tank


shotgun


context



init_app()

destroy_app()


get_setting(key, default=None)


    def get_template(self, key):
        """
        A shortcut for looking up which template is referenced in the given setting, and
        calling get_template_by_name() on it.
        """


    def get_template_by_name(self, template_name):
        """
        Find the named template.
        """
        return self.tank.templates.get(template_name)
    
    def execute_hook(self, key, **kwargs):
        """
        Shortcut for grabbing the hook name used in the settings, then calling execute_hook_by_name() on it.
        """
        hook_name = self.get_setting(key)
        return self.execute_hook_by_name(hook_name, **kwargs)
    
    def execute_hook_by_name(self, hook_name, **kwargs):
        """
        Execute the named hook.
        """


    def log_debug(self, msg):
        self.engine.log_debug(msg)

    def log_info(self, msg):
        self.engine.log_info(msg)

    def log_warning(self, msg):
        self.engine.log_warning(msg)

    def log_error(self, msg):
        self.engine.log_error(msg)

    def log_exception(self, msg):
        self.engine.log_exception(msg)



## Engine Base Class

name

display_name

version

instance_name

disk_location

context

apps

shotgun

tank

commands

documentation_url



init_engine()

destroy()

destroy_engine()



register_command(self, name, callback, properties=None):

get_setting(self, key, default=None):

execute_hook(self, key, **kwargs):

execute_hook_by_name(self, hook_name, **kwargs):

create_folder(self, path):





# Utility Functions


get_shotgun_user(sg):
    """
    Retrieves a shotgun user dict (with keys for id and type)
    for the current user. Returns None if the user is not found in shotgun.
    
    This method connects to shotgun.



def find_publish(tk, list_of_paths, filters=None, fields=None):
    """
    Finds publishes in Shotgun given paths on disk.
    This method is similar to the find method in the Shotgun API,
    except that instead of an Entity type, a list of files is 
    passed into the function.
    
    In addition to a list of files, shotgun filters can also be specified.
    This may be useful if for example all publishes with a certain status
    should be retrieved.
    
    By default, the shotgun id is returned for each successfully identified path.
    If you want to retrieve additional fields, you can specify these using
    the fields parameter. 
    
    The method will return a dictionary, keyed by path. The value will be 
    a standard shotgun query result dictionary, for example
    
    {
        "/foo/bar" : { "id": 234, "code": "some data" },
        "/foo/baz" : { "id": 23,  "code": "some more data" }
    }
    
    Fields that are not found, or filtered out by the filters parameter,
    is not returned in the dictionary.
    
    :param tk: Tank API Instance
    :param list_of_paths: List of full paths for which information should be retrieved
    :param fields: Optional list of shotgun filters to apply.
    :param fields: Optional list of fields from the matched entities to 
                   return. Defaults to id.
    :returns: dictionary keyed by path
    """
 


def register_publish(tk, context, path, name, version_number, **kwargs):
    """
    Creates a Tank Published File in Shotgun.
    
    Required parameters:
    
        tk - a Tank API instance
        
        context - the context we want to associate with the publish
        
        path - the path to the file or sequence we want to publish
        
        name - a name, without version number, which helps distinguish 
               this publish from other publishes. This is typically
               used for grouping inside of Shotgun so that all the
               versions of the same "file" can be grouped into a cluster.
               For example, for a maya publish, where we track only
               the scene name, the name would simply be that: the scene
               name. For something like a render, it could be the scene
               name, the name of the AOV and the name of the render layer.
               
        version_number - the verison numnber of the item we are publishing.
    
    Optional arguments:
    
        task - a shotgun entity dictionary with id and type (which should always be Task).
               if no value is specified, the task will be grabbed from the context object.
    
        comment - a string containing a description of the comment
        
        thumbnail_path - a path to a thumbnail (png or jpeg) which will be uploaded to shotgun
                         and associated with the publish.
        
        dependency_paths - a list of file system paths that should be attempted to be registered
                           as dependencies. Files in this listing that do not appear as publishes
                           in shotgun will be ignored.
        
        tank_type - a tank type in the form of a string which should match a tank type
                    that is registered in Shotgun.
        
    Future:
    - error handling
    - look at a project level config to see if publish should succeed if Shotgun is down?
    - if Shotgun is down, log to sqlite and try again later?
    """


