This page holds the release Notes for the Tank Core API.

# v0.10.7
Bug fixes and tweaks. Polish of the Starter Configuration.

* Improvements and polish to the Starter Configuration. 
* Bug: Fixed a bug which sometimes caused the wrong dependency chain to be generated
  in the case the same file was published multiple times.
* Bug: Fixed an issue with permissions and the core installer on Windows
* Feature: Ability to bubble up thumbnails on publish to associated Task and/or Entity
* Feature: Added a new method to the core API: tank_obj.entity_from_path() which lets
  you resolve the Shotgun entity that may be associated with a path on disk.

# v0.10.6
Upgraded the github backend connector to use v3 of the github API rather than v2 which has been deprecated.

# v0.10.5
Configuration updates.

# v0.10.3
Minor changes to update scripts. Shotgun user retrieval method returns more data.

* Split the update checking process into two scripts - one for the platform API
  and one for apps and engines.
* The current user retrieval method in tank.util now returns more fields. Previously
  it would only return id and type, now it returns name, email, thumbnail path.

# v0.10.2
Minor tweaks and a bug fix relating to template aliases.

* Added documentation urls to all github connected projects - whenever an app is installed from 
  github, the documentation will now point to the github wiki for that repository.
* Made the environment parameter for check_for_updates script optional, so that if you run 
  check_for_updates on a project, it will update all environments. 
* Fixed a bug which caused template aliasing to fail if a template containing an alias was
  contained inside a nested data structure in the configuration.

# v0.10.1
Minor tweaks following the big 0.10 release.

* Fixed a bug in the installer which caused some scripts not to have executable permissions after install.
* Tweaks to our standard starter configuration

# v0.10.0
API Platform Refactor and new App Store Concept.

This release contains a large number of major changes. It is not compatible with previous versions 
of Tank and the entire distribution and deployment model is different as of v0.10.0. In addition 
to making changes to the way the Tank infrastructure works, we have also added a number of new features:

* Tank work works with multiple roots on disk, so you can have assets located on one disk mount and 
  shots on another.
* We have improved and changed the configuration formats for templates and metadata to make them
  more flexible and future proof.
* The Shotgun Actions have been refactored and are now more flexible and powerful.
* We have added new API calls for retrieving data from shotgun for published items.


# v0.9.0
Dependency Handling and Tank Types support.

Details:
* Improved dependency handling
* Published data in shotgun now has a notion of type
* Environments now contain multiple engines
* Hooks are shared across environments

# v0.8.4
Fixed bugs.

Details:
* Exposed SequenceTemplate class in main Tank namespace.
* Fixed a bug where external paths would produce an invalid Context.
* Added an app location property to all apps which holds the path to the app code on disk.
* Better error reporting when Shotgun data required by the folder creation is missing.
* Better error reporting when apps error at startup.
* Better error reporting when an environemnt cannot be initialized.
      
    
# v0.8.3
Fixed bugs.

Details:
* Fixed an issue where some context strings were returned as unicode rather than string.
* Fixed an issue with windows paths being incorrectly compared if a windows application was using slashes even on windows.
* Fixed a bug where a context factory method raised an exception in some cases rather than returning an empty context.
      
# v0.8.2
Fixed bugs.

Details:
* Fixed a bug where paths were incorrectly stored in our cache database on windows machines.
    
    
# v0.8.1
Fixed bugs.

Details:
* Fixed a bug where context fields were returned in a generic way by Context.as_template_fields. The as_template_fields interface has changed to take a template as a parameter, and it will now generate fields suitable for that specific template.
* The path database stores paths in a normalized form.
* Added the ability to have compound fields in the folder creation, so that a folder name may consist of more than just a single shotgun field.
* The template configuration syntax now supports whitespace.
* Folder creation logic now suports Tasks.
* Folder creation logic now supports more complex folder names.
* Folder creation logic now validates the names and blocks illegal characters.
   
# v0.8.0
The very first release of the Tank Core API.

